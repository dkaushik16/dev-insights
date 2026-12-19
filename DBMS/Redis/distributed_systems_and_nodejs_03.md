# Phase 2 --- Redis in Distributed Systems & Node.js

> Revision guide 3 of 3\
> Scope: Pub/Sub, background jobs and queues, delivery semantics,
> availability/fallback, distributed locks, and Node.js integration.

## 1. Why multiple backend instances need shared coordination

Imagine Social Echo runs three API instances: Server A, Server B, and
Server C.

A user uploads a video through Server A, but clients connected to Server
B or C may also need to know about the new video. Process-local memory
on Server A cannot directly notify the other processes.

Redis can provide shared communication or coordination, but the correct
Redis feature depends on whether the application needs a transient
broadcast, durable work, shared state, or a lock.

## 2. Redis Pub/Sub

Pub/Sub means publish/subscribe:

-   A publisher sends a message to a channel.
-   Subscribers listening to that channel receive the message.
-   Redis distributes it to subscribers that are connected at
    publication time.

Example:

``` redis
SUBSCRIBE video-events
PUBLISH video-events "New video uploaded"
```

Possible application flow:

1.  Server A receives an upload-completed event.
2.  Server A publishes an event to `video-events`.
3.  Servers B and C, if subscribed, receive it.
4.  Each server can notify clients connected to that server, for example
    through a WebSocket connection.

Redis does not itself push the event into a browser. The backend server
that owns the client connection performs that step.

### Pub/Sub delivery limitation

Redis Pub/Sub is transient and provides **at-most-once delivery**:

-   If a subscriber is disconnected when the message is published, it
    misses that message.
-   Pub/Sub does not retain the message for that subscriber to retrieve
    later.
-   It does not provide a durable job record, acknowledgement, or retry
    of an unprocessed message.

Even a connected subscriber is not proof that the application completed
the intended business action.

### When Pub/Sub is appropriate

Use it for live broadcasts where missing an individual event is
acceptable or where the application can recover the important state
elsewhere.

Example: a notification is saved in MongoDB, then a Pub/Sub event tells
connected servers to notify their local clients. If a client misses the
live event, it can fetch persisted notifications after reconnecting.

Do not rely on plain Pub/Sub as the only record of work that must
eventually complete.

## 3. Durable queues and background workers

A **job** is data describing work to perform. It is not necessarily the
file or large payload itself.

Example job:

``` js
{
  type: "TRANSCODE_VIDEO",
  videoId: "501",
  sourceObjectKey: "uploads/video-501.mp4",
  requestedResolutions: ["360p", "720p", "1080p"]
}
```

A **worker** is a process that consumes jobs and performs the work. It
can run on the same machine as an API server or, commonly, as a separate
process/container/service.

### Social Echo video-transcoding flow

1.  API server receives the upload.
2.  The source video is stored in object storage.
3.  The database records the upload/video state.
4.  The API server adds a transcode job to a durable queue.
5.  A worker claims the job.
6.  The worker generates the requested video variants.
7.  It stores the output files and updates the video record's processing
    status.
8.  The job is acknowledged as completed.

This keeps long-running processing out of the normal API request path.
The API can respond that processing has been accepted or is in progress
rather than keeping the request open until every variant is generated.

### Job lifecycle

A typical conceptual lifecycle:

``` text
Waiting -> Active / Reserved -> Completed
                         |
                         +-> Failed -> Retry or dead-letter handling
```

A queue implementation may use different names and mechanisms. The
important concepts are that a job is claimed, processed, and
acknowledged; failures need a recovery policy.

## 4. Delivery semantics: at-most-once, at-least-once, exactly-once

### At-most-once

A message is delivered zero or one time. It may be lost, but it is not
automatically redelivered.

Plain Redis Pub/Sub has this behavior.

### At-least-once

A job is delivered one or more times until it is acknowledged, subject
to the queue's durability and recovery guarantees.

If a worker crashes before acknowledgement, a queue may make the job
available again after a lease or visibility timeout. Another worker can
process it.

This prevents some lost-work scenarios but allows duplicate processing.

### Exactly-once processing

Exactly-once business effects are difficult. Consider:

1.  Worker A transcodes a video and uploads the output.
2.  Worker A crashes before acknowledging the job.
3.  The queue redelivers the job.
4.  Worker B performs the same work again.

The queue cannot necessarily know whether the first external side effect
completed before the crash.

