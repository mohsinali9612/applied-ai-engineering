# AI Transition · Week 1 · Day 3 (Wed 16 Dec 2026) — Async Python vs Kotlin Coroutines

**This file is the whole lesson.** Prepared 14 Dec 2026. Code was run on Python 3.14.6 with httpx 0.29.0; outputs shown are real.
**Time budget: 4 hours** (about 1h read, 3h build). **Output:** a script that calls 3 public APIs concurrently with timeouts (`src/ai_lab/ex/d3_apis.py`) plus tests.

## Start here

LLM work is almost all **waiting**: waiting for a model to answer, for a vector database, for an HTTP call. Async code lets one process wait on dozens of those at once. You have used the same idea for years as Kotlin coroutines. Python's `asyncio` is the same family with different names and **three sharp differences**, which is what this day is about.

By tonight you will be able to:

- Translate any coroutine pattern you use (`launch`, `async/await`, `coroutineScope`, `withTimeout`, `Semaphore`, `Channel`, `Flow`) into asyncio.
- Explain, with a demo, why a blocking call inside `async def` is as bad as blocking the Android main thread.
- Fetch several APIs concurrently with per-request timeouts and clean failure handling.

| Time | Block | Done |
|---|---|---|
| 0:00–0:45 | M1 The map, M2 The three differences | ☐ |
| 0:45–1:30 | M3 Concurrency: gather, TaskGroup, timeouts | ☐ |
| 1:30–2:00 | M4 Blocking trap and `to_thread` | ☐ |
| 2:00–2:30 | M5 Queue, cancellation, Flow equivalent | ☐ |
| 2:30–3:30 | M6 httpx and the lab | ☐ |
| 3:30–4:00 | Interview drill, exit gate | ☐ |

---

<a id="m1"></a>
## M1 · The big map

### 📖 Learn

| Kotlin coroutines | Python asyncio | Note |
|---|---|---|
| `suspend fun f()` | `async def f()` | |
| calling a suspend fun | `await f()` | `await` is only legal inside `async def` |
| `runBlocking { }` | `asyncio.run(main())` | entry point from normal code; use once at the top |
| `delay(1000)` | `await asyncio.sleep(1)` | seconds, not milliseconds |
| `launch { }` → `Job` | `asyncio.create_task(coro)` → `Task` | |
| `async { }` → `Deferred<T>` | `asyncio.create_task(coro)` → `Task` | `await task` is `deferred.await()` |
| `awaitAll(a, b)` | `await asyncio.gather(a, b)` | returns results in order |
| `coroutineScope { }` | `async with asyncio.TaskGroup() as tg:` | structured concurrency, Python 3.11+ |
| `withTimeout(t) { }` | `async with asyncio.timeout(t):` | raises `TimeoutError` |
| `withTimeoutOrNull` | `try/except TimeoutError` around the above | |
| `supervisorScope` | `gather(..., return_exceptions=True)` or catch inside each task | |
| `Semaphore(n)` | `asyncio.Semaphore(n)` | `async with sem:` |
| `Mutex` | `asyncio.Lock()` | |
| `Channel<T>(capacity)` | `asyncio.Queue(maxsize=n)` | `put` suspends when full |
| `Flow<T>` / `flow { emit(x) }` | async generator: `async def f(): yield x` | |
| `flow.collect { }` | `async for x in f():` | |
| `Dispatchers.IO { blocking() }` | `await asyncio.to_thread(blocking)` | runs in a worker thread |
| `Job.cancel()` | `task.cancel()` | |
| `CancellationException` | `asyncio.CancelledError` | **re-raise it** in both |
| `Retrofit` `suspend fun` / `OkHttp` | `httpx.AsyncClient` | reuse one client |

### 🧠 Memorize

- `suspend` ↔ `async def`. `launch`/`async` ↔ `create_task`. `coroutineScope` ↔ `TaskGroup`. `withTimeout` ↔ `asyncio.timeout`. `Dispatchers.IO` ↔ `to_thread`.
- Seconds, not milliseconds.

### ✅ Check

1. Python for `val results = awaitAll(async { a() }, async { b() })`?

<details><summary>Answer</summary>

`results = await asyncio.gather(a(), b())`. (`gather` creates the tasks for you.)

</details>

---

