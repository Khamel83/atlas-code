# LLM-OVERVIEW — atlas-code
> Current compressed briefing. Updated 2026-09-19. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
`atlas-code` is a terminal-based AI pair programming tool and LLM benchmarking harness (upstream `aider-chat` / Aider, tracked in Homelab as service `atlas-code`). It pairs LLMs (OpenAI, Anthropic, OpenRouter, Google Gemini, Grok, DeepSeek, etc.) directly with local git repositories to coordinate multi-file editing, apply structured diffs, handle interactive terminal commands, and measure coding benchmark performance across programming languages.

## Machine & Host Ownership
There is no multi-host information available; configuration in `homelab.yaml` specifies `runtime.production.host: unknown`, `managed_by: unknown`, service unit `atlas-code`, lifecycle `development`, and monitoring `standby`.

## What is actually built
The repository consists of a core Python package (`aider`), an evaluation and benchmarking harness (`benchmark`), maintenance/site generation scripts (`scripts`), and test suites (`tests`):

- **Core Package (`aider/`)**:
  - `aider.main:main`: Primary CLI entry point and process lifecycle manager. Parses command-line arguments and environment settings via `args.py` and `args_formatter.py`, coordinates the interactive chat loop, and initializes coder sessions.
  - `aider.coders`: Pluggable coder orchestrations (`Coder`, `base_coder`) implementing editing strategies across formats (`diff`, `diff-func`, `whole`, `whole-func`).
  - `aider.commands.py`: In-chat slash command processor handling file management (`/add`, `/drop`), git commands, testing (`/test`, `/run`), and runtime model switching.
  - `aider.diffs.py`: Diff computation, hunk extraction, formatting, and target file reconciliation against git working trees.
  - `aider.io`: Terminal I/O abstraction (`InputOutput`) managing prompt history, colorization, rich console output, and interactive user prompts.
  - `aider.models` & `aider.sendchat`: LLM provider integration layer handling client connections, token limits, pricing contexts, streaming completions, and API routing for providers including OpenAI, Anthropic, OpenRouter, Google Gemini, Grok, and DeepSeek.
  - Supporting utilities: `analytics.py` (telemetry/usage tracking), `copypaste.py` (clipboard interaction), `deprecated.py` (legacy parameter shims), and `dump.py` (diagnostic inspection).

- **Benchmarking & Evaluation Suite (`benchmark/`)**:
  - `benchmark.py`: Typer-based CLI evaluation runner executing coding exercises across programming languages; leverages `lox` for parallel execution, isolates git environments, and logs results into `tmp.benchmarks/` (`AIDER_BENCHMARK_DIR`).
  - `problem_stats.py`: Evaluates pass rates and parse failures across benchmark runs, evaluating hard problem subsets (`HARD_SET_NUM = 3`) against `aider/website/_data/polyglot_leaderboard.yml`.
  - `over_time.py`: Historical model performance timeline visualizer (`ModelData`) categorizing model families (Gemini, Qwen, Mistral, Claude Haiku/Sonnet, DeepSeek, GPT-4/4o/3.5).
  - `refactor_tools.py`: AST transformation and integrity verification (`ParentNodeTransformer`, `verify_full_func_at_top_level`) verifying syntax trees and function node child counts during automated refactoring.
  - `swe_bench.py`: Evaluation parser and plotting pipeline (`plot_swe_bench`) for SWE-bench instances.
  - `rungrid.py`: Matrix automation runner evaluating combinations of models and edit formats (`diff`, `diff-func`, `whole`, `whole-func`).
  - Environment & Container Scripts: `benchmark/Dockerfile`, `docker.sh`, `docker_build.sh`, `install-docker-ubuntu.sh`, `clone-exercism.sh`, `cpp-test.sh`, `npm-test.sh`.

- **Maintenance & Site Utilities (`scripts/`)**:
  - `homepage.py`: Generates badge markdown (`get_badges_md`) embedded into `README.md` via Cog.
  - Site maintenance utilities: `30k-image.py`, `Dockerfile.jekyll`, `blame.py`, `clean_metadata.py`, `dl_icons.py`, `history_prompts.py`, `issues.py`, `jekyll_build.sh`.

- **Test Infrastructure (`tests/`)**:
  - Test suites covering core, browser, scrapers, and help systems (`tests/basic`, `tests/browser`, `tests/fixtures`, `tests/help`, `tests/scrape`), executed via `pytest` configured in `pytest.ini`.

- **Project Metadata, Build & Contracts**:
  - `homelab.yaml`: Declares schema `homelab.project/v1`, project identifier `atlas-code`, lifecycle `development`, owner `homelab`, service unit `atlas-code`, event sink `homelab-api:/observations`, and sanitized evidence policy.
  - `pyproject.toml`: Build configuration powered by `setuptools>=68` and `setuptools_scm[toml]>=8` generating `aider/_version.py`. Requires Python `>=3.10,<3.13`. Dynamic dependencies read from `requirements.txt`, with optional extras for `dev`, `help`, `browser`, and `playwright`.

## Canonical entry points
- `aider`: Primary CLI entry point mapped to `aider.main:main` via `project.scripts` in `pyproject.toml`.
- `python -m aider`: Direct package execution entry point mapped to `aider/__main__.py`.
- `benchmark/benchmark.py`: Typer CLI application for polyglot coding benchmarks and test runs.
- `benchmark/rungrid.py`: Matrix evaluation script iterating models over edit formats.
- `benchmark/problem_stats.py`: Benchmark pass-rate aggregator and polyglot leaderboard processor.
- `benchmark/swe_bench.py`: SWE-bench visualization entry point (`plot_swe_bench`).
- `benchmark/over_time.py`: Historical benchmark timeline plotter.
- `scripts/homepage.py`: Dynamic homepage and README badge generation utility (`get_badges_md`).