A practical design is usually **at-least-once delivery plus idempotent
processing**, rather than assuming a job will execute exactly once.

## 5. Making background jobs idempotent

A job handler should safely tolerate receiving the same logical job more
than once.

For video transcoding, possible safeguards include:

-   Use a stable job/idempotency key for a video and requested output.
-   Use deterministic output paths, such as `videos/501/720p.mp4`.
-   Check whether the expected output already exists and is valid before
    repeating work.
-   Use database state transitions that are safe under retries.
-   Add unique constraints for records that should exist only once, such
    as `{ videoId, resolution }`.
-   Ensure duplicate completion updates do not create duplicate business
    records.

An idempotency key alone is not magic. The side effect and database
update must also be protected against races and partial completion.

## 6. Pub/Sub vs durable queue

  ----------------------------------------------------------------------------
  Question                Pub/Sub                 Durable queue
  ----------------------- ----------------------- ----------------------------
  Main purpose            Broadcast an event to   Assign work that needs
                          current subscribers     processing

  Offline consumer        Misses the event        Job can remain available,
                                                  depending on queue
                                                  durability

  Acknowledgement         No job acknowledgement  Usually has
                                                  acknowledgement/completion

  Retry                   No built-in replay of   Usually supports retry
                          missed Pub/Sub message  policies

  Typical use             Live notifications      Transcoding, email, document
                          between backend         processing
                          instances               

  Delivery model          At-most-once            Often at-least-once
  ----------------------------------------------------------------------------

A useful distinction:

-   **Event broadcast:** "Something happened; interested servers should
    know now."
-   **Job queue:** "This work must be performed and tracked until it
    reaches a terminal state."

A system may use both. For example, a durable job queue handles
transcoding, while Pub/Sub broadcasts "video processing completed" to
currently connected servers.

## 7. Redis availability and fallback strategies

Redis can fail, become unreachable, or experience high latency. The
correct fallback depends on what Redis is doing.

  -----------------------------------------------------------------------
  Redis role              Possible impact         Fallback / policy
  ----------------------- ----------------------- -----------------------
  Cache                   Cache reads/writes fail Bypass cache and read
                                                  the primary DB, while
                                                  protecting it from
                                                  overload

  Rate limiter            Shared limit state      Use a defined stricter
                          unavailable             fallback, local
                                                  limiter, or reject
                                                  sensitive operations

  Session store           Session lookup          Authentication may be
                          unavailable             unavailable; do not
                                                  silently treat every
                                                  session as valid

  Job queue               New or pending jobs may Preserve/recover work;
                          be unavailable          do not silently discard
                                                  important jobs

  Pub/Sub                 Live events can be      Recover important state
                          missed                  from durable storage
                                                  after reconnect
  -----------------------------------------------------------------------

### Cache fallback risks

If every request bypasses Redis and hits MongoDB, the database may
become overloaded. When Redis recovers, a large number of simultaneous
misses can cause a cache stampede.

Safeguards include:

-   Connection and command timeouts.
-   Circuit breakers to avoid repeatedly waiting on a failing
    dependency.
-   Bounded retries with backoff.
-   Database protection and load shedding.
-   Monitoring Redis errors and cache bypass rates.
-   Gradual cache repopulation or request coalescing after recovery.

### Do not turn infrastructure failure into a false 404

A `404 Not Found` means the application successfully established that
the resource does not exist.

If Redis misses and MongoDB is unavailable, the application's knowledge
is incomplete. It must not claim the video is absent.

Typical distinction:

-   MongoDB confirms no record: `404 Not Found`.
-   MongoDB is temporarily unavailable: often `503 Service Unavailable`.
-   Unexpected application failure: `500 Internal Server Error`.

The exact status and error contract should reflect the actual failure.

### Redis recovery and stale cache

Redis recovery does not guarantee every cached value is fresh. A stale
entry may remain until expiry or invalidation.

If the application knows certain keys may be stale, invalidate or
rebuild them. Be mindful that invalidating many keys at once can create
a stampede.

## 8. Distributed locks

A distributed lock coordinates work across processes or machines. A
common Redis pattern is:

``` redis
SET lock:video:501 request-A NX EX 10
```

Meaning:

-   `lock:video:501`: lock key.
-   `request-A`: unique owner token.
-   `NX`: create only if the key does not already exist.
-   `EX 10`: expire the lock after 10 seconds.

If the command succeeds, the caller acquired the lock. If the key
already exists, another owner currently holds it.

### Why use an expiry?

