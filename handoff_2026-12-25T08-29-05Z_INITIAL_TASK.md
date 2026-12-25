# Agentic Work Session Handoff

**Timestamp**: 2026-12-25T08:29:05Z
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Project**: Quantitative-Trading-Public-Research-Prompted (2014–2026 US equities, futures, macro)
**Previous handoff**: `handoff_2026-12-25T08-27-47Z_INITIAL_TASK.md`

## Project State

- **Research phase**: COMPLETE (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`. Do not invent post-hoc experiments.
- **HEAD**: `ba138f4b` (chore(kilo): checkpoint agent session) on `main`; `git status --porcelain` empty; `origin/main...HEAD` = `0  0` (synced with origin).
- **Golden artifacts**: `experiments/*.json` are the canonical baseline, SHA-256 pinned in `ledger/golden_baseline.json`. `.verify_snapshot/` and `.verify_reports/` are absent (no run in progress).

## Initial Task for Next Session

Run the fast convention-robustness + golden-integrity gate first; do not proceed to experiment runs until it passes:

```bash
SEED=42 bash scripts/check.sh
# or
make check
```

This is the prerequisite gate (goldens clean vs HEAD, goldens match pinned baseline, data coverage pinned, portfolio_opt determinism test).

## Verification Commands

```bash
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

## Current Open Items

1. **Run the full verification suite** (the standing open item). Report any drift precisely (driver/field/magnitude via `.verify_reports/VERIFICATION_EXTENDED_SUMMARY.json`). Do NOT re-pin golden artifacts to silence drift — re-pinning is only warranted for a deliberate code change recorded in the ledger first.
2. If verification passes and the tree is clean, the repo is in a steady state. Propose (do not execute) the handoff cleanup: add `.gitignore` rules for `*_INITIAL_TASK.md` and the mirror dirs, then `git rm --cached` accumulated handoff files/alias symlinks. Surface to the user for explicit approval before executing.
3. Only if 1–2 are done or declined: explicitly-requested pre-registered research only.

## Critical Invariants (do not violate)

1. **Baseline integrity**: verification suite overwrites `experiments/*.json` during runs and restores afterward. Never leave a run half-finished; recover with `--restore-only`.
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
| `ledger/golden_baseline.json` | SHA-256 fingerprints of pinned golden artifacts |
| `ledger/data_baseline.json` | SHA-256 fingerprints of pinned data inputs |
| `experiments/*.json` | Canonical research artifacts (goldens) |
| `run_all_verification.py` | Verification orchestrator (`--extended`, `--full`, `--restore-only`) |
| `scripts/check.sh` | Fast offline gate (~seconds) |
| `scripts/check_goldens_clean.py` | Tracked artifacts match HEAD; stale `.verify_snapshot/` detection |
| `scripts/check_golden_baseline.py` | Artifacts match pinned SHA-256 baseline |
| `scripts/check_data_coverage.py` | Every `data.download()` has a pinned cache file |
| `src/portfolio_opt.py` | Tangency optimizer (E050 exact active-set enumeration) |
| `tests/test_portfolio_opt.py` | Pins optimizer determinism rule |
| `data/vintages.json` | Pinned data vintages (2026-10-12, 2026-10-11) |
| `data/fundamentals_vintages.json` | Pinned E029 fundamentals snapshot |