<a id="m2"></a>
## M2 · The three differences that will bite you

### 📖 Learn

**1. Calling an `async def` does not run it.** In Kotlin, calling a suspend function runs it right there (it just may suspend). In Python, `f()` returns a *coroutine object* and **nothing executes** until you `await` it or wrap it in a task. Forget the `await` and you get a warning, not an error:

```python
async def f(): return 1
async def main():
    f()            # forgot await
    print("after")
asyncio.run(main())
# RuntimeWarning: coroutine 'f' was never awaited
# after
```

Treat "coroutine ... was never awaited" as a bug in every case.

**2. One thread, one event loop, no parallelism between tasks.** `asyncio` runs all tasks on a single thread, cooperatively switching only at `await`. That is like running everything on `Dispatchers.Main` or a single-thread dispatcher. Kotlin's `Dispatchers.Default` spreads coroutines across cores; asyncio does not. For this plan that is fine: LLM and database calls are I/O waits. CPU-heavy work (parsing a huge file, local embeddings) needs a thread or process (M4).

**3. A blocking call freezes everything.** While one task is stuck in `time.sleep(5)` or a synchronous `requests.get(...)`, **no other task runs**. It is exactly "network on the main thread" on Android. Use `await asyncio.sleep` and `httpx.AsyncClient`, or push blocking code to a thread (M4).

Also: Python has no automatic structured concurrency for `asyncio.create_task`. A bare task you do not keep a reference to or await can be garbage-collected or fail silently. Use `TaskGroup` (M3) so every child is awaited and errors propagate.

### ✅ Check

1. You wrote `result = fetch_user()` where `fetch_user` is `async def`. What is `result`?
2. Why is `requests.get()` inside an `async def` a bug?

<details><summary>Answers</summary>

1. A coroutine object. The body never ran.
2. It blocks the single event-loop thread, so every other task stalls until it returns.

</details>

---

<a id="m3"></a>
## M3 · Concurrency: sequential vs gather vs TaskGroup, and timeouts

### 📖 Learn

Sequential awaits run one after another. Two 0.2 s calls take 0.4 s. Run them together and it takes 0.2 s. Real output:

```python
import asyncio, time

async def fake_fetch(name: str, delay: float) -> str:
    await asyncio.sleep(delay)
    return f"{name} done after {delay}s"

async def sequential() -> float:
    t = time.perf_counter()
    await fake_fetch("a", 0.2)
    await fake_fetch("b", 0.2)
    return time.perf_counter() - t

async def concurrent() -> float:
    t = time.perf_counter()
    await asyncio.gather(fake_fetch("a", 0.2), fake_fetch("b", 0.2))
    return time.perf_counter() - t
# seq  0.40
# conc 0.20
```

**`TaskGroup` is the structured way** (`coroutineScope`). You get the tasks back to read results from after the block:

```python
async def task_group_demo() -> list[str]:
    async with asyncio.TaskGroup() as tg:
        tasks = [tg.create_task(fake_fetch(f"t{i}", 0.05 * i)) for i in range(1, 4)]
    return [t.result() for t in tasks]
# ['t1 done after 0.05s', 't2 done after 0.1s', 't3 done after 0.15000000000000002s']
```

**Timeouts.** `asyncio.timeout` is `withTimeout`:

```python
async def with_timeout() -> str:
    try:
        async with asyncio.timeout(0.1):
            return await fake_fetch("slow", 1.0)
    except TimeoutError:
        return "timed out"
# timed out
```

**Failure in a TaskGroup** works like Kotlin's `coroutineScope`: when one child fails, the others are cancelled. The difference is that Python raises an **`ExceptionGroup`**, caught with `except*`. One rule that trips people: you **cannot `return` inside an `except*` block** (a `SyntaxError`), so set a variable and return after:

```python
async def taskgroup_failure() -> str:
    async def boom():
        await asyncio.sleep(0.01)
        raise ValueError("boom")

    msg = "no error"
    try:
        async with asyncio.TaskGroup() as tg:
            tg.create_task(boom())
            tg.create_task(fake_fetch("other", 1.0))   # gets cancelled
    except* ValueError as eg:
        msg = f"caught {len(eg.exceptions)} ValueError, sibling cancelled"
    return msg
# caught 1 ValueError, sibling cancelled
```

