# Agentic Work Session Handoff

**Timestamp**: 2026-12-25T08-30-41Z
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Project**: Quantitative Trading Public Research (2014–2026 US equities, futures, macro)
**Previous handoff**: `handoff_2026-12-25T08-27-47Z_INITIAL_TASK.md` (superseded — this is the current one)

## Project State (verified this session)

- **Research phase**: COMPLETE (E001–E043). Surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`. Do not invent post-hoc experiments.
- **HEAD**: `dfa625310a2c93072fea2e7c436fde600e693751` (`chore(kilo): checkpoint agent session`) on `main`; `origin/main...HEAD` = `0  0` (synced).
- **Working tree**: clean (`git status --porcelain` empty).
- **No verification run in progress**: `.verify_snapshot/` and `.verify_reports/` are absent.
- **Baseline re-verified first-hand**: `scripts/check_golden_baseline.py` → `ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT`; `scripts/check_goldens_clean.py` → `ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD`; `scripts/check_data_coverage.py` → `ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED`.
- **Dependencies NOT installed in this runtime** (`pandas`/`numpy` missing). Run `pip install -r requirements.txt` before any driver/test. As a result, `SEED=42 bash scripts/check.sh` exits 1 only for environment reasons: 3 `tests.test_data_coverage` errors and 3 `tests.test_portfolio_opt` errors from missing modules. Every `FAIL …` line printed by `check.sh` is a deliberate negative fixture written to a temp dir by the guard self-tests (`experiments/d.json`, `d2.json`, `b.json`, `x.json`, `e2.json`, `badlist.json`, `data/panel.parquet`, `nope.json`, `pid 999999`, `experiments/e001.json`) — none exist in the repo or HEAD. `data/panel.parquet` is absent, untracked, not pinned, and unreferenced by any driver (documented in the ledger).

## Initial Task for Next Session

Install deps and run the fast gate first; do not start verification until it passes end-to-end:

```bash
pip install -r requirements.txt
SEED=42 bash scripts/check.sh
# or
make check
```

Expected outcome: all guard steps and self-tests pass. If it still exits 1, separate environment issues (`pandas`/`numpy` missing) from real drift; do not treat fixture `FAIL` lines as repo defects.

Then, in priority order:

1. **Run the full verification suite (the standing open item).**
   ```bash
   SEED=42 python3 run_all_verification.py --extended   # ~21 min
   # or full: SEED=42 python3 run_all_verification.py --full
   ```
   Report drift precisely from `.verify_reports/VERIFICATION_EXTENDED_SUMMARY.json` (driver/field/magnitude). Do NOT re-pin golden artifacts to silence drift — re-pinning is only warranted for a deliberate code change recorded in the ledger first (E050 precedent).
2. After the run, confirm `git status` is clean (the suite restores goldens; use `--restore-only` or `git checkout -- experiments/` if it dies).
3. Only if 1–2 are complete or declined: explicitly-requested pre-registered research only.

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

1. **Baseline integrity**: verification overwrites `experiments/*.json` and restores afterward. Never leave a run half-finished; recover with `--restore-only`.
2. **Cache coverage**: every `data.download()` must have a committed, SHA-256-pinned cache file (`scripts/check_data_coverage.py`). Unpinned input = live yfinance download, not bit-reproducible.
3. **Seed**: always `SEED=42` (walk-forward + placebo RNG).
4. **Convention**: close-to-close is v1.2.3 primary convention; overnight decomposition reported alongside every strategy.
5. **Optimizer determinism**: `src/portfolio_opt.py` validates on the problem's constraints, never solver exit status (ledger E049/E050; `tests/test_portfolio_opt.py`).

## Files to Know

| Path | Purpose |
|------|---------|
| `AGENTS.md` | Project commands & conventions |
| `ledger/RESEARCH_LEDGER.md` | Experiment history & dispositions (E001–E043) |
| `ledger/HANDOFF.md` | Standing session handoff (task list + invariants) |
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

This file is the current handoff; symlinks `handoff_CURRENT.md`, `handoff_NEXT_SESSION.md`, `handoff_NEXT.md`, `handoff_LATEST.md` point to it.
