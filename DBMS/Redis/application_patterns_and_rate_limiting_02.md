# Phase 2 --- Redis Application Patterns

> Revision guide 2 of 3\
> Scope: counters, likes, idempotency, sessions, JWT revocation, and
> rate-limiting algorithms.

## 1. Redis counters and the source of truth

Redis supports atomic counter operations such as `INCR`:

``` redis
INCR video:501:views
```

Atomic means Redis performs that individual increment as one operation
relative to other Redis commands. Two concurrent increments will not
both read the same old value and overwrite each other.

However, atomicity inside Redis does **not** make Redis and MongoDB one
atomic system.

If MongoDB stores the durable view count and Redis stores a cached
count, failures can cause them to diverge:

-   MongoDB write succeeds, Redis increment fails.
-   Redis increment succeeds, MongoDB write fails.
-   A client retries and the same logical event is counted twice.
-   A process crashes between the two writes.

Choose which system owns the authoritative value. If Redis is only a
derived counter/cache, define how it is rebuilt or reconciled from
durable records/events.

## 2. Likes: uniqueness, concurrency, and idempotency

Consider a Social Echo user liking a video. A naive implementation
might:

1.  Check whether a like exists.
2.  If not, create one.
3.  Increment the count.

The check-then-create sequence is unsafe under concurrency. Two
simultaneous requests can both observe that no like exists and both
attempt to create one.

### Enforce uniqueness in the database

A unique compound index on `{ userId, videoId }` can ensure that a user
has at most one like record for a video.

``` js
likeSchema.index(
  { userId: 1, videoId: 1 },
  { unique: true }
);
```

The database constraint is the final protection against duplicate
records, even if two requests race.

### Increment only when a new like is actually created

Only increment the derived count when the database operation genuinely
creates a new like. A duplicate request should not increase the count
again.

The exact implementation depends on whether the application uses insert,
upsert, or another atomic operation. Handle duplicate-key outcomes
explicitly.

### What if Redis fails after the database write?

If the like record is saved but the Redis count update fails, the
durable like can still be correct while the cached count is stale. One
recovery option is to invalidate the cached count so the next read
recomputes it from the source of truth.

## 3. Idempotency

An operation is idempotent when repeating the same logical request does
not multiply its effect.

Example: a user retries a "like video" request because the network timed
out. The application should not create two likes or increment the count
twice.

Common tools:

-   Unique database constraints.
-   Idempotency keys for requests or jobs.
-   Atomic database operations.
-   Deterministic identifiers for generated outputs.
-   Explicit handling of duplicate-key responses.

Redis can help store short-lived idempotency state, but a Redis key
alone does not guarantee durable exactly-once business effects. The
durable data model and operation must also be safe against retries.

## 4. Redis for sessions and token-related use cases

### Stateless JWTs

A signed JWT can usually be validated using its signature and expiry
without a server-side session lookup. This makes validation stateless,
but it also means a copied, still-valid token may continue to work until
it expires unless the application adds a revocation mechanism.

### Token blacklist / revocation

On logout, the application can store a revoked-token marker in Redis:

``` redis
SET revoked:token123 "logged_out" EX 900
```

The expiry should not outlive the token's remaining validity. On each
protected request, the application checks whether the token is revoked.

This adds a Redis lookup to a flow that would otherwise be stateless. If
Redis is unavailable, the application needs an explicit security policy
rather than accidentally accepting every token.

### Server-side sessions

Instead of putting all session state in a self-contained JWT, the
application can issue an opaque session ID and store session data in
Redis:

``` redis
SET session:abc123 '{"userId":101,"role":"creator"}' EX 3600
```

The browser sends the session ID; the server looks it up. Logout can
delete that session key.

### Multiple devices

Use a distinct session per device:

``` text
session:device-A -> user 101
session:device-B -> user 101
user:101:sessions -> [device-A, device-B]
```

Then distinguish:

