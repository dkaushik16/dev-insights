# Phase 2 --- Redis Fundamentals & Caching

> Revision guide 1 of 3\
> Scope: Redis fundamentals, data structures, cache-aside, TTL,
> invalidation, cache stampedes, and cache design.

## 1. What Redis is --- and what problem it solves

Redis is an in-memory data store that primarily exposes a key-value
model. Because data is held in memory, reads and writes are typically
very fast. Redis is commonly used for cache data, counters, short-lived
state, coordination, and messaging.

Redis is not automatically a replacement for the primary database.

  -----------------------------------------------------------------------
  Primary database (e.g. MongoDB)     Redis
  ----------------------------------- -----------------------------------
  Usually the durable source of truth Often stores temporary or derived
  for application records             state

  Stores complete business records    Stores values under keys using
  and relationships                   suitable data structures

  Used for durable user, video,       Used for cache entries, counters,
  booking, and transaction data       sessions, rate-limit state, and
                                      coordination

  A normal read may involve disk and  In-memory access is generally very
  query/index work                    fast
  -----------------------------------------------------------------------

Redis can be configured with persistence, but that does not mean every
Redis use should become the authoritative copy of business data. Decide
which system is the source of truth for each piece of information.

**Social Echo example**

-   MongoDB stores the authoritative video record, including its title,
    creator, and other durable fields.
-   Redis may cache `video:501` so repeated reads do not need to query
    MongoDB every time.
-   If the cache disappears, the application should normally be able to
    rebuild it from MongoDB.

### Why not query MongoDB every time?

Repeatedly querying the database for frequently requested, relatively
stable data can increase database load and response latency. A cache can
absorb repeated reads.

Caching adds complexity, though: stale values, invalidation, memory use,
cache misses, and Redis outages must all be handled.

## 2. Redis key-value model and common data structures

A Redis key identifies a value. Choose the data structure based on the
operations the application needs.

### Strings

A string stores text or serialized data and supports simple values and
atomic counters.

``` redis
SET video:501:title "Redis Basics"
GET video:501:title

SET rate:user:101 1 EX 60
INCR rate:user:101
DEL video:501:title
```

Useful for cache values, flags, identifiers, and counters. `INCR` is
atomic at Redis, but it does not automatically keep a separate MongoDB
count synchronized.

### Hashes

A hash stores fields under one Redis key. It can be useful for a compact
object-like record.

``` redis
HSET user:101 name "Asha" role "creator"
HGET user:101 name
HGETALL user:101
```

Use hashes when field-level access or updates are useful. For a
serialized JSON object, a string may be simpler.

### Lists

A list is an ordered sequence that supports operations at either end.

``` redis
LPUSH notifications:user:101 "new-follower"
RPUSH jobs:example "process-video"
LRANGE notifications:user:101 0 9
LPOP notifications:user:101
```

Lists can support simple queues, but a production job system needs more
than just a list: reservation, acknowledgement, retry, recovery, and
failure handling matter.

### Sets

A set stores unique members without duplicates.

``` redis
SADD video:501:likers user:101 user:102
SADD video:501:likers user:101
SISMEMBER video:501:likers user:101
SMEMBERS video:501:likers
SREM video:501:likers user:102
```

Adding the same member again does not create a duplicate. Sets are
useful for membership checks and unique collections. They are not a
general replacement for a database's durable relationship records.

### Sorted sets

A sorted set stores unique members with a score that determines
ordering.

``` redis
ZADD trending-videos 120 video:501
ZADD trending-videos 250 video:502
ZREVRANGE trending-videos 0 9 WITHSCORES
ZSCORE trending-videos video:501
```

Useful for ranked feeds, leaderboards, timestamp-ordered activity, and
sliding-window rate-limit logs.

### Choosing a structure

  Need                              Likely structure
  --------------------------------- ------------------
  One cached object or a counter    String
  Field-based object access         Hash
  Ordered sequence / simple queue   List
  Unique membership                 Set
  Ranking or score/time ordering    Sorted set

Do not choose a data structure just because it sounds suitable. Start
from the operations, ordering, uniqueness, and consistency requirements.

## 3. Cache-aside pattern

Cache-aside is an application-managed caching pattern:

1.  The application checks Redis.
2.  If the value exists, return it: a **cache hit**.
3.  If it does not exist, query the primary database: a **cache miss**.
4.  If the database has the record, put it in Redis with a TTL.
5.  Return the record.

