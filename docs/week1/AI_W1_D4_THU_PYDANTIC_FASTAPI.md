# AI Transition · Week 1 · Day 4 (Thu 17 Dec 2026) — Pydantic and FastAPI

**This file is the whole lesson.** Prepared 14 Dec 2026. Verified with Python 3.14.6, FastAPI 0.168.0, Pydantic 2.14.4, Starlette 1.10.0, uvicorn 0.57.0. All outputs shown are real.
**Time budget: 4 hours** (about 1h read, 3h build). **Output:** `/health` and `/notes` CRUD service, running locally with interactive docs.

## Start here

Pydantic is your `kotlinx.serialization` data classes **with validation built in**. FastAPI is the server-side mirror of Retrofit: you declare typed functions, and the framework builds the HTTP layer, validation, JSON, and documentation from them. On Android you always consumed APIs. Today you are on the other side of the wire, and nearly every LLM product you will build is exactly this: a FastAPI service.

By tonight you will be able to:

- Model request and response data with Pydantic, including constraints and custom validators.
- Build REST routes with correct status codes and errors.
- Use `Depends` for injection (your Hilt/Koin) and explain why it makes testing easy (Friday).
- Open `/docs` and call your API from a browser.

| Time | Block | Done |
|---|---|---|
| 0:00–0:50 | M1 Pydantic models, M2 Validation | ☐ |
| 0:50–1:40 | M3 FastAPI routes, M4 Errors and status codes | ☐ |
| 1:40–2:15 | M5 Dependency injection | ☐ |
| 2:15–3:30 | Lab: the notes service | ☐ |
| 3:30–4:00 | Interview drill, exit gate | ☐ |

---

<a id="m1"></a>
## M1 · Pydantic models are `@Serializable` data classes that check themselves

### 📖 Learn

```bash
uv add "fastapi[standard]" pydantic
```

(`fastapi[standard]` pulls in the dev server, uvicorn and extras. Quote the brackets so your shell does not expand them.)

```kotlin
@Serializable
data class NoteCreate(
    val title: String,
    val body: String = "",
    val tags: List<String> = emptyList(),
) { init { require(title.isNotBlank()) } }
```

```python
from pydantic import BaseModel, Field

class NoteCreate(BaseModel):
    title: str = Field(min_length=1, max_length=120)
    body: str = ""
    tags: list[str] = Field(default_factory=list)
```

| Kotlin (kotlinx.serialization / Moshi) | Pydantic |
|---|---|
| `@Serializable data class` | `class X(BaseModel)` |
| `Json.decodeFromString<X>(s)` | `X.model_validate_json(s)` |
| `Json.encodeToString(x)` | `x.model_dump_json()` |
| decode from a Map | `X.model_validate(d)` |
| to Map | `x.model_dump()` |
| `copy(name = "x")` | `x.model_copy(update={"name": "x"})` (**does not re-validate**) |
| `init { require(...) }` | `Field(...)` constraints, or `@field_validator` |
| `@SerialName("x_y")` | `Field(alias="x_y")` |
| `SerializationException` | `pydantic.ValidationError` |
| `ignoreUnknownKeys = true` | default behavior: extra keys ignored |

**The key difference from the dataclass you wrote Tuesday:** a dataclass trusts you. A Pydantic model **checks and converts** on creation. `NoteCreate(title="")` raises. `Item(price="12")` for an `int` field converts the string `"12"` to `12` (this is "lax mode"; strict mode is opt-in). Know that this coercion exists.

### 🧠 Memorize

- `BaseModel` = data class + validation + JSON.
- `model_validate` in, `model_dump` out.
- Pydantic v2 names: `model_*` methods and `field_validator`. Old v1 tutorials (`.dict()`, `@validator`) are outdated.

### ✅ Check

1. Which raises on `title=""`: a dataclass or a BaseModel with `min_length=1`?

<details><summary>Answer</summary>

The BaseModel. The dataclass does no checking.

</details>

---

<a id="m2"></a>
## M2 · Validators, and one model per purpose

### 📖 Learn

A custom validator, for example normalizing tags (this is the real file we use below):

