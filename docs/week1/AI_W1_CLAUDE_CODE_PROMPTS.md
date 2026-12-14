# AI Transition · Week 1 · Claude Code Prompts

**What this is:** copy-paste prompts to run the Week 1 lessons with Claude Code on your own machine. The setup prompt was checked by running the same commands in a clean folder (project creation, dependencies, ruff, pre-commit install, `pre-commit run --all-files` passing, `uv run ai-lab` printing the hello line).

I cannot attach your local Claude Code session to this chat, so these prompts are the way to connect the two. The lesson files in this project are the source of truth; Claude Code reads copies of them from inside your repo.

## 0 · One-time prep (5 minutes)

1. Install uv (Monday's lesson, M2). Make sure `git` works. `gh` (GitHub CLI) is optional.
2. Create an empty parent folder, for example `~/ai-transition`, and open a terminal there.
3. Download these eight files from this project and keep them together in one folder on disk: `AI_W1_00_WEEK_OVERVIEW.md`, `AI_W1_D1…D6` and this file (`AI_W1_CLAUDE_CODE_PROMPTS.md`). The setup prompt copies them into the repo.
4. Start Claude Code in that folder and paste the **setup prompt** below. Replace `<PATH_TO_LESSON_FILES>` with the folder holding the seven files.

## 1 · Two modes: decide per day

| Mode | When | What Claude Code does |
|---|---|---|
| **Coach** (default) | Days 2, 3, 4, 5. You are learning Python. | You write the code first. Claude Code explains, reviews, runs tests, points at the lesson section, and shows the reference only after your attempt. |
| **Build** | Setup, boilerplate (Dockerfile, CI, README), or when you are behind. | Claude Code implements the day's output from the lesson, runs it, fixes failures, and explains what it did so you can read it back. |

Rule of thumb: build the things you will *not* be asked about in an interview (YAML, Dockerfile, CI). Write by hand the things you *will* be asked about (async, Pydantic, dependency injection, tests). If you let Claude Code write everything, you will finish the repo and still not know Python.

## 2 · Setup prompt (paste into Claude Code)

````text
You are helping me (Mohsin, senior Android/KMP engineer, new to Python) start a 13-week
transition into AI engineering. Today is Week 1, Day 1. Set up the project exactly as
described. Work in the current folder. Do not skip verification steps.

LESSON FILES
My lesson files are in: <PATH_TO_LESSON_FILES>
They are the source of truth for this week. Do not change them.

STEP 1 - create the project
- Confirm `uv` and `git` are installed (`uv --version`, `git --version`). If uv is missing,
  stop and tell me; do not install it with pip.
- Run: uv init --package ai-lab --python 3.14
  (uv creates the folder, a src/ai_lab package, pyproject.toml, .python-version, README.md
  and a git repo.) cd into ai-lab.
- If Python 3.14 cannot be installed on this machine, fall back to 3.13 with
  `uv python pin 3.13`, edit requires-python to ">=3.13", and tell me you did.

STEP 2 - dependencies and tooling
- Run: uv add --dev ruff pre-commit pytest
- Append this to the END of pyproject.toml. First check that pyproject.toml does not
  already contain a [tool.ruff] table (a duplicate table breaks ruff):

  [tool.ruff]
  line-length = 100

  [tool.ruff.lint]
  select = ["E", "F", "I", "UP", "B", "SIM"]

- Create .pre-commit-config.yaml with two local hooks that call the project's own ruff:

  repos:
    - repo: local
      hooks:
        - id: ruff-check
          name: ruff check
          entry: uv run ruff check --fix
          language: system
          types: [python]
          pass_filenames: false
        - id: ruff-format
          name: ruff format
          entry: uv run ruff format
          language: system
          types: [python]
          pass_filenames: false

- Add a line `.env` to .gitignore (keep everything uv already put there).
- Create ERROR_LOG.md containing a title line and this format example as a comment:
  `- YYYY-MM-DD | what happened | cause | what fixed it`
- Create docs/week1/ and copy all eight AI_W1_*.md files from <PATH_TO_LESSON_FILES> into it.

STEP 3 - claude rules for this repo
Create CLAUDE.md in the repo root with the exact content of the section "CLAUDE.md content"
from the file AI_W1_CLAUDE_CODE_PROMPTS.md (it is in <PATH_TO_LESSON_FILES>, or
docs/week1/ after the copy). If that file is not there, ask me for it instead of inventing rules.

STEP 4 - install the hook and prove it works
- Run: uv run pre-commit install   (it must print "pre-commit installed at .git/hooks/pre-commit")
- Make an initial commit of everything: "Initial ai-lab project with uv, ruff and pre-commit".
- Prove the gate blocks bad code. Create src/ai_lab/messy.py with these lines:
      import os,sys
      def f( x ):
          l = [1,2,3]
          return x
  Run `git add -A && git commit -m "try"`. It MUST be rejected by the hooks (ruff reports an
  unused variable it will not auto-fix). Show me the output. Then delete messy.py,
  `git add -A`, and confirm the tree is clean (do not commit the messy file).
- Run: uv run pre-commit run --all-files   -> both hooks must say Passed.
- Run: uv run ai-lab   -> must print "Hello from ai-lab!"
- Run: uv run pytest -q   -> "no tests ran" is expected today (exit code 5 is fine).

STEP 5 - GitHub (ASK ME FIRST)
Do not create or push to any remote without my explicit yes. Ask whether I want a public
repo named ai-lab. If I say yes and `gh auth status` works: `gh repo create ai-lab --public
--source=. --push`. Otherwise print the exact commands I should run myself.

RULES
- Use uv for everything. Never `pip install`.
- Never put secrets in files. Never commit .env.
- If a command fails, do not retry blindly: read the error, fix the cause, and add one line
  to ERROR_LOG.md.
- Do not add dependencies or code beyond what is listed above.

FINISH
Report in under 10 lines: Python version used, uv version, the result of each check in step 4
(blocked commit shown, hooks pass, hello line), whether GitHub was done, and anything
that differed from these instructions.
````

## 3 · CLAUDE.md content

This is what the setup prompt puts in the repo root. Claude Code reads it automatically every session. Keep it as is; edit only if your rules change.

````markdown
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
````

## 4 · Daily prompts

Start each day in the repo folder (`cd ai-lab`) with a fresh Claude Code session so it re-reads `CLAUDE.md`. Edit the first line to switch mode.

### Monday: done by the setup prompt

Then you do the lab by hand: read `docs/week1/AI_W1_D1_MON_ENVIRONMENT.md`, make sure you understand M1 to M6, and tick the exit gate. Optional check prompt:

````text
MODE: COACH. Read docs/week1/AI_W1_D1_MON_ENVIRONMENT.md. Ask me the six "Check" questions
one at a time, wait for my answer, and tell me if I am right. Then verify the Day 1 exit gate
by running the commands yourself and show me the output.
````

### Tuesday: core Python

````text
MODE: COACH. Today is Day 2. Read docs/week1/AI_W1_D2_TUE_CORE_PYTHON.md.
Goal: I write the 10 exercises myself in src/ai_lab/ex/d2.py (create src/ai_lab/ex/__init__.py).
1. Create tests/test_d2.py exactly as given in the lesson file (the test code block). Do NOT
   create d2.py or show its reference solutions.
2. Quiz me on M2 "the eight traps" (one question at a time).
3. When I say "exercise N done", run `uv run pytest -q tests/test_d2.py -k <relevant>` and
   review my code: correctness first, then idiom (is it Pythonic, what is the Kotlin analogy).
   If I am stuck, give a hint before any solution.
4. When all 10 pass, run ruff and the whole suite, then commit "Day 2: ten Python exercises".
````

If you are behind and want it built: change the first line to `MODE: BUILD` and replace item 1 to 4 with "Create d2.py from the reference solutions in the lesson, run the tests, commit, then walk me through each function with its Kotlin analogy."

### Wednesday: async

````text
MODE: COACH. Today is Day 3. Read docs/week1/AI_W1_D3_WED_ASYNC.md.
1. Add dev dependency pytest-asyncio and httpx as a normal dependency; add the
   [tool.pytest.ini_options] block from the lesson to pyproject.toml.
2. Create tests/test_d3_apis.py exactly as in the lesson. Do not create d3_apis.py or d3.py.
3. I write src/ai_lab/ex/d3.py (sequential vs concurrent, TaskGroup, timeout, semaphore) and then
   src/ai_lab/ex/d3_apis.py myself. Before I run d3.py, ask me to predict the two timings.
4. Review my code against the lesson's M2 "three differences": any blocking call inside async def,
   forgotten await, swallowed CancelledError. Run the tests. Run d3_apis.py live and show me the
   output; if a host is unreachable or rate-limited, explain that the script is meant to isolate
   that failure, and suggest a replacement public JSON API.
5. Commit "Day 3: async basics and three-API fetcher".
````

### Thursday: Pydantic and FastAPI

````text
MODE: COACH. Today is Day 4. Read docs/week1/AI_W1_D4_THU_PYDANTIC_FASTAPI.md.
1. Run: uv add "fastapi[standard]" pydantic  and create src/ai_lab/api/__init__.py.
2. I write src/ai_lab/api/models.py and main.py myself from the requirements list in the lab.
   Do not show the reference main.py until I have a working version or ask for it.
3. Walk me through each Pydantic or FastAPI concept as I need it, with the Kotlin analogy
   (kotlinx.serialization, Retrofit, Hilt). Flag anything that is Pydantic v1 style.
4. When I say it is ready: start `uv run fastapi dev src/ai_lab/api/main.py` in the background,
   run the curl commands from the lesson, show real responses, then stop the server.
   Also run the smoke script from the lesson with the TestClient (do not commit it).
5. Run ruff (the B008 rule must not fire; use Annotated for Depends) and commit
   "Day 4: notes API with in-memory store".
````

### Friday: tests and Postgres

````text
MODE: COACH for the tests, BUILD for compose.yaml. Today is Day 5.
Read docs/week1/AI_W1_D5_FRI_TESTS_AND_DATABASE.md.
1. BUILD: create compose.yaml (db service only) exactly as in the lesson, run
   `docker compose up -d db`, wait until healthy, create database ailab_test. If Docker is not
   running, tell me and stop this step.
2. Run: uv add "sqlalchemy[asyncio]" asyncpg aiosqlite
3. COACH: I write src/ai_lab/api/db.py and replace the in-memory store in main.py myself, and
   I write tests/conftest.py and tests/test_notes.py. Give hints on request; check my work against
   the lesson's reference only after I try.
4. Run the full suite twice: once with no env var (SQLite), once with
   TEST_DATABASE_URL=postgresql+asyncpg://ailab:ailab@localhost:5432/ailab_test (Postgres).
   Show both outputs.
5. Persistence proof: run the server against Postgres (DATABASE_URL set), create a note with curl,
   restart the server, list notes, and show the note is still there.
6. Help me write the two extra tests from step 6 of the lab. Then ruff and commit
   "Day 5: Postgres persistence and tests on SQLite and Postgres".
````

### Saturday: review and ship

````text
MODE: BUILD for Dockerfile, .dockerignore, compose api service and CI; COACH for the review.
Read docs/week1/AI_W1_D6_SAT_REVIEW_AND_SHIP.md.
1. COACH: run section A with me (the 12-row map from memory, then the four code-review questions
   against my own code). Search my code for blocking calls in async functions, mutable defaults,
   bare excepts and hard-coded secrets, and report findings with file and line.
2. BUILD: create Dockerfile, .dockerignore, the api service in compose.yaml, and
   .github/workflows/ci.yml exactly as in the lesson. Do NOT alter pinned action SHAs; if the
   workflow later fails to resolve them, tell me to copy the current snippet from the uv GitHub
   integration guide.
3. Run `docker compose up --build`, curl /health and create a note through the api container,
   show the output, then `docker compose down`.
4. Draft README.md from the lesson template using the real commands in this repo (verify each
   command works before putting it in the README).
5. Ask me before creating or pushing to GitHub. After I push, help me read any failing CI log and
   fix it in small commits.
6. Do not write my weekly post or LinkedIn headline; I do those myself. You may review them.
````

## 5 · When something breaks

Paste this into Claude Code:

````text
MODE: COACH. This failed: <paste the full command and error>.
Do not fix it silently. First explain the cause in plain words with the Kotlin/Android analogy if
one exists, show the minimal fix, apply it only after I say yes, and add the line to ERROR_LOG.md.
````

## 6 · Keeping the two places in sync

- This project holds the **lessons and the plan**. Claude Code holds the **code**. When you finish a day, tell me in this chat (hours spent, hardest part, anything that differed from the lesson) and I adjust the next days.
- If a lesson file is wrong or a command differs on your machine, tell me which file and the exact error. Claude Code's `ERROR_LOG.md` lines are good material to paste.
- Save tokens: one fresh Claude Code session per day, and point it at the day's lesson file instead of pasting content.
