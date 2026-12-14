# AI Transition · Week 1 · Day 1 (Mon 14 Dec 2026) — Environment

**This file is the whole lesson.** Prepared 14 Dec 2026. Commands were run on Python 3.14.6, uv 0.11.x, ruff 0.17.7, pytest 9.2.0, pre-commit 4.7.0.
**Time budget: 4 hours** (about 1h read, 3h build). **Output:** a repo `ai-lab` with `pyproject.toml` and a passing pre-commit run, pushed to GitHub.

## Start here

By tonight you will be able to:

- Create a Python project the way you create a Gradle project, and add and remove dependencies from the command line.
- Run, lint, format and test code with one tool (`uv run …`) instead of juggling `pip`, `venv` and `pyenv`.
- Block a bad commit automatically with a pre-commit hook, the same job `spotless` or `ktlint` hooks do on Android.

Read the module, then do its lab. Do not read the whole file first.

| Time | Block | Done |
|---|---|---|
| 0:00–0:45 | M1 Mental model, M2 Install | ☐ |
| 0:45–1:45 | M3 Create the project, M4 Dependencies | ☐ |
| 1:45–2:45 | M5 Ruff and pre-commit | ☐ |
| 2:45–3:30 | M6 Git and GitHub | ☐ |
| 3:30–4:00 | Check, interview drill, exit gate | ☐ |

---

<a id="m1"></a>
## M1 · Mental model: the Python toolchain is Gradle plus a JDK manager, in one binary

### 📖 Learn

On Android you never install "Kotlin". You install a JDK, Gradle runs it, `build.gradle.kts` says which libraries you want, and a lockfile pins versions. Python has the same pieces. For years they were separate tools (`pyenv`, `pip`, `venv`, `pip-tools`, `poetry`). **`uv`** is one tool that does all of it, and it is what the rest of this plan uses.

| Android / Kotlin world | Python world (this plan) | Note |
|---|---|---|
| JDK (toolchain) | Python interpreter, version in `.python-version` | `uv` downloads it for you, like Gradle toolchains |
| Gradle | `uv` | install, sync, run, lock |
| `build.gradle.kts` dependencies block | `pyproject.toml` `[project] dependencies` | one file, TOML not Kotlin script |
| `testImplementation(...)` | `[dependency-groups] dev = [...]` (`uv add --dev`) | not shipped to production |
| `libs.versions.toml` + dependency lock | `uv.lock` | commit it, like a lockfile |
| `./gradlew <task>` | `uv run <command>` | runs inside the project's environment |
| Maven Central / Google Maven | PyPI | the package index |
| `build/` + Gradle cache | `.venv/` (project-local environment) | git-ignore it, never edit it |
| ktlint / detekt / spotless | `ruff` (lint + format) | one tool, very fast |
| spotless pre-commit hook | `pre-commit` | runs checks before each commit |
| `src/main/kotlin/com/acme/…` | `src/ai_lab/…` | the "src layout" |
| `application` plugin, `main()` | `[project.scripts]` entry point | `uv run ai-lab` |

Two differences to carry with you:

1. **Python has no compiler step that checks your code.** Kotlin refuses to build if types are wrong. Python happily runs broken code until the bad line executes. Ruff catches many mistakes (unused variables, bad imports) before you run, but it is not a type checker. Tests matter more in Python for exactly this reason.
2. **There is one environment per project, not one global one.** Never `pip install` into your system Python. Everything goes through `uv`, into `.venv`.

### 🧠 Memorize

- `pyproject.toml` = `build.gradle.kts`. `uv.lock` = lockfile. `.venv` = build output. `.python-version` = JDK toolchain.
- `uv run X` = "run X inside this project's environment". Use it for everything.
- `uv add pkg` = `implementation`. `uv add --dev pkg` = `testImplementation`.

### ✅ Check (answers below)

1. Which file would you edit by hand to change the minimum Python version?
2. You deleted `.venv`. Is any work lost? What command recreates it?

<details><summary>Answers</summary>

