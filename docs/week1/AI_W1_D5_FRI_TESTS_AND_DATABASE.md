# AI Transition · Week 1 · Day 5 (Fri 18 Dec 2026) — Tests and Persistence

**This file is the whole lesson.** Prepared 14 Dec 2026. Verified with pytest 9.2.0, pytest-asyncio 1.5.0, SQLAlchemy 2.1.10, asyncpg 0.32.0, aiosqlite 0.22.1. The full test suite (21 tests) passed against **in-memory SQLite and against a real PostgreSQL 16 server**; outputs below are real. Docker itself could not run in the preparation environment, so the Compose file is written from standard Postgres image conventions and is the one part you will be the first to run (troubleshooting included).
**Time budget: 4 hours** (about 1h read, 3h build). **Output:** the notes API persisting to Postgres, with tests running against Postgres.

## Start here

Yesterday's API forgets everything on restart. Today it gets a real database and a test suite you can trust. Tests are more important in Python than in Kotlin, because no compiler is checking you (Day 1, difference 1). The two skills here map directly to Android:

- **pytest** is JUnit + MockK + parameterized tests, with less ceremony.
- **SQLAlchemy 2 (async)** is Room: entities, a session, queries, transactions. It is the standard database layer for Python services.

By tonight you will be able to:

- Write pytest tests with fixtures and parametrization.
- Replace a dependency in tests with `dependency_overrides` (a Hilt test module).
- Define a table as a Python class, query it asynchronously, and run the same tests on SQLite or Postgres.
- Start Postgres with Docker Compose.

| Time | Block | Done |
|---|---|---|
| 0:00–0:45 | M1 pytest, M2 fixtures, M3 async tests | ☐ |
| 0:45–1:45 | M4 SQLAlchemy, M5 session as a dependency | ☐ |
| 1:45–2:30 | M6 Docker Compose and Postgres | ☐ |
| 2:30–3:30 | Lab: migrate the API, run tests on both databases | ☐ |
| 3:30–4:00 | Interview drill, exit gate | ☐ |

---

<a id="m1"></a>
## M1 · pytest is JUnit without the ceremony

### 📖 Learn

| JUnit 5 / Kotlin | pytest |
|---|---|
| `class FooTest { @Test fun x() }` | a plain function `def test_x():` in a file named `test_*.py` |
| `assertEquals(a, b)` | `assert a == b` (pytest rewrites it to show both sides on failure) |
| `assertThrows<X> { }` | `with pytest.raises(X):` |
| `@ParameterizedTest @MethodSource` | `@pytest.mark.parametrize("a,b", [...])` |
| `@TempDir` | built-in fixture `tmp_path` |
| `@BeforeEach` | a **fixture** (M2) |
| `@Ignore` | `@pytest.mark.skip` |
| `@Tag("slow")` | custom marks, e.g. `@pytest.mark.slow` |
| `./gradlew test` | `uv run pytest -q` |
| `--tests "*Foo*"` | `uv run pytest -k foo` ; one file: `uv run pytest tests/test_x.py` |

Plain `assert` is all you need. On failure pytest prints both values, so no `assertEquals` helpers.

Config lives in `pyproject.toml`:

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
asyncio_mode = "auto"
asyncio_default_fixture_loop_scope = "function"
```

`asyncio_mode = "auto"` means every `async def test_...` just works (needs `pytest-asyncio`, which you installed on Wednesday). Without it you would mark each test with `@pytest.mark.asyncio`. The second line silences a deprecation warning that pytest-asyncio prints when the loop scope is unset.

### ✅ Check

1. Which command runs only tests with "delete" in the name?

<details><summary>Answer</summary>

`uv run pytest -k delete`

</details>

---

<a id="m2"></a>
## M2 · Fixtures are `@BeforeEach` plus dependency injection

### 📖 Learn

A **fixture** is a function that builds something a test needs. A test asks for it **by parameter name**, and pytest passes it in. Code after `yield` runs as teardown.

```python
import pytest

@pytest.fixture
def numbers():
    data = [1, 2, 3]
    yield data            # test runs here
    data.clear()          # teardown

def test_sum(numbers):    # name matches the fixture → injected
    assert sum(numbers) == 6
