---
name: fastapi/schema
description: Create Pydantic v2 schemas for request/response validation
argument-hint: "[resource] [list fields e.g: name:str email:str age:int]"
---

Create Pydantic v2 schemas for the "$0" resource in `api/app/schemas/$0.py`.

## Rules

- Use Pydantic v2 syntax (`model_config`, not `class Config`)
- Define separate schemas for each concern — never reuse one schema for everything:
  - `$0Base` — shared fields between create/update
  - `$0Create` — fields required to create (POST body)
  - `$0Update` — all fields optional (PATCH body), use `$0Update(BaseModel)` with `Optional`
  - `$0Response` — what the API returns (includes `id`, `created_at`, `updated_at`)
- Enable ORM mode on `$0Response` only
- Use `Field(...)` for required fields with descriptions
- Use `EmailStr` for email fields, `HttpUrl` for URLs
- Add validators with `@field_validator` for business rules (e.g. password length, age range)

## Structure

```python
from datetime import datetime
from typing import Optional
from uuid import UUID

from pydantic import BaseModel, EmailStr, Field, field_validator, model_config


class $0Base(BaseModel):
    # shared fields here


class $0Create($0Base):
    # additional required fields for creation
    pass


class $0Update(BaseModel):
    # all fields optional for partial update
    # example:
    # name: Optional[str] = None


class $0Response($0Base):
    model_config = model_config(from_attributes=True)

    id: UUID
    created_at: datetime
    updated_at: datetime
```

## Type mapping reference

| Argument type | Pydantic field |
|--------------|----------------|
| `str` | `field: str = Field(..., description="...")` |
| `str?` | `field: Optional[str] = None` |
| `int` | `field: int = Field(..., ge=0)` |
| `bool` | `field: bool = False` |
| `email` | `field: EmailStr` |
| `url` | `field: HttpUrl` |
| `datetime` | `field: datetime` |

Show example JSON request/response bodies for each schema after creating.
