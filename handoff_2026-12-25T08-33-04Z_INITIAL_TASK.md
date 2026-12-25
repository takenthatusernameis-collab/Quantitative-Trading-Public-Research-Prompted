# Agentic Work Session Handoff — Initial Task

**Timestamp**: 2026-12-25T08:33:04Z
**Supersedes**: `handoff_2026-12-25T08-30-41Z_INITIAL_TASK.md`
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Project**: Quantitative Trading Public Research (2014–2026 US equities, futures, macro)

## Project State (verified this session)

- **Research phase**: COMPLETE (E001–E043). Surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`. Do not invent post-hoc experiments.
- **HEAD**: `2f2c45e2c38f684e49af46059825b6ffa4fe043c` — `chore(kilo): checkpoint agent session` on `main`; `origin/main...HEAD` = `0 0` (synced).
- **Working tree**: clean apart from this handoff file and the alias repointings below; no source changes. The tracked `__pycache__/*.pyc` files that a check run rewrites were restored.
- **No verification in progress**: `.verify_snapshot/` and `.verify_reports/` are absent; no `run_all_verification.py` process is running.
- **Dependencies NOT installed** in this runtime (`pandas`/`numpy` missing). Run `pip install -r requirements.txt` before any driver/test.
- **Fast gate observed**: `SEED=42 bash scripts/check.sh` exits 1 only because of the missing deps (3 `tests.test_data_coverage` errors). Every `FAIL …` line it prints (`experiments/e001.json`, `d.json`, `d2.json`, `b.json`, `x.json`, `e2.json`, `badlist.json`, `data/panel.parquet`, `nope.json`, `pid 999999`, live pid 6831) is an expected negative/self-test fixture created in a temp dir by the guard test suites — not a repo defect. Do not "fix" those fixtures.
- **Tracked `.pyc` note**: running `check.sh` rewrites tracked `scripts/__pycache__/*.pyc`, `tests/__pycache__/*.pyc`, `src/__pycache__/*.pyc`, so `git status` can show them modified. Restore with `git checkout -- scripts/__pycache__ tests/__pycache__ src/__pycache__`; they are build artifacts, not source changes.
- **Current handoff aliases**: all generic `CURRENT`/`LATEST`/`NEXT`/`INITIAL_TASK`/`HANDOFF` aliases (with and without `.md`) resolve to this file, including `.handoff.md`. `ledger/HANDOFF.md` remains the standing long-lived doc (2026-12-24T21:56Z); this timestamped file is the current session handoff.

## Initial Task for Next Session

Do these in order. Stop as soon as you hit genuinely substantive work — that is real work, better than another handoff.

1. **Install deps and run the fast gate** (prerequisite):
   ```bash
   pip install -r requirements.txt
   SEED=42 bash scripts/check.sh
   # or
   make check
   ```
   Expected: all guard steps and self-tests pass. If it still exits 1, separate environment issues from real drift; do not treat fixture `FAIL` lines as repo defects.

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

- The repo has accumulated many handoff files/aliases. The canonical current set is the root symlinks updated above; the `.handoff/` mirror and stale `2026-11-12` aliases are legacy noise (cleanup is propose-only, task 3).
- This file and the alias updates are left in the working tree for the session checkpoint to commit; no commit was made explicitly (none was requested).
