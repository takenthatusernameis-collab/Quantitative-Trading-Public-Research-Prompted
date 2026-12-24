# Agentic Work Session Handoff — 2026-12-24T21:56:00Z

**Timestamp**: 2026-12-24T21:56:00Z
**HEAD**: `745b727fbdc530e13d767e161fb389dfeba9a765` on `main` (== `origin/main`, `0  0`)
**Project**: Quantitative-Trading-Public-Research-Prompted
**Research phase**: COMPLETE (E001–E043). Surviving validated strategies in `ledger/RESEARCH_LEDGER.md`.

---

## READ THIS FIRST

This repo's research phase is closed. Do not invent post-hoc experiments. The standing open item is the full verification suite. Do not re-pin golden artifacts to silence drift — re-pinning is only warranted for a deliberate code change recorded in the ledger first.

---

## Verified state (this session)

- `git status --porcelain` clean (no tracked source change)
- `git rev-list --left-right --count origin/main...HEAD` = `0  0` (synced with origin)
- `.verify_snapshot/` absent, `.verify_reports/` absent (no run in progress)

Deps are NOT provisioned (`pip install -r requirements.txt` needed to run verification).

---

## Prioritized task list for the next session

Do these in order. Stop as soon as you hit genuinely substantive work — that is real work, better than another handoff.

1. **Run the full verification suite (the actual open item).**
   ```bash
   pip install -r requirements.txt   # deps are not provisioned
   SEED=42 python3 run_all_verification.py --extended   # ~21 min
   ```
   Report drift precisely (`.verify_reports/VERIFICATION_EXTENDED_SUMMARY.json`). If any driver drifts, name driver/field/magnitude — do NOT re-pin to silence it.
   After the run confirm `git status` is clean (the suite restores goldens; use `--restore-only` if it dies).

2. **Address E049 E041/E042 ill-conditioned-QP drift** if still present after step 1.
   Root-cause it; do not re-pin the artifacts (E050 exact active-set enumeration made them bit-reproducible).

3. **Propose (do NOT execute) the handoff cleanup.**
   Draft a plan to add `.gitignore` rules for `*_INITIAL_TASK.md` and the mirror dirs, then `git rm --cached` the accumulated handoff files/alias symlinks. Surface to the user for explicit approval before executing.

4. **Only if 1–3 are done or declined:** explicitly-requested pre-registered research only.

---

## Critical invariants (do not violate)

1. **Baseline integrity**: verification suite overwrites `experiments/*.json` during runs and restores afterward. Never leave a run half-finished. Recover with `SEED=42 python3 run_all_verification.py --restore-only`.
2. **Cache coverage**: every `data.download()` must have a committed, SHA-256-pinned cache file (`scripts/check_data_coverage.py`). Unpinned input = live yfinance download, not bit-reproducible.
3. **Convention**: close-to-close is v1.2.3 primary; overnight decomposition reported alongside.
4. **Seed**: always `SEED=42` (walk-forward + placebo RNG).
5. **Optimizer determinism**: `src/portfolio_opt.py` validates on problem constraints, never solver exit status (ledger E049/E050).

---

## Key file map

| Path | Purpose |
|------|---------|
| `ledger/RESEARCH_LEDGER.md` | Experiment history, dispositions (E001–E043) |
| `ledger/golden_baseline.json` | SHA-256 fingerprints of pinned golden artifacts |
| `experiments/*.json` | Canonical research artifacts (goldens) |
| `run_all_verification.py` | Verification orchestrator (`--extended`, `--full`, `--restore-only`) |
| `scripts/check.sh` | Fast offline gate (`check_goldens_clean` + `check_golden_baseline` + `check_data_coverage` + `portfolio_opt` tests) |
| `scripts/check_goldens_clean.py` | Tracked artifacts match HEAD; detects stale `.verify_snapshot/` |
| `scripts/check_golden_baseline.py` | Artifacts match pinned SHA-256 baseline |
| `scripts/check_data_coverage.py` | Every `data.download()` has a pinned cache file |
| `src/portfolio_opt.py` | Tangency optimizer (E050 exact active-set enumeration) |
| `data/vintages.json` | Pinned data vintages (2026-10-12, 2026-10-11) |
| `data/fundamentals_vintages.json` | Pinned E029 fundamentals snapshot |

---

## Quick reference

```bash
# Fast offline gate (~seconds)
SEED=42 bash scripts/check.sh

# Full verification suites
SEED=42 python3 run_all_verification.py --extended   # ~21 min
SEED=42 python3 run_all_verification.py --full       # ~15 min

# Recover from interrupted run
SEED=42 python3 run_all_verification.py --restore-only
```
