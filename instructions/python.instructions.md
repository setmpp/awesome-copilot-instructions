---
description: "Use when: editing Python files. Modern Python 3.12+ conventions."
applyTo: "**/*.py"
---

# Python Conventions

## Types
- Type hints на всех публичных функциях.
- `X | None`, не `Optional[X]`.
- `list[X]`, не `List[X]` (нативные дженерики).
- `dict[str, Any]` только если действительно `Any`.
- Use `TypedDict` или Pydantic для структурированных dict.

## Style
- f-strings, никаких `.format()` или `%`.
- Pathlib (`Path`), не `os.path`.
- `match/case` для discriminated unions.
- Walrus `:=` в comprehensions ок.
- Однострочные импорты лучше многострочных.

## Async
- `async def` для всего I/O.
- `httpx.AsyncClient`, не `requests`.
- `asyncio.gather` для параллельных вызовов.
- Никогда `time.sleep` в async — `await asyncio.sleep`.

## Errors
- Конкретные исключения, не `except Exception`.
- Не глотать ошибки. Логировать и пробрасывать.
- `raise X from e` для wrapping.

## Tests
- pytest, fixtures, не unittest.
- Имена: `test_<unit>_<scenario>_<expectation>`.
- AAA: Arrange, Act, Assert — пустые строки между секциями.
- Никаких `print` в тестах.

## Avoid
- `from x import *`.
- Mutable defaults: `def f(x=[])`.
- Magic numbers — выносить в константы.
- Длинные функции (>50 строк) — разбивать.
- Comments объясняющие что код делает — переписать код.
