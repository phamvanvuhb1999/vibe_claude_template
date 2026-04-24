---
name: fastapi/cache-mixin
description: Add async Redis caching mixin to a SQLAlchemy model or service
argument-hint: "[ModelName] [ttl in seconds, default 300] [optional: fields to cache e.g. find_by_id find_by_email]"
---

Add async Redis caching to "$0" with a TTL of $1 seconds (default: 300).

## First: ensure Redis client is set up

Create `api/app/cache.py` if it doesn't exist:

```python
import json
from typing import Any
import redis.asyncio as aioredis
from app.config import settings

_redis: aioredis.Redis | None = None


async def get_redis() -> aioredis.Redis:
    global _redis
    if _redis is None:
        _redis = await aioredis.from_url(
            settings.REDIS_URL,
            encoding="utf-8",
            decode_responses=True,
        )
    return _redis


async def close_redis() -> None:
    global _redis
    if _redis:
        await _redis.aclose()
        _redis = None
```

Register lifecycle hooks in `api/app/main.py`:

```python
from contextlib import asynccontextmanager
from app.cache import close_redis

@asynccontextmanager
async def lifespan(app: FastAPI):
    yield
    await close_redis()

app = FastAPI(lifespan=lifespan)
```

Add `REDIS_URL` to `api/app/config.py`:
```python
REDIS_URL: str = "redis://localhost:6379/0"
```

## Caching mixin: `api/app/mixins/cache_mixin.py`

Create this file if it doesn't exist:

```python
import json
from typing import Any, TypeVar, Type
import redis.asyncio as aioredis

T = TypeVar("T")


class CacheMixin:
    """
    Async Redis caching mixin for service classes.

    Usage:
        class UserService(CacheMixin):
            CACHE_PREFIX = "user"
            CACHE_TTL = 300

        svc = UserService(redis=redis_client)
        await svc.cache_set("123", user_dict)
        data = await svc.cache_get("123")
        await svc.cache_delete("123")
    """

    CACHE_PREFIX: str = "base"
    CACHE_TTL: int = 300

    def __init__(self, redis: aioredis.Redis, *args, **kwargs):
        self.redis = redis
        super().__init__(*args, **kwargs)

    def _cache_key(self, identifier: str) -> str:
        return f"{self.CACHE_PREFIX}:{identifier}"

    async def cache_get(self, identifier: str) -> dict | None:
        raw = await self.redis.get(self._cache_key(identifier))
        if raw is None:
            return None
        return json.loads(raw)

    async def cache_set(self, identifier: str, data: dict, ttl: int | None = None) -> None:
        await self.redis.set(
            self._cache_key(identifier),
            json.dumps(data, default=str),
            ex=ttl or self.CACHE_TTL,
        )

    async def cache_delete(self, identifier: str) -> None:
        await self.redis.delete(self._cache_key(identifier))

    async def cache_delete_pattern(self, pattern: str) -> None:
        """Delete all keys matching a pattern, e.g. 'user:*'"""
        keys = await self.redis.keys(f"{self.CACHE_PREFIX}:{pattern}")
        if keys:
            await self.redis.delete(*keys)
```

## Apply mixin to $0 service: `api/app/services/$0_service.py`

```python
from sqlalchemy.orm import Session
import redis.asyncio as aioredis

from app.mixins.cache_mixin import CacheMixin
from app.repositories.$0_repository import $0Repository
from app.schemas.$0 import $0Response


class $0Service(CacheMixin):
    CACHE_PREFIX = "$0"
    CACHE_TTL = $1

    def __init__(self, db: Session, redis: aioredis.Redis):
        super().__init__(redis=redis)
        self.repo = $0Repository(db)

    async def get_by_id(self, $0_id: str) -> dict | None:
        # 1. check cache
        cached = await self.cache_get($0_id)
        if cached:
            return cached

        # 2. fetch from DB
        item = self.repo.find_by_id($0_id)
        if not item:
            return None

        # 3. populate cache
        data = $0Response.model_validate(item).model_dump(mode="json")
        await self.cache_set($0_id, data)
        return data

    async def create(self, payload) -> dict:
        item = self.repo.save($0(**payload.model_dump()))
        data = $0Response.model_validate(item).model_dump(mode="json")
        await self.cache_set(str(item.id), data)
        return data

    async def update(self, $0_id: str, payload) -> dict | None:
        item = self.repo.update($0_id, payload)
        if not item:
            return None
        # invalidate stale cache
        await self.cache_delete($0_id)
        data = $0Response.model_validate(item).model_dump(mode="json")
        await self.cache_set($0_id, data)
        return data

    async def delete(self, $0_id: str) -> bool:
        deleted = self.repo.delete_by_id($0_id)
        if deleted:
            await self.cache_delete($0_id)
        return deleted
```

## Inject into the route via FastAPI Depends

```python
from fastapi import Depends
from sqlalchemy.orm import Session
import redis.asyncio as aioredis

from app.db import get_db
from app.cache import get_redis
from app.services.$0_service import $0Service


async def get_$0_service(
    db: Session = Depends(get_db),
    redis: aioredis.Redis = Depends(get_redis),
) -> $0Service:
    return $0Service(db=db, redis=redis)


@router.get("/{$0_id}")
async def get_$0($0_id: str, svc: $0Service = Depends(get_$0_service)):
    return await svc.get_by_id($0_id)
```

## Rules

- Always use `async`/`await` — never use `redis.Redis` (sync) in an async context
- Invalidate cache on every write (update, delete) — never serve stale data
- Serialize with `model_dump(mode="json")` so datetimes and UUIDs are JSON-safe
- Use `CACHE_PREFIX` per model to avoid key collisions across models
- `cache_delete_pattern` is for bulk invalidation (e.g. invalidate all pages for a user)
- Store serialized Pydantic response schemas in cache — not raw ORM objects

Only generate cache methods for the operations listed in the arguments.
