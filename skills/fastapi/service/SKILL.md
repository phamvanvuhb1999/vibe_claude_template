---
name: fastapi/service
description: Create a FastAPI service layer with business logic for a resource
argument-hint: "[resource] [brief description of business logic]"
---

Create a service module for "$0" in `api/app/services/$0_service.py`.

## Rules

- Services contain ALL business logic — routes must stay thin
- Accept `db: Session` as first argument on every function
- Use SQLAlchemy models from `api/app/models/`
- Accept and return Pydantic schemas or ORM model instances — never raw dicts
- Raise `ValueError` or custom exceptions for business rule violations (not `HTTPException` — that belongs in routes)
- Use `db.commit()` and `db.refresh()` after writes
- Each function does one thing

## Structure

```python
from sqlalchemy.orm import Session

from app.models.$0 import $0 as $0Model
from app.schemas.$0 import $0Create, $0Update


def get_all(db: Session) -> list[$0Model]:
    return db.query($0Model).all()


def get_by_id(db: Session, $0_id: str) -> $0Model | None:
    return db.query($0Model).filter($0Model.id == $0_id).first()


def create(db: Session, payload: $0Create) -> $0Model:
    item = $0Model(**payload.model_dump())
    db.add(item)
    db.commit()
    db.refresh(item)
    return item


def update(db: Session, $0_id: str, payload: $0Update) -> $0Model | None:
    item = get_by_id(db, $0_id)
    if not item:
        return None
    for field, value in payload.model_dump(exclude_unset=True).items():
        setattr(item, field, value)
    db.commit()
    db.refresh(item)
    return item


def delete(db: Session, $0_id: str) -> bool:
    item = get_by_id(db, $0_id)
    if not item:
        return False
    db.delete(item)
    db.commit()
    return True
```

## Test file: api/tests/services/test_$0_service.py

- Use pytest fixtures with a test database session
- Test each function: happy path + not-found case
- Do NOT mock the database — use a real SQLite test session
- Use `pytest.fixture` for setup/teardown

Show which route functions should call which service functions.
