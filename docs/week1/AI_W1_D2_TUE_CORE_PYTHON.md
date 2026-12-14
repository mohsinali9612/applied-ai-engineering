# AI Transition · Week 1 · Day 2 (Tue 15 Dec 2026) — Core Python for a Kotlin Engineer

**This file is the whole lesson.** Prepared 14 Dec 2026. Every code block below was run on Python 3.14.6 and the outputs shown are real.
**Time budget: 4 hours** (about 1h read, 3h build). **Output:** 10 small exercises committed in `src/ai_lab/ex/d2.py` with tests in `tests/test_d2.py`.

## Start here

You already know most of this. Python and Kotlin share a lot: lambdas, destructuring, string templates, data classes, higher-order functions, null-aware types, coroutines (tomorrow). The work today is **mapping**, not learning from zero. For each idea you get the Kotlin form on the left and the Python form on the right.

By tonight you will be able to:

- Read and write idiomatic Python, not "Kotlin with colons".
- Name the 8 places where Python behaves differently and will bite you (section M2).
- Explain Python's equivalents of `data class`, `use {}`, `Sequence`, `when`, `interface` and `sealed class`/`Result`.

| Time | Block | Done |
|---|---|---|
| 0:00–0:30 | M1 Type hints, M2 Traps | ☐ |
| 0:30–1:15 | M3 Syntax map, M4 Collections | ☐ |
| 1:15–2:00 | M5 Dataclasses, M6 Generators | ☐ |
| 2:00–2:45 | M7 Context managers, M8 Exceptions, M9 `match`, Protocol, closures | ☐ |
| 2:45–3:45 | The 10 exercises (do them before opening solutions) | ☐ |
| 3:45–4:00 | Interview drill, exit gate | ☐ |

---

<a id="m1"></a>
## M1 · Type hints are notes, not rules

### 📖 Learn

In Kotlin the compiler enforces `String?` vs `String`. In Python you write hints, and **nothing enforces them at runtime**. Editors and type checkers (pyright, mypy) read them; the interpreter ignores them.

| Kotlin | Python 3.14 |
|---|---|
| `val name: String = "Ada"` | `name: str = "Ada"` |
| `val age: Int? = null` | `age: int \| None = None` |
| `List<String>` | `list[str]` |
| `Map<String, Int>` | `dict[str, int]` |
| `Set<Int>` | `set[int]` |
| `Pair<Int, String>` | `tuple[int, str]` |
| `(Int) -> String` | `Callable[[int], str]` (from `collections.abc`) |
| `fun <T> first(l: List<T>): T?` | `def first[T](l: list[T]) -> T \| None:` |
| `Any` | `object` (or `Any` from `typing`) |
| `Unit` | `None` |
| `Nothing` | `NoReturn` |

Python 3.12+ has the `def f[T](...)` generic syntax shown above, so you do not need the old `TypeVar` ceremony.

There is no `?.` or `?:`. You write `x.y if x is not None else None` or use `or` for defaults (careful: see truthiness in M2). Your editor will flag unsafe access only if you run a type checker. We do not add one today; ruff is not a type checker.

### 🧠 Memorize

- `T?` ↔ `T | None`. `List<T>` ↔ `list[T]`. `Unit` ↔ `None`.
- Hints do not stop `add("a", "b")` from running.

### ✅ Check

1. `def f(x: int) -> int: return x * 2` and you call `f("ab")`. What happens?

<details><summary>Answer</summary>

It runs and returns `"abab"`. Strings can be multiplied by an int. No error, because hints are not enforced.

</details>

---

<a id="m2"></a>
## M2 · The eight traps for a Kotlin engineer

### 📖 Learn

