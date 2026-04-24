---
name: fastapi/cache
description: Add a function-level @cached decorator and cache invalidation helpers using the shared AsyncRedisClient singleton. Unlike cache-mixin (class inheritance), this decorator works on any standalone async function or service method without modifying its class.
argument-hint: "[prefix] [ttl_seconds, default 300] [optional: function names to cache e.g. get_by_id list_active]"
---

Apply function-level Redis caching for "$0" with TTL of $1 seconds (default: 300).

## Difference from cache-mixin

| | cache-mixin | cache (this skill) |
|---|---|---|
| Style | Class inheritance (`CacheMixin`) | Decorator (`@cached`) |
| Scope | Service class methods | Any async function |
| Key building | Manual via `cache_get/cache_set` | Automatic from function args |
| Best for | Full service with many cached methods | Individual functions, route handlers |

## Pipelining — batch independent commands

Use a pipeline whenever you issue **multiple Redis commands that don't depend on each other's results**. This sends them in a single round-trip instead of one network call per command.

```python
# BAD — 3 round-trips
await redis.rpush(recs_key, *ids)
await redis.expire(recs_key, 3600)
await redis.set(offset_key, 0, ex=3600)

# GOOD — 1 round-trip
pipe = redis.pipeline()
pipe.rpush(recs_key, *ids)
pipe.expire(recs_key, 3600)
pipe.set(offset_key, 0, ex=3600)
await pipe.execute()
```

**When to pipeline:**
- `set` + `expire` (or use `set(..., ex=ttl)` directly for single-key)
- `rpush` + `expire` + reset a cursor key
- `sadd` + `incr` + `expire` in a write path (e.g. recording a swipe)
- Any fan-out writes to multiple independent keys

**When NOT to pipeline:**
- The next command depends on the result of the previous one (e.g. `sismember` after `sadd` for match detection — you need to know the sadd result to decide whether a match exists)
- You need error handling per command — pipeline errors surface as a list, not exceptions

**Async pipeline note:** `redis.pipeline()` in `redis.asyncio` returns an async pipeline. Queue commands synchronously (`pipe.cmd(...)`) then `await pipe.execute()`. Do **not** `await` individual pipeline command calls — they buffer, not execute.

## Prerequisite: AsyncRedisClient must exist

`api/app/redis_client.py` must have `AsyncRedisClient` (Singleton, connection pool).
If it doesn't exist yet, create it:

```python
from typing import ClassVar, Optional
import redis.asyncio
from app.config import settings


class AsyncRedisClient:
    _instance: ClassVar[Optional["AsyncRedisClient"]] = None
    _client: ClassVar[Optional[redis.asyncio.Redis]] = None

    def __new__(cls) -> "AsyncRedisClient":
        if cls._instance is None:
            cls._instance = super().__new__(cls)
        return cls._instance

    @classmethod
    def get_instance(cls) -> "AsyncRedisClient":
        if cls._instance is None:
            cls._instance = cls()
        return cls._instance

    @property
    def client(self) -> redis.asyncio.Redis:
        if type(self)._client is None:
            type(self)._client = redis.asyncio.from_url(
                settings.REDIS_URL,
                encoding="utf-8",
                decode_responses=True,
                max_connections=settings.REDIS_MAX_CONNECTIONS_ASYNC,
            )
        return type(self)._client

    async def close(self) -> None:
        if type(self)._client is not None:
            await type(self)._client.aclose()
            type(self)._client = None
```

## The decorator: `api/app/decorators/cached.py`

Create this file (create `api/app/decorators/__init__.py` too):

