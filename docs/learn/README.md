# Reading guide

Read the files in this order. Each one only uses ideas from the files above it.

Every code file has an explanation right next to it, with the same name plus `.md`. For example, `main.py.md` explains each line of `main.py`. Open the two side by side.

| # | Code file | Explanation | What it does | What to understand | Read first | Added in |
|---|---|---|---|---|---|---|
| 1 | [.gitignore](../../.gitignore) | [.gitignore.md](../../.gitignore.md) | Lists what Git should not save | Generated files, secrets and macOS files stay out of Git | – | Step 06 (new) |
| 2 | [requirements.txt](../../backend/requirements.txt) | [requirements.txt.md](../../backend/requirements.txt.md) | Lists the packages that run the backend, with exact versions | FastAPI is the framework; Uvicorn is the server; `==` pins a version | – | Step 06 (new) |
| 3 | [requirements-dev.txt](../../backend/requirements-dev.txt) | [requirements-dev.txt.md](../../backend/requirements-dev.txt.md) | Adds testing and checking tools, with exact versions | `-r` includes another file | 2 | Step 06 (new) |
| 4 | [pyproject.toml](../../backend/pyproject.toml) | [pyproject.toml.md](../../backend/pyproject.toml.md) | Holds the Ruff and pytest settings | `pythonpath` lets tests import `app` | 3 | Step 06 (new) |
| 5 | [app/\_\_init\_\_.py](../../backend/app/__init__.py) | [\_\_init\_\_.py.md](../../backend/app/__init__.py.md) | Marks `app` as a package | A package is a folder; a module is a file | – | Step 06 (new) |
| 6 | [app/main.py](../../backend/app/main.py) | [main.py.md](../../backend/app/main.py.md) | Creates the app and `GET /api/health` | How a URL is connected to a function | 2, 5 | Step 06 (new) |
| 7 | [tests/test_health.py](../../backend/tests/test_health.py) | [test_health.py.md](../../backend/tests/test_health.py.md) | Tests the health endpoint | How pytest finds tests and what `assert` does | 3, 4, 6 | Step 06 (new) |