| # | Trap | Kotlin | Python |
|---|---|---|---|
| 1 | **Blocks by indentation** | `{ }` | 4-space indent; wrong indent = different program |
| 2 | **Truthiness** | `if (list.isEmpty())`; only `Boolean` in `if` | Any value in `if`. Falsy: `None`, `0`, `""`, `[]`, `{}`, `set()`, `False` |
| 3 | **Mutable default arguments** | Defaults re-evaluated per call | Evaluated **once**, shared across calls |
| 4 | **`==` vs `is`** | `==` equals, `===` identity | `==` equals, `is` identity |
| 5 | **No `val`** | `val` is read-only | Everything rebinds; immutability is by convention or `frozen` dataclass |
| 6 | **No overloading** | Overload by signature | One function; use defaults, `*args`, `match` |
| 7 | **Everything is public** | `private`, `internal` | `_name` by convention; nothing enforced |
| 8 | **Exceptions are normal flow** | `Result`, sealed classes | `try/except` is idiomatic (M8) |

Run these to see traps 2, 3 and 4 yourself. Output is real:

```python
print(bool([]), bool(""), bool(0), bool(None), bool([0]))
# False False False False True

def add_item(x, items=[]):          # trap 3: the list is created ONCE
    items.append(x)
    return items
print(add_item(1), add_item(2))
# [1, 2] [1, 2]    <- second call sees the first call's item

def add_item_ok(x, items=None):     # the fix
    items = [] if items is None else items
    items.append(x)
    return items
print(add_item_ok(1), add_item_ok(2))
# [1] [2]

print("a" == "a", [1] == [1], [1] is [1])
# True True False
```

Trap 3 is the famous one. The rule: **never use a mutable value (`[]`, `{}`, `set()`) as a default.** Use `None` and create inside, or `field(default_factory=list)` in a dataclass (M5). Ruff's `B` rules catch this.

### 🧠 Memorize

- Empty collections, `0`, `""`, `None` are falsy. `if items:` means "non-empty".
- Defaults are evaluated once. Mutable default = shared state bug.
- Use `is None` / `is not None`, never `== None`.

### ✅ Check

1. What does `None or "default"` return? What does `0 or "zero"` return? Why is the second a bug magnet?
2. Is `if user.age:` safe for "age was provided"?

<details><summary>Answers</summary>

1. `"default"` and `"zero"`. `or` returns the first truthy operand, so a legitimate `0` is replaced.
2. No. `age == 0` is falsy. Use `if user.age is not None:`.

</details>

---

<a id="m3"></a>
## M3 · Syntax map

### 📖 Learn

| Kotlin | Python | Note |
|---|---|---|
| `val x = 5` / `var x = 5` | `x = 5` | no keyword |
| `"Hi $name, ${a + b}"` | `f"Hi {name}, {a + b}"` | f-string; `{x!r}` repr, `{pi:.2f}` format, `{n:,}` thousands |
| `if (a) x else y` (expression) | `x if a else y` | conditional expression |
| `when (x) { 1 -> ... }` | `match x: case 1: ...` | M9 |
| `for (i in 0 until n)` | `for i in range(n)` | |
| `for ((i, v) in list.withIndex())` | `for i, v in enumerate(items)` | |
| `list.zip(other)` | `zip(a, b)` | stops at shortest |
| `fun f(a: Int = 0)` | `def f(a: int = 0)` | defaults and named args work the same |
| `fun f(vararg x: Int)` | `def f(*x: int)` | `x` is a tuple |
| named args `f(a = 1)` | `f(a=1)` | same; `**kwargs` collects extra named args as a dict |
| `val (a, b) = pair` | `a, b = pair` | unpacking; swap with `a, b = b, a` |
| `val (head, tail) = ...` | `head, *tail = items` | star-unpacking |
| `{ x -> x * 2 }` | `lambda x: x * 2` | single expression only; use `def` for more |
| `a?.b ?: c` | `a.b if a is not None else c` | no safe-call operator |
| `x as? T`, `x is T` | `isinstance(x, T)` | |
| `object Singleton` | a module-level variable or module | modules are singletons |
| `companion object { fun make() }` | `@classmethod def make(cls)` / `@staticmethod` | |
| `by lazy { ... }` | `@functools.cached_property` | computes once, caches |
| `Pair(a, b)` | `(a, b)` tuple | |
| `println` | `print` | |
| `TODO()` | `raise NotImplementedError` | |
| `enum class Color { RED }` | `class Color(Enum): RED = "red"` | `Color("red")`, `.name`, `.value` |
| extension function | none | write a free function, or a method on your own class |
| scope functions `let`, `apply` | none | write plain statements |