```

| Kotlin / Android | pytest |
|---|---|
| `@BeforeEach`/`@AfterEach` | fixture with `yield` |
| JUnit `@Rule` (e.g. `TemporaryFolder`) | fixture |
| `@Before` creating a fake and passing it to the class under test | fixture returning the fake |
| `MainDispatcherRule` / `runTest` setup | an async fixture |
| shared across tests (`@BeforeAll`) | `@pytest.fixture(scope="module")` (default scope is per test) |

Fixtures defined in **`tests/conftest.py`** are visible to every test file in that folder with no import. That is where shared fixtures live.

### ✅ Check

1. A test function has a parameter `client`. Where does pytest find a value for it?

<details><summary>Answer</summary>

In a fixture named `client`, from the test file, or from `conftest.py`.

</details>

---

<a id="m3"></a>
## M3 · Async tests and the HTTP client

### 📖 Learn

To test FastAPI you call the real app **in-process**, no server, through `httpx` with `ASGITransport`. This is Kotlin's `testApplication {}` (Ktor) or `MockWebServer`, but in memory:

```python
from httpx import ASGITransport, AsyncClient

async with AsyncClient(transport=ASGITransport(app=app), base_url="http://test") as c:
    r = await c.get("/health")
```

Then the big idea, **`app.dependency_overrides`** (Hilt's `@TestInstallIn` replacing a module): tell FastAPI to use a different provider while the test runs.

```python
app.dependency_overrides[get_session] = override   # use the test database
...
app.dependency_overrides.clear()                  # always clean up
```

| Hilt test | FastAPI test |
|---|---|
| `@TestInstallIn(replaces = [DbModule::class])` | `app.dependency_overrides[get_session] = test_provider` |
| `@HiltAndroidTest` | no special runner needed |
| Room `inMemoryDatabaseBuilder` | SQLite `sqlite+aiosqlite://` |

### ✅ Check

1. What happens if you forget `dependency_overrides.clear()`?

<details><summary>Answer</summary>

The override leaks into the next test (or other test files), which can produce confusing cross-test failures. A fixture with `yield` guarantees the cleanup runs.

</details>

---

<a id="m4"></a>
## M4 · SQLAlchemy 2 (async) is Room

### 📖 Learn

Install the database pieces. Note the **`[asyncio]` extra**; without it the import fails (we hit this while preparing the lesson):

```bash
uv add "sqlalchemy[asyncio]" asyncpg aiosqlite
```

- `asyncpg` is the async driver for Postgres (used in production).
- `aiosqlite` is the async driver for SQLite (used in fast tests).

| Room | SQLAlchemy 2 |
|---|---|
| `@Entity data class` | a class extending `DeclarativeBase` with `Mapped[...]` columns |
| `@PrimaryKey(autoGenerate = true)` | `mapped_column(primary_key=True)` |
| `@ColumnInfo` | `mapped_column(...)` |
| `RoomDatabase` | the **engine** (`create_async_engine(url)`) |
| a DAO call | a **session** call: `await session.get(...)`, `await session.scalars(select(...))` |
| `@Insert`, `@Delete` | `session.add(obj)`, `await session.delete(obj)` |
| `@Transaction` | `commit()` ends a transaction; the session batches changes until then |
| `@Query("SELECT ...")` | `select(NoteRow).where(...).order_by(...)` |
| schema version + `Migration` | **Alembic** (we skip it this week; see the note in M5) |
| connection string in the builder | URL such as `postgresql+asyncpg://user:pw@host:5432/db` |

The table definition, as run:

```python
import os
from collections.abc import AsyncIterator
from datetime import datetime

from sqlalchemy import JSON, DateTime, String, Text, func
from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column

DATABASE_URL = os.getenv("DATABASE_URL", "postgresql+asyncpg://ailab:ailab@localhost:5432/ailab")

engine = create_async_engine(DATABASE_URL, echo=False)
SessionLocal = async_sessionmaker(engine, expire_on_commit=False)


class Base(DeclarativeBase):
    pass


class NoteRow(Base):
    __tablename__ = "notes"

    id: Mapped[int] = mapped_column(primary_key=True)
    title: Mapped[str] = mapped_column(String(120))
    body: Mapped[str] = mapped_column(Text, default="")
    tags: Mapped[list[str]] = mapped_column(JSON, default=list)
    created_at: Mapped[datetime] = mapped_column(DateTime(timezone=True), server_default=func.now())


async def get_session() -> AsyncIterator[AsyncSession]:
    async with SessionLocal() as session:
        yield session
```

