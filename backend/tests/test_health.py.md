# `test_health.py` explained

**What this file is for:** it checks that `GET /api/health` returns the right status code and the right content.

**Line 1**
```python
from fastapi.testclient import TestClient
```
- **What it does:** makes `TestClient` available in this file.
- **How it works:** `fastapi.testclient` is the module `testclient` inside the package `fastapi`. `TestClient` is a class in it.
- **Used by:** line 5.

**Line 2** is blank. It separates installed packages from our own code.

**Line 3**
```python
from app.main import app
```
- **What it does:** imports our application, so the test can send requests to it.
- **How it works:** `app.main` is the file `app/main.py`. The last `app` is the variable created on line 3 of that file.
- **Depends on:** the `pythonpath` setting in `pyproject.toml`, which lets Python find the `app` folder.
- **Used by:** line 5.

**Line 4** is blank.

**Line 5**
```python
client = TestClient(app)
```
- **What it does:** creates a pretend browser connected to our application.
- **How it works:** it passes requests directly to `app` inside the same program, so you don't need to start Uvicorn.
- **When it runs:** once, when pytest loads this file.
- **Used by:** line 9.

**Lines 6 and 7** are blank. Python style puts two blank lines before a function.

**Line 8**
```python
def test_health_returns_ok() -> None:
```
- **What it does:** defines the test.
- **How it works:** pytest treats functions whose names start with `test` as tests. `-> None` means the function returns nothing.
- **When it runs:** pytest calls it for you. No code in this file calls it.

**Line 9**
```python
    response = client.get("/api/health")
```
- **What it does:** sends a GET request to `/api/health` and stores the reply in `response`.
- **How it works:** this makes FastAPI call `health()` in `main.py`.
- **Used by:** lines 11 and 12.

**Line 10** is blank. It separates doing the action from checking the result.

**Line 11**
```python
    assert response.status_code == 200
```
- **What it does:** checks that the request succeeded.
- **How it works:** `assert` means "this must be true, or the test fails". `==` compares two values, while a single `=` stores a value. 200 is the HTTP code for "OK".
- **If it fails:** the test stops here, and line 12 does not run.

**Line 12**
```python
    assert response.json() == {"status": "ok"}
```
- **What it does:** checks that the content is exactly what we expect.
- **How it works:** `response.json()` turns the JSON text of the reply into a Python dictionary. `==` compares it with the expected one.
- **Why check this too:** a reply can have status 200 and still have the wrong content.

## Order of events

When you run `pytest` from `backend/`:

1. Pytest reads its settings from `pyproject.toml` and finds this file in `tests/`.
2. Lines 1 and 3 run the imports. Line 3 also loads `main.py`, which creates the application.
3. Line 5 creates the client.
4. Line 8 defines the test, and pytest then calls it.
5. Line 9 sends the request, and lines 11 and 12 check the reply.
6. If both checks are true, the test passes.