```python
import functools
import json
import logging
from typing import Any, Callable

import redis.asyncio as aioredis

from app.redis_client import AsyncRedisClient

logger = logging.getLogger(__name__)


def _build_key(prefix: str, args: tuple, kwargs: dict, key_args: list[str]) -> str:
    """Build cache key from selected kwargs or positional args."""
    if key_args:
        parts = [str(kwargs.get(k, "")) for k in key_args]
    else:
        # Default: use all positional args that are int/str (skip db, redis sessions)
        parts = [str(a) for a in args if isinstance(a, (int, str, float))]
    return f"{prefix}:{':'.join(parts)}"


def cached(
    prefix: str,
    ttl: int = 300,
    key_args: list[str] | None = None,
) -> Callable:
    """Decorator that caches the return value of an async function in Redis.

    Args:
        prefix:   Redis key prefix, e.g. "profile" → key "profile:42"
        ttl:      Time-to-live in seconds (default 300)
        key_args: Kwarg names to use when building the cache key.
                  If omitted, uses positional int/str args automatically.

    Usage:
        @cached(prefix="profile", ttl=300, key_args=["profile_id"])
        async def get_profile(profile_id: int, db: AsyncSession) -> dict:
            ...

        # Invalidate one entry
        await invalidate(prefix="profile", key="42")

        # Invalidate all entries for prefix
        await invalidate_prefix(prefix="profile")
    """

    def decorator(fn: Callable) -> Callable:
        @functools.wraps(fn)
        async def wrapper(*args: Any, **kwargs: Any) -> Any:
            redis: aioredis.Redis = AsyncRedisClient.get_instance().client
            cache_key = _build_key(prefix, args, kwargs, key_args or [])

            raw = await redis.get(cache_key)
            if raw is not None:
                logger.debug("Cache hit: %s", cache_key)
                return json.loads(raw)

            logger.debug("Cache miss: %s", cache_key)
            result = await fn(*args, **kwargs)

            if result is not None:
                await redis.set(cache_key, json.dumps(result, default=str), ex=ttl)

            return result

        return wrapper

    return decorator


async def invalidate(prefix: str, key: str) -> None:
    """Delete a single cached entry."""
    redis: aioredis.Redis = AsyncRedisClient.get_instance().client
    await redis.delete(f"{prefix}:{key}")


async def invalidate_prefix(prefix: str) -> None:
    """Delete all cached entries for a prefix using SCAN (never KEYS)."""
    redis: aioredis.Redis = AsyncRedisClient.get_instance().client
    keys = [k async for k in redis.scan_iter(f"{prefix}:*", count=100)]
    if keys:
        await redis.delete(*keys)
```

## Apply to $0: `api/app/services/$0_service.py` (or any async function)

```python
from app.decorators.cached import cached, invalidate

@cached(prefix="$0", ttl=$1, key_args=["$0_id"])
async def get_$0_by_id($0_id: int, db: AsyncSession) -> dict | None:
    result = await db.get($0Model, $0_id)
    if result is None:
        return None
    return $0Response.model_validate(result).model_dump(mode="json")


async def update_$0($0_id: int, payload, db: AsyncSession) -> dict | None:
    # ... update logic ...
    await invalidate(prefix="$0", key=str($0_id))
    return updated_data


async def delete_$0($0_id: int, db: AsyncSession) -> bool:
    # ... delete logic ...
    await invalidate(prefix="$0", key=str($0_id))
    return True
```

## Rules

- The decorated function **must return a JSON-serialisable dict or None**. Returning ORM objects will fail.
  Serialize with `Model.model_validate(obj).model_dump(mode="json")` before returning.
- Always call `invalidate()` or `invalidate_prefix()` in every write path (update, delete).
- Use `key_args` to pin the cache key to specific kwargs — avoids accidentally keying on
  `db` or `redis` sessions which are different objects each request.
- Do **not** cache endpoints that depend on the current user's identity unless you include
  the user ID in the key prefix, e.g. `prefix=f"profile:{current_user.id}"`.
- Use `invalidate_prefix` only for bulk invalidation (e.g. after a migration or admin action).
  For individual record changes always use `invalidate`.
- Store only serialized **response schemas** — never raw SQLAlchemy ORM instances.
- TTL should reflect how stale the data can be: profile reads → 300s, discovery feeds → 60s,
  auth tokens → never cache.

Only generate cache decorators for the functions listed in the arguments ($2).