**`gather` vs `TaskGroup`:** `gather(..., return_exceptions=True)` is the `supervisorScope`-like option: nothing is cancelled, and you get exceptions as values:

```python
res = await asyncio.gather(ok(), bad(), return_exceptions=True)
# ["'ok'", "RuntimeError('bad')"]    (as repr strings)
```

Choose: **TaskGroup** when the tasks form one unit of work (fail together). **gather with `return_exceptions=True`** when independent calls may fail separately and you still want the others, which is the Week 1 lab.

**Limiting concurrency** (don't fire 500 calls at an API that allows 10): `Semaphore`:

```python
async def bounded(urls: list[str], limit: int = 2) -> list[int]:
    sem = asyncio.Semaphore(limit)
    results: list[int] = []

    async def one(u: str):
        async with sem:
            await asyncio.sleep(0.05)
            results.append(len(u))

    async with asyncio.TaskGroup() as tg:
        for u in urls:
            tg.create_task(one(u))
    return sorted(results)
# [1, 2, 3, 4]
```

### 🔧 Lab (predict first)

Create `src/ai_lab/ex/d3.py` with the functions above and an `asyncio.run(main())` that prints each result. Before running, predict the `seq` and `conc` numbers within 0.05 s. Then run: `uv run python src/ai_lab/ex/d3.py`.

### ✅ Check

1. Python for `withTimeoutOrNull(1000) { call() }`?
2. In a TaskGroup, task A raises and task B is mid-await. What happens to B?
3. Why can't you `return` inside `except*`?

<details><summary>Answers</summary>

1. ```python
   try:
       async with asyncio.timeout(1.0):
           value = await call()
   except TimeoutError:
       value = None
   ```
2. B is cancelled (a `CancelledError` is raised at its `await`), then the group raises an `ExceptionGroup` containing A's error.
3. The language forbids `return`, `break` and `continue` inside `except*`. Assign to a variable and return afterwards.

</details>

---

<a id="m4"></a>
## M4 · The blocking trap, and `to_thread`

### 📖 Learn

Demonstration: a "heartbeat" task ticks every 50 ms while we run a 200 ms blocking call. Run it blocking, then via `to_thread`:

```python
import asyncio, time

def blocking_io() -> str:
    time.sleep(0.2)
    return "blocking done"

async def heartbeat(stop: asyncio.Event) -> int:
    beats = 0
    while not stop.is_set():
        await asyncio.sleep(0.05)
        beats += 1
    return beats

async def demo_block(use_thread: bool) -> int:
    stop = asyncio.Event()
    hb = asyncio.create_task(heartbeat(stop))
    await asyncio.sleep(0)               # let the heartbeat start
    if use_thread:
        await asyncio.to_thread(blocking_io)
    else:
        blocking_io()                    # blocks the whole loop
    stop.set()
    return await hb

# heartbeats blocking:   1
# heartbeats to_thread:  5
```

While blocked, the heartbeat could not run (it only got its one tick afterward). With `to_thread` it ticked about 4 times during the call. That is the whole lesson: **never call blocking code directly inside `async def`.**

| Kotlin / Android | Python |
|---|---|
| network on main thread → `NetworkOnMainThreadException` / ANR | blocking call in `async def` → silent freeze of all tasks, no exception |
| `withContext(Dispatchers.IO) { blocking() }` | `await asyncio.to_thread(blocking)` |
| `Dispatchers.Default` for CPU work | a process pool, or keep CPU work out of the request path |

Rule for the next 12 weeks: if a library function is not `async` and it touches the network or disk for longer than a blink, wrap it in `to_thread`, or find the async variant.

### ✅ Check

1. A teammate's FastAPI endpoint calls `requests.get(...)` inside `async def`. What do users experience under load?

<details><summary>Answer</summary>

Every request is delayed behind each blocking call, because one event loop serves them all. Latency spikes together. Fix: use `httpx.AsyncClient`, or make the endpoint a plain `def` (FastAPI runs those in a thread pool), or wrap with `to_thread`.

</details>

---

<a id="m5"></a>
## M5 · Queue, cancellation, and the Flow equivalent

### 📖 Learn

**`Queue` is `Channel`.** Bounded, so `put` waits when full (back-pressure):

```python
async def producer_consumer() -> list[int]:
    q: asyncio.Queue[int | None] = asyncio.Queue(maxsize=2)
    out: list[int] = []

    async def prod():
        for i in range(5):
            await q.put(i)
        await q.put(None)            # sentinel = close

    async def cons():
        while (item := await q.get()) is not None:
            out.append(item)

    async with asyncio.TaskGroup() as tg:
        tg.create_task(prod())
        tg.create_task(cons())
    return out
# [0, 1, 2, 3, 4]
```

**Cancellation** is cooperative, delivered at an `await`. Run cleanup, then **re-raise**:

```python
async def worker():
    try:
        await asyncio.sleep(10)
    except asyncio.CancelledError:
        print("cleanup ran")
        raise                      # same rule as Kotlin's CancellationException
# cleanup ran  →  the awaiting caller sees CancelledError
```

If you swallow `CancelledError`, you break timeouts and task groups, since they rely on it. In Python 3.8+ it is a `BaseException`, so a plain `except Exception:` does not catch it. Do not write `except BaseException`.

**Async generators are `Flow`.** This is how streamed LLM tokens will arrive in Week 2:

```python
from collections.abc import AsyncIterator

async def ticker(n: int) -> AsyncIterator[int]:
    for i in range(n):
        await asyncio.sleep(0.01)
        yield i

print([x async for x in ticker(3)])   # [0, 1, 2]
# or: async for x in ticker(3): ...
```

| Kotlin | Python |
|---|---|
| `flow { emit(1) }` | `async def f(): yield 1` |
| `flow.collect { }` | `async for x in f():` |
| `flow.map{}.filter{}` | async comprehension, or loop with `if` |
| cold flow: runs per collector | async generator: runs per iteration, once |
| `callbackFlow` | adapt with an `asyncio.Queue` |

### ✅ Check

1. `except Exception:` wraps an `await`. Does it swallow a cancellation?
2. What is the sentinel `None` for?

<details><summary>Answers</summary>

1. No. `CancelledError` derives from `BaseException`, so it passes through `except Exception`. (Still avoid bare `except:`.)
2. Python queues have no close(); a sentinel tells the consumer there is nothing more.

</details>

---

<a id="m6"></a>
## M6 · httpx and the lab: three APIs, concurrently, with timeouts

### 📖 Learn

`httpx` is the Retrofit/OkHttp of Python. One `AsyncClient` should be **reused** across requests, like one `OkHttpClient` instance, and closed when done (`async with`).

```python
async with httpx.AsyncClient(headers={"User-Agent": "ai-lab/0.1"}) as client:
    resp = await client.get("https://pypi.org/pypi/fastapi/json")
    resp.raise_for_status()          # raises for 4xx/5xx, like Retrofit's HttpException
    data = resp.json()
```

| OkHttp / Retrofit | httpx |
|---|---|
| `OkHttpClient` | `httpx.AsyncClient` |
| `connectTimeout`, `readTimeout` | `httpx.Timeout(10.0, connect=5.0)` → `connect=5.0, read=10.0, write=10.0, pool=10.0` |
| response code check | `resp.raise_for_status()` |
| `Response.body().string()` | `resp.text`; `resp.json()` |
| `HttpException` / `IOException` | `httpx.HTTPStatusError` / `httpx.TransportError`; both are `httpx.HTTPError` |
| `MockWebServer` | `httpx.MockTransport` (no network needed in tests) |

Note: httpx applies a default timeout of **5 seconds** per phase, unlike OkHttp's longer defaults. Set timeouts deliberately for LLM calls, which can run much longer.

### 🔧 Lab

Create `src/ai_lab/ex/d3_apis.py`. It calls three public APIs at once (GitHub repository info, PyPI package info, and the Open-Meteo weather API for Lahore), each with its own timeout, and prints one line each. A failure in one must not kill the others. Write it yourself first with the requirements below; the reference follows.

Requirements:

1. `fetch_all(urls, timeout=5.0, client=None)` returns a list of `Result(name, ok, detail, seconds)`.
2. Per-call timeout with `asyncio.timeout`. Timeouts and HTTP errors become `ok=False` results, not exceptions.
3. Accept an optional `client` so tests can inject a fake one.
4. `main()` prints status per call and the total time. Total must be about the slowest call, not the sum.

<details><summary>Reference solution</summary>

```python
import asyncio
import time
from dataclasses import dataclass

import httpx

URLS = {
    "github": "https://api.github.com/repos/JetBrains/kotlin",
    "pypi": "https://pypi.org/pypi/fastapi/json",
    "weather": (
        "https://api.open-meteo.com/v1/forecast"
        "?latitude=31.55&longitude=74.34&current=temperature_2m"
    ),
}


@dataclass
class Result:
    name: str
    ok: bool
    detail: str
    seconds: float


def summarize(name: str, data: dict) -> str:
    match name:
        case "github":
            return f"{data['full_name']} has {data['stargazers_count']} stars"
        case "pypi":
            return f"fastapi latest = {data['info']['version']}"
        case "weather":
            return f"Lahore temperature = {data['current']['temperature_2m']} C"
        case _:
            return "unknown"


async def fetch_one(client: httpx.AsyncClient, name: str, url: str, timeout: float) -> Result:
    start = time.perf_counter()
    try:
        async with asyncio.timeout(timeout):
            resp = await client.get(url)
            resp.raise_for_status()
            detail = summarize(name, resp.json())
            return Result(name, True, detail, time.perf_counter() - start)
    except TimeoutError:
        return Result(name, False, f"timed out after {timeout}s", time.perf_counter() - start)
    except httpx.HTTPError as e:
        return Result(name, False, f"{type(e).__name__}: {e}", time.perf_counter() - start)


async def fetch_all(
    urls: dict[str, str], timeout: float = 5.0, client: httpx.AsyncClient | None = None
) -> list[Result]:
    own = client is None
    client = client or httpx.AsyncClient(headers={"User-Agent": "ai-lab/0.1"})
    try:
        async with asyncio.TaskGroup() as tg:
            tasks = [tg.create_task(fetch_one(client, n, u, timeout)) for n, u in urls.items()]
        return [t.result() for t in tasks]
    finally:
        if own:
            await client.aclose()


async def main() -> None:
    start = time.perf_counter()
    results = await fetch_all(URLS)
    for r in results:
        mark = "OK  " if r.ok else "FAIL"
        print(f"{mark} {r.name:8} {r.seconds:5.2f}s  {r.detail}")
    print(f"total {time.perf_counter() - start:.2f}s (slowest call, not the sum)")


if __name__ == "__main__":
    asyncio.run(main())
```

Design note: each `fetch_one` catches its own errors and returns a `Result`, so a `TaskGroup` is safe here (no child raises, so nothing is cancelled). That is the `supervisorScope` behavior achieved by catching inside the child.

</details>

Run it: `uv run python src/ai_lab/ex/d3_apis.py`.

**What was observed when this was prepared** (in a restricted sandbox, so your numbers will differ): the PyPI call succeeded (`fastapi latest = 0.168.0`, 0.11 s). GitHub returned `403 Forbidden` and the weather call was blocked by the sandbox's network rules. Both appeared as `FAIL` lines in 0.2–0.3 s while PyPI still printed `OK`, and the total was 0.40 s. That proved the failure isolation live. On your machine all three should print `OK`. If GitHub returns 403 or 429 for you, it is unauthenticated rate limiting: wait, or replace that URL with another public JSON API. The lab is about the pattern, not that specific host.

Now the tests, which run **offline** with `httpx.MockTransport` (this is the pattern you will reuse for every external API in this plan). Save as `tests/test_d3_apis.py`:

```python
import asyncio

import httpx

from ai_lab.ex.d3_apis import URLS, fetch_all


def make_client(slow_host: str | None = None) -> httpx.AsyncClient:
    async def handler(request: httpx.Request) -> httpx.Response:
        host = request.url.host
        if host == slow_host:
            await asyncio.sleep(1.0)
        if host == "api.github.com":
            return httpx.Response(
                200, json={"full_name": "JetBrains/kotlin", "stargazers_count": 1}
            )
        if host == "pypi.org":
            return httpx.Response(200, json={"info": {"version": "9.9.9"}})
        return httpx.Response(200, json={"current": {"temperature_2m": 18.5}})

    return httpx.AsyncClient(transport=httpx.MockTransport(handler))


async def test_all_three_succeed_concurrently():
    async with make_client() as client:
        results = await fetch_all(URLS, timeout=1.0, client=client)
    assert [r.ok for r in results] == [True, True, True]
    assert "9.9.9" in results[1].detail


async def test_one_slow_api_times_out_without_breaking_others():
    async with make_client(slow_host="pypi.org") as client:
        results = await fetch_all(URLS, timeout=0.1, client=client)
    by_name = {r.name: r for r in results}
    assert by_name["pypi"].ok is False
    assert "timed out" in by_name["pypi"].detail
    assert by_name["github"].ok and by_name["weather"].ok
```

These `async def test_...` functions need the async plugin. Install it and enable it (Friday explains in depth):

```bash
uv add --dev pytest-asyncio
```

and add to `pyproject.toml`:

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
asyncio_mode = "auto"
asyncio_default_fixture_loop_scope = "function"
```

Run `uv run pytest -q`. Both new tests pass (along with Tuesday's 12). Then `uv run ruff check --fix && uv run ruff format`, commit.

### ✅ Check

1. Why does the test pass a fake `client` instead of patching `httpx`?
2. What would happen to the other two results if `fetch_one` let `httpx.HTTPError` escape inside the TaskGroup?

<details><summary>Answers</summary>

1. Dependency injection: the function accepts the thing it needs, so tests give it a fake. Same idea as passing a fake repository into a ViewModel.
2. The group would cancel the other two tasks and raise an `ExceptionGroup`, so you would lose their results.

</details>

---

## Cheat sheet

```text
suspend→async def   call→await   runBlocking→asyncio.run   delay→asyncio.sleep(seconds)
launch/async→create_task   awaitAll→gather   coroutineScope→TaskGroup   withTimeout→asyncio.timeout
Semaphore→asyncio.Semaphore   Mutex→Lock   Channel→Queue   Flow→async generator
Dispatchers.IO→to_thread    CancellationException→CancelledError (re-raise)
Rules: never block inside async def | never ignore "never awaited" | one shared AsyncClient
       set timeouts on purpose | catch errors inside the child if you want the others to finish
```

## 🎤 Interview drill (60 seconds each)

1. **Compare Kotlin coroutines and Python asyncio.** *Model answer:* Same idea, cooperative concurrency with suspension points and structured scopes. asyncio runs on one thread with an event loop, so there is no parallelism between tasks, while Kotlin dispatchers can use many threads. Calling an async function in Python only creates a coroutine; you must await or schedule it. `TaskGroup` is `coroutineScope`, `asyncio.timeout` is `withTimeout`.
2. **Why is a blocking call inside an async function dangerous?** *Model answer:* It occupies the single event-loop thread, so every other task waits, like blocking the main thread in Android. Use async libraries or `asyncio.to_thread`.
3. **How do you call 3 APIs concurrently but tolerate one failing?** *Model answer:* Start them as tasks, catch errors inside each task and return a result object, or use `gather(return_exceptions=True)`. Add a per-call `asyncio.timeout`. Use TaskGroup only when the calls should succeed or fail together.
4. **What happens on cancellation?** *Model answer:* A `CancelledError` is raised at the next await. Clean up, then re-raise it. Swallowing it breaks timeouts and task groups.
5. **How do you limit concurrent requests to a rate-limited API?** *Model answer:* An `asyncio.Semaphore` around each call.

## Exit gate

- ☐ `d3.py` timings: sequential ≈ sum, concurrent ≈ max, and you predicted them
- ☐ `d3_apis.py` runs and prints a line per API even when one fails
- ☐ Both offline tests pass; `uv run pytest -q` is green
- ☐ You can explain the three differences in M2 without notes
- ☐ Committed and pushed; new surprises logged in `ERROR_LOG.md`

## Tomorrow at a glance (Thu)

Pydantic and FastAPI: validated models (your `kotlinx.serialization` plus `require`), routes as decorators, dependency injection with `Depends` (your Hilt/Koin), and the `/health` plus `/notes` CRUD service with automatic docs at `/docs`. Today's async knowledge is what makes the route handlers make sense.

## Optional reading (after the exit gate)

- asyncio: https://docs.python.org/3/library/asyncio.html
- TaskGroup and timeout: https://docs.python.org/3/library/asyncio-task.html
- httpx async: https://www.python-httpx.org/async/
