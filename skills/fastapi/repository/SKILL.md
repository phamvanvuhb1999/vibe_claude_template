---
name: fastapi/repository
description: Create a Repository class for data access following the Repository pattern
argument-hint: "[ModelName] [optional: custom query methods e.g. find_by_email find_active]"
---

Create a repository for the "$0" model in `api/app/repositories/$0_repository.py`.

## What the Repository pattern does

- Encapsulates ALL database queries for a model in one place
- Services call the repository — never query SQLAlchemy directly in a service
- Makes testing easier: swap the real repo for a fake in tests without touching service code

## Base repository (create `api/app/repositories/base.py` if missing)

```python
from typing import Generic, TypeVar, Type
from sqlalchemy.orm import Session
from app.db import Base

ModelType = TypeVar("ModelType", bound=Base)


class BaseRepository(Generic[ModelType]):
    def __init__(self, model: Type[ModelType], db: Session):
        self.model = model
        self.db = db

    def find_by_id(self, id: str) -> ModelType | None:
        return self.db.query(self.model).filter(self.model.id == id).first()

    def find_all(self, skip: int = 0, limit: int = 100) -> list[ModelType]:
        return self.db.query(self.model).offset(skip).limit(limit).all()

    def save(self, instance: ModelType) -> ModelType:
        self.db.add(instance)
        self.db.commit()
        self.db.refresh(instance)
        return instance

    def delete(self, instance: ModelType) -> None:
        self.db.delete(instance)
        self.db.commit()

    def exists(self, id: str) -> bool:
        return self.db.query(self.model).filter(self.model.id == id).count() > 0
```

## File: api/app/repositories/$0_repository.py

```python
from sqlalchemy.orm import Session

from app.models.$0 import $0
from app.repositories.base import BaseRepository


class $0Repository(BaseRepository[$0]):
    def __init__(self, db: Session):
        super().__init__($0, db)

    # Add custom query methods requested in arguments, e.g.:

    # def find_by_email(self, email: str) -> $0 | None:
    #     return self.db.query($0).filter($0.email == email).first()

    # def find_active(self) -> list[$0]:
    #     return self.db.query($0).filter($0.is_active == True).all()

    # def find_by_field(self, value: str) -> list[$0]:
    #     return self.db.query($0).filter($0.field == value).all()
```

## Rules

- One repository per model — never query across models in a repository
- Repositories return ORM model instances, never dicts or schemas
- Complex joins that span multiple models belong in a dedicated query service, not a repository
- Pagination params (`skip`, `limit`) on all list methods
- Never call `db.commit()` for reads — only for writes
- Keep filter logic explicit — no dynamic query builders that hide what SQL is generated

## Update the service to use the repository

Refactor `api/app/services/$0_service.py` to inject and use `$0Repository`:

```python
from app.repositories.$0_repository import $0Repository


def get_by_id(db: Session, $0_id: str):
    repo = $0Repository(db)
    return repo.find_by_id($0_id)


def create(db: Session, payload: $0Create):
    repo = $0Repository(db)
    item = $0(**payload.model_dump())
    return repo.save(item)
```

Generate the custom methods named in the arguments with correct SQLAlchemy filter syntax.