Verified snippets:

```python
name = "Ada"
print(f"Hi {name!r} {3.14159:.2f} {1_000_000:,}")
# Hi 'Ada' 3.14 1,000,000

head, *rest = ["apple", "avocado", "banana"]
print(head, rest[:1])
# apple ['avocado']

for i, w in enumerate(["apple", "avocado"]):
    print(i, w)
# 0 apple
# 1 avocado

print(None or "default", 0 or "zero", "" and "x")
# default zero   (and an empty string for the last one)
```

### ✅ Check

1. Write `val label = if (n > 0) "pos" else "non-pos"` in Python.
2. How do you swap two variables without a temp?

<details><summary>Answers</summary>

1. `label = "pos" if n > 0 else "non-pos"`
2. `a, b = b, a`

</details>

---

<a id="m4"></a>
## M4 · Collections and comprehensions

### 📖 Learn

Python has four built-in collection types you will use every hour:

| Kotlin | Python | Mutable? |
|---|---|---|
| `mutableListOf` / `listOf` | `list` `[1, 2]` | list yes |
| fixed array / `Pair` | `tuple` `(1, 2)` | **no** |
| `mutableMapOf` | `dict` `{"a": 1}` | yes; keeps insertion order |
| `mutableSetOf` | `set` `{1, 2}` | yes |
| `listOf(...)` read-only view | no built-in read-only list; use a `tuple` | |

The Kotlin chain `list.filter { }.map { }` becomes a **comprehension**, the single most Pythonic construct:

| Kotlin | Python |
|---|---|
| `nums.map { it * 2 }` | `[n * 2 for n in nums]` |
| `nums.filter { it > 1 }` | `[n for n in nums if n > 1]` |
| `nums.filter { it % 2 == 0 }.map { it * it }` | `[n * n for n in nums if n % 2 == 0]` |
| `users.associateBy { it.id }` | `{u.id: u for u in users}` |
| `words.associateWith { it.length }` | `{w: len(w) for w in words}` |
| `list.toSet()` | `{x for x in items}` or `set(items)` |
| `list.sortedBy { it.length }` | `sorted(items, key=len)`; add `reverse=True` |
| `list.any { it > 1 }` / `all` | `any(n > 1 for n in nums)` / `all(...)` |
| `list.sumOf { it.length }` | `sum(len(w) for w in words)` |
| `list.joinToString(", ")` | `", ".join(words)` (note: the separator is the receiver) |
| `list.groupBy { it.first() }` | `defaultdict(list)` loop (below) or `itertools.groupby` after sorting |
| `list.groupingBy{}.eachCount()` | `collections.Counter(items)` |
| `map[key]` (null if missing) | `d.get(key)` (None if missing); `d[key]` raises `KeyError` |
| `map.getOrDefault(k, 0)` | `d.get(k, 0)` |

Real output:

```python
from collections import defaultdict, Counter

words = ["apple", "avocado", "banana", "blueberry", "cherry"]
g = defaultdict(list)
for w in words:
    g[w[0]].append(w)
print(dict(g))
# {'a': ['apple', 'avocado'], 'b': ['banana', 'blueberry'], 'c': ['cherry']}

print(Counter("hello").most_common(1))   # [('l', 2)]
print({w: len(w) for w in words if len(w) > 5})
# {'avocado': 7, 'banana': 6, 'blueberry': 9, 'cherry': 6}
print(sorted(words, key=len, reverse=True)[:2])   # ['blueberry', 'avocado']
print(", ".join(words[:2]))                       # apple, avocado
```