Save as `src/ai_lab/api/db.py`. Notes:

- `Mapped[int]` is the typed column. The type hints here **do** matter: SQLAlchemy reads them.
- `expire_on_commit=False` keeps objects readable after `commit()`, which async code needs (otherwise accessing an attribute would trigger a hidden lazy load that async cannot perform).
- `tags` uses a `JSON` column so it works on both SQLite and Postgres. Postgres arrays or a join table are more "proper"; JSON keeps today simple.
- Secrets and URLs come from the **environment** (`DATABASE_URL`), never hard-coded. The default is for local development only.

Queries:

```python
from sqlalchemy import select

row = await session.get(NoteRow, 1)                                  # by primary key, or None
rows = await session.scalars(select(NoteRow).order_by(NoteRow.id))  # list-like
session.add(NoteRow(title="x"))
await session.commit()
await session.refresh(row)                                           # reload server-set fields (id, created_at)
```

### ✅ Check

1. Why `await session.refresh(row)` after `commit()`?
2. What does `Mapped[list[str]]` + `JSON` buy you?

<details><summary>Answers</summary>

1. The database assigns `id` and `created_at`; refresh loads them into the object so the API can return them.
2. A typed attribute that your code reads as a normal list, stored as JSON in the database.

</details>

---

<a id="m5"></a>
## M5 · The session is a dependency (and where the schema comes from)

### 📖 Learn

`get_session` above is a **`yield` dependency**: open a session, hand it to the route, close it after the response. This is the `@ViewModelScoped`/lifecycle idea. Routes receive it like this:

```python
Session = Annotated[AsyncSession, Depends(get_session)]

@app.get("/notes/{note_id}", response_model=NoteOut)
async def get_note(note_id: int, session: Session) -> NoteRow:
    row = await session.get(NoteRow, note_id)
    if row is None:
        raise HTTPException(status_code=404, detail="note not found")
    return row
```

Returning a `NoteRow` where the signature says the response is `NoteOut` works because `NoteOut` has `from_attributes=True` (you added it Thursday): Pydantic reads the row's attributes. The route returns an ORM object; the client receives clean JSON.

**Creating tables.** Real projects use Alembic migrations (your Room `Migration`). For this week we create tables at startup in development using FastAPI's **lifespan** hook (setup before the first request, teardown at shutdown):

```python
from contextlib import asynccontextmanager

@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncIterator[None]:
    async with engine.begin() as conn:  # dev only: Alembic replaces this later
        await conn.run_sync(Base.metadata.create_all)
    yield
    await engine.dispose()

app = FastAPI(title="ai-lab notes", lifespan=lifespan)
```

`create_all` only creates missing tables; it never alters existing ones. If you change a column later, you need a migration (or drop the dev table). We add Alembic when the schema first has to survive a deploy (Phase 3).

### ✅ Check

1. What is `lifespan` equivalent to in Android?

<details><summary>Answer</summary>

`Application.onCreate` for startup work, plus a teardown at process end. It runs once per server process, not per request.

</details>

---

<a id="m6"></a>
## M6 · Docker Compose and Postgres

### 📖 Learn

Install Docker Desktop (macOS/Windows) or Docker Engine (Linux). Compose describes services in one file; a database is the classic first use. Create `compose.yaml` at the repo root:

```yaml
services:
  db:
    image: postgres:17
    environment:
      POSTGRES_USER: ailab
      POSTGRES_PASSWORD: ailab
      POSTGRES_DB: ailab
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ailab -d ailab"]
      interval: 5s
      timeout: 3s
      retries: 10

volumes:
  pgdata:
```

Commands:

```bash
docker compose up -d db        # start in background
docker compose ps              # shows "healthy" once ready
docker compose logs db         # see why it will not start
docker compose down            # stop (data kept in the pgdata volume)
docker compose down -v         # stop AND delete the data
```

| Android world | Compose |
|---|---|
| emulator image + AVD | a container image and a container |
| `adb shell` | `docker compose exec db psql -U ailab ailab` |
| wipe emulator data | `docker compose down -v` |

