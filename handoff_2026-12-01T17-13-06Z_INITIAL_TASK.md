# Agentic Work Session Handoff

**Timestamp:** 2026-12-01T17:13:06Z
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Project:** Quantitative Trading Public Research (2014–2026 US equities, futures, macro)

## Project Status
- Research phase complete (E001–E043)
- Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`
- Golden artifacts in `experiments/*.json` are canonical baselines

## Verification Commands (always use SEED=42)
```bash
# Fast convention-robustness check (~seconds)
make check

# Quick full verification (~8 min)
make verify-quick

# Extended verification (~21 min)
make verify-extended

# Full verification (~15 min)
make verify-full
```

## Key Conventions
- **Seed**: Always `SEED=42` for reproducibility
- **Convention**: Close-to-close primary (v1.2.3), overnight decomposition reported alongside
- **Data**: Cached parquet in `data/` (gitignored except pinned vintages)
- **Cache coverage**: Enforced invariant - all downloads must be pinned
- **Golden files**: `experiments/*.json` are committed artifacts; verification backs up/restores them
- **Never commit verification output** - restore with `run_all_verification.py --restore-only` if interrupted

## Recent Context
- E050 fix (exact KKT active-set enumeration) made E041/E042 bit-reproducible
- E029 fundamentals pinned in `data/fundamentals/` per `data/fundamentals_vintages.json`
- E030 16-ETF panel committed and golden re-pinned
- Optimizer validates on problem constraints, not solver exit status (ledger E049)

## Next Steps for New Session
1. Run `make check` to verify baseline integrity
2. Run `make verify-quick` for standard verification
3. Check `ledger/RESEARCH_LEDGER.md` for current strategy dispositions
4. Review any open issues in the ledger (E042 PARTIAL, E041 REJECTED, etc.)

## Important Files
- `AGENTS.md` - Project commands & conventions
- `ledger/RESEARCH_LEDGER.md` - Strategy dispositions & decisions
- `ledger/golden_baseline.json` - SHA-256 pinned artifact fingerprints
- `ledger/data_baseline.json` - Data cache SHA-256 pins
- `scripts/check_goldens_clean.py` - Working tree vs HEAD check
- `scripts/check_golden_baseline.py` - Committed artifacts vs pinned SHA-256
- `scripts/check_data_coverage.py` - Cache coverage enforcement

---
*This handoff was created automatically at session end. Update as needed.*