-   Log out one device: revoke/delete only that session.
-   Log out all devices: revoke all sessions belonging to the user.

The session index and individual session keys can become inconsistent if
only one write succeeds. Design cleanup and recovery behavior.

### Password changes and token invalidation

A password change does not automatically invalidate already-issued JWTs
or server-side sessions.

One approach is a user-level token version:

-   Store `tokenVersion` for the user.
-   Include the current version in newly issued JWTs.
-   Compare the token's version against the current version during
    authorization.
-   Increment the stored version to invalidate older tokens.

This requires a reliable lookup, potentially from the database or a
carefully managed cache. For server-side sessions, use a corresponding
session revocation/version strategy.

### Access and refresh tokens

-   Access tokens are usually short-lived.
-   Refresh tokens are longer-lived and need stronger protection.
-   Rotation issues a new refresh token and invalidates the old one.
-   Reuse of an already-rotated refresh token can indicate theft; the
    application may revoke the token family or affected session.
-   Secure browser cookie settings commonly include `HttpOnly`,
    `Secure`, and an appropriate `SameSite` policy.

The exact policy depends on the application's threat model and
device/session requirements.

## 5. Why rate limiting is needed

Rate limiting restricts how frequently a client can perform an operation
during a period.

It helps protect:

-   Login and password-reset endpoints from abuse.
-   APIs from excessive traffic.
-   Expensive operations from resource exhaustion.
-   Shared services from one client consuming disproportionate capacity.

Redis is useful because multiple API instances can share the same
rate-limit state. If each server kept only a local counter, a client
could send requests to different instances and receive a separate
allowance on each.

A rate limiter must define its identity key: user ID, IP address,
account, API key, endpoint, or a combination. For login, combining
account and IP dimensions can help avoid both targeted abuse and overly
broad IP blocking.

## 6. Fixed-window counter

A fixed window divides time into fixed buckets, such as one-minute
intervals.

Example: allow 10 requests per user per minute.

Conceptually:

``` redis
INCR rate:user:101:minute-123
EXPIRE rate:user:101:minute-123 60
```

Set expiry only when the counter is first created; do not blindly reset
the TTL on every increment.

**Strengths** - Simple. - Low memory use. - Easy to understand and
implement.

**Weakness** - Boundary burst: a client can send close to the full limit
at the end of one window and another full limit at the beginning of the
next. The total over a short interval can be nearly twice the configured
limit.

The increment, initial expiry, and allow/reject decision should be
coordinated atomically in a real implementation. A separate `INCR`
followed by `EXPIRE` can leave a counter without expiry if the process
fails between commands.

## 7. Sliding-window log

Store each request timestamp in a sorted set.

For a 60-second window:

1.  Remove entries older than the current time minus 60 seconds.
2.  Count the remaining entries.
3.  If the count is below the limit, add the current request.
4.  Otherwise reject it.

Conceptual Redis operations:

``` redis
ZREMRANGEBYSCORE rate:user:101 -inf <window-start>
ZCARD rate:user:101
ZADD rate:user:101 <current-timestamp> <unique-request-id>
```

The sequence must be atomic in production, commonly using a Lua script
or another atomic design.

**Strength:** accurate rolling-window behavior.

**Costs:** stores an entry per request and requires cleanup/counting
work. Memory and processing cost can become significant at high request
volumes.

## 8. Sliding-window counter

This approach approximates a rolling window using the current and
previous fixed-window counters.

Let:

-   `previous_count` = requests in the previous window.
-   `current_count` = requests in the current window.
-   `elapsed_current_window` = time elapsed in the current window.
-   `window_duration` = total window length.

Estimate:

``` text
estimated_count =
  previous_count * ((window_duration - elapsed_current_window) / window_duration)
  + current_count
```

Example with a 60-second window:

-   Previous count = 6.
-   Current count = 3.
-   30 seconds have elapsed in the current window.

``` text
estimated_count = 6 * ((60 - 30) / 60) + 3
                = 6 * 0.5 + 3
                = 6
```