The `ailab`/`ailab` password is fine for a local throwaway database. **Never reuse it anywhere real.** Real secrets come from environment variables or a secret manager, not from files in git.

Also create the **test** database once the container is up:

```bash
docker compose exec db psql -U ailab -d ailab -c "create database ailab_test"
```

**Honest status:** the application and tests below were verified against a real PostgreSQL 16 server started without Docker, using the same user, password and database names. The `compose.yaml` itself was not run (no Docker daemon was available while preparing this). If `docker compose up` misbehaves, the troubleshooting table at the end of this module covers the usual causes.

### Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `port is already allocated` / bind error on 5432 | another Postgres is running locally | stop it, or map `"5433:5432"` and use port 5433 in the URL |
| `connection refused` from the app | container not ready yet | wait for `healthy` in `docker compose ps` |
| `password authentication failed` | stale volume created with other credentials | `docker compose down -v`, then up again |
| `database "ailab_test" does not exist` | you skipped the create command | run it, see above |
| `ModuleNotFoundError: greenlet` / "requires greenlet" | installed `sqlalchemy` without the extra | `uv add "sqlalchemy[asyncio]"` |
| tests hang or fail with "attached to a different loop" | missing `asyncio_default_fixture_loop_scope`/mode config | use the `[tool.pytest.ini_options]` above |

---

<a id="lab"></a>
## 🔧 Lab: swap the store for the database and test on both

**Step 1.** Add `src/ai_lab/api/db.py` (M4).

**Step 2.** Replace `src/ai_lab/api/main.py` with the database version. The `NoteStore` class and `get_store` are deleted; the routes keep the same paths, models and status codes. (This is the exact file that passed.)

```python
from collections.abc import AsyncIterator
from contextlib import asynccontextmanager
from typing import Annotated

from fastapi import Depends, FastAPI, HTTPException, status
from sqlalchemy import select
from sqlalchemy.ext.asyncio import AsyncSession

from ai_lab.api.db import Base, NoteRow, engine, get_session
from ai_lab.api.models import NoteCreate, NoteOut, NoteUpdate

Session = Annotated[AsyncSession, Depends(get_session)]


@asynccontextmanager
async def lifespan(app: FastAPI) -> AsyncIterator[None]:
    async with engine.begin() as conn:  # dev only: Alembic replaces this later
        await conn.run_sync(Base.metadata.create_all)
    yield
    await engine.dispose()


app = FastAPI(title="ai-lab notes", lifespan=lifespan)


@app.get("/health")
async def health() -> dict[str, str]:
    return {"status": "ok"}


@app.post("/notes", response_model=NoteOut, status_code=status.HTTP_201_CREATED)
async def create_note(data: NoteCreate, session: Session) -> NoteRow:
    row = NoteRow(title=data.title, body=data.body, tags=data.tags)
    session.add(row)
    await session.commit()
    await session.refresh(row)
    return row


@app.get("/notes", response_model=list[NoteOut])
async def list_notes(session: Session) -> list[NoteRow]:
    result = await session.scalars(select(NoteRow).order_by(NoteRow.id))
    return list(result)


@app.get("/notes/{note_id}", response_model=NoteOut)
async def get_note(note_id: int, session: Session) -> NoteRow:
    row = await session.get(NoteRow, note_id)
    if row is None:
        raise HTTPException(status_code=404, detail="note not found")
    return row


@app.patch("/notes/{note_id}", response_model=NoteOut)
async def update_note(note_id: int, data: NoteUpdate, session: Session) -> NoteRow:
    row = await session.get(NoteRow, note_id)
    if row is None:
        raise HTTPException(status_code=404, detail="note not found")
    for key, value in data.model_dump(exclude_unset=True).items():
        setattr(row, key, value)
    await session.commit()
    await session.refresh(row)
    return row


@app.delete("/notes/{note_id}", status_code=status.HTTP_204_NO_CONTENT)
async def delete_note(note_id: int, session: Session) -> None:
    row = await session.get(NoteRow, note_id)
    if row is None:
        raise HTTPException(status_code=404, detail="note not found")
    await session.delete(row)
    await session.commit()
```

**Step 3.** Tests. Create `tests/conftest.py`. It builds a fresh database for each test, **SQLite in memory by default** (fast), or **Postgres when `TEST_DATABASE_URL` is set**. Same tests, two backends.

