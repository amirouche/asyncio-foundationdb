# Hacking on asyncio-foundationdb

## Prerequisites

- Python 3.9+ and a C compiler.
- FoundationDB 7.3.69, installed with one of:

  ```
  sudo make debian   # Linux, x86_64 or aarch64
  sudo make macos    # macOS, x86_64 or arm64
  ```

  Install it before `make init`: the CFFI build links against `libfdb_c`.
- A running FoundationDB server, for the tests.

## Setup

```
make init
```

This installs `uv`, syncs all dependencies, and installs git hooks.

**Warning:** it overwrites `.git/hooks/pre-commit` (runs `make check`) and
`.git/hooks/pre-push` (runs `make lint`). Committing therefore needs a running
FoundationDB server. Run `make hooks` to reinstall only the hooks.

## Daily commands

| Command | Description |
|---------|-------------|
| `make check` | Run `found/tests.py`, stop on first failure, then `ruff check` |
| `make check-fast` | Run pytest on `found/`, stop on first failure, no lint |
| `make check-coverage` | Coverage report, in the terminal and as HTML |
| `make lint` | `ruff check` |
| `make lock` | Update `uv.lock`, `requirements.txt` and `requirements.dev.txt` |

Run `make help` to list the documented targets.

## Binding tester

```
make check-correctness ITERATIONS=1
```

Runs the FoundationDB binding tester against both `found` testers (POSIX
threads and asyncio). It needs a running server. The first run clones the
FoundationDB sources into `fdb-source/`.

## Continuous integration

Every push runs `readme.py` and then `make check` on CPython 3.9 to 3.15,
free-threaded 3.14t and 3.15t, and PyPy 3.9 to 3.11.

**Warning:** run `readme.py` only against a throwaway database. It expects an
empty one and leaves keys behind.

## Releasing

1. Set `version` in `pyproject.toml`, run `make lock`, and add the changelog
   entry in `README.md`.
2. Merge the change into `main` through a pull request; direct pushes are
   rejected.
3. Tag the merged commit on `main` as `v<version>`, matching `pyproject.toml`
   exactly, and push the tag.

The `Release` workflow checks that the tag is on `main`, builds the sdist and
wheels, and publishes to PyPI. The package version comes from `pyproject.toml`,
not from the tag.
