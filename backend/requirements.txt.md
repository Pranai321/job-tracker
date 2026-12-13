# `requirements.txt` explained

**What this file is for:** it lists the packages needed to **run** the backend, one per line, each with an exact version.

**Line 1**
```text
fastapi==0.168.0
```
- **What it does:** asks for FastAPI, the web framework. It decides which of our functions answers each request.
- **How it works:** `==` means "exactly this version", so `pip` (Python's package installer) installs 0.168.0 even if a newer one exists. This is called pinning.
- **Why:** every computer gets the same version, so a new release can't change how the app behaves without you choosing it. To upgrade, change the number and install again.
- **Used by:** `app/main.py`, which imports it.

**Line 2**
```text
uvicorn[standard]==0.56.0
```
- **What it does:** asks for Uvicorn, the server. It listens for requests and passes them to our app.
- **How it works:** square brackets ask for a package's optional extras. The set named `standard` adds faster networking and better file watching for `--reload`. The `==0.56.0` comes after the brackets and pins Uvicorn itself, not the extras.
- **Used by:** you, when you run `uvicorn app.main:app`. Our code never imports it.

## Order of events

1. `pip install -r requirements.txt` opens this file. `-r` means "read package names from a file".
2. `pip` finds the exact version of both packages, plus the packages they need. Those extra packages are not pinned here, so their versions can still change.
3. It installs them all into the active virtual environment, `.venv`.
