# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-29T00:47:23Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `351b20b45ac37d2691ff8be12a09447998656f57` (== origin/main)

## Initial Task

Await explicit user instructions; do not modify canonical artifacts unprompted.

Confirm canonical state before acting:
1. `git log -1 --format="%H"` and `git rev-parse origin/main` — expect both == `351b20b45ac37d2691ff8be12a09447998656f57`.
2. `git status --short experiments/ data/ ledger/ src/ scripts/` — confirm canonical artifacts unmodified (working tree clean apart from ignored `src/__pycache__/`).
3. Confirm no `.verify_snapshot/` directory exists (no interrupted verification run left to recover).
4. Environment: `python3 -c "import numpy, pandas"` currently raises `ModuleNotFoundError: No module named 'numpy'` (confirmed this session). Run `python3 -m pip install -r requirements.txt` before executing any driver or the verification suite.
5. Run `scripts/check_goldens_clean.py` and `scripts/check_golden_baseline.py` to confirm goldens match the pinned baseline (`ledger/golden_baseline.json`).
6. Read `ledger/RESEARCH_LEDGER.md` for surviving validated strategies and open items (research phase closed, E001–E043).
7. Optionally run `SEED=42 bash scripts/check.sh` (or `make check`) — only if the user directs it.

Key constraints (from AGENTS.md):
- `experiments/*.json` are committed goldens — verification backs them up and restores them; never commit verification output or leave a run half-finished.
- Golden baseline enforced by `scripts/check_golden_baseline.py` vs `ledger/golden_baseline.json`; data coverage by `scripts/check_data_coverage.py` vs `ledger/data_baseline.json`.
- Optimizer: validate on problem constraints, not solver exit status (see `tests/test_portfolio_opt.py`, ledger E049/E050).
- Always use `SEED=42`. Close-to-close is the v1.2.3 primary convention.
- CI workflow cannot be created by automated agents. Use local `make check/verify/*`.
- Never re-pin artifacts to silence drift unless following the re-pinning process; the committed golden is the authoritative record.
- Do **not** re-run the full verification suite, modify `experiments/`, change baselines, re-pin artifacts, or commit without explicit direction. Do **not** invent new tasks, create additional handoffs unprompted, or re-open closed items (E049/E050 optimizer determinism; E041/E042 ill-conditioned QP drift — closed, artifacts reproduce 0 diffs).

## Handoff provenance

Supersedes previous INITIAL_TASK handoff `handoff_2026-11-28T21-46-31Z_INITIAL_TASK.md` and `.handoff.md` (2026-11-28T23:43:38Z). This file is the authoritative initial-task message for the next session.

Handoff written by agent at 2026-11-29T00:47:23Z.
