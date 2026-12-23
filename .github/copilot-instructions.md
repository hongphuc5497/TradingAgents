# Copilot instructions

Follow `AGENTS.md` at the repository root. It holds the setup, test, lint, layering and
fork/PR rules for this repo. Short version: `pip install -e '.[dev]'`, `pytest -q`, `ruff check .`,
no repo-wide `ruff format`, only `tradingagents/dataflows` imports vendor libraries.
