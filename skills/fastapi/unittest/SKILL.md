---
name: fastapi/unittest
description: Create pytest unit tests for a FastAPI service, route, or repository
argument-hint: "[resource] [layer: route|service|repository]"
---

Create unit tests for "$0" at `api/tests/$1/test_$0.py`.

## Rules

- Use `pytest` with `pytest-asyncio` for async tests
- Use a real SQLite in-memory session — never mock the database
- Mock only external dependencies (Redis, S3, email, third-party APIs) using `unittest.mock.AsyncMock` / `MagicMock`
- Use `pytest.fixture` for all shared setup (db session, test client, seed data)
- Each test function tests ONE behaviour — name it `test_<action>_<expected_outcome>`
- Use `pytest.mark.asyncio` on every async test
- Assert both the return value AND the database state where relevant
- Cover: happy path, not-found, validation error, permission error (if auth involved)

## Setup fixtures (create `api/tests/conftest.py` if missing)

```python
import pytest
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from fastapi.testclient import TestClient

from app.main import app
from app.db import Base, get_db

TEST_DATABASE_URL = "sqlite:///./test.db"

engine = create_engine(TEST_DATABASE_URL, connect_args={"check_same_thread": False})
TestingSessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)


@pytest.fixture(scope="function")
def db():
    Base.metadata.create_all(bind=engine)
    session = TestingSessionLocal()
    try:
        yield session
    finally:
        session.close()
        Base.metadata.drop_all(bind=engine)


@pytest.fixture(scope="function")
def client(db):
    def override_get_db():
        try:
            yield db
        finally:
            pass
    app.dependency_overrides[get_db] = override_get_db
    with TestClient(app) as c:
        yield c
    app.dependency_overrides.clear()
```

## Route tests (layer: route)

Test via `TestClient` — treat routes as black boxes:

```python
def test_create_$0_returns_201(client, db):
    payload = { /* valid fields */ }
    response = client.post("/$0s/", json=payload)
    assert response.status_code == 201
    assert response.json()["field"] == payload["field"]


def test_get_$0_not_found_returns_404(client):
    response = client.get("/$0s/nonexistent-id")
    assert response.status_code == 404


def test_create_$0_invalid_payload_returns_422(client):
    response = client.post("/$0s/", json={})
    assert response.status_code == 422
```

## Service tests (layer: service)

Test service functions directly with a real db session:

```python
from app.services import $0_service
from app.schemas.$0 import $0Create


def test_create_$0_persists_to_db(db):
    payload = $0Create(/* valid fields */)
    result = $0_service.create(db, payload)
    assert result.id is not None
    # verify it was actually saved
    from_db = $0_service.get_by_id(db, result.id)
    assert from_db is not None


def test_get_$0_by_id_returns_none_when_missing(db):
    result = $0_service.get_by_id(db, "nonexistent")
    assert result is None


def test_delete_$0_returns_false_when_missing(db):
    result = $0_service.delete(db, "nonexistent")
    assert result is False
```

## Repository tests (layer: repository)

```python
from app.repositories.$0_repository import $0Repository
from app.models.$0 import $0 as $0Model


def test_find_by_id_returns_none_for_missing(db):
    repo = $0Repository(db)
    result = repo.find_by_id("nonexistent")
    assert result is None


def test_save_and_retrieve(db):
    repo = $0Repository(db)
    item = $0Model(/* fields */)
    saved = repo.save(item)
    assert saved.id is not None
    fetched = repo.find_by_id(str(saved.id))
    assert fetched is not None
```

Generate tests for the layer specified in the arguments.
