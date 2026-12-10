# AGENTS Instructions

## Project & Environment Overview
- **Repository:** Origin repository is on GitHub (`https://github.com/SalishSeaCast/tools`).
- **Package Manager:** This project strictly uses [mamba](https://mamba.readthedocs.io/en/latest/) for environment, and dependency management.
- **Python Version:** Python version is managed the `envs/environment-dev.yaml` file.
- **GitHub CLI:** The GitHub CLI (`gh`) tool is included in the `salishsea-tools` environment for use by agents.

## Execution Rules (Crucial)
1. **Never use raw global tools:** Do NOT execute direct `pip install`, `python`, `pytest`, or `pixi` commands.
2. **Always activate the `salishsea-tools` environment before using commands.** `mamba activate salishsea-tools`
2. **Commands:**
   - Run Python scripts: `python <script.py>`
   - Add new dependencies: `mamba install <package_name>` and update `SalishSeaTools/pyproject.toml`, `SalishSeaTools/envs/environment-dev.yaml`, `SalishSeaTools/envs/environment-test.yaml`, and `autodoc_mock_imports` in `docs/conf.py`.
   - Run test suite: `pytest` (extra arguments can be appended, e.g. `tests/test_config.py` for serial single-file debugging).
   - Check code formatting and linting: `pre-commit run --all-files`
   - Build documentation: `cd docs && make clean html` (or `sphinx-build -b html . _build/html` if `make` is unavailable)
   - Check documentation links: `cd docs && make clean linkcheck` (or `sphinx-build -b linkcheck . _build/linkcheck`)
   - Run GitHub CLI commands: `gh <command>`

## Directory Layout
- `SalishSeaTools/`: Main Python package (`salishsea_tools`) for working with SalishSeaCast NEMO model configurations, results, and observations.
  - `SalishSeaTools/salishsea_tools/`: Core library modules.
  - `SalishSeaTools/tests/`: Pytest suite for `salishsea_tools`.
  - `SalishSeaTools/envs/`: Mamba/conda environment definitions (`environment-dev.yaml`, `environment-test.yaml`, `requirements.txt`).
  - `SalishSeaTools/docs/`: Package Sphinx documentation (symlinked at `docs/SalishSeaTools`).
  - `SalishSeaTools/notebooks/`: Example and visualization notebooks for the package.
  - `SalishSeaTools/pyproject.toml`: Package metadata, dependencies, build (`hatchling`), and coverage configuration.
- `SOGTools/`: Python modules (`sog_tools/`), notebooks, and docs (symlinked at `docs/SOGTools`) for working with SOG 1-D model output.
- `docs/`: Top-level Sphinx documentation for the repository (built on Read the Docs using `environment-rtd.yaml`; build output in `docs/_build/` is excluded from git).
- `analysis_tools/`: Introductory and workflow Jupyter notebooks for exploring and plotting NEMO netCDF and ERDDAP datasets.
- `bathymetry/`: Jupyter notebooks for creating, smoothing, and adding metadata to bathymetry and mesh-mask netCDF files.
- `I_ForcingFiles/`: Jupyter notebooks and scripts for preparing initial conditions and forcing files (`Atmos/`, `Initial/`, `OBC/`, `Rivers/`, `Tides/`, `LookAtOthersFiles/`).
- `double_resolution/`: Jupyter notebooks for generating grid, bathymetry, forcing, and boundary files for the double-resolution model domain.
- `Run_Files/`, `nocscombine/`, `NetCDF_Plot/`: Legacy NEMO build/HPC scripts, legacy Fortran output-collation tool, and deprecated redirect stub (content moved to `analysis_tools/`).
- `htmlcov/`: Generated HTML test coverage reports (excluded from git).
- `SalishSeaTools/salishsea_tools/namelist.py` and `SalishSeaTools/tests/test_namelist.py` are derived from third-party code licensed under LGPL-3.0 (see `README.rst`); preserve their license headers.

## Code Style
- **Formatter & Linters:** Code formatting is enforced via [pre-commit](https://pre-commit.com/) hooks.
- Ensure any code changes conform to code formatting check before committing.
- This repo uses Sphinx/reStructuredText field lists (:arg ...:, :type ...:, :py:class:), not Google or NumPy style.
### Unit Tests
1. **Pytest Fixtures over Mocks**: Prefer `monkeypatch` and `tmp_path` fixtures over `unittest.mock.patch`
   decorators or context managers.
2. **Real File Operations in Tests**: Use `tmp_path` and real file creation/inspection instead of mocking
   `pathlib.Path.exists` and `pathlib.Path.open`.
3. **Autouse Fixtures**: Consolidate repetitive monkeypatching across test classes into class-level
   `@staticmethod` autouse fixtures.
4. **Callable Stubs**: Prefer named local `def` functions (not `lambda` expressions or
   `unittest.mock.Mock` instances) for `monkeypatch.setattr()` and simple return-value stubs.

## Git Commits & Remote Actions
- **Committing:** Agents may commit changes automatically on their working branch once formatting checks and tests pass.
- **Confirmation required:** Wait for explicit user confirmation before pushing branches, opening a pull request, or deleting a worktree/branch.
- **Commit message format:**
  - Start with a short imperative sentence (≤50 characters, no period).
  - Leave a blank line.
  - Follow with a detailed explanation of 2–3 sentences maximum, or a bullet list of up to 7 items.
  - Avoid overly verbose descriptions or unnecessary details.

## Git Branch & Worktree Workflow
Never commit or work directly on `main`. Always create a new, descriptively named branch
(e.g., `feature/auth-refactor`, `fix/data-loading`, `docs/readme-typo`) for every change:

- **Trivial changes** (e.g., typos, minor doc edits, small config tweaks): create and check out the new branch in the main checkout.
- **Non-trivial changes** (e.g., new features, bug fixes, complex refactors): a separate Git worktree is required:
  1. Create a new Git worktree and branch inside `.worktrees/` at the project root (e.g., `git worktree add -b <branch-name> .worktrees/<worktree-name>`).
  2. Activate the `salishsea-tools` mamba environment; when running `pytest` inside `<worktree>/SalishSeaTools`, prefix with `PYTHONPATH=.` (e.g., `PYTHONPATH=. pytest`) so imports resolve to the worktree rather than the main checkout's editable install.
  3. Run all tests, `pre-commit` checks, and doc builds inside the worktree.
  4. After explicit user confirmation, remove the worktree and prune the branch once the task is merged or completed.

## Safety & Constraints
- **Environment Isolation:** Do not suggest creating global virtual environments (`venv` or `virtualenv`) or Pixi environments.