1. `pyproject.toml` (`requires-python`). `.python-version` is the pinned interpreter that `uv` selects.
2. Nothing is lost, it is generated. `uv sync` rebuilds it from `pyproject.toml` and `uv.lock`.

</details>

---

<a id="m2"></a>
## M2 · Install uv (and let it install Python)

### 📖 Learn

Install `uv` from the official installer, then let `uv` fetch Python. You do not install Python separately.

macOS or Linux:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Windows (PowerShell):

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Open a new terminal and check:

```bash
uv --version
uv python install 3.14
uv python list --only-installed
```

**Which Python?** The plan says "3.12+". As of today Python 3.14 is a current, supported release (security support into 2030), Python 3.15 was released on 9 Oct 2026, and 3.12 and 3.13 are still fine. We use **3.14**. If a library in a later week refuses to install on 3.14, pin that project to 3.13 with `uv python pin 3.13`. Do not spend time debating this.

### 🔧 Lab

Run the three commands above. Write down the output of `uv --version`.

### ✅ Check

1. Does `uv python install 3.14` change your system Python?

<details><summary>Answer</summary>

No. It downloads a managed interpreter into uv's own folder. Your system Python stays untouched.

</details>

---

<a id="m3"></a>
## M3 · Create the project

### 📖 Learn

```bash
uv init --package ai-lab --python 3.14
cd ai-lab
```

`--package` gives the `src/` layout (like `src/main/kotlin`). This is what we ran; the tree is:

```
ai-lab/
├── .git/                  ← uv init also created a git repo
├── .gitignore
├── .python-version        ← contains: 3.14
├── README.md
├── pyproject.toml
└── src/ai_lab/__init__.py
```

Notice the folder is `ai-lab` (with a hyphen) but the importable package is `ai_lab` (underscore). Python import names cannot contain hyphens. This is the same reason Gradle module `:feature-login` becomes package `feature.login`.

`pyproject.toml` as generated:

```toml
[project]
name = "ai-lab"
version = "0.1.0"
description = "Add your description here"
readme = "README.md"
authors = [
    { name = "Your Name", email = "you@example.com" }
]
requires-python = ">=3.14"
dependencies = []

[project.scripts]
ai-lab = "ai_lab:main"

[build-system]
requires = ["uv_build>=0.11.32,<0.12.0"]
build-backend = "uv_build"
```

Your `uv_build` version numbers and author line will differ; that is fine. `[project.scripts]` is the "main class": `ai-lab = "ai_lab:main"` means "the command `ai-lab` calls function `main` in package `ai_lab`".

Open `src/ai_lab/__init__.py`:

```python
def main() -> None:
    print("Hello from ai-lab!")
```

Run it:

```bash
uv run ai-lab
```

The first run creates `.venv` and `uv.lock` and prints `Hello from ai-lab!`.

### 📱 Side by side: the hello world

| Kotlin (JVM) | Python |
|---|---|
| `fun main() { println("Hello") }` | `def main() -> None:` ⏎ `    print("Hello")` |
| Braces define blocks | **Indentation defines blocks** (4 spaces) |
| `->` return type is `: Unit` | `-> None` |
| Compiler checks types | Hints are documentation + tooling; runtime ignores them |

### 🔧 Lab (predict first)

Before running `uv run ai-lab`, write down: will a `.venv` folder exist afterward? Will `uv.lock` exist? Then run it and check.

<details><summary>Answer</summary>

Yes to both. `uv run` creates the environment and lockfile on first use if they are missing.

</details>

### ✅ Check

1. Why is the folder `ai-lab` but the import `ai_lab`?
2. Which file maps the command `ai-lab` to a function?

<details><summary>Answers</summary>

1. Import names must be valid identifiers, so hyphens become underscores.
2. `pyproject.toml`, under `[project.scripts]`.

</details>

---

<a id="m4"></a>
## M4 · Dependencies: add the tools for this week

### 📖 Learn

```bash
uv add --dev ruff pre-commit pytest
```

