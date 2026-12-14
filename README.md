# Applied AI Engineering

A 13-week, hands-on path from senior Android/KMP engineering into AI engineering, built in public.
Each week ships working, tested, linted code rather than notes.

## Week 1: Python engineering foundations

| Day | Focus |
|-----|-------|
| Mon | Environment: uv, ruff, pre-commit, project layout |
| Tue | Core Python: types, data model, idioms |
| Wed | Async: asyncio, TaskGroup, cancellation |
| Thu | Pydantic v2 and FastAPI |
| Fri | Testing with pytest and a Postgres-backed API |
| Sat | Review and ship |

Lesson material lives in [`docs/week1/`](docs/week1/).

## Stack

- Python 3.14, managed with [uv](https://docs.astral.sh/uv/)
- Lint and format: [ruff](https://docs.astral.sh/ruff/), enforced on every commit via pre-commit
- Tests: pytest
- API (from Thursday): FastAPI, Pydantic v2, SQLAlchemy 2 (async)

## Quick start

```bash
uv sync
uv run pre-commit install
uv run ai-lab        # Hello from ai-lab!
uv run pytest -q
```

## Engineering standards

Type hints everywhere, no secrets in the repo, and a commit gate that blocks code failing
lint or format checks. Working rules are in [`CLAUDE.md`](CLAUDE.md).