```python
from datetime import UTC, datetime
from pydantic import BaseModel, ConfigDict, Field, field_validator


class NoteCreate(BaseModel):
    title: str = Field(min_length=1, max_length=120)
    body: str = ""
    tags: list[str] = Field(default_factory=list)

    @field_validator("tags")
    @classmethod
    def normalize_tags(cls, v: list[str]) -> list[str]:
        return sorted({t.strip().lower() for t in v if t.strip()})


class NoteUpdate(BaseModel):
    title: str | None = Field(default=None, min_length=1, max_length=120)
    body: str | None = None


class NoteOut(BaseModel):
    model_config = ConfigDict(from_attributes=True)

    id: int
    title: str
    body: str
    tags: list[str]
    created_at: datetime


def utcnow() -> datetime:
    return datetime.now(UTC)
```

Input `{"title": "hi", "tags": [" A ", "a", "B"]}` is stored as `tags == ["a", "b"]` (stripped, lower-cased, de-duplicated, sorted).

**Why three models?** It is the same discipline as Android's DTO / domain / entity split:

| Role | Android | Here |
|---|---|---|
| What a client may send to create | request DTO | `NoteCreate` (no `id`, no `created_at`) |
| What a client may send to patch | partial DTO | `NoteUpdate` (everything optional) |
| What the server returns | response DTO | `NoteOut` (includes server-set fields) |
| What the database stores | Room `@Entity` | `NoteRow` (Friday) |

Never reuse one class for all four. A client must not be able to set its own `id`.

`from_attributes=True` lets Pydantic read values from an object's attributes (like a database row) instead of only from a dict. We need that on Friday; it costs nothing to add now.

**PATCH semantics.** Kotlin has the "absent vs null" problem: did the client send `"body": null`, or omit it? Pydantic solves it: `data.model_dump(exclude_unset=True)` returns **only the fields the client actually sent**. That is the correct way to implement PATCH.

### ✅ Check

1. A client sends `PATCH {"title": "new"}`. What does `NoteUpdate(...).model_dump(exclude_unset=True)` return? Without `exclude_unset`?

<details><summary>Answer</summary>

`{"title": "new"}`. Without it: `{"title": "new", "body": None}`, which would wrongly erase the body.

</details>

---

<a id="m3"></a>
## M3 · FastAPI routes are Retrofit interfaces, turned inside out

### 📖 Learn

```kotlin
interface Api {
    @GET("notes/{id}") suspend fun get(@Path("id") id: Int): Note
    @POST("notes")     suspend fun create(@Body body: NoteCreate): Note
}
```

```python
@app.get("/notes/{note_id}", response_model=NoteOut)
async def get_note(note_id: int) -> NoteOut: ...

@app.post("/notes", response_model=NoteOut, status_code=201)
async def create_note(data: NoteCreate) -> NoteOut: ...
```

| Retrofit (client) | FastAPI (server) |
|---|---|
| `@GET("notes/{id}")` | `@app.get("/notes/{note_id}")` |
| `@Path("id") id: Int` | a function parameter with the same name as the `{...}` → `note_id: int` (validated and converted) |
| `@Query("limit") limit: Int?` | a parameter **not** in the path: `limit: int \| None = None` |
| `@Body body: NoteCreate` | a parameter typed as a `BaseModel` |
| `@Header("X-Key")` | `x_key: Annotated[str, Header()]` |
| return type `Note` | `response_model=NoteOut` / return annotation: output is filtered and serialized |
| `suspend fun` | `async def` (or plain `def`, which FastAPI runs in a thread pool) |
| Generated Swagger client | automatic **OpenAPI** schema + `/docs` UI |

Where each parameter comes from is decided by its type and name. That is the whole routing model.

**Automatic docs:** open `/docs` (Swagger UI) and `/redoc`. FastAPI generates the OpenAPI schema from your types, so the docs can never drift from the code. Later (Week 10), that same schema can generate a typed Kotlin client for your KMP app.

**Run it.** From the project root:

```bash
uv run fastapi dev src/ai_lab/api/main.py
```

`dev` mode reloads on file change (like Compose hot reload). The default port is 8000. On a server you use `fastapi run` (no reload).

### ✅ Check

