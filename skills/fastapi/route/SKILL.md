---
name: fastapi/route
description: Create a FastAPI router with typed endpoints for a resource
argument-hint: "[resource] [operations: get|create|update|delete|all]"
---

Create a FastAPI router for the "$0" resource in `api/app/routes/$0s.py`.

## Rules

- Use `APIRouter` with a prefix and tags
- Route handlers must be thin — delegate all logic to `api/app/services/$0_service.py`
- Use Pydantic schemas from `api/app/schemas/$0.py` for request/response types
- Inject database session with `Depends(get_db)`
- Use correct HTTP methods and status codes:
  - GET list → 200, GET single → 200 (404 if not found)
  - POST → 201
  - PATCH → 200
  - DELETE → 204
- Raise `HTTPException` with meaningful detail messages
- Add docstrings on each endpoint

## Structure

```python
from fastapi import APIRouter, Depends, HTTPException, status
from sqlalchemy.orm import Session

from app.db import get_db
from app.schemas.$0 import $0Response, $0Create, $0Update
from app.services import $0_service

router = APIRouter(prefix="/$0s", tags=["$0s"])


@router.get("/", response_model=list[$0Response])
def list_$0s(db: Session = Depends(get_db)):
    """Return all $0s."""
    return $0_service.get_all(db)


@router.get("/{$0_id}", response_model=$0Response)
def get_$0($0_id: str, db: Session = Depends(get_db)):
    """Return a single $0 by ID."""
    item = $0_service.get_by_id(db, $0_id)
    if not item:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail="$0 not found")
    return item


@router.post("/", response_model=$0Response, status_code=status.HTTP_201_CREATED)
def create_$0(payload: $0Create, db: Session = Depends(get_db)):
    """Create a new $0."""
    return $0_service.create(db, payload)


@router.patch("/{$0_id}", response_model=$0Response)
def update_$0($0_id: str, payload: $0Update, db: Session = Depends(get_db)):
    """Update an existing $0."""
    item = $0_service.update(db, $0_id, payload)
    if not item:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail="$0 not found")
    return item


@router.delete("/{$0_id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_$0($0_id: str, db: Session = Depends(get_db)):
    """Delete a $0."""
    deleted = $0_service.delete(db, $0_id)
    if not deleted:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail="$0 not found")
```

## Also update api/app/main.py

Register the router:
```python
from app.routes.$0s import router as $0s_router
app.include_router($0s_router)
```

Only generate the operations requested. Create the service and schema stubs if they don't exist.