This edits `pyproject.toml`, resolves versions, updates `uv.lock`, and installs into `.venv`. In `pyproject.toml` you will now see:

```toml
[dependency-groups]
dev = [
    "pre-commit>=4.7.0",
    "pytest>=9.2.0",
    "ruff>=0.17.7",
]
```

(Your numbers may be newer.)

| Gradle | uv |
|---|---|
| `implementation("io.ktor:ktor-client-core:3.x")` | `uv add httpx` |
| `testImplementation("junit:junit:4.13")` | `uv add --dev pytest` |
| Remove a dependency by deleting the line | `uv remove httpx` |
| `./gradlew dependencies` | `uv tree` |
| `./gradlew build` (resolves + builds) | `uv sync` (makes `.venv` match the lockfile) |

Version ranges: `>=0.17.7` means "this or newer". The lockfile, not the range, decides what is installed. Commit both.

### 🔧 Lab

Run `uv add --dev ruff pre-commit pytest`, then `uv tree`. Find `ruff` in the tree. Then `uv remove pytest` and `uv add --dev pytest` again to feel the loop.

### ✅ Check

1. What is the difference between `pyproject.toml` and `uv.lock`?

<details><summary>Answer</summary>

`pyproject.toml` is what you ask for (ranges). `uv.lock` is the exact resolved set that was installed. Commit both so every machine and CI get the same versions.

</details>

---

<a id="m5"></a>
## M5 · Ruff and pre-commit: a gate before every commit

### 📖 Learn

**Ruff** does two jobs: `ruff check` (lint, like detekt) and `ruff format` (formatter, like ktfmt/spotless). Add this to the end of `pyproject.toml`:

```toml
[tool.ruff]
line-length = 100

[tool.ruff.lint]
select = ["E", "F", "I", "UP", "B", "SIM"]
```

What the rule codes mean: `E` style errors, `F` real bugs (unused variable, undefined name), `I` import sorting, `UP` modernize old syntax, `B` likely bugs, `SIM` simplifications.

Careful: if `pyproject.toml` already has a `[tool.ruff]` block, do not add a second one. TOML rejects duplicate tables with "duplicate key" and ruff stops working. (We hit this while preparing this lesson.)

**pre-commit** runs commands before `git commit` and blocks the commit if they fail. Create `.pre-commit-config.yaml` in the repo root:

```yaml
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
```

This uses `local` hooks that call your project's own ruff, so the version in `uv.lock` is the single source of truth. Now **install the hook into git** (this step is easy to forget, and without it nothing is blocked):

```bash
uv run pre-commit install
# prints: pre-commit installed at .git/hooks/pre-commit
```

What a blocked commit looks like. With a messy file such as:

```python
import os,sys
def f( x ):
    l = [1,2,3]
    return x
```

`git commit` runs both hooks. Ruff auto-fixes what is safe (unused imports, import order, spacing), reports what it will not guess (here, unused variable `l` → `F841`, which is an "unsafe fix"), and the commit stops. The formatter then rewrites the file. The commit is rejected with "files were modified by this hook". You re-stage (`git add -A`), fix the remaining error by hand, and commit again.

### 📱 Side by side

| Android | Python |
|---|---|
| Spotless + ktlint formatting | `ruff format` |
| detekt rules | `ruff check` with `select = [...]` |
| Lint baseline file | `per-file-ignores` or `# noqa: CODE` (use sparingly) |
| Gradle `spotlessApply` | `uv run ruff format` |
| Git hook that runs `./gradlew spotlessCheck` | `pre-commit` hook running ruff |

### 🔧 Lab (predict first)

1. Create `src/ai_lab/messy.py` with the four messy lines above. `git add -A` and `git commit -m "try"`.
2. Before it runs: how many problems will ruff report, and will the commit succeed? Write a guess.
3. Observe. Fix the remaining error by hand (delete the unused variable), re-stage, commit.
4. Finally run `uv run pre-commit run --all-files` and confirm both hooks say `Passed`.

<details><summary>What you should see</summary>

