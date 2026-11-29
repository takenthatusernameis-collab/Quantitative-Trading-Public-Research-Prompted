# INITIAL TASK — Handoff for Next Agentic Work Session

**Timestamp (UTC): 2026-11-29T23:21:48Z**
**Repository:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Live-Verified State (this session, 2026-11-29T23:21:48Z)

- State to be confirmed at start of next session: `git log -1 --format="%H"`, `git status --short experiments/ data/ ledger/`, HEAD == origin/main, no `.verify_snapshot/`.
- Dependencies (`numpy`, `pandas`, `scipy`, `pyarrow`, `statsmodels`, `yfinance`) were NOT importable in the prior session — `pip install -r requirements.txt` is required before running any driver or the verification suite.
- Canonical artifacts `experiments/*.json` are committed goldens; verification backs them up to `.verify_snapshot/` (with `ACTIVE.json`) and restores them afterwards — never leave a verification run half-finished.

## CLEAR INITIAL TASK

**Await explicit user instructions; do not modify canonical artifacts unprompted.**

The next agentic work session must:

1. Confirm canonical state: HEAD == origin/main, `git status --short experiments/ data/ ledger/` empty, no `.verify_snapshot/`/`ACTIVE.json`.
2. Provision dependencies: `pip install -r requirements.txt`.
3. Run the integrity guards and confirm green: `python3 scripts/check_goldens_clean.py`, `python3 scripts/check_golden_baseline.py`, `python3 scripts/check_data_coverage.py`.
4. Read `ledger/RESEARCH_LEDGER.md` for surviving validated strategies and open items (research phase closed E001–E043; E049/E050 optimizer determinism closed).
5. Only if the user directs it: run `SEED=42 python3 run_all_verification.py --extended` (~21 min) to re-confirm the 18 extended drivers reproduce with 0 diffs and E041/E042 ill-conditioned-QP drift stays closed **without re-pinning** any baseline.
6. If this session itself hands off, create its own timestamped durable handoff following the established pattern (`HANDOFF_YYYY-MM-DDTHH-MM-SSZ_INITIAL_TASK.md` at repo root) and repoint canonical symlinks in place.

Do **not** re-run the full verification suite, modify `experiments/`, re-pin baselines, or create mirror dirs/alias names without explicit direction. Do **not** manufacture a handoff refresh as a substitute for real work — the handoff-file churn is itself a documented defect (E652–E784).

## Prioritized Real-Work List (do the top item the user authorizes, not a handoff refresh)

1. `pip install -r requirements.txt` (deps are missing — blocks everything).
2. `SEED=42 python3 run_all_verification.py --extended` — confirm 18 extended drivers, 0 diffs, E041/E042 drift closed, no re-pin.
3. *Propose* (do not execute) a handoff-file cleanup to break the ~94.8% handoff-artifact loop; await user approval.
4. *Propose* (do not execute) creating the CI gate workflow via GitHub UI from `.github/workflow-templates/verification-gate.yml` (maintainer-only; `GITHUB_TOKEN` lacks `workflows` scope).

## Key Constraints (from AGENTS.md)

- `experiments/*.json` are committed goldens; never commit verification output or leave a run half-finished. Recover with `SEED=42 python3 run_all_verification.py --restore-only`.
- Golden baseline enforced by `scripts/check_golden_baseline.py` vs `ledger/golden_baseline.json`; data coverage by `scripts/check_data_coverage.py` vs `ledger/data_baseline.json`. Re-pin only for a deliberate, ledger-recorded change (E050 precedent).
- Optimizer determinism: `src/portfolio_opt.py` validates on problem constraints, not solver exit status (`tests/test_portfolio_opt.py`, ledger E049/E050).
- Always use `SEED=42`. Close-to-close is the v1.2.3 primary convention; overnight decomposition reported alongside.
- No separate linter; run `python3 -m py_compile` on changed Python files.
