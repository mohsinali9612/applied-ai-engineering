# AI Transition · Week 1 · Day 6 (Sat 19 Dec 2026) — Review and Ship

**This file is the whole lesson.** Prepared 14 Dec 2026.
**Time budget: 5 hours.** **Output (from the plan):** public repo, weekly post draft, LinkedIn headline updated. Plus the Week 1 gate.

## Start here

Saturday is for turning a week of work into **visible, reviewable proof**. A recruiter or engineer who opens `ai-lab` should understand in 60 seconds what it is, how to run it, and see that CI is green. Today you also set the habit that decides whether the next 12 weeks work: review honestly, ship publicly, then rest.

What is verified and what is not, so you know where to expect friction:

- **Verified in preparation:** the project layout, `uv sync --locked --no-dev` install, running the API with `fastapi run` outside Docker, the ruff and pytest commands, tests on SQLite and on a real Postgres 16.
- **Not run in preparation (no Docker daemon, no GitHub runner):** the `Dockerfile`, the updated `compose.yaml`, and the GitHub Actions workflow. They follow uv's and Docker's documented patterns, but you are the first to run them. Part of today's job is fixing whatever they surface. The troubleshooting tables are there for that.

| Time | Block | Done |
|---|---|---|
| 0:00–0:45 | A. Week 1 review (code and concepts) | ☐ |
| 0:45–1:30 | B. README | ☐ |
| 1:30–2:30 | C. Dockerfile and compose | ☐ |
| 2:30–3:30 | D. GitHub Actions CI | ☐ |
| 3:30–4:15 | E. Weekly post and LinkedIn headline | ☐ |
| 4:15–5:00 | F. Gate check, Week 2 setup, close | ☐ |

---

<a id="a"></a>
## A · Week 1 review (45 min)

Do this without opening the lesson files first.

**1. Say the maps aloud (5 minutes).** Fill the right-hand column from memory, then check.

| Kotlin / Android | Python (Week 1) |
|---|---|
| Gradle + toolchain | ? |
| `data class` | ? |
| `use { }` | ? |
| `coroutineScope` | ? |
| `withTimeout` | ? |
| `Dispatchers.IO` | ? |
| `@Serializable` + `require` | ? |
| Retrofit interface (server side) | ? |
| Hilt `@Inject` | ? |
| Hilt test module | ? |
| Room entity / DAO / database | ? |
| detekt + ktfmt + git hook | ? |

<details><summary>Answers</summary>

`uv` + `pyproject.toml`; `@dataclass(frozen=True)`; `with` / `@contextmanager`; `asyncio.TaskGroup`; `asyncio.timeout`; `asyncio.to_thread`; Pydantic `BaseModel` + `Field`/validators; FastAPI routes; `Depends`; `app.dependency_overrides`; SQLAlchemy model / session / engine; ruff + pre-commit.

</details>

**2. Review your own code (30 min).** Open every file you wrote this week and ask four questions. Fix what is cheap, log what is not.

- Any `except Exception: pass`, bare `except:`, or swallowed `CancelledError`?
- Any mutable default argument, or `== None`?
- Any blocking call (`time.sleep`, `requests`) inside `async def`?
- Any secret or password that should be an environment variable? (Only the local `ailab` demo password is acceptable.)

**3. Update `ERROR_LOG.md` (10 min).** One line per surprise from the week, in this shape:

```
- 2026-12-14 | pre-commit did nothing | forgot `uv run pre-commit install` | hooks live in .git/hooks, install once per clone
```

Your top three entries are the content of your weekly post.

---

<a id="b"></a>
## B · README (45 min)

A README answers: what is it, why does it exist, how do I run it, how do I know it works. Replace the generated `README.md` with the following and edit the bracketed parts.

````markdown
# ai-lab

A small FastAPI notes service built as the foundation for my AI engineering projects.
It is deliberately boring: the goal is production habits (typed models, tests against a
real database, containers, CI) before any LLM code is added in Week 2.