If the lock holder crashes, a lock without expiry could remain forever.
A TTL gives the lock a lease that eventually expires.

### Never blindly delete a lock

Suppose:

1.  A acquires the lock with owner token `request-A`.
2.  A runs longer than 10 seconds.
3.  The lock expires.
4.  B acquires the same lock with owner token `request-B`.
5.  A finishes and issues a blind `DEL lock:video:501`.

A could accidentally delete B's lock.

The release operation must verify ownership and delete atomically,
commonly with a Lua compare-and-delete script. Conceptually:

``` text
if stored lock value equals my owner token:
    delete the lock
```

Do not perform the comparison and deletion as separate unprotected
commands; another owner could acquire the lock between them.

### Lock expiry while work is still running

A TTL does not stop the original process from continuing its work. If A
still runs after its lease expires, B may acquire the lock and start the
same work.

Possible advanced approaches include lease renewal and fencing tokens. A
fencing token is a monotonically increasing value that lets the
protected resource reject operations from an older lock holder after a
newer owner has taken over.

Locks are not a substitute for idempotency or database constraints. Use
them only when coordination is genuinely needed, and understand the
failure model.

## 9. Using Redis from Node.js

Install the Redis client:

``` bash
npm install redis
```

Create and configure one shared client:

``` js
// config/redis.js
const { createClient } = require("redis");

const redisClient = createClient({
  url: process.env.REDIS_URL
});

redisClient.on("error", (error) => {
  console.error("Redis error:", error);
});

async function connectRedis() {
  await redisClient.connect();
}

module.exports = { redisClient, connectRedis };
```

Connect during application startup:

``` js
const { connectRedis } = require("./config/redis");

async function startServer() {
  await connectRedis();
  app.listen(process.env.PORT || 3000);
}

startServer();
```

This startup example treats Redis as required for startup. If Redis is
optional because it is only a cache, the application may instead start
in a degraded mode. That is a deliberate product/reliability decision,
not something to leave accidental.

### Basic operations

``` js
await redisClient.set("video:501:title", "Redis Basics", {
  EX: 600
});

const title = await redisClient.get("video:501:title");

await redisClient.del("video:501:title");
```

Redis strings store text. For JavaScript objects, serialize and parse:

``` js
await redisClient.set(
  "video:501",
  JSON.stringify(video),
  { EX: 600 }
);

const raw = await redisClient.get("video:501");
const cachedVideo = raw ? JSON.parse(raw) : null;
```

Treat cached data as untrusted input to the parser: handle malformed
JSON and schema/version changes safely.

## 10. Organizing cache logic

Avoid scattering Redis commands and key construction throughout every
controller. A small cache service can centralize serialization, TTL
handling, and error behavior.

``` js
// services/cacheService.js
const { redisClient } = require("../config/redis");

async function get(key) {
  try {
    const raw = await redisClient.get(key);
    return raw === null ? null : JSON.parse(raw);
  } catch (error) {
    console.error("Cache GET failed:", error);
    return null; // cache-aside caller can fall back to DB
  }
}

async function set(key, value, ttlSeconds = 600) {
  try {
    await redisClient.set(key, JSON.stringify(value), {
      EX: ttlSeconds
    });
  } catch (error) {
    console.error("Cache SET failed:", error);
    // A cache write failure need not fail a successful DB read.
  }
}

async function del(key) {
  try {
    await redisClient.del(key);
  } catch (error) {
    console.error("Cache DELETE failed:", error);
    // Log/monitor; stale data may remain until expiry.
  }
}

module.exports = { get, set, del };
```

This is a simple optional-cache abstraction, not a complete production
cache framework.

Important production refinements:

-   Distinguish a genuine cache miss from a Redis connection/command
    error for metrics and alerting.
-   Decide which failures may be swallowed and which must fail the
    request.
-   Validate cached JSON and handle serialization/schema changes.
-   Use consistent key naming and TTL policies.
-   Centralize invalidation logic where practical.
-   Add timeouts, monitoring, and tests for failure paths.
-   Avoid allowing a Redis outage to overload the primary database.

### Example controller using cache-aside

``` js
async function getVideo(req, res) {
  const videoId = req.params.id;
  const key = `video:${videoId}`;

  const cached = await cache.get(key);
  if (cached !== null) {
    return res.status(200).json(cached);
  }

  let video;
  try {
    video = await Video.findById(videoId);
  } catch (error) {
    return res.status(503).json({
      message: "Unable to fetch video at the moment."
    });
  }

  if (!video) {
    return res.status(404).json({
      message: "Video not found"
    });
  }

  await cache.set(key, video, 600);
  return res.status(200).json(video);
}
```

