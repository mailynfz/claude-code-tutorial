# .claude/rules/python.md
#
# These rules are loaded automatically when Claude reads any .py file.
# Place this file at: .claude/rules/python.md
#
# Path-scoped rules let you keep your root CLAUDE.md short while still
# giving Claude file-type-specific guidance.

## Python Conventions for This Project

### Package Management
- Use `uv` for all package operations (not pip, not poetry)
- Add new dependencies: `uv add <package>`
- Add dev dependencies: `uv add --dev <package>`
- Never edit `pyproject.toml` by hand for dependency changes

### Type Hints
- All functions must have complete type hints (parameters + return type)
- Use `from __future__ import annotations` at the top of every new file
- Prefer `list[str]` over `List[str]` (Python 3.10+ syntax)
- Use `X | None` over `Optional[X]`

### Error Handling
- Never use bare `except:` — always catch specific exceptions
- Log exceptions with `logger.exception(...)` (includes traceback)
- Custom exceptions live in `src/exceptions.py`

### Testing
- All test functions must be prefixed with `test_`
- Use `pytest` fixtures (not `unittest.TestCase`)
- Use `pytest-anyio` for async tests (not `asyncio.run`)
- Mock external services at the boundary (HTTP calls, DB) using `respx` and `pytest-mock`
- Test files mirror source structure: `src/services/user.py` → `tests/unit/services/test_user.py`

### Async
- All DB operations must be async (use `AsyncSession`)
- All I/O must be async
- Never use `time.sleep()` — use `await asyncio.sleep()`

### Formatting
- Line length: 100 characters
- Formatter: `ruff format` (not black)
- Linter: `ruff check` (not flake8, not pylint)
- Run before committing: `ruff check --fix src/ && ruff format src/`
