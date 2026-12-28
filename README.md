# prj1

A small Python project. It prints a greeting.

## Requirements

- Python 3.14 or later
- [uv](https://docs.astral.sh/uv/) (recommended)

## Run

```bash
uv run main.py
```

Or with Python directly:

```bash
python main.py
```

Output:

```text
Hello from prj1!
```

## Project files

- `main.py` — entry point. Defines `main()` and starts it.
- `pyproject.toml` — project metadata. No external dependencies.
- `uv.lock` — locked dependency versions for `uv`.
