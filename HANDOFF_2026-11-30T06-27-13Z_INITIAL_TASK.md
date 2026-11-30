# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-30T06:27:13Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `0225f185` (== `origin/main`, 0 ahead/behind)
**Snapshot state:** no `.verify_snapshot/` (no live/interrupted verification run)

## State

Golden baseline: **ALL 107 PINNED ARTIFACTS MATCH** (`scripts/check_golden_baseline.py` → PASS, confirmed live at this timestamp).
Working tree clean for `experiments/`, `data/`, `ledger/` (git status empty for those trees; only ignored bytecache shows as modified).

## Initial Task (run in order)

1. Confirm no active run: `.verify_snapshot/` must be absent (it is, as of this handoff). If a live `ACTIVE.json` owner exists, recover with `SEED=42 python3 run_all_verification.py --restore-only`; do NOT delete a live snapshot.
2. Provision deps if not installed: `python3 -m pip install -r requirements.txt` (numpy/pandas/scipy/pyarrow/statsmodels/yfinance; `cvxpy`/`cvxopt` optional).
3. `SEED=42 python3 scripts/check_golden_baseline.py` → expect ALL 107 MATCH.
4. `SEED=42 python3 scripts/check_data_coverage.py` → expect PASS (35 pinned inputs).
5. `SEED=42 bash scripts/check.sh` → expect PASS (goldens clean + baseline pinned + template valid).
6. If any step fails, follow AGENTS.md recovery rules; do NOT re-pin to silence drift.

## Key Constraints (do not violate)

- **Never re-pin to silence drift.** Re-pinning is only for a *deliberate* code change that alters a published number, recorded in `ledger/RESEARCH_LEDGER.md` first (E050 precedent).
- **Never commit verification output.** Restore with `SEED=42 python3 run_all_verification.py --restore-only` if interrupted.
- **Never leave a verification run half-finished.**
- Always `SEED=42`.
- **Commit only on explicit user request.**

## Context

Research phase complete (E001–E043); surviving validated strategies in `ledger/RESEARCH_LEDGER.md`. Canonical artifacts are `experiments/*.json` (107 files, SHA-256 pinned in `ledger/golden_baseline.json`); data coverage pinned in `ledger/data_baseline.json` (35 inputs).

*Created at user request: "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff."*