The commit is **rejected** the first time. Ruff reports several issues, fixes some automatically, and leaves the unused-variable error for you. After you fix it and re-stage, the commit succeeds. The last command shows `ruff check ... Passed` and `ruff format ... Passed`.

</details>

### ✅ Check

1. You cloned the repo on a new laptop. Pre-commit does not block anything. What did you forget?
2. Why `pass_filenames: false`?

<details><summary>Answers</summary>

1. `uv run pre-commit install`. Hooks live in `.git/hooks`, which is not part of the repo.
2. It makes ruff run on the whole project with its own config instead of only on the staged files that pre-commit passes in.

</details>

---

<a id="m6"></a>
## M6 · Git and GitHub

### 📖 Learn

`uv init` already ran `git init`, and its `.gitignore` already excludes `.venv`, `__pycache__/`, `dist/` and similar. You still need to commit **`uv.lock`** and **`.python-version`** (they are not ignored).

```bash
git add -A
git commit -m "Initial ai-lab project with uv, ruff and pre-commit"
```

Create the remote. With the GitHub CLI: `gh repo create ai-lab --public --source=. --push`. Or create an empty repo on github.com and:

```bash
git remote add origin git@github.com:<you>/ai-lab.git
git push -u origin main
```

(If your branch is called `master`, either push that, or rename with `git branch -M main` first.)

**Why public from day one:** the plan's job-search track depends on visible work. A green public repo that grows daily is a stronger signal than a polished one that appears in Week 4. Do not put secrets in it, ever. Add `.env` to `.gitignore` now:

```bash
echo ".env" >> .gitignore
```

### 🔧 Lab

Commit, create the GitHub repo, push. Open the repo page and confirm `pyproject.toml`, `uv.lock` and `.pre-commit-config.yaml` are visible and `.venv` is not.

---

## Cheat sheet

```bash
uv init --package NAME --python 3.14   # new project
uv add pkg / uv add --dev pkg          # dependency / dev dependency
uv remove pkg                          # remove
uv sync                                # rebuild .venv from lockfile
uv run CMD                             # run anything in the env
uv tree                                # dependency tree
uv run ruff check --fix && uv run ruff format
uv run pre-commit install              # once per clone
uv run pre-commit run --all-files      # run hooks everywhere
```

## 🎤 Interview drill (answer aloud in 60 seconds each)

1. **Why use `uv` instead of `pip install` into the system Python?** *Model answer:* A project needs its own interpreter version and exact dependency versions. Installing globally makes projects interfere with each other and makes builds irreproducible. `uv` gives each project a `.venv`, a lockfile, and a pinned Python, and it is much faster than the older tools.
2. **What does a lockfile give you that a version range does not?** *Model answer:* Reproducibility. The range says what is allowed; the lock records what was actually installed, so CI, teammates and production resolve to identical versions.
3. **Python has no compiler checking types. How do you keep quality up?** *Model answer:* Linting and formatting in pre-commit, type hints with a type checker where useful, and a real test suite run in CI. The gate has to be automated because nothing stops you at compile time.

## Exit gate (tick all, then commit)

- ☐ `uv run ai-lab` prints the hello line
- ☐ `uv run pre-commit run --all-files` passes
- ☐ A deliberately messy commit was blocked at least once
- ☐ Repo is on GitHub, includes `pyproject.toml`, `uv.lock`, `.python-version`, `.pre-commit-config.yaml`
- ☐ Logged any surprises in `ERROR_LOG.md` (create it; one line per surprise: what happened, what fixed it)

## Tomorrow at a glance (Tue)

Core Python for a Kotlin engineer: type hints, dataclasses, comprehensions, generators, context managers, exceptions, `match`. Ten small exercises with a Kotlin comparison for each. Come back with the repo open and `uv run pytest` working.

## Optional reading (only after the exit gate)

- uv documentation: https://docs.astral.sh/uv/
- Ruff documentation: https://docs.astral.sh/ruff/
- pre-commit: https://pre-commit.com/
