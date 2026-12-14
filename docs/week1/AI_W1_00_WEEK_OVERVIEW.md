# AI Transition · Week 1 · Overview (Mon 14 Dec – Sat 19 Dec 2026)

**Read this first, once.** Week 1 of the 90-day plan ("Python and backend foundations"), Phase 1 of 3. Source of truth for the plan: the Doc "90-Day AI Engineer Transition Plan". These six files are the written lessons for its Week 1.

## Schedule

| Day | Date | File | Hours | Output |
|---|---|---|---|---|
| Mon | 14 Dec | `AI_W1_D1_MON_ENVIRONMENT.md` | 4 | repo `ai-lab` with pyproject and a passing pre-commit run |
| Tue | 15 Dec | `AI_W1_D2_TUE_CORE_PYTHON.md` | 4 | 10 small exercises committed (with tests) |
| Wed | 16 Dec | `AI_W1_D3_WED_ASYNC.md` | 4 | script calling 3 public APIs concurrently with timeouts |
| Thu | 17 Dec | `AI_W1_D4_THU_PYDANTIC_FASTAPI.md` | 4 | `/health` and `/notes` CRUD service |
| Fri | 18 Dec | `AI_W1_D5_FRI_TESTS_AND_DATABASE.md` | 4 | notes API with tests running against Postgres |
| Sat | 19 Dec | `AI_W1_D6_SAT_REVIEW_AND_SHIP.md` | 5 | public repo, README, Dockerfile, CI, weekly post draft, headline updated |
| Sun | 20 Dec | — | 0 | rest |

Phase 1 gate dates (from the start date, Mon 14 Dec): **Day-30 gate Sat 9 Jan 2027**, Day-60 Sat 6 Feb 2027, Day-90 Sat 13 Mar 2027. (Week 1 of 13 starts today; weeks run Mon to Sat.)

## How each day file works

Every file follows the same shape as your frontend day files:

1. **Start here** and a timed schedule with checkboxes.
2. **Modules**: 📖 Learn → 🧠 Memorize → 🔧 Lab (predict first) → ✅ Check (answers in `<details>`).
3. A **side-by-side Kotlin / Android / KMP table** in every module that introduces a Python concept. Read the left column first, then the right.
4. Cheat sheet, **🎤 interview drill** with model answers, **exit gate**, "tomorrow at a glance", and official links last (optional).

Working rules for the week:

- Type the code yourself. Reference solutions are in collapsed blocks; open them **after** your attempt.
- Predict before you run. It is what makes the lesson stick.
- End every day with a commit and a push.
- Log every surprise in `ERROR_LOG.md` (one line each). Saturday's post comes from it.
- Tick a day only when its output exists, not when the time is spent.

## The master map (keep this open all week)

| Kotlin / Android / KMP | Python |
|---|---|
| JDK + Gradle + `build.gradle.kts` | Python + `uv` + `pyproject.toml` |
| `libs.versions.toml` lock | `uv.lock` |
| ktlint/detekt/spotless + git hook | `ruff` + `pre-commit` |
| `T?` | `T \| None` |
| `data class` | `@dataclass(frozen=True)` |
| `use { }` | `with` / `@contextmanager` |
| `when` | `match` |
| `interface` | `Protocol` |
| `sequence { }` | generator (`yield`) |
| `suspend` / `runBlocking` | `async def` / `asyncio.run` |
| `coroutineScope` / `withTimeout` | `TaskGroup` / `asyncio.timeout` |
| `Dispatchers.IO` | `asyncio.to_thread` |
| `Channel` / `Flow` | `asyncio.Queue` / async generator |
| OkHttp + Retrofit (client) | `httpx.AsyncClient` |
| Ktor server / Retrofit inverted | FastAPI |
| `@Serializable` + `require` | Pydantic `BaseModel` + `Field` |
| Hilt `@Inject` | `Depends` |
| Hilt test module | `app.dependency_overrides` |
| JUnit + MockK | pytest + fixtures + `MockTransport` |
| Room | SQLAlchemy 2 (async) |
| Room migrations | Alembic (later) |
| emulator + AVD | Docker container |
| GitHub Actions for Android | GitHub Actions with uv |

## What was verified, and what was not

Every lesson was prepared by running the code. Status as of 14 Dec 2026, so you know where friction is likely:

| Item | Status |
|---|---|
| uv project creation, `uv add`, `uv run`, ruff config, pre-commit blocking a bad commit | Run and verified |
| Tuesday's 10 exercises and 12 tests | Run and verified |
| Wednesday's async examples (timings, `TaskGroup`, `except*`, timeout, queue, cancellation, blocking vs `to_thread`) | Run and verified |
| Wednesday's three-API script | Verified offline with mock transport (2 tests). Live: PyPI worked; GitHub returned 403 and the weather host was blocked **in the preparation sandbox only**, and the script handled both failures correctly. Your network may differ |
| Thursday's API | Run with the dev server, curl and the test client |
| Friday's database layer and 21 tests | Run on SQLite **and** on a real PostgreSQL 16 server. App persistence checked across a restart |
| `compose.yaml`, `Dockerfile` | **Not run** (no Docker daemon in the preparation environment). The install-and-serve steps inside the Dockerfile were run outside Docker |
| GitHub Actions workflow | **Not run** (follows uv's published workflow; action SHAs copied from uv's guide) |

Tool versions used: Python 3.14.6, uv 0.11.x, ruff 0.17.7, pytest 9.2.0, pytest-asyncio 1.5.0, FastAPI 0.168.0, Pydantic 2.14.4, SQLAlchemy 2.1.10, httpx 0.29.0, asyncpg 0.32.0. Your `uv add` may fetch newer patch versions. If something behaves differently from the lesson, check the version first, then log it in `ERROR_LOG.md` and tell me.

## If you fall behind

- Cut in this order: optional reading, the two extra Friday tests, Saturday's LinkedIn polish. **Do not cut** the exit gates, the daily commit, or Saturday's review.
- If a week slips by more than two days, the plan's rule applies: cut optional items, never the Saturday review.
- Python 3.14 too new for some library later? Pin 3.13 with `uv python pin 3.13` and run `uv lock`.

## Final repo layout at the end of Saturday

```
ai-lab/
├── .github/workflows/ci.yml
├── .dockerignore  .gitignore  .pre-commit-config.yaml  .python-version
├── Dockerfile  compose.yaml  README.md  ERROR_LOG.md
├── pyproject.toml  uv.lock
├── src/ai_lab/
│   ├── __init__.py
│   ├── ex/            (d2.py, d3.py, d3b.py, d3_apis.py)
│   └── api/           (models.py, db.py, main.py)
└── tests/             (conftest.py, test_d2.py, test_d3_apis.py, test_notes.py)
```

Add an empty `src/ai_lab/ex/__init__.py` and `src/ai_lab/api/__init__.py`. (`d3.py` and `d3b.py` are the Wednesday practice scripts built from the code shown in the lesson; they are not imported by tests.)
