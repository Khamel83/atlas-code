# LLM-OVERVIEW — atlas-code
> Current compressed briefing. Updated 2026-09-13. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
`atlas-code` (package name `aider-chat`, CLI executable `aider`) is an AI pair programming tool for the terminal. It enables developers to pair program with Large Language Models to edit codebases, execute benchmarks, scrape documentation, and automate software engineering workflows. The repository includes an extensive benchmarking suite (`benchmark/`), web/browser helper scripts, and automated site/leaderboard publishing code (`scripts/`).

## Machine & Host Ownership
According to `homelab.yaml`, `atlas-code` is defined as a service managed by `homelab` with lifecycle status `development` and monitoring state `standby`. Its production host and deployment unit host are currently marked as `unknown`. No additional multi-host deployment configurations are present.

## What is actually built
- **Core CLI & Pair Programming Engine (`aider/`)**:
  - `aider.main:main`: Primary entry point defined in `pyproject.toml` (`aider = "aider.main:main"`).
  - CLI argument parsing (`aider/args.py`, `aider/args_formatter.py`) supporting LLM backend models (e.g., OpenAI, OpenRouter/Grok-4, Kimi K2, Anthropic, Gemini).
  - Coder engines (`aider/coders/`): Manages diff formats, whole-file edits, function-level modifications, and chat loops (`aider/commands.py`, `aider/diffs.py`, `aider/copypaste.py`).
  - System interaction: Git interface integration, telemetry/analytics (`aider/analytics.py`), and chat sending pipeline (`aider/sendchat.py`).
- **Benchmarking Subsystem (`benchmark/`)**:
  - Polyglot & SWE-bench execution runner (`benchmark/benchmark.py`, `benchmark/swe_bench.py`).
  - Grid run testing (`benchmark/rungrid.py`), refactoring verification tools (`benchmark/refactor_tools.py`), and historical pass-rate plotting (`benchmark/over_time.py`, `benchmark/problem_stats.py`).
  - Docker container wrappers and Exercism test execution scripts (`benchmark/Dockerfile`, `benchmark/clone-exercism.sh`, `benchmark/cpp-test.sh`, `benchmark/npm-test.sh`).
- **Utility & Web Scripts (`scripts/`)**:
  - Documentation, metadata cleaning (`scripts/clean_metadata.py`), prompt history aggregation (`scripts/history_prompts.py`), homepage content generator (`scripts/homepage.py`), icon downloader (`scripts/dl_icons.py`), and Jekyll documentation build tooling (`scripts/Dockerfile.jekyll`, `scripts/jekyll_build.sh`).
- **Configuration & Dependencies**:
  - Configured via `pyproject.toml` targeting Python `>=3.10,<3.13`.
  - Core dependencies defined via `requirements.txt` with optional extras: `dev`, `help`, `browser`, and `playwright`.
  - Homelab metadata registered via `homelab.yaml` (`schema: homelab.project/v1`).

## Canonical entry points
- **CLI Executable**: `aider` (invokes `aider.main:main`).
- **Python Execution**: `python3 -m aider` (via `aider/__main__.py`).
- **Benchmark Suite**: `python3 benchmark/benchmark.py` or `./benchmark/docker.sh`.
- **Test Runner**: `pytest` or `python3 -m pytest` (configured via `pytest.ini`).
- **Editable Development Setup**: `pip install -e .` or `pip install -e .[dev,browser,playwright,help]`.
