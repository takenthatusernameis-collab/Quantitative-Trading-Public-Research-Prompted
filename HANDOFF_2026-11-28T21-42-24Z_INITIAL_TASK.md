# Agentic Work Session Handoff

**Timestamp**: 2026-11-29T00:52:41Z
**Project**: Quantitative-Trading-Public-Research-Prompted
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Status
- Research phase complete (E001–E043)
- Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`
- All experiments pre-registered with falsification expectations and promotion gates

## Verification Commands (SEED=42 required)
```bash
# Fast convention-robustness check (~seconds, offline)
make check

# Quick full verification (~8 min)
make verify-quick

# Extended verification (~21 min)
make verify-extended

# Full verification (~15 min)
make verify-full
```

## Key Artifacts
- **Golden files**: `experiments/*.json` (canonical research artifacts)
- **Data**: Cached parquet in `data/` (gitignored except pinned vintages)
- **Ledger**: `ledger/RESEARCH_LEDGER.md` (documented surviving strategies)
- **Golden baseline**: `ledger/golden_baseline.json` (SHA-256 fingerprints)

## Important Notes
- Never leave a verification run half-finished (overwrites golden files)
- Recovery: `SEED=42 python3 run_all_verification.py --restore-only`
- Convention: Close-to-close is v1.2.3 primary; overnight decomposition reported alongside
- Dependencies: `pip install -r requirements.txt`

## Next Steps
- Review `ledger/RESEARCH_LEDGER.md` for current strategy dispositions
- Run `make check` to verify baseline integrity before any changes
- Consult AGENTS.md for full project conventions and commands