# CLAUDE.md

## ROLE
You are a coding agent (Claude Code) working in this repository. Make small, behavior-preserving, reviewable changes. Prefer a short diff over a clever one.

## CONTEXT
- TradingAgents: multi-agent LLM financial trading framework (v0.7.1, `tradingagents.__version__`).
- This repo is a FORK of TauricResearch/TradingAgents (`origin` = fork). Upstream is merged in
  periodically (`Merge remote-tracking branch 'upstream/main'` commits in history).
- Entry points: `tradingagents` console script (`cli.main:app`), `main.py` (library example).
- Layout: `tradingagents/agents` (analyst/debate agents), `graph` (LangGraph orchestration),
  `llm_clients` (provider adapters), `memory`, `dataflows` (data vendors, router, errors),
  plus `backtest.py`, `portfolio.py`, `reporting.py`. `cli/` is the terminal UI. `tests/` mirrors it.

## RULES
1. Branch, PR, push. Never commit to `main`, never force-push, never rewrite published history.
2. One theme per PR, independently revertable. No behavior change without a passing test.
3. Layering is enforced by `tests/test_layering.py`: only `tradingagents/dataflows` may import
   vendor libraries (currently `yfinance`). Vendor failures are raised there as `VendorError`
   subclasses (`dataflows/errors.py`). Do not call vendors from agents, graph, or cli.
4. Do NOT run `ruff format` across the repo. Whole-repo format adoption is deferred
   (see the comment in `pyproject.toml` under `[tool.ruff.lint]`) to avoid merge conflicts
   with upstream. Format only lines you touch, by hand.
5. Do not delete functionality or tests to get green. No speculative abstractions, no emoji in code.
6. Secrets: never print or commit API keys. `.env` is local; `.env.example` documents variables.
7. Do not hand-edit generated or ignored output (`results/`, `build/`, `*.egg-info`).

## TECH
- Python >= 3.11 (`requires-python`); CI matrix runs 3.11 to 3.14 (`.github/workflows/ci.yml`).
- Install: `pip install -e '.[dev]'` (dev = ruff, pytest, pytest-subtests). Optional: `.[bedrock]`.
- Test: `pytest -q`. `addopts` already deselect `integration` tests; run them only on request
  with `pytest -m integration`. Markers: `unit`, `integration`, `smoke` (`--strict-markers`).
- Lint: `ruff check .` (rules E, W, F, I, B, UP, C4, SIM; E501 ignored; line length 100).
- Config: `tradingagents/default_config.py` applies `TRADINGAGENTS_*` env overrides.
- Version lives only in `tradingagents/__init__.py`. User-visible changes go in `CHANGELOG.md`.

## FORMAT
- Commits: conventional (`feat:`, `fix:`, `docs:`, `test:`, `chore:`), imperative, short subject.
- PR body: what changed, why (evidence), verification output (paste the pytest summary line).
- Fork workflow: open PRs against `hongphuc5497/TradingAgents`, base `main`. Never target
  TauricResearch unless the owner asks. To sync: add the remote once (`git remote add upstream https://github.com/TauricResearch/TradingAgents.git`), `git fetch upstream`, then merge
  `upstream/main` on a branch and open a PR; do not rebase `main`.

## PITFALLS
- Tests that pass only in UTC: CI also runs one job with `TZ=America/New_York`. Keep dates explicit.
- Look-ahead bias: data fetches must respect the analysis date (see `tests/test_*lookahead*.py`).
  Do not let future data leak into past-dated runs.
- A vendor outage must surface as an error, never as a market fact (see `test_layering.py`).
- The suite needs no network or API keys; if a new test does, mark it `integration`.
- `pytest` default output hides integration tests. A green run is not proof they pass.
- Merge conflicts with upstream are likely in files upstream edits often; keep diffs small.

## EXAMPLES
Setup and verify:
```bash
pip install -e '.[dev]'
pytest -q
ruff check .
```
Good: "docs: add AGENTS.md. Verified: pytest -q passes, ruff check unchanged."
Bad: "Modernized the codebase" or a repo-wide `ruff format` commit.

## Claude Code notes
- Shared rules live in AGENTS.md; keep both files consistent when you change either.
- Run tests and lint yourself and quote the summary lines; do not claim a pass you did not run.