Slicing, which Kotlin does with `subList`/`take`/`drop`: `items[1:3]`, `items[:2]` (take 2), `items[2:]` (drop 2), `items[-1]` (last).

Rule of thumb: a comprehension with one `for` and at most one `if` is readable. More than that, write a loop.

### ✅ Check

1. Rewrite `words.filter { it.length > 5 }.map { it.uppercase() }`.
2. `d["missing"]` vs `d.get("missing")`?

<details><summary>Answers</summary>

1. `[w.upper() for w in words if len(w) > 5]`
2. The first raises `KeyError`, the second returns `None`.

</details>

---

<a id="m5"></a>
## M5 · Dataclasses are Kotlin `data class`

### 📖 Learn

```kotlin
data class User(
    val id: Int,
    val name: String,
    val email: String? = null,
    val tags: List<String> = emptyList(),
)
```

```python
from dataclasses import dataclass, field

@dataclass(frozen=True)
class User:
    id: int
    name: str
    email: str | None = None
    tags: list[str] = field(default_factory=list)
```

| Kotlin `data class` | Python `@dataclass` |
|---|---|
| auto `equals`/`hashCode`/`toString` | auto `__eq__`/`__repr__` (and `__hash__` if `frozen=True`) |
| `val` properties | `frozen=True` makes fields read-only |
| `var` properties | default (mutable) |
| `copy(name = "Bo")` | `dataclasses.replace(u, name="Bo")` |
| default value `= emptyList()` | `field(default_factory=list)` (never `= []`, see trap 3) |
| `componentN` destructuring | not automatic; use `dataclasses.astuple(u)` |
| `init { require(...) }` | `__post_init__(self)` method |
| `@Serializable` | Pydantic `BaseModel` (Thursday); dataclasses do **not** validate |

Real output:

```python
u = User(1, "Ada")
print(u, u == User(1, "Ada"))
# User(id=1, name='Ada', email=None, tags=[]) True
u.name = "x"      # raises dataclasses.FrozenInstanceError
```

Gotchas: fields with defaults must come after fields without. Dataclasses do not check types at runtime, so `User("x", 5)` happily builds. That is exactly the gap Pydantic fills on Thursday.

### ✅ Check

1. What is Python's `copy(...)` for a frozen dataclass?
2. Why not `tags: list[str] = []`?

<details><summary>Answers</summary>

1. `dataclasses.replace(obj, field=value)`.
2. Shared mutable default. Dataclasses actually raise an error for this to protect you; use `default_factory`.

</details>

---

<a id="m6"></a>
## M6 · Generators are `Sequence` / `Flow`

### 📖 Learn

A function with `yield` returns a lazy iterator, like Kotlin's `sequence { yield(x) }`.

```kotlin
fun countdown(n: Int) = sequence { var i = n; while (i > 0) { yield(i); i-- } }
```

```python
from collections.abc import Iterator

def countdown(n: int) -> Iterator[int]:
    while n > 0:
        yield n
        n -= 1

print(list(countdown(3)))   # [3, 2, 1]
```

| Kotlin | Python |
|---|---|
| `sequence { yield(x) }` | generator function with `yield` |
| `asSequence().map{}.filter{}` | generator expression `(f(n) for n in nums if ...)` |
| `Sequence` is lazy, `List` is eager | generator is lazy, list is eager |
| `Flow<T>` (async, tomorrow) | async generator `async def ... yield` |
| `iterator.next()` | `next(gen)` |

A generator can be consumed **once**. After `list(gen)` it is empty. This matters for streaming LLM responses in Week 2.

```python
gen = (n * n for n in range(3))
print(next(gen), list(gen))
# 0 [1, 4]
```

### ✅ Check

1. What does the second `list(gen)` print after the first one consumed it?

<details><summary>Answer</summary>

`[]`. Generators are single-pass.

</details>

---

<a id="m7"></a>
## M7 · Context managers are `use {}`

### 📖 Learn

Kotlin guarantees cleanup with `use`:

```kotlin
File("a.txt").bufferedReader().use { it.readText() }
```

