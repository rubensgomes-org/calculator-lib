# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## How this file is used

`.github/workflows/release.yml` extracts the section matching the version
being released and uses it verbatim as the GitHub Release notes. An empty or
missing section fails the run, so the section must exist before the release
is cut.

The order is:

1. Write what changed under `[Unreleased]`, commit, and push to `main`.
2. Run the `Release to PyPI` workflow.

It renames `[Unreleased]` to the version being released, adds a fresh empty
`[Unreleased]` above it, and pushes that change to `main` itself. It rejects
an `[Unreleased]` section that still holds only the empty `### Added` /
`### Changed` / `### Fixed` skeleton, since there is nothing to rename.

## [Unreleased]

### Added

### Changed

### Fixed

## [1.0.3] - 2026-12-14

### Added

- Added GitHub Copilot project instructions in
  `.github/copilot-instructions.md`.

### Changed

### Fixed

## [1.0.2] - 2026-12-13

### Added

### Changed

### Fixed

- Corrected the workflow input description syntax in
  `.github/workflows/build-verify.yml`.

## [1.0.1] - 2026-12-11

### Added

- Added `uv.lock` to record resolved dependency versions.
- Expanded calculator tests for signed-zero errors, negative divisors, root and
  power boundaries, rounding behavior, and exponential underflow.

### Changed

- Clarified validation ordering for nth-root and modulo calculations.
- Updated SonarCloud build verification to run on pushes and manual dispatch
  and wait for the quality gate result.

### Fixed

- Added missing class docstrings to `TestPower` and `TestRoundNumber` to satisfy
  Pylint.

## [1.0.0] - 2026-12-11

### Added

### Changed

- Set the next release version to `1.0.0`.
- Marked the project as `Development Status :: 5 - Production/Stable`.
- Updated the GitHub Actions badge link to the repository's Actions page.
- Standardized Markdown table separator formatting in `README.md`.
- Standardized author metadata formatting in `pyproject.toml`.

### Fixed

- Limited SonarCloud analysis to the `main` branch.
- Disabled quality-gate status polling in `sonar-project.properties` and
  `pyproject.toml` to avoid the organization's access restriction while
  preserving analysis uploads.
- Updated workflow input descriptions and development documentation to clarify
  that SonarCloud scans do not wait for or enforce the quality gate.
- Added missing class docstrings to `TestFloor` and `TestCeil` to satisfy pylint.
- Corrected “Therefor” to “Therefore” in `pyproject.toml`.
- Capitalized “Python” in the project description.
- Rejected non-integer degrees and non-finite radicands in `nth_root`.
- Returned `ValueError` for negative roots of zero.
- Returned `ValueError` for non-finite inputs to `exp`, `floor`, and `ceil`.
- Converted exponential overflow to `ValueError`.

## [0.2.5] - 2026-10-02

### Added

### Changed

- `README.md` "Documentation" section is now "Links", with a GitHub
  Project link.

### Fixed

- Grammar in `AI_DISCLAIMER.md`.

## [0.2.4] - 2026-10-02

### Added

- README "Uninstall" section

### Changed

- README badges restyled
- README installation steps reduced to a single `pip install`

### Fixed

- README "Error Handling" example is now self-contained

## [0.2.3] - 2026-10-02

### Added

### Changed

- `build-verify` runs Sonar only when dispatched with `run-sonar` checked;
  it no longer runs on push or by default
- `build-verify` job name marks the SonarCloud scan as optional

### Fixed

## [0.2.2] - 2026-10-01

### Added

### Changed

- `release.yml` builds and publishes to PyPI through the shared
  `poetry-publish-pypi.yml` reusable workflow

### Fixed

## [0.2.1] - 2026-10-01

### Added

- GitHub Actions workflows: `build-verify.yml` (type checks, linting, tests,
  SonarCloud quality gate) and `release.yml` (publishes to PyPI and creates
  the GitHub Release)
- Dependabot daily updates for Poetry dependencies and GitHub Actions
- `scripts/initvars.sh` to provision the `PYPI_API_TOKEN` and `SONAR_TOKEN`
  Actions secrets
- `docs/RELEASE.md`, `docs/DEVELOPMENT_SETUP.md`, and `docs/PYCHARM.md`
- `AI_DISCLAIMER.md`, `.flake8`, and `sonar-project.properties`
- `flake8`, `pip-audit`, `poethepoet`, and `pysonar` dev dependencies, and a
  `test` dependency group

### Changed

- Moved the AI notice from `LICENSE` to `AI_DISCLAIMER.md`; `LICENSE` is now
  the standard MIT License
- Restructured `README.md` with badges, features, installation, and
  documentation links
- `pytest` now writes `coverage.xml` for SonarCloud
- Updated build requirement to `poetry-core>=2.5`
- Updated dev dependency minimums (`isort>=9.0.1`, `pylint>=4.0.8`,
  `coverage>=7.16.0`) and regenerated `poetry.lock`
- `.gitignore` now excludes IDE, secrets, Sonar, and `coverage.xml` files
- `.pylintrc` now accepts `__main__` as a module name
- `[project.urls]` now point to `github.com/rubensgomes-org/calculator-lib`
- Updated classifiers to `Development Status :: 4 - Beta` and
  `Programming Language :: Python :: 3.14`
- `release.yml` now builds and publishes via the reusable
  `poetry-publish-pypi.yml` workflow from `azure-workflows`

### Removed

