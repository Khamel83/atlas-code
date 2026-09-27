<!-- janitor:begin:overview -->
<!-- janitor:fingerprint:overview sha256=b250f11aba096192f08f90ef79c364498be4da9d8b7fc461e68f3f0c67320e39 managed=cb25aa35d3e2572800b8119e905e9ec51f674e4946971ab6a59e0d1b2f20a0a7 -->
# LLM-OVERVIEW — atlas-code
> Current compressed briefing. Updated 2026-09-25. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
`atlas-code` is a Python-based repository derived from the Aider AI pair programming system (released under the Apache 2.0 License). It provides a terminal chat interface that connects to various cloud and local LLMs (e.g., Anthropic Claude, OpenAI, Google Gemini, DeepSeek, xAI Grok, and OpenRouter) to edit local codebases directly. The system automatically commits code modifications to Git, constructs an AST-based repository map using Tree-sitter, manages multi-file edits (using formats like unified diffs, search/replace blocks, or whole files), and integrates with linters and test suites. Branch history reflects work on a Homelab project contract (`homelab.yaml`), an intelligent router design (`v5` roadmap / `atlas-code-v3`), and OpenRouter client integrations.

## Machine & Host Ownership
- **Local Checkout Path**: `/Volumes/2TB_SSD/GitHub/atlas-code`
- **Git Base Reference**: `refs/remotes/origin/main` at commit `16242e74f739e10f9e820578793d9f58890b320e`
- **Active Working Tree**: `main` is clean, unmerged, and ahead of `origin/main` by +1/-0 (`chore: add Homelab project contract; paths: homelab.yaml`).
- **Branches**:
  - Abandoned auto-wip: `auto-wip/20260912-210328` (+1/-0), `auto-wip/20260914-100124` (+1/-0).
  - Stale remote tracking branches: `origin/v5` (+92/-1), `origin/atlas-code-v3` (+14/-1), `origin/backup-v5-roadmap` (+14/-1), `origin/atlas-code-v2` (+12/-1), `origin/temp/openrouter-client` (+14/-1).
- **Runtime / Hosting**: No active deployments or live production runtimes are evidenced.

## What is actually built
- **Aider Pair Programming CLI**: Python application providing terminal interaction, model orchestration, automatic Git commits, automated patch application, and optional features such as voice input, web page scraping, and file watching.
- **Repository Map Engine (`repomap`)**: AST extraction engine using Tree-sitter grammars and query definitions (`aider/queries/tree-sitter-language-pack`, `aider/queries/tree-sitter-languages`) combined with graph ranking to select relevant code symbols within token budgets.
- **Benchmarking Suite (`benchmark/`)**: Docker-isolated evaluation harness (`benchmark.py`) for executing models against Exercism coding exercises (`polyglot-benchmark`) and generating YAML performance statistics.
- **Documentation Site (`aider/website/`)**: Jekyll-based static documentation and leaderboard site.
- **Containerization**: `docker/Dockerfile` and associated scripts for building and executing containerized test and benchmark environments.

## Canonical entry points
- **Interactive CLI**: `aider` (or `python -m aider`)
- **CLI Configuration Utility**: `aider-args` (or `python -m aider.args`)
- **Scraper CLI**: `aider scrape`
- **Environment Setup & Dependencies**:
  - Editable install: `pip install -e .`
  - Development dependencies: `pip install -r requirements/requirements-dev.txt`
  - Dependency compilation: `./scripts/pip-compile.sh`
- **Quality & Testing**:
  - Test runner: `pytest`
  - Specific test suite: `pytest tests/basic/test_coder.py`
  - Pre-commit checks: `pre-commit run --all-files`
- **Benchmarking**:
  - Container build: `./benchmark/docker_build.sh`
  - Container execution: `./benchmark/docker.sh`
  - Run benchmark harness: `./benchmark/benchmark.py <run-name> --model <model> --edit-format <format> --exercises-dir polyglot-benchmark`
  - Generate run report: `./benchmark/benchmark.py --stats <benchmark-dir>`
- **Documentation Website**:
  - Build site: `bundle exec jekyll build` (from `aider/website`)
  - Serve site: `bundle exec jekyll serve` (from `aider/website`)
- **Container Build**: `docker build -t aider -f docker/Dockerfile .`
<!-- janitor:end:overview -->