![CI](https://github.com/<you>/ai-lab/actions/workflows/ci.yml/badge.svg)

## What it does

- `GET /health` health check
- `POST /notes`, `GET /notes`, `GET /notes/{id}`, `PATCH /notes/{id}`, `DELETE /notes/{id}`
- Validated input (Pydantic), normalized tags, proper `201/204/404/422` responses
- PostgreSQL persistence via async SQLAlchemy
- Interactive API docs at `/docs`

## Stack

Python 3.14 · uv · FastAPI · Pydantic v2 · SQLAlchemy 2 (async) · PostgreSQL · pytest · ruff · pre-commit · Docker · GitHub Actions

## Run it

Requires [uv](https://docs.astral.sh/uv/) and Docker.

```bash
uv sync
docker compose up -d db
export DATABASE_URL="postgresql+asyncpg://ailab:ailab@localhost:5432/ailab"
uv run fastapi dev src/ai_lab/api/main.py     # http://127.0.0.1:8000/docs
```

## Test it

```bash
uv run pytest -q                              # fast: in-memory SQLite
docker compose exec db psql -U ailab -d ailab -c "create database ailab_test"   # once
TEST_DATABASE_URL="postgresql+asyncpg://ailab:ailab@localhost:5432/ailab_test" uv run pytest -q
```

## Design notes

- **Three models per resource** (`NoteCreate`, `NoteUpdate`, `NoteOut`) plus the database row,
  so clients cannot set server-owned fields.
- **Dependency injection** for the database session, so tests swap the database without touching routes.
- **Same tests, two databases**: SQLite for speed, Postgres for fidelity.
- Tables are created at startup for development; Alembic migrations come before any real deployment.

## Roadmap

Part of a 13-week plan: LLM APIs and structured output (Week 2), retrieval and evals (Weeks 3–4), agents (Weeks 5–8).
````

Keep it short. Do not claim anything the repo does not do. (Add a screenshot of `/docs` later if you like.)

### ✅ Check

1. Can a stranger run it using only the README? Test by following your own instructions in a fresh clone (`git clone` into a new folder, then `uv sync`).

---

<a id="c"></a>
## C · Dockerfile and compose (60 min)

### 📖 Learn

A Dockerfile is a recipe for an image: start from a base, copy the app in, install dependencies, say how to start it. It is the Python equivalent of "the APK plus the instructions to run it anywhere".

| Android | Docker |
|---|---|
| Build variant → APK/AAB | `docker build` → image |
| Install and launch on a device | `docker run` → container |
| `gradlew assembleRelease` | `docker build -t ai-lab .` |
| Signing config, secrets in `local.properties` | environment variables at run time, never baked into the image |

Create `Dockerfile` (based on uv's documented FastAPI pattern, but with a locked, production-only install and a src layout):

```dockerfile
FROM python:3.14-slim

COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /bin/

WORKDIR /app
COPY pyproject.toml uv.lock .python-version README.md ./
COPY src ./src

RUN uv sync --locked --no-dev --no-cache

ENV PATH="/app/.venv/bin:$PATH"
EXPOSE 8000
CMD ["fastapi", "run", "src/ai_lab/api/main.py", "--host", "0.0.0.0", "--port", "8000"]
```

What each part does:

- `COPY --from=ghcr.io/astral-sh/uv:latest ...` pulls the `uv` binary from uv's official image (this is the pattern uv's own FastAPI guide uses).
- `README.md` is copied because `pyproject.toml` declares it as the project readme, and the project install needs it.
- `uv sync --locked --no-dev`: install exactly what `uv.lock` says (`--locked` fails if the lock is out of date), without dev tools such as pytest and ruff.
- `--host 0.0.0.0` makes the server reachable from outside the container. Inside a container, `127.0.0.1` would be unreachable.
- Add a `.dockerignore` so your local environment and git history are not copied into the image:

```
.venv
.git
__pycache__
*.pyc
.env
*.db
.pytest_cache
.ruff_cache
```

Add the API as a second service in `compose.yaml` (the `db` service stays as written on Friday). Containers on one Compose network reach each other by service name, so the URL host is `db`, not `localhost`:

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

  api:
    build: .
    environment:
      DATABASE_URL: postgresql+asyncpg://ailab:ailab@db:5432/ailab
    ports:
      - "8000:8000"
    depends_on:
      db:
        condition: service_healthy

volumes:
  pgdata:
```

Run:

```bash
docker compose up --build
# in another terminal:
curl -s localhost:8000/health
# {"status":"ok"}
curl -s -X POST localhost:8000/notes -H 'content-type: application/json' -d '{"title":"from docker"}'
```

What was verified without Docker: with the same files (`pyproject.toml`, `uv.lock`, `.python-version`, `README.md`, `src/`), `uv sync --locked --no-dev --no-cache` succeeded in a clean folder, and `.venv/bin/fastapi run src/ai_lab/api/main.py --port 8125 --host 0.0.0.0` served `/health` and created a note (with a SQLite `DATABASE_URL`). pytest was absent from that environment, as intended by `--no-dev`. The image build and the container networking are what you are testing today.

### Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `failed to solve ... python:3.14-slim: not found` | tag not available on your registry mirror | try `python:3.13-slim` and `uv python pin 3.13` (then `uv lock`) |
| build fails at `uv sync --locked` "lockfile needs to be updated" | you changed `pyproject.toml` and did not re-lock | run `uv lock` locally and commit `uv.lock` |
| build fails: cannot find `README.md` or `src` | files not in build context, or excluded by `.dockerignore` | make sure they are not ignored |
| `api` container exits: connection refused to `localhost:5432` | wrong `DATABASE_URL` host inside Compose | host must be `db` |
| `api` starts before the DB is ready | healthcheck missing or removed | keep `depends_on` with `condition: service_healthy` |
| `Bind for 0.0.0.0:5432 failed` | local Postgres on that port | stop it, or change the host port to `5433:5432` |
| Changed code, nothing changes in the container | image is cached | `docker compose up --build` |

Commit as `feat: Dockerfile and compose api service`.

---

<a id="d"></a>
## D · GitHub Actions CI (60 min)

### 📖 Learn

CI runs your checks on every push so "works on my machine" stops mattering. On Android you have probably run `./gradlew lint test` on GitHub Actions or Bitrise; this is the same job.

The structure below follows the workflow on uv's GitHub integration guide (checkout, setup-uv, `uv python install`, `uv sync --locked`, run tests). It adds ruff, and a Postgres service so the tests run on a real database. Create `.github/workflows/ci.yml`:

```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest

    services:
      postgres:
        image: postgres:17
        env:
          POSTGRES_USER: ailab
          POSTGRES_PASSWORD: ailab
          POSTGRES_DB: ailab_test
        ports:
          - 5432:5432
        options: >-
          --health-cmd "pg_isready -U ailab -d ailab_test"
          --health-interval 5s
          --health-timeout 3s
          --health-retries 10

    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1

      - name: Install uv
        uses: astral-sh/setup-uv@1db35dd8eee11c5894872e0b383ae6c406cf738d # v10.4.0
        with:
          enable-cache: true

      - name: Set up Python
        run: uv python install

      - name: Install the project
        run: uv sync --locked --all-extras --dev

      - name: Lint
        run: uv run ruff check

      - name: Format check
        run: uv run ruff format --check

      - name: Tests (SQLite)
        run: uv run pytest -q

      - name: Tests (Postgres)
        env:
          TEST_DATABASE_URL: postgresql+asyncpg://ailab:ailab@localhost:5432/ailab_test
        run: uv run pytest -q
```

Notes:

- The two action references are pinned to commit SHAs with a version comment, which is the form uv's guide shows (pinning to a SHA stops a moved tag from changing what your pipeline runs). They were copied from the uv guide on 14 Dec 2026. **If GitHub says it cannot resolve either reference, open https://docs.astral.sh/uv/guides/integration/github/ and copy the current snippet.** Those versions move.
- The uv guide also shows optional hardening on the setup step (`version: latest-known`, `require-checksums: true`). Add them if you want stricter installs.
- `uv python install` with no argument installs the version pinned in the project (`.python-version`).
- `uv sync --locked` fails the build when `uv.lock` does not match `pyproject.toml`, which catches "I forgot to commit the lockfile".
- The Postgres database `ailab_test` is created by the service's `POSTGRES_DB`, so there is no manual create step in CI.
- Password `ailab` is acceptable because the database exists only for the job's lifetime.

Push and watch the **Actions** tab. Expect at least one failure the first time (a typo, a missing file, a lint error you did not see locally). **Fix it with small commits**; that is the skill being practised. Add the badge from the README once it is green.

### Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `ruff format --check` fails in CI only | not formatted before commit, or pre-commit not installed | run `uv run ruff format`, commit |
| `uv sync --locked` fails | lockfile out of date | `uv lock`, commit `uv.lock` |
| Postgres tests: connection refused | service not healthy yet | keep the `options` healthcheck block exactly |
| `Unable to resolve action` | pinned SHA or tag no longer exists | copy the current snippet from the uv guide |
| Tests pass locally, fail in CI | different Python or missing lock | CI uses `.python-version` and `uv.lock`; check both are committed |

### ✅ Check

1. Why run the test suite twice (SQLite then Postgres)?

<details><summary>Answer</summary>

SQLite catches logic errors quickly. Postgres catches database-specific differences (types, constraints, sequences) that SQLite hides.

</details>

---

<a id="e"></a>
## E · Weekly post and LinkedIn headline (45 min)

### 📖 Learn

The plan commits you to one public post per week. It is not marketing; it is a record that makes you easier to hire and forces you to explain what you learned. Rules:

- Specific beats impressive. One real surprise is worth more than a list of tools.
- No claims you cannot back with the repo.
- Link the repo. Keep it under about 200 words.

**Draft (edit with your real surprises from `ERROR_LOG.md`).** Replace every bracket with something true:

> Week 1 of my move from mobile (Android/KMP) into AI engineering: Python and backend foundations.
>
> I built a small FastAPI + Postgres notes service with typed models, tests that run against both SQLite and real Postgres, Docker, and CI. [One-line link: github.com/<you>/ai-lab]
>
> What surprised me coming from Kotlin:
> 1. [e.g. Type hints are not enforced at runtime. The compiler safety net is gone, so tests and linting do the job.]
> 2. [e.g. A blocking call inside async code freezes every other task. Same disaster as network on the Android main thread, but with no exception.]
> 3. [e.g. Your real surprise from the week.]
>
> Next: calling LLM APIs, structured outputs and streaming.

Pick **two** of the three surprises from your own log. The Kotlin comparison is your differentiator; keep it.

**LinkedIn headline (the plan's Week 1 task).** Pick one and edit. Keep your current strength first; the transition is a direction, not a claim of experience you do not have yet.

- `Senior Mobile Engineer (Android · KMP · Flutter) → building toward Applied AI Engineering | LLM apps and agents`
- `Senior Mobile Engineer | Android, Kotlin Multiplatform, Flutter | Now building LLM and agent projects in public`
- `Mobile engineer (7 yrs, Android/KMP) moving into Applied AI | Python, FastAPI, LLM apps`

Also set the "Open to work" preference with the titles you want, for example Applied AI Engineer, Mobile Engineer (AI features). Do **not** list "AI Engineer" as your current title until a project proves it (Week 4).

Add the `ai-lab` repository to your LinkedIn "Featured" section only after CI is green.

---

<a id="f"></a>
## F · Gate check, Week 2 setup, close (45 min)

**Week 1 gate (every box must be true; if not, the missing item is Monday's first task):**

- ☐ Monday: repo with `pyproject.toml` and a passing pre-commit run
- ☐ Tuesday: 10 exercises committed, 12 tests passing
- ☐ Wednesday: three-API async script plus offline tests
- ☐ Thursday: `/health` and `/notes` CRUD working locally
- ☐ Friday: notes API persisting to Postgres, tests passing on SQLite **and** Postgres
- ☐ Saturday: public repo, README, Dockerfile, CI (green or only a known, logged failure), post draft written, headline updated
- ☐ `ERROR_LOG.md` has this week's surprises

**Check your pace honestly.** Did each day take about 4 hours (5 for Saturday)? If any day took much longer, note which module and why. The plan says: if a week slips by more than two days, cut optional items, never the evals or the Saturday review. Nothing in Week 1 is evals, so this week you can drop the extra tests on Friday if you must.

**Week 2 setup (10 minutes, so Monday starts instantly).**

1. Create an account at the Anthropic Console and generate an API key. Billing needs to be enabled before API calls work, and you should set a spending limit. Check the current instructions at https://docs.claude.com before you start.
2. Save the key in a `.env` file in `ai-lab` (it is already in `.gitignore` from Monday). **Never commit it, never paste it into a post or screenshot.** Do not put it in the Dockerfile or compose file either.
3. Check `git status` shows `.env` as untracked-and-ignored (it should not appear at all).

Week 2 at a glance, straight from the plan:

| Day | Topic | Output |
|---|---|---|
| Mon | First calls: SDK setup, messages, system prompts, temperature, stop reasons | command-line chat with the model |
| Tue | Structured outputs: JSON schema, Pydantic validation, retry on invalid output | extractor turning free text into typed objects |
| Wed | Streaming: server-sent events from FastAPI, token usage logging | `/chat` streaming endpoint |
| Thu | Prompting craft: instructions, examples, delimiters, versioning, caching | three prompt versions compared on the same inputs |
| Fri | Cost, latency, reliability | cost and latency table for 20 calls |
| Sat | Package as `llm-toolkit` with tests | public repo, weekly post, shortlist of 20–30 target companies |

Everything you built this week is used directly: Pydantic validates the model's structured output, FastAPI serves the stream, async handles concurrent calls, tests and CI keep it honest. Week 2 lesson files will be written after you tell me Week 1 is done; if the pace this week was off, say so then and I will adjust.

## Rest

Sunday is zero hours by design. The plan fails from burnout far more often than from lack of effort. Close the laptop.

## 🎤 Interview drill (the Week 1 story)

Practise telling this in two minutes. It is the opening of your "why the switch" answer.

1. **What did you build in your first week and what did you learn?** *Model answer:* "I moved from mobile engineering into AI engineering and started by getting production habits right in Python. I built a FastAPI service with validated Pydantic models, async SQLAlchemy on Postgres, tests that run on both SQLite and Postgres, a Docker image and CI. Coming from Kotlin, the biggest shifts were losing compile-time type enforcement, so tests and linting carry that weight, and that async code runs on a single event loop, so a blocking call stalls everything."
2. **Why did you write tests against both SQLite and Postgres?** *Model answer:* "SQLite is fast for feedback; Postgres is what production runs, so it catches dialect differences. Same tests, selectable by an environment variable."
3. **How is your mobile background an advantage for AI engineering?** *Model answer:* "I have shipped production apps, I know streaming UIs, latency, offline failure and release discipline, and I can build the client side of an AI feature, which many AI-only engineers cannot." (You will back this with Project 3.)

## Exit gate for Week 1

Tick the Week 1 gate list in section F. Then tell me "Week 1 done" with two numbers: total hours you actually spent, and the one day that was hardest. Week 2's lesson files are written from that.

## Optional reading (after the gate)

- uv in GitHub Actions: https://docs.astral.sh/uv/guides/integration/github/
- uv with FastAPI and Docker: https://docs.astral.sh/uv/guides/integration/fastapi/
- Docker Compose healthchecks: https://docs.docker.com/compose/
