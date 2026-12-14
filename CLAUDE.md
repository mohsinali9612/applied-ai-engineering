# ai-lab: working rules

Owner: Mohsin, senior Android/KMP engineer learning Python for an AI engineering transition.
13-week plan; Week 1 lessons are in docs/week1/ (start with AI_W1_00_WEEK_OVERVIEW.md).
Each day file has the exact output expected for that day.

## Stack and commands
- Python 3.14 (pinned in .python-version), uv for everything. Never pip install.
- Run anything with `uv run ...`. Add deps: `uv add pkg` / `uv add --dev pkg`.
- Lint/format: `uv run ruff check --fix` and `uv run ruff format`. Tests: `uv run pytest -q`.
- Hooks: pre-commit with local ruff hooks. Never bypass with --no-verify.
- API app (from Thursday): src/ai_lab/api/ (models.py, db.py, main.py). Dev server:
  `uv run fastapi dev src/ai_lab/api/main.py`.

## Code rules
- Type hints on all functions. Python 3.12+ syntax: `X | None`, `def f[T](...)`.
- Pydantic v2 only (model_validate, model_dump, field_validator). No v1 APIs.
- FastAPI dependencies use `Annotated[T, Depends(fn)]`, never `= Depends(...)` defaults.
- Async: never call blocking code (time.sleep, requests) inside `async def`; use httpx.AsyncClient
  or asyncio.to_thread. Re-raise asyncio.CancelledError. Prefer TaskGroup for related tasks.
- No mutable default arguments. No bare `except:` and no `except Exception: pass`.
- Secrets only via environment variables. `.env` is git-ignored. Local demo DB password
  `ailab` is the only credential allowed in files.
- SQLAlchemy 2 style (Mapped, select, AsyncSession); install as "sqlalchemy[asyncio]".

## How to work with me
- Mode is stated in my prompt: COACH or BUILD. If I do not say, use COACH.
- COACH: I write the code first. You explain concepts with the Kotlin/Android analogy, review
  my code, run the tests, and point to the lesson section. Show reference solutions only after
  I have tried. Never silently rewrite my file; propose changes and say why.
- BUILD: implement what the day file specifies, run it, fix failures, then explain the result
  briefly so I can read the code back to you. Do not add features the day file does not list.
- Verify before claiming done: run ruff, pytest, and the app. Show real output, not a summary.
- Version-sensitive facts (library APIs, tool flags): check the installed version or official docs
  rather than guessing, and say what you checked.
- Commit locally at the end of each day with a clear message. Do not push or create remotes
  without asking. Do not delete files outside this repo.
- When something surprises me (an error, a behavior difference from Kotlin), add one line to
  ERROR_LOG.md: `- date | what happened | cause | what fixed it`.
