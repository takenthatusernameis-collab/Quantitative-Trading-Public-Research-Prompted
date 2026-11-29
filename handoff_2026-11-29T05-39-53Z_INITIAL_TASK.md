# Agentic Work Session Handoff

**Timestamp**: 2026-11-29T11:00:29Z
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context
Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. All experiments pre-registered with falsification expectations and promotion gates. Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Quick Start Commands
```bash
# Convention-robustness check + template validation (~seconds, offline)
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

## Key Integrity Notes
- **Never leave verification half-finished**: The suite backs up `experiments/*.json` to `.verify_snapshot/` and restores after. If killed, recover with `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`
- **Golden baseline protection**: `scripts/check_golden_baseline.py` compares tracked artifacts to SHA-256 fingerprints in `ledger/golden_baseline.json`. Never re-pin as side effect of verification.
- **Cache coverage enforced**: All `data.download()` call sites must have committed parquet files matching SHA-256 in `ledger/data_baseline.json`. Run `python3 scripts/check_data_coverage.py --update` to add new inputs.
- **Seed**: Always use `SEED=42` for reproducibility.

## Current State
- Research phase complete (E001–E043)
- Ledger at `ledger/RESEARCH_LEDGER.md` documents surviving strategies
- Verification suite ready for execution
- All dependencies in `requirements.txt` (numpy, pandas, scipy, pyarrow, statsmodels, yfinance)

## Next Session Suggestions
1. Run `make check` to verify convention robustness
2. Run `make verify-quick` for full quick verification
3. Check `ledger/RESEARCH_LEDGER.md` for current strategy dispositions
4. Review any open items in the ledger (E042 PARTIAL, E041 REJECTED, etc.)

---
*Generated automatically for durable handoff between agentic sessions.*