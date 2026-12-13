# `main.py` explained

**What this file is for:** it creates the web application and defines its first URL, `/api/health`, which answers "is the server running?".

**Line 1**
```python
from fastapi import FastAPI
```
- **What it does:** makes `FastAPI` available in this file.
- **How it works:** `from fastapi` names the installed package. `import FastAPI` picks one thing from it: a **class**, which is a blueprint for creating objects. Capital letters matter, so `fastapi` and `FastAPI` are different names.
- **When it runs:** once, when this file is loaded.
- **Used by:** line 3.

**Line 2** is blank. It separates the imports from the rest.

**Line 3**
```python
app = FastAPI(title="Job Tracker API")
```
- **What it does:** creates the web application and stores it in a variable named `app`.
- **How it works:** `FastAPI(...)` creates an object from the class imported on line 1. `title=` passes the API's name to it, which appears on the `/docs` page. `=` stores the result in `app`.
- **When it runs:** once, when this file is loaded.
- **Used by:** line 6, Uvicorn, and `tests/test_health.py`.

**Lines 4 and 5** are blank. Python style puts two blank lines before a function.

**Line 6**
```python
@app.get("/api/health")
```
- **What it does:** connects the URL `/api/health` to the function below it.
- **How it works:** `@` marks a **decorator**, which does something with the function that follows. `app.get` means "for GET requests", the kind used to read data. The text in quotes is the path.
- **When it runs:** once, when this file is loaded. It only registers the function; it does not call it.
- **Without it:** a request to `/api/health` would get a 404 (Not Found) response.

**Line 7**
```python
def health() -> dict[str, str]:
```
- **What it does:** defines a function named `health`.
- **How it works:**
  - `def` starts a function definition.
  - `()` is empty because the function takes no inputs.
  - `->` introduces the type of the return value.
  - `dict[str, str]` means a dictionary (key-value pairs) whose keys and values are both text.
  - `:` says the function's body comes next.
- **When it runs:** the definition is read once, when this file is loaded. The body runs for each request.

**Line 8**
```python
    return {"status": "ok"}
```
- **What it does:** sends back the answer.
- **How it works:** `return` ends the function and hands back a value. `{"status": "ok"}` is a dictionary with one key, `"status"`, and one value, `"ok"`. The four spaces at the start tell Python this line is inside the function.
- **When it runs:** every time someone requests `GET /api/health`.
- **Afterwards:** FastAPI turns the dictionary into JSON text and sends it with status code 200 (OK).

## Order of events

**When you start the server** with `uvicorn app.main:app --reload --port 8000`:

1. `app.main:app` tells Uvicorn to load the file `app/main.py` and use the variable `app` inside it.
2. Line 1 imports `FastAPI`.
3. Line 3 creates the application.
4. Lines 6 and 7 define `health` and register it. Line 8 does not run yet.
5. Uvicorn waits for requests.

**When a request arrives** for `GET /api/health`:

1. Uvicorn passes the request to `app`.
2. FastAPI finds the function registered on line 6 and calls it.
3. Line 8 returns the dictionary.
4. The browser receives `{"status":"ok"}`.