Python uses `with`, which calls the object's enter and exit logic, and cleanup runs even if an exception is thrown:

```python
from pathlib import Path

text = Path("a.txt").read_text()          # simple case
with open("a.txt") as f:                   # closes the file for you
    text = f.read()
```

Write your own with a generator and `@contextmanager`: everything before `yield` is setup, everything after is cleanup (put it in `finally`).

```python
import time
from contextlib import contextmanager

@contextmanager
def timed(label: str):
    start = time.perf_counter()
    try:
        yield
    finally:
        print(f"{label}: {(time.perf_counter() - start) * 1000:.1f} ms")

with timed("sleep"):
    time.sleep(0.01)
# sleep: 10.1 ms
```

| Kotlin | Python |
|---|---|
| `Closeable.use { }` | `with ... as x:` |
| `try { } finally { close() }` | same, but prefer `with` |
| `measureTimeMillis { }` | `with timed("x"):` (your own context manager) |
| `coroutineScope { }` | `async with asyncio.TaskGroup()` (tomorrow) |
| Room `@Transaction` | `async with session.begin():` (Friday) |

`pathlib.Path` replaces `java.io.File`: `Path("a") / "b.txt"` joins, `.exists()`, `.read_text()`, `.write_text()`, `.mkdir(parents=True, exist_ok=True)`.

### ✅ Check

1. In `timed`, why is the print inside `finally`?

<details><summary>Answer</summary>

So it runs even if the body of the `with` raises an exception, just as cleanup in `use` always runs.

</details>

---

<a id="m8"></a>
## M8 · Exceptions: no checked exceptions, and chaining

### 📖 Learn

Python has only unchecked exceptions. Nothing forces callers to handle them. The idiom is **EAFP**: try the thing and handle failure ("easier to ask forgiveness than permission"), instead of checking first.

```kotlin
try { parse() } catch (e: IOException) { throw ConfigError("...", e) } finally { cleanup() }
```

```python
import json
from pathlib import Path

class ConfigError(Exception):
    pass

def load_config(path: Path) -> dict:
    try:
        return json.loads(path.read_text())
    except FileNotFoundError as e:
        raise ConfigError(f"missing config: {path}") from e
    except json.JSONDecodeError as e:
        raise ConfigError(f"bad json in {path}: {e.msg}") from e
```

`raise X from e` is Kotlin's `throw X(cause = e)`: the original is kept in `X.__cause__`.

Full form, real behavior:

```python
try:
    int("x")
except ValueError as e:      # specific first
    print("ValueError", e)
else:                        # runs only if no exception (Kotlin has no equivalent)
    print("no error")
finally:                     # always
    print("finally")
# ValueError invalid literal for int() with base 10: 'x'
# finally
```

| Kotlin | Python |
|---|---|
| `catch (e: Exception)` | `except Exception as e` (avoid bare `except:`) |
| `throw IllegalArgumentException("x")` | `raise ValueError("x")` |
| `require(x > 0)` | `if x <= 0: raise ValueError(...)` |
| `Result.success/failure`, `runCatching` | usually exceptions; for expected outcomes return `T \| None`, or a small dataclass |
| sealed class for outcomes | a union of dataclasses plus `match` (M9) |
| `e.cause` | `e.__cause__` |
| `CancellationException` rethrow rule | `asyncio.CancelledError` rethrow rule (tomorrow) |

When to prefer which: use exceptions for **unexpected** failures and for I/O. Use a return value (`None`, or a result dataclass) when "not found" is a normal outcome. Never write `except Exception: pass`.

### ✅ Check

1. Why catch `FileNotFoundError` before a general `Exception`?
2. What does `from e` buy you in a stack trace?

<details><summary>Answers</summary>

1. `except` clauses are checked in order; the first match wins, so specific ones go first.
2. The trace shows both errors ("The above exception was the direct cause of…"), so the root cause is not lost.

</details>

---

<a id="m9"></a>
## M9 · `match`, `Protocol` and closures

### 📖 Learn

