# Project Instructions

- This is a Python calculator library. Package source is in `src/calculator_lib/`; tests are in `tests/`.
- Support Python 3.14 and later, below Python 4 (`requires-python = ">=3.14,<4.0.0"`).
- Keep changes focused and consistent with existing APIs and style.
- Format with Black and isort, using the project's 80-character line length and Black-compatible isort profile.
- Add or update focused pytest coverage for behavior changes. The configured coverage minimum is 90%.
- Run relevant checks before finishing. Tests can be run with `poetry run pytest`; project tooling includes mypy, flake8, pylint, and pip-audit.
- Update directly related documentation when behavior or public APIs change.
- Don't modify dependency manifests or lockfiles unless dependencies need to change.
