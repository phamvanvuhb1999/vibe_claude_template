---
name: fastapi/model
description: Create a SQLAlchemy ORM model with Alembic migration
argument-hint: "[ModelName] [list key fields e.g: email:str age:int is_active:bool]"
---

Create a SQLAlchemy model named $0 and its Alembic migration.

## File: api/app/models/$0.py

Rules:
- Inherit from `Base` imported from `api/app/db.py`
- Table name: snake_case plural (e.g. `User` → `users`)
- Primary key: UUID string generated server-side
- Always include `created_at` and `updated_at` with server defaults
- Use `nullable=False` by default — only add `nullable=True` when the field is truly optional
- Add `__repr__` for easy debugging
- Index columns used in `WHERE` or `JOIN` clauses (`index=True`)

```python
import uuid
from datetime import datetime

from sqlalchemy import Column, String, Boolean, DateTime, func
from sqlalchemy.dialects.postgresql import UUID

from app.db import Base


class $0(Base):
    __tablename__ = "$0s"

    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    # add fields from arguments here

    created_at = Column(DateTime(timezone=True), server_default=func.now(), nullable=False)
    updated_at = Column(DateTime(timezone=True), server_default=func.now(), onupdate=func.now(), nullable=False)

    def __repr__(self) -> str:
        return f"<$0 id={self.id}>"
```

## Type mapping reference

| Argument type | SQLAlchemy column |
|--------------|-------------------|
| `str` | `Column(String, nullable=False)` |
| `str?` | `Column(String, nullable=True)` |
| `int` | `Column(Integer, nullable=False)` |
| `bool` | `Column(Boolean, default=False, nullable=False)` |
| `float` | `Column(Float, nullable=False)` |
| `datetime` | `Column(DateTime(timezone=True), nullable=False)` |
| `fk:OtherModel` | `Column(UUID(as_uuid=True), ForeignKey("other_models.id"), nullable=False)` |

## Alembic migration

After creating the model, generate the migration:
```bash
cd api
alembic revision --autogenerate -m "add $0s table"
```

Then show the generated migration file path and remind to review it before running `alembic upgrade head`.

## Also update api/app/models/__init__.py

Add the import so Alembic detects the model:
```python
from app.models.$0 import $0
```