**`match` is `when` with pattern power.**

```python
def describe(x: object) -> str:
    match x:
        case int(n) if n < 0:
            return "negative int"
        case int():
            return "int"
        case [first, *rest]:
            return f"list starting {first!r} with {len(rest)} more"
        case {"name": str(name)}:
            return f"dict with name {name}"
        case None:
            return "nothing"
        case _:
            return "other"
```

Real outputs for `-1, 5, [1,2,3], {"name": "Z"}, None, 3.5`:

```
negative int
int
list starting 1 with 2 more
dict with name Z
nothing
other
```

`_` is `else`. `case int(n) if n < 0` is a guard, like `when { x < 0 -> }`. It destructures lists and dicts, which Kotlin `when` cannot.

**`Protocol` is a structural interface.** A Kotlin class must declare `: Greeter`. A Python class conforms if it simply has the method. This is "duck typing, checked by tools".

```python
from typing import Protocol

class Greeter(Protocol):
    def greet(self) -> str: ...

class English:                     # note: no "implements Greeter"
    def greet(self) -> str:
        return "hello"

def say(g: Greeter) -> str:
    return g.greet().upper()

print(say(English()))   # HELLO
```

| Kotlin | Python |
|---|---|
| `interface Greeter` (nominal) | `Protocol` (structural), or `abc.ABC` (nominal) |
| `sealed interface` + `when` | union type `A \| B` + `match` |
| `fun interface` / SAM lambda | `Callable[..., ...]` |

**Closures** capture variables like Kotlin lambdas, but to *reassign* a captured variable you must declare `nonlocal`:

```python
def make_counter():
    count = 0
    def inc() -> int:
        nonlocal count
        count += 1
        return count
    return inc

c = make_counter()
print(c(), c(), c())   # 1 2 3
```

(Kotlin lets you mutate a captured `var` directly.)

**`*args` / `**kwargs`:**

```python
def log(level: str, *parts: object, sep: str = " ", **fields: object) -> str:
    return f"[{level}] {sep.join(map(str, parts))} {fields}"

print(log("INFO", "a", "b", user=1))   # [INFO] a b {'user': 1}
```

You will see `**kwargs` everywhere in AI SDKs (`client.messages.create(model=..., max_tokens=...)`), so be comfortable reading it.

### ✅ Check

1. Do you need to write `: Greeter` on `English`?
2. What happens if you forget `nonlocal count` in `inc`?

<details><summary>Answers</summary>

1. No. Structural typing.
2. `count += 1` makes `count` local to `inc`, so Python raises `UnboundLocalError` when it reads it before assignment.

</details>

---

<a id="lab"></a>
## 🔧 Lab: the 10 exercises

Create `src/ai_lab/ex/__init__.py` (empty) and put your solutions in `src/ai_lab/ex/d2.py`. **Write each one yourself first**, run it, then compare with the reference below. Tests in `tests/test_d2.py` (end of this section) check your behavior; they call the functions by the exact names listed.

| # | Name | What to build | Kotlin you are mapping |
|---|---|---|---|
| 1 | `first_or_none[T](items: list[T]) -> T \| None` | first element or `None` | `firstOrNull()` |
| 2 | `User` frozen dataclass | `id`, `name`, optional `email`, `tags` list defaulting to empty | `data class` |
| 3 | `squares_of_evens(nums)` and `index_by_id(users)` | comprehensions | `filter/map`, `associateBy` |
| 4 | `countdown(n)` generator | yields `n` down to 1 | `sequence {}` |
| 5 | `timed(label)` context manager | prints elapsed ms in `finally` | `use {}` / `measureTimeMillis` |
| 6 | `load_config(path) -> dict` + `ConfigError` | wraps `FileNotFoundError` and `JSONDecodeError`, chaining the cause | `try/catch`, `cause` |
| 7 | `describe(x)` with `match` | the six cases shown in M9 | `when` |
| 8 | `log(level, *parts, sep=" ", **fields)` | formatted string | `vararg` + named args |
| 9 | `Greeter` Protocol, `English`, `say(g)` | structural interface | `interface` |
| 10 | `make_counter()` | closure with `nonlocal` | captured `var` |

