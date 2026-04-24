---
name: fastapi/review
description: Review a FastAPI/SQLAlchemy/Pydantic file for bugs and best practices
argument-hint: "[file path relative to project root]"
---

Review the file at $0. For each issue found: show the line number, explain why it's a problem, and show the corrected code.

## FastAPI Issues
- [ ] Business logic inside a route handler (should be in a service)
- [ ] Missing `response_model` on endpoints
- [ ] Wrong HTTP status codes (e.g. returning 200 for POST creation instead of 201)
- [ ] `HTTPException` raised inside a service (belongs in routes only)
- [ ] Missing `Depends(get_db)` — database session created manually inside a function
- [ ] Route not closing DB session on error (use `Depends` to ensure cleanup)
- [ ] Synchronous blocking I/O inside an `async def` route (use `def` or run in threadpool)

## SQLAlchemy Issues
- [ ] Missing `db.commit()` or `db.refresh()` after write operations
- [ ] Direct state mutation of ORM objects without going through the session
- [ ] N+1 query — loading relationships one by one instead of using `joinedload` or `selectinload`
- [ ] Raw SQL strings instead of ORM queries (unless justified for performance)
- [ ] Hardcoded table names instead of using `Model.__tablename__`
- [ ] Missing `nullable=False` on columns that should always have a value
- [ ] No index on columns used in frequent `WHERE` or `JOIN` clauses

## Pydantic Issues
- [ ] Using `dict()` instead of `model_dump()` (Pydantic v2)
- [ ] Using `parse_obj()` instead of `model_validate()` (Pydantic v2)
- [ ] `$0Response` missing `model_config = model_config(from_attributes=True)`
- [ ] Sensitive fields (passwords, tokens) included in response schemas
- [ ] Mutable default values (e.g. `field: list = []` — use `Field(default_factory=list)`)
- [ ] No validation on user-controlled string fields (missing length limits)

## Security
- [ ] Passwords stored or returned in plain text
- [ ] No authentication/authorization check on protected endpoints
- [ ] User input used directly in raw SQL (SQL injection risk)
- [ ] Secrets hardcoded in source — should come from environment variables

## Python Quality
- [ ] Functions longer than ~30 lines (should be split)
- [ ] Bare `except:` catching all exceptions silently
- [ ] Missing type annotations on function signatures
- [ ] Returning `None` implicitly where a value is expected

Summarize severity: **critical** (bug/security), **warning** (best practice), **suggestion** (style/maintainability).