The previous window is weighted by the fraction that overlaps the
rolling window.

**Strength:** lower memory cost than storing every request; smoother
behavior than a plain fixed window.

**Limitation:** it is an approximation. It assumes requests in the
previous bucket were distributed roughly evenly, which may not be true.

## 9. Token Bucket

A token bucket controls sustained request rate while allowing a limited
burst.

It has:

-   **Capacity:** maximum tokens the bucket can hold.
-   **Refill rate:** how quickly tokens are added.
-   **Request cost:** usually one token per request.

Example:

-   Capacity = 20 tokens.
-   Refill = 2 tokens per second.
-   Each request consumes 1 token.

If the bucket is full, 20 requests can be accepted immediately. A 21st
request is rejected until tokens refill. After one second, about 2
tokens are available again; after two seconds, about 4 are available,
subject to the capacity limit.

The refill calculation is time-based:

``` text
new_tokens = min(capacity, old_tokens + elapsed_time * refill_rate)
```

Then, if enough tokens exist, subtract the request cost.

**Strengths** - Allows controlled bursts. - Enforces a sustained average
rate. - Useful for APIs whose traffic naturally arrives in bursts.

**Trade-offs** - More state and calculation than a simple counter. - The
state update must be atomic across concurrent requests. - The chosen
capacity and refill rate must reflect the endpoint's risk and resource
cost.

## 10. Comparing the algorithms

  -----------------------------------------------------------------------
  Algorithm               Main behavior           Main limitation
  ----------------------- ----------------------- -----------------------
  Fixed window            Simple count per fixed  Boundary bursts
                          time bucket             

  Sliding-window log      Accurate rolling window Stores each request;
                                                  more memory/work

  Sliding-window counter  Approximate rolling     Assumes rough
                          window                  distribution within
                                                  previous window

  Token Bucket            Sustained rate plus     More complex state and
                          controlled bursts       atomic updates
  -----------------------------------------------------------------------

### Choosing by endpoint

-   Login: strict policy; consider account and IP dimensions, abuse
    signals, and a safe fallback if Redis fails.
-   Feed reads: a token bucket may allow normal bursts while limiting
    sustained abuse.
-   Expensive media or AI operation: use a limit that reflects actual
    resource cost, not only request count.

There is no universally best algorithm. Pick based on acceptable burst
behavior, precision, memory, complexity, and abuse risk.

## 11. Interview-ready mental models

**Counters and likes**

> "Redis can provide fast atomic increments, but that does not
> synchronize it transactionally with MongoDB. I keep durable
> relationships in the database, enforce uniqueness there, increment
> derived counts only when a new record is actually created, and define
> a repair or invalidation path if the cache update fails."

**Sessions and JWTs**

> "A signed JWT is generally stateless until I add revocation checks.
> Redis can hold revoked-token markers or server-side sessions with
> expiry. I choose the approach based on logout requirements,
> multi-device behavior, security, and the availability policy for
> Redis."

**Rate limiting**

> "Redis lets multiple API instances share rate-limit state. I choose
> the algorithm based on the traffic shape and endpoint risk: fixed
> window for simplicity, sliding log for precision, sliding counter for
> a lower-cost approximation, and token bucket when controlled bursts
> are useful. The check/update sequence must be atomic."

## 12. Self-check questions

1.  Why doesn't `INCR` in Redis guarantee consistency with MongoDB?
2.  Why is check-then-create unsafe for likes?
3.  What database constraint can prevent duplicate likes?
4.  What does idempotency protect against?
5.  What makes a JWT revocable if validation is otherwise stateless?
6.  How can logout-one-device differ from logout-all-devices?
7.  Why might a local in-memory rate limiter fail behind multiple API
    instances?
8.  Explain the boundary burst in a fixed-window limiter.
9.  Why is a sliding-window log more precise but more expensive?
10. How does a token bucket permit bursts without allowing unlimited
    sustained traffic?