1. `@app.get("/notes/{note_id}")` and `def f(note_id: int, limit: int = 10)`. Where does `limit` come from?
2. What happens on `GET /notes/abc`?

<details><summary>Answers</summary>

1. The query string: `/notes/3?limit=5`.
2. FastAPI returns **422 Unprocessable Entity** with a JSON body describing that `note_id` must be an integer. You wrote no code for it.

</details>

---

<a id="m4"></a>
## M4 · Errors and status codes

### 📖 Learn

| Situation | Status | How |
|---|---|---|
| Created | `201` | `status_code=201` on the decorator |
| No body returned | `204` | `status_code=204`, return `None` |
| Validation failed | `422` | automatic |
| Not found | `404` | `raise HTTPException(status_code=404, detail="note not found")` |
| Auth, rate limit, etc. | `401/403/429` | same pattern, later weeks |

Validation error body (real, for `{"title": ""}`): the response has `"detail": [ { "type": "string_too_short", ... } ]`, a list pointing at the field and the rule that failed. Your mobile client can show per-field errors from that.

| Android | FastAPI |
|---|---|
| `HttpException(404)` thrown by Retrofit | `HTTPException(404)` raised by you |
| `Result` / sealed error | exception → status code; the framework converts it |

### ✅ Check

1. A resource is missing. Do you `return` an error dict or `raise HTTPException`?

<details><summary>Answer</summary>

Raise. It sets the status code properly. Returning `{"error": ...}` would send a misleading `200 OK`.

</details>

---

<a id="m5"></a>
## M5 · `Depends` is dependency injection

### 📖 Learn

`Depends(provider)` tells FastAPI "call this function and pass me the result". It is Hilt's `@Inject` without annotation processing. Use `Annotated` to give the dependency a reusable name:

```python
from typing import Annotated
from fastapi import Depends

def get_store() -> NoteStore: ...

Store = Annotated[NoteStore, Depends(get_store)]

@app.get("/notes")
async def list_notes(store: Store) -> list[NoteOut]:
    return store.list()
```

| Hilt / Koin | FastAPI |
|---|---|
| `@Inject constructor(repo: Repo)` | a parameter `repo: Annotated[Repo, Depends(get_repo)]` |
| `@Provides fun provideRepo()` | the provider function `get_repo()` |
| scope (`@Singleton`) | module-level object returned by the provider, or created per request |
| `@TestInstallIn` / replace binding in tests | `app.dependency_overrides[get_repo] = fake` (Friday) |
| `@ViewModelScoped` / lifecycle-bound | a provider with `yield` (setup, then cleanup after the response) |

This is the most important design idea of the week: **routes never construct their own dependencies**. They ask for them. That is why tests can swap in fakes.

