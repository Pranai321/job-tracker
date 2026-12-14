# `pyproject.toml` explained

**What this file is for:** it holds the settings for Ruff and pytest. The format is TOML: `[section]` headings with `name = value` lines below them.

**Line 1**
```toml
[tool.ruff]
```
- **What it does:** starts the section of settings for Ruff.
- **How it works:** every setting below belongs to this section until the next heading.

**Line 2**
```toml
line-length = 100
```
- **What it does:** sets the longest line Ruff's formatter aims for, in characters.
- **How it works:** `ruff format .` wraps longer code where it can.

**Line 3**
```toml
target-version = "py312"
```
- **What it does:** tells Ruff that our code is for Python 3.12.
- **How it works:** Ruff then only suggests code that works in that version. The quotes make it text.

**Line 4** is blank. It separates the two sections.

**Line 5**
```toml
[tool.pytest.ini_options]
```
- **What it does:** starts the section of settings for pytest.
- **How it works:** pytest looks for exactly this name.

**Line 6**
```toml
testpaths = ["tests"]
```
- **What it does:** tells pytest to look for tests in the `tests` folder.
- **How it works:** square brackets make a list. This one has a single item.
- **When it matters:** when you run `pytest` from `backend/` without naming a file or folder.

**Line 7**
```toml
pythonpath = ["."]
```
- **What it does:** lets tests import our code from `backend/`.
- **How it works:** `.` means "the folder this file is in". Pytest adds it to the places Python searches when it runs an `import`.
- **Without it:** `pytest` stops with `ModuleNotFoundError: No module named 'app'`.
- **Used by:** line 3 of `tests/test_health.py`.

## Order of events

- **When you run Ruff:** it finds this file, reads lines 1 to 3, then checks the code.
- **When you run pytest:** it finds this file, reads lines 5 to 7, makes `backend/` importable, then looks for tests in `tests/`.
