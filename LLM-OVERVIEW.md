# LLM-OVERVIEW — atlas-code
> Current compressed briefing. Updated 2026-10-04. Agent behavior is defined in `AGENTS.md`. This derived file is not an independent authority.

## What this repo is
- Vendored fork of **Aider** (`aider-chat` — "AI pair programming in your terminal"), registered in a homelab as project `atlas-code` via `homelab.yaml` (schema `homelab.project/v1`). Upstream: `https://github.com/Aider-AI/aider`; fork remote: `https://github.com/Khamel83/atlas-code`.
- Python CLI package; PyPI name `aider-chat`; Apache-2.0; Python `>=3.10,<3.13`; version `0.85.3.dev` (commit `b336dee9`), git-derived via `setuptools_scm` (writes `aider/_version.py`).
- Recent history interleaves upstream Aider `main` merges (model-metadata churn: Grok-4 / Gemini Flash Lite added, Kimi K2 added in `102f6ef2` then removed in `9d6ddcd0`; polyglot leaderboard updates; CLI enhancements) with homelab janitor commits (branch/worktree inventory) and a "Homelab project contract" commit.
- No `AGENTS.md` exists in the tree despite the header reference. Status probe output unavailable (disabled; enable with `JANITOR_RUN_STATUS_PROBE=1`).

## Machine & Host Ownership
- No multi-host information available. `homelab.yaml` registers a single service unit `atlas-code` (kind `service`, lifecycle `development`, owner `homelab`) with production runtime `host: unknown`, `managed_by: unknown`, monitoring state `standby`, health source `homelab-api` with zero checks, no required/optional dependencies, no secret references, and `repair_ids: []`.

## What is actually built
### Core package `aider/`
- Entry point `aider.main:main` (pyproject `[project.scripts]`); `aider/__main__.py` enables `python3 -m aider`.
- Modules observed in tree: `__init__.py`, `__main__.py`, `analytics.py`, `args.py`, `args_formatter.py`, `commands.py`, `copypaste.py`, `deprecated.py` (retirement shim for old CLI surface), `diffs.py`, plus `coders/` package.
- Modules confirmed via benchmark imports (tree listing is partial): `aider.models`, `aider.sendchat`, `aider.dump` (`dump()` debug helper), `aider.io.InputOutput`, `aider.coders.Coder`, `aider.coders.base_coder`.
- `aider/website/_data/polyglot_leaderboard.yml` — leaderboard data (dirname + model per entry) consumed by benchmark tooling.

### Benchmark subsystem `benchmark/`
- `benchmark.py` — typer CLI app running polyglot benchmarks: shells out to `git`, loads `.env`, uses pandas/typer/rich; imports `aider.models`, `aider.sendchat`, `aider.coders.Coder`/`base_coder`, `aider.io.InputOutput`; results under `tmp.benchmarks/` (`AENCHMARK_DIR` env override) with exercises from `polyglot-benchmark`.
- `problem_stats.py` — aggregates per-exercise pass stats from leaderboard dirs; hard-set threshold `HARD_SET_NUM = 3`.
- `refactor_tools.py` — AST verification (`ParentNodeTransformer`) that refactored functions stay top-level with expected node counts.
- `swe_bench.py` — parses SWE-bench result files into matplotlib bar charts.
- `rungrid.py` — grid runner over models × edit formats (`diff`, `diff-func`, `whole`, `whole-func`).
- `over_time.py` — plots model pass rates vs release date (matplotlib + imgcat).
- Support: `clone-exercism.sh`, `cpp-test.sh`, `npm-test.sh`, `docker.sh`, `docker_build.sh`, `install-docker-ubuntu.sh`, `Dockerfile`. Benchmark-local modules `prompts`, `plots`, `lox`, `imgcat` are imported by `benchmark.py`.

### Scripts `scripts/`
- `homepage.py` — `get_badges_md()` invoked by cog blocks in `README.md`.
- `blame.py`, `clean_metadata.py`, `dl_icons.py`, `history_prompts.py`, `issues.py`, `30k-image.py`, `Dockerfile.jekyll`, `jekyll_build.sh` — site/maintenance utilities.

### Tests `tests/`
- Suites: `basic/`, `browser/`, `fixtures/`, `help/`, `scrape/`; `pytest.ini` present.