(Ruff's `B008` rule rejects `Depends(...)` written as a default value, `store: NoteStore = Depends(get_store)`. The `Annotated` form above is the modern style and avoids the warning.)

### ✅ Check

1. Why does `Depends` make testing easier?

<details><summary>Answer</summary>

The test can register a replacement provider (for example an in-memory database) without touching the route code.

</details>

---

<a id="lab"></a>
## 🔧 Lab: the notes service

Create the package folder `src/ai_lab/api/` with an empty `__init__.py`, plus `models.py` (from M2) and `main.py`. Today's storage is a simple in-memory object. Friday replaces it with a real database, and the routes barely change; that is the payoff of `Depends`.

Requirements (write it yourself first, using only the tables above):

- `GET /health` → `{"status": "ok"}`
- `POST /notes` → 201 with the created note (title 1–120 chars; tags normalized)
- `GET /notes` → list
- `GET /notes/{id}` → note or 404
- `PATCH /notes/{id}` → only fields sent are changed; 404 if missing
- `DELETE /notes/{id}` → 204, or 404 if missing

<details><summary>Reference <code>main.py</code> (the exact file that was run)</summary>

```python
from typing import Annotated

from fastapi import Depends, FastAPI, HTTPException, status

from ai_lab.api.models import NoteCreate, NoteOut, NoteUpdate, utcnow


class NoteStore:
    """In-memory store (Thursday). Replaced by SQLAlchemy on Friday."""

    def __init__(self) -> None:
        self._items: dict[int, NoteOut] = {}
        self._next_id = 1

    def create(self, data: NoteCreate) -> NoteOut:
        note = NoteOut(
            id=self._next_id,
            title=data.title,
            body=data.body,
            tags=data.tags,
            created_at=utcnow(),
        )
        self._items[note.id] = note
        self._next_id += 1
        return note

    def list(self) -> list[NoteOut]:
        return list(self._items.values())

    def get(self, note_id: int) -> NoteOut | None:
        return self._items.get(note_id)

    def update(self, note_id: int, data: NoteUpdate) -> NoteOut | None:
        note = self._items.get(note_id)
        if note is None:
            return None
        patch = data.model_dump(exclude_unset=True)
        updated = note.model_copy(update=patch)
        self._items[note_id] = updated
        return updated

    def delete(self, note_id: int) -> bool:
        return self._items.pop(note_id, None) is not None


_store = NoteStore()


def get_store() -> NoteStore:
    return _store


Store = Annotated[NoteStore, Depends(get_store)]

app = FastAPI(title="ai-lab notes")


@app.get("/health")
async def health() -> dict[str, str]:
    return {"status": "ok"}


@app.post("/notes", response_model=NoteOut, status_code=status.HTTP_201_CREATED)
async def create_note(data: NoteCreate, store: Store) -> NoteOut:
    return store.create(data)


@app.get("/notes", response_model=list[NoteOut])
async def list_notes(store: Store) -> list[NoteOut]:
    return store.list()


@app.get("/notes/{note_id}", response_model=NoteOut)
async def get_note(note_id: int, store: Store) -> NoteOut:
    note = store.get(note_id)
    if note is None:
        raise HTTPException(status_code=404, detail="note not found")
    return note


@app.patch("/notes/{note_id}", response_model=NoteOut)
async def update_note(note_id: int, data: NoteUpdate, store: Store) -> NoteOut:
    note = store.update(note_id, data)
    if note is None:
        raise HTTPException(status_code=404, detail="note not found")
    return note


@app.delete("/notes/{note_id}", status_code=status.HTTP_204_NO_CONTENT)
async def delete_note(note_id: int, store: Store) -> None:
    if not store.delete(note_id):
        raise HTTPException(status_code=404, detail="note not found")
```

</details>

(`model_copy(update=...)` does not validate the patch values. That is acceptable here because `NoteUpdate` has already validated them.)

### Run and prove it three ways

1. **Browser:** `uv run fastapi dev src/ai_lab/api/main.py`, open http://127.0.0.1:8000/docs, and use "Try it out" on each route.
2. **curl:**

```bash
curl -s localhost:8000/health
# {"status":"ok"}

curl -s -X POST localhost:8000/notes -H 'content-type: application/json' \
     -d '{"title":"hello","tags":["X"]}'
# {"id":1,"title":"hello","body":"","tags":["x"],"created_at":"2026-12-14T13:49:05.002925Z"}
```

(Real output from the prepared run: tag `"X"` came back as `"x"`, and the timestamp is UTC.) Windows PowerShell users: `curl` is an alias there; use `curl.exe` or the `/docs` page.

3. **In code**, with FastAPI's test client, no server needed. Save as a scratch script `smoke4.py` and run it with `uv run python smoke4.py`:

```python
from fastapi.testclient import TestClient
from ai_lab.api.main import app

c = TestClient(app)
print(c.get("/health").json())
r = c.post("/notes", json={"title": "hi", "body": "x", "tags": [" A ", "a", "B"]})
print(r.status_code, r.json())
print(c.post("/notes", json={"title": ""}).status_code)
print(c.get("/notes").json())
print(c.patch("/notes/1", json={"body": "new"}).json())
print(c.get("/notes/99").status_code)
print(c.delete("/notes/1").status_code, c.delete("/notes/1").status_code)
```

Real output:

```
{'status': 'ok'}
201 {'id': 1, 'title': 'hi', 'body': 'x', 'tags': ['a', 'b'], 'created_at': '2026-12-14T13:48:44.235984Z'}
422
[{'id': 1, 'title': 'hi', 'body': 'x', 'tags': ['a', 'b'], 'created_at': '...'}]
{'id': 1, 'title': 'hi', 'body': 'new', 'tags': ['a', 'b'], 'created_at': '...'}
404
204 404
```

Your timestamps and ids will differ. Delete `smoke4.py` afterwards, or turn it into a real test (you will do that on Friday).

### 🔧 Predict-first questions

Before running, answer on paper:

1. What status does `POST /notes` with `{"body": "no title"}` return?
2. After `PATCH /notes/1 {"body": "new"}`, is `title` still there?
3. Which line would you change to make notes persist across restarts? (Hint: Friday answers this.)

<details><summary>Answers</summary>

1. 422 (title is required).
2. Yes, `exclude_unset=True` only applies the sent fields.
3. The `NoteStore` and `get_store`; the routes would not change.

</details>

### Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `ModuleNotFoundError: ai_lab.api` | missing `__init__.py` or ran from wrong folder | add `src/ai_lab/api/__init__.py`; run from project root with `uv run` |
| `fastapi: command not found` | not installed as `fastapi[standard]` | `uv add "fastapi[standard]"` and use `uv run fastapi dev ...` |
| Port in use | old server still running | stop it, or `--port 8001` |
| `ruff` complains `B008` | `= Depends(...)` default | use the `Annotated` form |

---

## Cheat sheet

```text
BaseModel = @Serializable data class + validation       model_validate / model_dump
Field(min_length=1, max_length=120)   @field_validator("x") @classmethod
NoteCreate / NoteUpdate / NoteOut / NoteRow  ≙  request DTO / patch DTO / response DTO / entity
PATCH → data.model_dump(exclude_unset=True)
@app.get("/x/{id}")  path param by name | other params = query | BaseModel param = JSON body
raise HTTPException(404, "...")        201 / 204 / 404 / 422
Store = Annotated[NoteStore, Depends(get_store)]       ≙ Hilt @Inject
uv run fastapi dev path/to/main.py     /docs  /redoc
```

## 🎤 Interview drill

1. **Why Pydantic instead of plain dataclasses for an API?** *Model answer:* A dataclass does not validate; it trusts its inputs. Pydantic validates and coerces at the boundary, gives clear error details, and powers FastAPI's request parsing, response filtering and OpenAPI schema. Untrusted input is what an API receives.
2. **Explain dependency injection in FastAPI.** *Model answer:* Routes declare dependencies with `Depends`; the framework calls the provider and passes the result. Routes never build their own database sessions or clients, so tests can override providers with fakes, and providers with `yield` handle per-request setup and cleanup.
3. **How do you implement PATCH correctly?** *Model answer:* A model where every field is optional, and `model_dump(exclude_unset=True)` to apply only what the client sent. Otherwise omitted fields get overwritten with `None`.
4. **Why separate request, response and database models?** *Model answer:* Clients must not set server-controlled fields like `id`, responses must not leak internal columns, and the storage schema should be free to change without breaking the API contract.
5. **`async def` or `def` for a route?** *Model answer:* `async def` when everything inside awaits async I/O. If the body calls blocking code, use plain `def` (FastAPI runs it in a thread pool) or wrap the blocking part in `to_thread`, otherwise it blocks the event loop.

## Exit gate

- ☐ All six routes work, verified in `/docs` **and** with curl or the smoke script
- ☐ You can say which model is used where and why there are three
- ☐ `uv run ruff check` and `uv run pre-commit run --all-files` pass
- ☐ Committed and pushed (`feat: notes API with in-memory store`)
- ☐ New surprises logged in `ERROR_LOG.md`

## Tomorrow at a glance (Fri)

Tests and persistence: pytest fixtures and parametrization (your JUnit/MockK), `dependency_overrides` (your Hilt test module), then SQLAlchemy 2 async (your Room) against **Postgres in Docker Compose**. The in-memory `NoteStore` is deleted and the tests keep passing.

## Optional reading (after the exit gate)

- FastAPI tutorial: https://fastapi.tiangolo.com/tutorial/
- Pydantic models: https://docs.pydantic.dev/latest/concepts/models/
- Dependencies: https://fastapi.tiangolo.com/tutorial/dependencies/
