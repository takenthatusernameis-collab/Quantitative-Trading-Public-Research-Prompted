# Agentic Work Session Handoff

**Timestamp:** 2026-11-29T15:06:43Z
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context

Quantitative Trading Research Project — Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Quick Commands Reference

```bash
# Fast convention-robustness check + template validation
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

## Key Artifacts

- **Golden files:** `experiments/*.json` (canonical research artifacts, never modified by verification)
- **Ledger:** `ledger/RESEARCH_LEDGER.md` (surviving validated strategies)
- **Data cache:** `data/` (gitignored except pinned vintages)
- **Verification snapshot:** `.verify_snapshot/` (gitignored, for recovery)

## Important Notes

- Always use `SEED=42` for reproducibility
- Never commit verification output — restore goldens with `run_all_verification.py --restore-only` if interrupted
- Baseline integrity: `scripts/check_golden_baseline.py` compares artifacts against SHA-256 fingerprints in `ledger/golden_baseline.json`
- Cache coverage is enforced: `scripts/check_data_coverage.py` validates all data inputs are pinned
- `experiments/*.json` are overwritten during verification runs and restored afterwards — never leave a run half-finished

## Next Steps for New Session

1. Run `make check` to verify environment and baseline integrity
2. Review `ledger/RESEARCH_LEDGER.md` for current strategy status
3. Consider running `make verify-quick` to validate current state
4. Check for any pending tasks or experiment drivers to execute
5. If a previous verification run was interrupted, recover with `SEED=42 python3 run_all_verification.py --restore-only`

---
*This handoff was created automatically at session start.*
