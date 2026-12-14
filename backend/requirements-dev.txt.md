# `requirements-dev.txt` explained

**What this file is for:** it lists the packages needed to **develop** the backend: everything that runs it, plus testing and checking tools, each with an exact version.

**Line 1**
```text
-r requirements.txt
```
- **What it does:** includes every package from `requirements.txt`.
- **How it works:** `-r` means "also read this file". The versions pinned there apply here too.
- **Why:** the list of main packages lives in one place, so the two files can't disagree.

**Line 2**
```text
pytest==9.2.0
```
- **What it does:** asks for pytest, the tool that finds and runs tests.
- **How it works:** `==9.2.0` pins the exact version, as in `requirements.txt`.
- **Used by:** you, when you run `pytest`. Its settings are in `pyproject.toml`.

**Line 3**
```text
httpx2==2.18.1
```
- **What it does:** asks for HTTPX2, a library that sends HTTP requests.
- **How it works:** the `2` in `httpx2` is part of the package's name. The version is the part after `==`, 2.18.1.
- **Used by:** FastAPI's `TestClient`, behind the scenes. Our code never imports it.

**Line 4**
```text
ruff==0.17.7
```
- **What it does:** asks for Ruff, which checks code for mistakes (linting) and for consistent layout (formatting).
- **Why pin it:** a new Ruff version can add or change rules, so the same code could pass on one computer and fail on another.
- **Used by:** you, when you run `ruff check .` and `ruff format .`. Its settings are in `pyproject.toml`.

## Order of events

1. `pip install -r requirements-dev.txt` opens this file.
2. Line 1 sends `pip` to `requirements.txt` for FastAPI and Uvicorn.
3. Lines 2 to 4 add the development tools, at the exact versions listed.
4. `pip` installs everything into the active virtual environment, `.venv`.