<details><summary>Reference solutions (open only after your attempt). This is the exact file that was run.</summary>

```python
import json
import time
from collections.abc import Iterator
from contextlib import contextmanager
from dataclasses import dataclass, field
from pathlib import Path
from typing import Protocol


# 1. Types: nullable + generics
def first_or_none[T](items: list[T]) -> T | None:
    return items[0] if items else None


# 2. dataclass vs Kotlin data class
@dataclass(frozen=True)
class User:
    id: int
    name: str
    email: str | None = None
    tags: list[str] = field(default_factory=list)


# 3. comprehensions vs map/filter
def squares_of_evens(nums: list[int]) -> list[int]:
    return [n * n for n in nums if n % 2 == 0]


def index_by_id(users: list[User]) -> dict[int, User]:
    return {u.id: u for u in users}


# 4. generators vs Sequence / Flow
def countdown(n: int) -> Iterator[int]:
    while n > 0:
        yield n
        n -= 1


# 5. context manager vs use {} / try-finally
@contextmanager
def timed(label: str):
    start = time.perf_counter()
    try:
        yield
    finally:
        print(f"{label}: {(time.perf_counter() - start) * 1000:.1f} ms")


# 6. exceptions vs sealed Result
class ConfigError(Exception):
    pass


def load_config(path: Path) -> dict:
    try:
        return json.loads(path.read_text())
    except FileNotFoundError as e:
        raise ConfigError(f"missing config: {path}") from e
    except json.JSONDecodeError as e:
        raise ConfigError(f"bad json in {path}: {e.msg}") from e


# 7. match vs when
def describe(x: object) -> str:
    match x:
        case int(n) if n < 0:
            return "negative int"
        case int():
            return "int"
        case [first, *rest]:
            return f"list starting {first!r} with {len(rest)} more"
        case {"name": str(name)}:
            return f"dict with name {name}"
        case None:
            return "nothing"
        case _:
            return "other"


# 8. *args / **kwargs vs vararg / named args
def log(level: str, *parts: object, sep: str = " ", **fields: object) -> str:
    return f"[{level}] {sep.join(map(str, parts))} {fields}"


# 9. Protocol vs interface (structural)
class Greeter(Protocol):
    def greet(self) -> str: ...


class English:
    def greet(self) -> str:
        return "hello"


def say(g: Greeter) -> str:
    return g.greet().upper()


# 10. higher-order + closures
def make_counter():
    count = 0

    def inc() -> int:
        nonlocal count
        count += 1
        return count

    return inc
```

</details>

Now create `tests/test_d2.py`. This is the exact file that passed:

```python
import dataclasses
from pathlib import Path

import pytest

from ai_lab.ex.d2 import (
    ConfigError,
    English,
    User,
    countdown,
    describe,
    first_or_none,
    index_by_id,
    load_config,
    log,
    make_counter,
    say,
    squares_of_evens,
)


def test_first_or_none():
    assert first_or_none([]) is None
    assert first_or_none([3, 4]) == 3


def test_user_is_frozen_and_equal_by_value():
    u = User(1, "Ada")
    assert u == User(1, "Ada")
    with pytest.raises(dataclasses.FrozenInstanceError):
        u.name = "x"  # type: ignore[misc]
    assert dataclasses.replace(u, name="Bo").name == "Bo"


def test_comprehensions():
    assert squares_of_evens([1, 2, 3, 4]) == [4, 16]
    u = User(1, "Ada")
    assert index_by_id([u]) == {1: u}


def test_generator():
    assert list(countdown(3)) == [3, 2, 1]


def test_exceptions(tmp_path: Path):
    with pytest.raises(ConfigError) as ei:
        load_config(tmp_path / "nope.json")
    assert isinstance(ei.value.__cause__, FileNotFoundError)
    bad = tmp_path / "bad.json"
    bad.write_text("{oops")
    with pytest.raises(ConfigError):
        load_config(bad)
    ok = tmp_path / "ok.json"
    ok.write_text('{"a": 1}')
    assert load_config(ok) == {"a": 1}


@pytest.mark.parametrize(
    ("value", "expected"),
    [
        (-1, "negative int"),
        (5, "int"),
        ([1, 2, 3], "list starting 1 with 2 more"),
        ({"name": "Z"}, "dict with name Z"),
        (None, "nothing"),
        (3.5, "other"),
    ],
)
def test_describe(value, expected):
    assert describe(value) == expected


def test_log_say_counter():
    assert log("INFO", "a", "b", user=1) == "[INFO] a b {'user': 1}"
    assert say(English()) == "HELLO"
    c = make_counter()
    assert (c(), c(), c()) == (1, 2, 3)
```