This illustrates the control flow. Production code should classify
database errors accurately rather than mapping every possible exception
to 503.

## 11. Cache key design checklist

A good key should be:

-   **Specific:** identify the resource or query represented.
-   **Consistent:** follow a predictable naming convention.
-   **Scoped:** include user/tenant/role dimensions when the cached
    result differs by them.
-   **Versionable when useful:** support safe schema or cache-format
    changes.
-   **Invalidatable:** make it possible to identify which data changes
    affect it.

Examples:

``` text
video:501
user:101:uploaded-video-ids
feed:home:user:101
rate:login:ip:203.0.113.10
session:abc123
revoked:token123
```

Do not omit authorization dimensions from a key if two users or tenants
can receive different data. A cache-key mistake can become a data-leak
bug, not merely a stale-data bug.

## 12. Interview-ready mental models

**Pub/Sub vs queue**

> "I use Pub/Sub for transient broadcasts to currently connected
> subscribers. I use a durable queue for work that must wait for a
> worker, be acknowledged, and be retried. Pub/Sub can lose events for
> disconnected subscribers; a queue is designed to retain pending work
> according to its durability guarantees."

**Worker reliability**

> "A worker may complete an external side effect and crash before
> acknowledging the job, so the job can be delivered again. I design
> handlers to be idempotent using stable identifiers, deterministic
> outputs, and database constraints."

**Redis outage**

> "The fallback depends on Redis's role. For a cache, I can bypass it
> and read the source of truth while protecting the database. For
> sessions, rate limiting, or durable jobs, bypassing Redis may be
> unsafe, so I define a role-specific failure policy."

**Locks**

> "A Redis lock can coordinate work using `SET key owner NX EX ttl`. The
> owner token matters: release must compare ownership and delete
> atomically. A TTL handles abandoned locks, but it does not stop an
> expired owner from continuing, so long-running work may need lease
> renewal or fencing."

## 13. Self-check questions

1.  Why can't a Redis Pub/Sub subscriber retrieve a message it missed
    while disconnected?
2.  Why is Pub/Sub not a suitable sole mechanism for important video
    transcoding work?
3.  What is the difference between a job and a worker?
4.  Why can a durable queue redeliver a job?
5.  Why is at-least-once delivery commonly paired with idempotent
    handlers?
6.  Why is exactly-once business processing difficult when external side
    effects are involved?
7.  What should happen if Redis is unavailable while it is used only as
    a cache?
8.  Why might bypassing Redis overload MongoDB?
9.  Why should a MongoDB outage after a cache miss not be returned as
    404?
10. What does `NX` do in a Redis lock acquisition?
11. Why is blind lock deletion dangerous?
12. What can happen if a lock expires while its original owner is still
    processing?
13. Why should Redis key construction and cache behavior be centralized?
14. Why must user or tenant scope sometimes be part of a cache key?

## 14. Phase 2 completion checklist

You should be able to explain and apply the following without relying on
memorized definitions:

-   [ ] Explain why Redis is useful alongside a primary database.
-   [ ] Choose a Redis data structure based on required operations.
-   [ ] Trace cache hit, cache miss, and database fallback.
-   [ ] Choose cache keys and TTLs for a feature.
-   [ ] Explain cache invalidation, stale data, and cache stampedes.
-   [ ] Identify what should and should not be cached.
-   [ ] Explain counters, likes, uniqueness, and idempotency.
-   [ ] Explain Redis-backed sessions and token revocation trade-offs.
-   [ ] Design a basic rate limiter and compare fixed window, sliding
    log, sliding counter, and token bucket.
-   [ ] Explain Pub/Sub delivery limitations.
-   [ ] Distinguish transient event broadcasts from durable background
    jobs.
-   [ ] Explain at-most-once, at-least-once, and why idempotency
    matters.
-   [ ] Define role-specific Redis outage and fallback behavior.
-   [ ] Explain safe lock ownership and expiry.
-   [ ] Describe a basic Node.js Redis integration and cache service.

**Phase completion standard:** Be able to choose keys/TTLs, reason about
invalidation and consistency, design a basic rate limiter, and explain
when Pub/Sub is appropriate versus a durable queue. These are the
completion criteria in the project roadmap.
