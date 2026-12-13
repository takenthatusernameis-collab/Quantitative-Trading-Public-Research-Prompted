# Agentic Work Session Handoff

**Timestamp**: 2026-12-13T21:04:49Z
**Project**: Quantitative-Trading-Public-Research-Prompted
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Status

- **Research Phase**: Complete (E001–E043)
- **Validated Strategies**: Documented in `ledger/RESEARCH_LEDGER.md`
- **Current State**: Ready for verification/reproduction runs

## Quick Commands Reference

```bash
# Fast convention-robustness check (~seconds, offline)
SEED=42 bash scripts/check.sh
# or
make check

# Quick full verification (~8 min)
SEED=42 python3 run_all_verification.py
# or
make verify-quick

# Extended verification (~21 min)
SEED=42 python3 run_all_verification.py --extended
# or
make verify-extended

# Full verification (~15 min)
SEED=42 python3 run_all_verification.py --full
# or
make verify-full
```

## Key Notes for Next Session

1. **Golden Artifacts**: `experiments/*.json` are canonical baselines. Verification overwrites and restores them.
2. **Recovery**: If verification interrupted, use `SEED=42 python3 run_all_verification.py --restore-only`
3. **Seed**: Always use `SEED=42` for reproducibility
4. **Data**: Cached in `data/` (gitignored except pinned vintages)
5. **Dependencies**: `pip install -r requirements.txt`

## Integrity Guards Active

- `scripts/check_goldens_clean.py` - detects working tree vs HEAD mismatches
- `scripts/check_golden_baseline.py` - compares artifacts against pinned SHA-256 in `ledger/golden_baseline.json`
- `scripts/check_data_coverage.py` - enforces cache coverage invariant

## Last Verification Status

Run `scripts/check.sh` to verify current baseline integrity before starting new work.