Run: `uv run pytest -q tests/test_d2.py`. Expect `12 passed` here (7 test functions, 6 of the parametrized `describe` cases counted individually). If a test fails, read the failure line: pytest shows the expected and actual values.

Then: `uv run ruff check --fix && uv run ruff format`, `git add -A`, `git commit -m "Day 2: ten Python exercises"`.

(`@pytest.mark.parametrize` is Python's `@ParameterizedTest`. Tests are covered properly on Friday; today they are just your self-check.)

---

## Cheat sheet

```text
T?              -> T | None          List<T> -> list[T]       Unit -> None
data class      -> @dataclass(frozen=True)    copy() -> dataclasses.replace
map/filter      -> [expr for x in xs if cond]
associateBy     -> {k(x): x for x in xs}
sequence{}      -> generator with yield     use{} -> with
when            -> match/case               interface -> Protocol
vararg / named  -> *args / **kwargs         "$x" -> f"{x}"
Traps: truthiness, mutable defaults, == vs is, hints not enforced, indentation
```

## 🎤 Interview drill (60 seconds each, aloud)

1. **Python's version of a Kotlin `data class`?** *Model answer:* `@dataclass`. It generates `__init__`, `__eq__` and `__repr__`; `frozen=True` gives immutability, `replace()` gives `copy()`. It does not validate types at runtime; for that I use Pydantic.
2. **What is the mutable default argument bug?** *Model answer:* Default values are evaluated once when the function is defined, so a list or dict default is shared by every call. Use `None` and create inside, or `default_factory` in a dataclass.
3. **How do generators differ from lists?** *Model answer:* Lazy and single-pass. They compute one item at a time, use constant memory, and can be consumed once. Useful for streaming, such as LLM tokens.
4. **How does `with` relate to Kotlin's `use`?** *Model answer:* Both guarantee cleanup on exit even if an exception is thrown. In Python I can write my own with `@contextmanager`, and the same pattern covers locks, timers, transactions and task groups.
5. **Python has no checked exceptions and no compile-time types. How do you stay safe?** *Model answer:* Narrow `except` clauses, chained custom exceptions, type hints checked by tools, and tests in CI. The safety moves from the compiler to the pipeline.

## Exit gate

- ☐ All 10 exercises written by you first, then compared with the reference
- ☐ `uv run pytest -q` passes
- ☐ `uv run pre-commit run --all-files` passes
- ☐ Committed and pushed
- ☐ You can say the 8 traps from memory
- ☐ New surprises logged in `ERROR_LOG.md`

## Tomorrow at a glance (Wed)

Async Python: `asyncio`, `httpx`, `gather`, `TaskGroup`, timeouts, cancellation, compared one-to-one with Kotlin coroutines. Output: a script that calls 3 public APIs concurrently with timeouts. Today's generator and context-manager material is the prerequisite.

## Optional reading (after the exit gate)

- Python tutorial: https://docs.python.org/3/tutorial/
- `dataclasses`: https://docs.python.org/3/library/dataclasses.html
- Structural pattern matching: https://docs.python.org/3/reference/compound_stmts.html#match
