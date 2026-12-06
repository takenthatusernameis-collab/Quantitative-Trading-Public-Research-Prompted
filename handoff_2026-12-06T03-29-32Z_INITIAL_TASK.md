# Agentic Work Session Handoff

**Timestamp**: 2026-12-06T03:29:32Z
**Session ID**: Initial handoff for next agentic session
**Project**: Quantitative-Trading-Public-Research-Prompted

## Project State Summary

This is an independent reproducible quantitative-strategy research project on 2014–2026 US equities, futures, and macro data. Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Key Commands for Next Session

```bash
# Fast convention-robustness check + template validation (~seconds, offline)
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

# Full verification (~15 min; E042 n_sim=50 + 96-config sensitivity grid)
SEED=42 python3 run_all_verification.py --full
# or
make verify-full
```

## Critical Baseline Integrity Notes

- **`experiments/*.json` are canonical research artifacts** — verification suite overwrites them during re-run and restores afterward
- **Never leave a verification run half-finished** — use `--restore-only` to recover if interrupted
- **Golden baseline pinned in `ledger/golden_baseline.json`** — do not re-pin without ledger entry
- **Cache coverage enforced** — `scripts/check_data_coverage.py` validates all data inputs