```python
import os
from collections.abc import AsyncIterator

import pytest_asyncio
from httpx import ASGITransport, AsyncClient
from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine
from sqlalchemy.pool import StaticPool

from ai_lab.api.db import Base, get_session
from ai_lab.api.main import app

# Set TEST_DATABASE_URL to run the suite against Postgres.
# Unset: fast in-memory SQLite.
TEST_DATABASE_URL = os.getenv("TEST_DATABASE_URL")


def make_engine():
    if TEST_DATABASE_URL:
        return create_async_engine(TEST_DATABASE_URL)
    return create_async_engine(
        "sqlite+aiosqlite://",
        poolclass=StaticPool,  # one shared connection, else each connection is a new empty DB
        connect_args={"check_same_thread": False},
    )


@pytest_asyncio.fixture
async def client() -> AsyncIterator[AsyncClient]:
    engine = make_engine()
    async with engine.begin() as conn:
        await conn.run_sync(Base.metadata.drop_all)
        await conn.run_sync(Base.metadata.create_all)
    maker = async_sessionmaker(engine, expire_on_commit=False)

    async def override() -> AsyncIterator[AsyncSession]:
        async with maker() as session:
            yield session

    app.dependency_overrides[get_session] = override
    async with AsyncClient(transport=ASGITransport(app=app), base_url="http://test") as c:
        yield c
    app.dependency_overrides.clear()
    await engine.dispose()
```

Why `StaticPool`: an in-memory SQLite database lives only as long as its connection. Without a single shared connection, each new connection from the pool would be a different, empty database and your tables would "vanish".

Then `tests/test_notes.py`:

```python
import pytest
from httpx import AsyncClient

pytestmark = pytest.mark.asyncio


async def test_health(client: AsyncClient):
    r = await client.get("/health")
    assert r.status_code == 200
    assert r.json() == {"status": "ok"}


async def test_create_and_get(client: AsyncClient):
    r = await client.post("/notes", json={"title": "hi", "tags": [" B", "a", "b"]})
    assert r.status_code == 201
    body = r.json()
    assert body["tags"] == ["a", "b"]
    got = await client.get(f"/notes/{body['id']}")
    assert got.json()["title"] == "hi"


@pytest.mark.parametrize("payload", [{"title": ""}, {"body": "x"}, {"title": "x" * 121}])
async def test_validation_rejects_bad_input(client: AsyncClient, payload: dict):
    r = await client.post("/notes", json=payload)
    assert r.status_code == 422


async def test_patch_only_changes_sent_fields(client: AsyncClient):
    created = (await client.post("/notes", json={"title": "t", "body": "keep"})).json()
    r = await client.patch(f"/notes/{created['id']}", json={"title": "new"})
    assert r.json()["title"] == "new"
    assert r.json()["body"] == "keep"


async def test_delete_then_404(client: AsyncClient):
    created = (await client.post("/notes", json={"title": "t"})).json()
    assert (await client.delete(f"/notes/{created['id']}")).status_code == 204
    assert (await client.get(f"/notes/{created['id']}")).status_code == 404
    assert (await client.delete(f"/notes/{created['id']}")).status_code == 404
```

(`pytestmark = pytest.mark.asyncio` is redundant with `asyncio_mode = "auto"` but harmless, and shows the explicit form.)

**Step 4. Run on SQLite**, then on Postgres:

```bash
uv run pytest -q
# 21 passed      (12 from Tuesday, 2 from Wednesday, 7 here)

docker compose up -d db
TEST_DATABASE_URL="postgresql+asyncpg://ailab:ailab@localhost:5432/ailab_test" uv run pytest -q
# 21 passed
```

On Windows PowerShell set the variable first: `$env:TEST_DATABASE_URL="postgresql+asyncpg://ailab:ailab@localhost:5432/ailab_test"`.

**Step 5. Prove persistence.** With the dev server using the Postgres URL:

```bash
export DATABASE_URL="postgresql+asyncpg://ailab:ailab@localhost:5432/ailab"
uv run fastapi run src/ai_lab/api/main.py --port 8000
curl -s -X POST localhost:8000/notes -H 'content-type: application/json' -d '{"title":"pg note","tags":["Db"]}'
# {"id":1,"title":"pg note","body":"","tags":["db"],"created_at":"2026-12-14T13:49:27.329491Z"}
```