``` js
async function getVideo(videoId) {
  const key = `video:${videoId}`;

  const cached = await cache.get(key);
  if (cached !== null) {
    return cached;
  }

  const video = await Video.findById(videoId);
  if (!video) {
    return null;
  }

  await cache.set(key, video, 600);
  return video;
}
```

This is conceptual code. A real implementation must define how Redis
errors, malformed cached data, and database errors are distinguished.

**Important distinction:** a cache miss means "not in Redis"; it does
not mean "not in MongoDB."

### Cache stampede

A cache stampede happens when many requests encounter the same expired
or missing key at roughly the same time. They all query the database
before any request repopulates the cache.

Possible mitigations:

-   **Request coalescing:** requests within one application instance
    share one in-flight database lookup.
-   **Locking:** one request/process refreshes the key while others
    wait, use a safe fallback, or serve stale data.
-   **Stale-while-revalidate:** serve a previous value briefly while
    refreshing it in the background, if the feature can tolerate
    staleness.
-   **TTL jitter:** add a small random variation to TTLs so many keys do
    not expire simultaneously.

A stampede is a load/concurrency problem. Stale data is a
correctness/consistency problem. They are related but not the same.

## 4. TTL and expiration

TTL means time to live: how long a key is allowed to remain before it
expires.

``` redis
SET video:501 '{"title":"Redis Basics"}' EX 600
TTL video:501
EXPIRE video:501 300
PERSIST video:501
```

Useful inspection values:

-   `TTL key` returns remaining whole seconds.
-   `PTTL key` returns remaining milliseconds.
-   `TTL` returns `-1` if the key exists without an expiry.
-   `TTL` returns `-2` if the key does not exist.

### Important `SET` behavior

A normal `SET` on an existing key replaces its value and clears its
existing TTL unless a TTL option is supplied.

``` redis
SET otp:user:101 "123456" EX 300
SET otp:user:101 "654321"
```

The second command removes the expiry. If the key should expire, set the
expiry again:

``` redis
SET otp:user:101 "654321" EX 300
```

If the intention is to replace the value but retain the existing expiry,
Redis supports `KEEPTTL`:

``` redis
SET otp:user:101 "654321" KEEPTTL
```

`GET` does not reset the TTL.

### Fixed TTL vs sliding TTL

-   **Fixed TTL:** expiry is measured from when the key is created or
    its expiry is set. Reads do not extend it.
-   **Sliding TTL:** access refreshes the expiry, so active data remains
    cached longer.

Sliding TTL can be useful for some session-like data, but frequently
accessed keys may never expire unless another cleanup policy exists. It
also causes additional writes.

### TTL is not a complete consistency strategy

TTL limits how long an entry can remain, but it does not guarantee that
data is fresh during that period. If a title changes now and the cache
has a ten-minute TTL, a stale title could still be served for the
remaining time unless the key is invalidated or updated.

TTL jitter can also reduce synchronized expiration:

``` js
const ttlSeconds = 600 + Math.floor(Math.random() * 60);
```

## 5. Cache invalidation and stale data

A common cache-aside write sequence is:

1.  Update the source-of-truth database.
2.  Delete the affected cache key.
3.  Let the next read repopulate the cache from the database.

``` js
await Video.findByIdAndUpdate(videoId, { title: newTitle });
await cache.del(`video:${videoId}`);
```

### Why update the database first?

If the application deletes the cache first, another request may miss the
cache, read the old database value before the update commits, and
repopulate Redis with stale data.

Updating MongoDB first and then deleting Redis avoids that particular
race, although it does not make the two systems one atomic transaction.

### What if Redis deletion fails?

The database update may succeed while the cache deletion fails. The old
cached value can then be served until it expires or is otherwise
invalidated.

Possible production safeguards include logging and monitoring the failed
invalidation, retrying it, using an outbox/event-driven invalidation
process, or designing the cache so stale data has a bounded and
acceptable impact.

Do not silently assume that a successful database update means Redis was
also updated.

### Invalidation across dependent keys

A video title may appear in several cached views:

``` text
video:501
user:101:uploaded-videos
category:technology:videos
home-feed:user:101
```

If those keys contain full video objects, a title update can require
invalidating every affected key. Missing one can leave a stale copy.

One design that reduces duplicated metadata is to cache feed membership
separately from video metadata:

``` text
user:101:uploaded-videos -> [501, 502, 503]
category:technology:videos -> [501, 504, 505]
home-feed:user:101 -> [501, 502, 504]

video:501 -> {"title":"Redis Basics", ...}
```

Now a title update can invalidate `video:501` while feed membership keys
remain valid. The trade-off is that building a feed requires fetching
metadata for its IDs.

This design is not always best. If a feed needs a fully precomputed
snapshot, duplicated data may be a deliberate performance trade-off.
Choose based on read cost, freshness requirements, and invalidation
complexity.

## 6. Efficiently loading feed metadata

Suppose a feed contains 20 video IDs. Fetching each metadata key with an
individual `GET` can create 20 Redis network round trips.

Use `MGET` for multiple string keys in one command:

``` redis
MGET video:501 video:502 video:503 video:504
```

With `node-redis`:

``` js
const keys = videoIds.map(id => `video:${id}`);
const values = await redisClient.mGet(keys);
```

`MGET` returns values in the same order as the requested keys. A missing
key appears as `null` in the Node.js result.

### Fetch only cache misses

If 15 of the 20 values are present, fetch only the 5 missing records
from MongoDB rather than re-fetching all 20.

Conceptual flow:

``` js
const cachedValues = await redisClient.mGet(keys);

const missingIds = [];
cachedValues.forEach((value, index) => {
  if (value === null) missingIds.push(videoIds[index]);
});

const missingVideos = missingIds.length
  ? await Video.find({ _id: { $in: missingIds } })
  : [];
```

Then populate Redis for the records found in MongoDB and reconstruct the
final response in the original feed-ID order. Database query results are
not guaranteed to preserve the input order.

For a missing record in MongoDB, do not keep treating it as an ordinary
cache miss forever if repeated requests are likely. Consider short-lived
negative caching.

## 7. Negative caching

Negative caching temporarily stores the fact that a resource was not
found.

Example marker:

``` redis
SET video:502:missing "1" EX 60
```

On a later request, the application can return `404` without querying
MongoDB again.

Use a short TTL because a record may be restored or created later. Clear
the marker when the resource is created or restored.

Do not confuse these outcomes:

-   Redis miss + MongoDB record exists: ordinary cache miss; fetch and
    cache the record.
-   Redis miss + MongoDB confirms no record: resource is not found;
    optionally negative-cache the result.
-   Redis miss + MongoDB unavailable: existence is unknown; this is not
    a 404.

## 8. What should and should not be cached?

Good candidates are often:

-   Read frequently.
-   Expensive to compute or retrieve.
-   Allowed to be slightly stale.
-   Rebuildable from a source of truth.

Examples: video metadata, popular feed fragments, aggregate counts, and
frequently read reference data.

Avoid caching something merely because it can be cached. Consider:

-   How frequently does it change?
-   How expensive is it to rebuild?
-   How stale may it safely become?
-   How large is it?
-   Does it contain sensitive information?
-   What is the invalidation strategy?

Do not store plaintext passwords in Redis. Password hashes belong in the
appropriate durable authentication store. Large media files generally
belong in object storage/CDN rather than Redis.

### Example: separate cache entries by consistency need

For a video:

-   Video metadata may tolerate a short period of staleness.
-   An aggregate like count may tolerate a small delay if it is clearly
    treated as a derived count.
-   Whether the current user has liked the video may need more careful
    handling because it affects the user's immediate interaction.

Do not assume all fields on one screen need the same TTL or consistency
guarantee.

## 9. Interview-ready mental model

A concise explanation:

> "I use Redis as a cache in front of the primary database for
> frequently read, rebuildable data. With cache-aside, the application
> checks Redis first and queries the database on a miss. I set a TTL as
> a safety bound, but I don't rely on TTL alone for freshness. After a
> database write, I invalidate affected cache entries. I also consider
> duplicated data across feed or list caches, cache stampedes, and what
> happens if Redis is unavailable."

## 10. Self-check questions

1.  Why is Redis usually not the source of truth for a Social Echo video
    record?
2.  What is the difference between a cache miss and a database record
    not existing?
3.  Why can a cache stampede overload MongoDB?
4.  Why is TTL not a complete cache invalidation strategy?
5.  Why can deleting `video:501` alone be insufficient if full video
    objects are duplicated in feed caches?
6.  What does `MGET` improve, and what does it not improve?
7.  Why must a feed response be reconstructed in its original ID order?
8.  When is negative caching useful, and why should its TTL usually be
    short?
