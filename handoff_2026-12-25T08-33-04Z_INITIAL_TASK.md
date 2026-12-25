# Agentic Work Session Handoff — Initial Task

**Timestamp**: 2026-12-25T15:56:34Z
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Project**: Quantitative Trading Public Research (2014–2026 US equities, futures, macro)

## Project State (verified this session)

- **Research phase**: COMPLETE (E001–E043). Surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`. Do not invent post-hoc experiments.
- **HEAD**: `e3ec062054d16cb93bbcb6527f1bb9b75f5ca4b6` on `main`; `origin/main...HEAD` = `0 0` (synced).
- **Working tree**: clean apart from this handoff file; no source changes.
- **No verification in progress**: `.verify_snapshot/` and `.verify_reports/` are absent; no `run_all_verification.py` process is running.
- **Dependencies NOT installed** in this runtime (`pandas`/`numpy` missing). Run `pip install -r requirements.txt` before any driver/test.
- **Fast gate**: `SEED=42 bash scripts/check.sh` — deps install first, then run. Any `FAIL …` lines pointing at temp fixtures (e.g. `experiments/e001.json`, `data/panel.parquet`, `pid 999999`, live pids) are expected negative/self-test fixtures, not repo defects; do not "fix" them.
- **Tracked `.pyc` note**: running `check.sh` can rewrite tracked `scripts/__pycache__/*.pyc`, `tests/__pycache__/*.pyc`, `src/__pycache__/*.pyc`, so `git status` can show them modified. Restore with `git checkout -- scripts/__pycache__ tests/__pycache__ src/__pycache__`; they are build artifacts, not source changes.
- **Current handoff alias**: `.handoff.md` is the current session handoff. `ledger/HANDOFF.md` remains the standing long-lived doc (2026-12-24T21:56Z).

## Initial Task for Next Session

Do these in order. Stop as soon as you hit genuinely substantive work — that is real work, better than another handoff.

1. **Install deps and run the fast gate** (prerequisite):
   ```bash
   pip install -r requirements.txt
   SEED=42 bash scripts/check.sh
   # or
   make check
   ```
   Expected: all guard steps and self-tests pass. Separate environment issues from real drift; do not treat fixture `FAIL` lines as repo defects.

2. **Run the full verification suite (the standing open item).**
   ```bash
   SEED=42 python3 run_all_verification.py --extended   # ~21 min
   # or full: SEED=42 python3 run_all_verification.py --full
   ```
   Report drift precisely from `.verify_reports/VERIFICATION_EXTENDED_SUMMARY.json` (driver/field/magnitude). Do NOT re-pin golden artifacts to silence drift — re-pinning is only warranted for a deliberate code change recorded in the ledger first (E050 precedent). After the run, confirm `git status` is clean; if the suite dies, recover with `--restore-only` or `git checkout -- experiments/`.

3. **Propose (do NOT execute) handoff cleanup.** Draft a plan to add `.gitignore` rules for `*_INITIAL_TASK.md` and the mirror dirs, then `git rm --cached` the accumulated handoffs/aliases. Surface to the user for explicit approval before executing.

4. **Only if 1–3 are done or declined:** explicitly-requested pre-registered research only.

## Verification Commands

```bash
# Fast offline gate (~seconds; needs deps for the test suite)
SEED=42 bash scripts/check.sh
# or
make check

# Quick full verification (~8 min): re-executes 8 drivers in block 5a
SEED=42 python3 run_all_verification.py
# or
make verify-quick

# Extended verification (~21 min): quick + remaining 18 committed drivers vs committed goldens
SEED=42 python3 run_all_verification.py --extended
# or
make verify-extended

# Full verification (~15 min): E042 n_sim=50 + 96-config sensitivity grid
SEED=42 python3 run_all_verification.py --full
# or
make verify-full

# Recover after an interrupted run
SEED=42 python3 run_all_verification.py --restore-only
# or
git checkout -- experiments/
```

## Critical Invariants (do not violate)

1. **Baseline integrity**: verification overwrites `experiments/*.json` and restores afterward. Never leave a run half-finished; recover with `--restore-only` or `git checkout -- experiments/`.
2. **Cache coverage**: every `data.download()` must have a committed, SHA-256-pinned cache file (`scripts/check_data_coverage.py`). Unpinned input = live yfinance download, not bit-reproducible.
3. **Seed**: always `SEED=42` (walk-forward + placebo RNG).
4. **Convention**: close-to-close is v1.2.3 primary convention; overnight decomposition reported alongside every strategy.
5. **Optimizer determinism**: `src/portfolio_opt.py` validates on the problem's constraints, never solver exit status (ledger E049/E050; `tests/test_portfolio_opt.py`).
6. **No re-pinning to silence drift**: re-pin only for a deliberate code change recorded in the ledger first (E050 precedent).
7. **Handoff cleanup is propose-only**: draft the plan, get explicit user approval, then execute.
8. **Do not commit verification output**: if a run is interrupted, restore the goldens before committing.

## Key Files

| Path | Purpose |
|------|---------|
| `AGENTS.md` | Project commands & conventions |
| `ledger/RESEARCH_LEDGER.md` | Experiment history & dispositions (E001–E043) |
| `ledger/HANDOFF.md` | Standing long-lived session handoff (2026-12-24T21:56Z) |
| `ledger/golden_baseline.json` | SHA-256 fingerprints of pinned golden artifacts (107) |
| `ledger/data_baseline.json` | SHA-256 fingerprints of pinned data inputs (35) |
| `experiments/*.json` | Canonical research artifacts (goldens) |
| `run_all_verification.py` | Verification orchestrator (`--extended`, `--full`, `--restore-only`) |
| `scripts/check.sh` | Fast offline gate (~seconds; needs deps for tests) |
| `scripts/check_goldens_clean.py` | Tracked artifacts match HEAD; stale `.verify_snapshot/` detection |
| `scripts/check_golden_baseline.py` | Artifacts match pinned SHA-256 baseline |
| `scripts/check_data_coverage.py` | Every `data.download()` has a pinned cache file |
| `src/portfolio_opt.py` | Tangency optimizer (E050 exact active-set enumeration) |
| `tests/test_portfolio_opt.py` | Pins optimizer determinism rule |
| `data/vintages.json` | Pinned data vintages (2026-10-12, 2026-10-11) |
| `data/fundamentals_vintages.json` | Pinned E029 fundamentals snapshot |

## Notes

- The repo has accumulated many handoff files/aliases. The canonical current set is the root `.handoff.md`; stale mirror/alias files are legacy noise (cleanup is propose-only, task 3).
- This file is left in the working tree for the session checkpoint to commit; no commit was made explicitly (none was requested).

## This Session (2026-12-25T15:56:34Z)

No substantive work was performed; state was read only. The working tree is clean apart from this timestamp refresh, and no verification is in progress. The Initial Task above (tasks 1–4) stands unchanged for the next session.
