# Agentic Work Session Handoff

**Timestamp**: 2026-11-30T14:06:59Z
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context
Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Quick Start Commands
```bash
# Fast convention-robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh

# Quick full verification (~8 min)
SEED=42 python3 run_all_verification.py

# Extended verification (~21 min)
SEED=42 python3 run_all_verification.py --extended

# Full verification (~15 min)
SEED=42 python3 run_all_verification.py --full

# Convention robustness only
SEED=42 python3 verify_convention_robustness.py
```

## Key Integrity Rules
- **Golden files**: `experiments/*.json` are canonical artifacts. Verification overwrites and restores them.
- **Never leave verification half-finished** — use `--restore-only` to recover if interrupted.
- **Seed**: Always use `SEED=42` for reproducibility.
- **Data**: Cached parquet in `data/` (gitignored except pinned vintages). Cache coverage is enforced invariant.

## Recent Verification Status (per ledger)
- E042 min-var confirmatory: PARTIAL
- E041 market-neutral portfolio: REJECTED
- E025 cointegration stat-arb: REJECTED
- E050 exact KKT active-set fix: landed (bit-reproducible E041/E042)

## Next Session Suggestions
- Run `make check` to verify baseline integrity before any changes
- Consider running `verify-quick` if baseline needs validation
- Check `ledger/RESEARCH_LEDGER.md` for surviving strategy details
- Review any new experiment ideas against pre-registration requirements