Stop the server, start it again, `curl -s localhost:8000/notes`: the note is still there. And in the database:

```bash
docker compose exec db psql -U ailab ailab -c "select id,title,tags from notes"
#  id |  title  |  tags
# ----+---------+--------
#   1 | pg note | ["db"]
```

(That was the real result against Postgres during preparation; your timestamp differs.)

**Step 6. Two more tests of your own** (write them before looking anything up):

1. `GET /notes` returns notes in `id` order after creating three.
2. Creating a note with duplicate tags (`["a","A"," a "]`) stores `["a"]`.

Then `uv run ruff check --fix && uv run ruff format`, `uv run pre-commit run --all-files`, commit, push.

### 🔧 Predict first

1. After you run the Postgres test run, does the `notes` table exist in `ailab_test`? Is the data from the last test still there?
2. If you delete `app.dependency_overrides.clear()`, will tests fail inside this file?

<details><summary>Answers</summary>

1. The table exists (`drop_all` runs at the *start* of each test, so the last test's data is still there until the next run). 
2. Probably not: the same override is re-registered every time. It can bite other test files that expect the real dependency, which is why you clear it.

</details>

---

## Cheat sheet

```text
assert a == b          with pytest.raises(X):       @pytest.mark.parametrize("p", [...])
fixture + yield = setup/teardown      tests/conftest.py is shared         tmp_path
Hilt test module → app.dependency_overrides[provider] = fake  (and .clear())
Room → SQLAlchemy:  entity=DeclarativeBase class, DAO call=session.get/scalars/add/delete, commit()
URLs: postgresql+asyncpg://user:pw@host:5432/db      sqlite+aiosqlite://
SQLite in-memory needs StaticPool.     uv add "sqlalchemy[asyncio]"
docker compose up -d db | ps | logs | down | down -v
```

## 🎤 Interview drill

1. **How do you test a FastAPI endpoint that uses a database?** *Model answer:* Call the app in-process with `httpx.AsyncClient(ASGITransport(app))`, and override the session dependency to point at an isolated test database. Fast tests use in-memory SQLite; a CI job can run the same suite against real Postgres to catch dialect differences.
2. **What is a fixture, and how is it different from setUp?** *Model answer:* A named, injectable setup function; tests request it by parameter name, it can have teardown after `yield`, and it can be scoped per test, module or session. Fixtures compose, which `setUp` does not.
3. **Why use SQLite for tests if production is Postgres?** *Model answer:* Speed and zero setup, but it can hide differences, so the same suite should also run against Postgres (we do via `TEST_DATABASE_URL`). The trade-off is speed locally versus fidelity in CI.
4. **`expire_on_commit=False`, why?** *Model answer:* By default SQLAlchemy marks objects expired after commit and reloads them lazily on next access. In async code that implicit load fails, so we disable expiry and call `refresh` explicitly when we need server-set values.
5. **Why not `create_all` in production?** *Model answer:* It cannot alter existing tables or track versions. Migrations (Alembic) make schema changes repeatable and reversible across environments.

## Exit gate

- ☐ Notes survive a server restart (shown in Postgres)
- ☐ `uv run pytest -q` passes on SQLite **and** with `TEST_DATABASE_URL` pointing at Postgres
- ☐ Your two extra tests exist and pass
- ☐ `compose.yaml` committed; no real secrets anywhere in git
- ☐ `uv run pre-commit run --all-files` passes; pushed
- ☐ New surprises logged in `ERROR_LOG.md`

## Tomorrow at a glance (Sat, 5 hours)

Review and ship: weekly review against the Week 1 gate, a real README with an architecture sketch, a `Dockerfile` for the API, GitHub Actions CI running ruff and pytest, the weekly public post draft, and your LinkedIn headline. Then a short preview of Week 2 (LLM API fundamentals).

## Optional reading (after the exit gate)

- pytest fixtures: https://docs.pytest.org/en/stable/how-to/fixtures.html
- SQLAlchemy 2.1 asyncio: https://docs.sqlalchemy.org/en/21/orm/extensions/asyncio.html
- FastAPI testing and dependency overrides: https://fastapi.tiangolo.com/advanced/testing-dependencies/
- Docker Compose: https://docs.docker.com/compose/
