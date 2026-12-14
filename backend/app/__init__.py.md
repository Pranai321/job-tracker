# `__init__.py` explained

**What this file is for:** it marks the `app` folder as a Python **package**, which is a folder of code that can be imported.

The file is empty on purpose, so there are no lines to explain. Its name does the work: Python looks for a file called exactly `__init__.py`.

- **Module:** one Python file, such as `main.py`.
- **Package:** a folder of modules, such as `app`.
- **`app.main`:** the module `main` inside the package `app`.

## Order of events

1. Something imports from the package, such as `from app.main import app`.
2. Python finds the `app` folder and runs `__init__.py` first. It is empty, so nothing happens.
3. Python then runs `main.py`.
