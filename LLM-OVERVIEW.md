# LLM-OVERVIEW — atlas-code
> Current compressed briefing. Updated 2026-09-27. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
`atlas-code` is the Homelab service repository tracking and packaging `aider-chat` (Aider), an interactive AI pair-programming assistant that operates directly in the terminal. It orchestrates LLM interactions (supporting OpenAI, Anthropic, Gemini, Grok, and OpenRouter models) to modify codebases, generate contextual git commits, parse unified diffs, and automate coding workflows. The repository also maintains an extensive evaluation and benchmarking suite for measuring LLM code editing performance across multiple programming languages.

## Machine & Host Ownership
Host ownership is currently unassigned; configuration designates `production.host: unknown` and `managed_by: unknown` for unit `atlas-code` in `homelab.yaml`, and no multi-host runtime deployment information is available from the status probe or configuration files.

## What is actually built
- **Core CLI & Runtime (`aider/`)**:
  - `aider.main:main` and `aider.__main__`: CLI bootstrap, initialization, and primary execution loop.
  - `aider.args` & `aider.args_formatter`: Command-line interface argument definitions, environment loading, and configuration flag formatting.
  - `aider.coders`: Core coding agent architectures implementing different LLM interaction and editing paradigms (including diff, diff-func, whole-file, and architect modes).
  - `aider.io`: Terminal user input/output management, console styling, and interactive prompt handling.
  - `aider.models` & `aider.sendchat`: LLM provider integration, model metadata, pricing, context window tracking, and chat completion dispatch.
  - `aider.commands`: Interactive terminal slash-commands (`/add`, `/drop`, `/commit`, `/run`, etc.).
  - `aider.diffs` & `aider.copypaste`: Git-aware unified diff generation, lint error handling, AST validation, and clipboard integration.
  - `aider.analytics`: Usage telemetry and token consumption metrics tracking.
  - `aider._version.py`: Package versioning managed dynamically via `setuptools_scm`.
- **Benchmarking & Evaluation Harness (`benchmark/`)**:
  - `benchmark.py`: Typer-based benchmark harness running multi-language test suites (default directory `polyglot-benchmark` or `AIDER_BENCHMARK_DIR`).
  - `rungrid.py`: Matrix execution of models against various edit formats (`diff`, `diff-func`, `whole`, etc.).
  - `swe_bench.py`: SWE-bench test execution, result parsing, and visualization generation (`plot_swe_bench`).
  - `problem_stats.py`: Leaderboard data parser consuming `aider/website/_data/polyglot_leaderboard.yml` to track benchmark error rates and hard exercise subsets.
  - `refactor_tools.py`: AST analysis using `ParentNodeTransformer` to ensure structural integrity and AST node counts across automated refactorings.
  - `over_time.py`: Historical model pass rate visualizer generating progress charts over time.
  - Execution scripts: Shell harnesses for multi-language execution (`clone-exercism.sh`, `cpp-test.sh`, `npm-test.sh`, `docker.sh`, `docker_build.sh`, `install-docker-ubuntu.sh`).
- **Homelab Contract (`homelab.yaml`)**:
  - Schema: `homelab.project/v1`, project `atlas-code`, lifecycle `development`, owner `homelab`.
  - Service monitoring state `standby`, health check source `homelab-api`, event sink `homelab-api:/observations` with sanitized evidence policy.
- **Packaging & Build System**:
  - `pyproject.toml`: Build backend `setuptools.build_meta` with `setuptools_scm[toml]>=8`. Requires Python `>=3.10,<3.13`.
  - Requirements definitions in `requirements/`: `requirements.txt` (core), `requirements-dev.txt`, `requirements-help.txt`, `requirements-browser.txt`, and `requirements-playwright.txt`, bounded by `common-constraints.txt`.
- **Website & Documentation Pipeline (`scripts/`)**:
  - Jekyll documentation assets, metadata scrubbing scripts (`clean_metadata.py`), homepage generators (`homepage.py`), icon fetchers (`dl_icons.py`), and Docker build automation (`Dockerfile.jekyll`, `jekyll_build.sh`).

## Canonical entry points
- **CLI Binary**: `aider` (invoking `aider.main:main`).
- **Python Module**: `python3 -m aider` (via `aider/__main__.py`).
- **Local Package Installation**: `python3 -m pip install -e .` (or with extras: `python3 -m pip install -e .[dev,browser,playwright,help]`).
- **Test Suite**: `python3 -m pytest` (configured via `pytest.ini`, covering `tests/basic`, `tests/browser`, `tests/help`, `tests/scrape`, and `tests/fixtures`).
- **Benchmarking CLI**: `python3 benchmark/benchmark.py` (CLI options managed via Typer).
- **Benchmark Grid Runner**: `python3 benchmark/rungrid.py`.
- **Container Build**: `docker build -f docker/Dockerfile .` or benchmark environments via `benchmark/Dockerfile`.
