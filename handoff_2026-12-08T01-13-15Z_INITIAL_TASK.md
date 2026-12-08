# Agentic Work Session Handoff

**Timestamp**: 2026-12-08T01:13:15Z
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Project**: Quantitative Trading Public Research (2014–2026 US equities, futures, macro)

## Current State

- Research phase complete (E001–E043)
- Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`
- All experiments pre-registered with falsification expectations and promotion gates
- Verification suite available via `SEED=42 python3 run_all_verification.py` (quick/extended/full)
- Working tree is clean (no uncommitted changes)
- Latest handoff prior to this one: `handoff_2026-12-06T21-00-46Z_INITIAL_TASK.md`

## Quick Commands

```bash
# Fast convention-robustness check (~seconds, offline)
SEED=42 bash scripts/check.sh

# Quick full verification (~8 min)
SEED=42 python3 run_all_verification.py

# Extended verification (~21 min)
SEED=42 python3 run_all_verification.py --extended

# Full verification (~15 min)
SEED=42 python3 run_all_verification.py --full

# Recover golden artifacts after an interrupted verification run
SEED=42 python3 run_all_verification.py --restore-only
```

## Key Artifacts

- `experiments/*.json` - Canonical research artifacts (golden files)
- `ledger/RESEARCH_LEDGER.md` - Documented surviving strategies
- `ledger/golden_baseline.json` - SHA-256 pinned artifact fingerprints
- `data/vintages.json` - Pinned data cache vintages (2026-10-12)
- `data/fundamentals_vintages.json` - E029 fundamentals snapshot

## Important Notes

- **Never leave verification half-finished** - it overwrites `experiments/*.json` and restores after
- Recovery: `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`
- `scripts/check_goldens_clean.py` and `scripts/check_golden_baseline.py` guard baseline integrity
- Cache coverage is enforced: `scripts/check_data_coverage.py` validates all download call sites
- Convention: Close-to-close primary (v1.2.3), overnight decomposition reported alongside
- Seed: Always use `SEED=42` for reproducibility

## Initial Task for Next Session

1. Run `SEED=42 bash scripts/check.sh` to verify environment integrity
2. Check `ledger/RESEARCH_LEDGER.md` for current strategy dispositions
3. Run verification suite as needed (`verify-quick` recommended for iteration)
4. Any new experiments must be pre-registered with falsification expectations
5. If a verification run was interrupted, recover with `--restore-only` before committing