- Claude-driven release plans (`RELEASE.md`, `docs/release-plan-v*.md`,
  `.claude/commands/release-plan.md`), replaced by `release.yml`
- `CLAUDE.md`, `SETUP.md` (replaced by `docs/DEVELOPMENT_SETUP.md`),
  `llms.txt`, and `scripts/test_github.sh`
- Unused `httpx`, `pytest-asyncio`, and `types-pyyaml` dev dependencies

## [0.2.0] - 2026-08-19

### Changed

- Updated `requires-python` from `>=3.12.0,<4.0.0` to `>=3.14.0,<4.0.0`
- Updated build requirement from `poetry-core>=2.0.0` to `poetry-core>=2.4.1`
- Updated dev dependency minimum versions in `pyproject.toml` (`black`, `coverage`,
  `httpx`, `mypy`, `pylint`, `pytest`, `pytest-asyncio`)
- Relaxed `types-pyyaml` constraint from `>=6.0.12.20250915` to `>=6.0.12`
- Updated `poetry.lock` with latest dependency versions
- Updated `SETUP.md` to run `black` with an explicit `--target-version py314`
  and to list `httpx` among the dev dependencies
- Updated `RELEASE.md` with the `claude` CLI invocation used to start a release
  and corrected the `release-plan.md` link text
- Updated `README.md` Python badge and requirements to 3.14+
- Updated `llms.txt` build system reference to `poetry-core >= 2.4.1`
- Updated `CLAUDE.md` to reflect Python >= 3.14 and `poetry-core >= 2.4.1`, plus
  common commands, project structure, and tooling notes
- Added `target-version = ["py314"]` to `[tool.black]` in `pyproject.toml` so
  `black` no longer warns about an inferred Python 3.15 target

### Removed

- Removed the deprecated `License :: OSI Approved :: MIT License` classifier from
  `pyproject.toml` (superseded by the PEP 639 `license = "MIT"` expression)

## [0.1.6] - 2026-04-05

### Changed

- Updated `requires-python` from `>=3.10.0` to `>=3.12.0,<4.0.0`
- Added `[tool.black]`, `[tool.isort]`, `[tool.mypy]`, `[tool.pytest.ini_options]` configurations to `pyproject.toml`
- Added `[tool.poe.tasks]` clean tasks to `pyproject.toml`
- Updated dev dependency versions (`black`, `coverage`, `pytest-cov`) and added `pytest-asyncio`
- Sorted dev dependencies alphabetically in `pyproject.toml`
- Updated `CLAUDE.md` to reflect Python >= 3.12, Black line-length 80, and consolidated docs listing
- Updated `README.md` badges and requirements to Python 3.12+
- Updated `.claude/commands/release-plan.md` to include documentation update step

## [0.1.5] - 2026-02-26

### Changed

- Adopted the Google Python Style Guide as the project coding standard
- Converted all docstrings from RST markup to Google-style plain text
- Added missing module and class docstrings for full pylint compliance
- Updated `.pylintrc` to disable `redefined-outer-name` (standard pytest fixture pattern)
- Updated `CLAUDE.md` to document the Google Python Style Guide convention

## [0.1.4] - 2026-02-23

### Changed

- Lowered minimum Python version requirement from `>=3.14` to `>=3.10.0` for broader compatibility
- Updated `poetry.lock` with latest dependency versions

## [0.1.3] - 2026-02-20

### Changed

- Expanded `.gitignore` with comprehensive ignore rules (Claude Code, Jupyter, AI/ML artifacts, secrets, OS files)
- Fixed minor typos in `LICENSE` (missing period, capitalized "Limitation of Liability")
- Simplified and updated `RELEASE.md` (removed outdated steps, corrected script references)
- Updated `poetry.lock` with latest dependency versions
- Cleaned up `pyproject.toml`

### Added

- New `SETUP.md` documentation file with project setup instructions

## [0.1.2] - 2026-02-18

### Changed

- Improved `README.md` with PyPI/license badges, API reference tables, categorized usage examples, and error handling section
- Updated `CLAUDE.md` to include v0.1.1 release plan in project structure
- Updated `.claude/commands/release-plan.md` to create NEW release plans per release
- Updated `llms.txt` with minor formatting fixes

## [0.1.1] - 2026-02-18

### Changed

- Renamed distribution from `calculator-lib` to `calculator-lib-rubens` for PyPI uniqueness
- Updated `pyproject.toml` with keywords, MIT license classifier, and bumped uvicorn dependency
- Updated `README.md` with correct distribution name, fixed license reference, and improved commands section
- Updated `CLAUDE.md` with distribution name, repository link, expanded project structure, and release process section
- Updated `llms.txt` with correct distribution name, installation instructions, categorized API sections, and error handling examples
- Updated `poetry.lock` with latest dependency versions

## [0.1.0] - 2026-02-16

### Added

- Core `Calculator` class with 16 stateless mathematical operations:
  - Arithmetic: `add`, `subtract`, `multiply`, `divide`
  - Power & roots: `power`, `sqrt`, `nth_root`
  - Modulo & integer math: `modulo`, `floor_divide`
  - Absolute & rounding: `absolute`, `round_number`, `floor`, `ceil`
  - Logarithmic & exponential: `log10`, `ln`, `exp`
- `ValueError` guards for invalid inputs (division by zero, negative square roots, non-positive logarithms, even roots of negatives, zeroth root)
- Debug and warning logging on all operations
- Full test suite with 62 tests and 100% code coverage
- Project documentation: README.md, CLAUDE.md, llms.txt, CHANGELOG.md