### Packaging & dependencies
- `pyproject.toml`: setuptools backend, `setuptools_scm[toml]>=8`, dynamic core deps from `requirements.txt`; optional extras `dev`, `help`, `browser`, `playwright` from `requirements/*.txt`; `requirements/common-constraints.txt` pins shared bounds; `MANIFEST.in` for sdist data.
- codespell configured (skips `*.svg`, `Gemfile.lock`, `tests/fixtures/*`, `aider/website/assets/*`).

### Homelab contract `homelab.yaml`
- id `atlas-code`, name "Atlas Code", kind `service`, lifecycle `development`, owner `homelab`; monitoring `standby`; runtime production host/managed_by `unknown`, unit `atlas-code`; health source `homelab-api`, checks `[]`; event sink `homelab-api:/observations`; evidence policy `sanitized`; docs index `README.md`, operations `docs/OPERATIONS.md` (**referenced but absent from tree**); repair_ids `[]`.

## Canonical entry points
- `aider` (console script) → `aider.main:main` — primary CLI.
- `python3 -m aider` → `aider/__main__.py`.
- `python3 -m pytest` — test suite.
- `python3 benchmark/benchmark.py` — typer benchmark runner.
- `python3 scripts/homepage.py` — README badge generation (cog).
- `pip install -e .` — editable install (requires git metadata for `setuptools_scm`).

## Gotchas
- This is a fork of `Aider-AI/aider`: upstream merges and model-metadata churn (e.g., Kimi K2 added then removed) are expected; do not treat leaderboard/model data as stable.
- `homelab.yaml` points to `docs/OPERATIONS.md`, which does not exist in the tree; the docs index is `README.md`.
- No `AGENTS.md` is present even though the mandated header references it.
- Version is git-derived (`setuptools_scm`); commit `b336dee9` set `0.85.3.dev`.
- Python support is strictly `>=3.10,<3.13`.
- No live runtime state: monitoring is `standby` per `homelab.yaml` and the status probe is disabled; production host is `unknown`.

<!-- janitor:brief-provenance
{"body_sha256": "9beff5cc3ffbb057ec1810b5105960404faac03755ef62d89492c5d260414ac1", "default_branch": "main", "generated_at": "2026-10-04T12:01:33+00:00", "input_dirty": false, "input_hashes": {"LLM-OVERVIEW.md": "dcc6d4a97781cb192d3481099f5899c5cbce55d0227e6c29bac14448d6af21a4", "README.md": "824b1b95369dd2427851324f6225729c7f1a0ee447778cf6fce072572740e076", "benchmark/benchmark.py": "ba350b7b3ebcc9da6f588c0724dade552791b3c5edd9f16641eadb5931de9c30", "benchmark/over_time.py": "c638817a57e80fb11e60425601c380965731ab839d96faf51f438d1e76033477", "benchmark/problem_stats.py": "48dcdd6338c8c357c94ddda47c860598f73d2d02683a4cc12f0c0330781e26d1", "benchmark/refactor_tools.py": "4d6c71f566d3c455fb500e4f4921424a4d14fd17f57614c3a4be449d742845e7", "benchmark/rungrid.py": "2c21a144a94003093d6fb9541c76b46d76a5ca4ffec602930f67c882a266a7a5", "benchmark/swe_bench.py": "07f0616e4aed0e762c7d1a146e684e5511b478692113519662eeec03b045fd26", "homelab.yaml": "e92bfb91d267ff8be96421c74afdfe8e12e1b29254ceb8a7a1b465c0e32b6293", "pyproject.toml": "d7642428cdefa0b4e4d9ebfe325775f9f58147ce8df4a3efec70054ba896521a"}, "lifecycle": "archived", "observed_default_branch_sha": "16242e74f739e10f9e820578793d9f58890b320e", "origin_repository": "Khamel83/atlas-code", "prompt_sha256": "68458a431a604cc7d0df0df0642e4547806474957b552619d1316ca76f744876", "repository": "Khamel83/atlas-code", "repository_id": "R_kgDOPP43bA", "schema": "janitor.brief/v1", "source_observed_at": "2026-10-04T12:00:00+00:00", "source_sha": "2f00fc7171cc912c80fa70981a34170199ddd07e", "source_status": "local_commit", "visibility": "public"}
-->
