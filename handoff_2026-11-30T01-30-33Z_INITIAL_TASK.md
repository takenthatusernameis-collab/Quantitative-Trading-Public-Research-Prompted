# Agentic Work Session Handoff

**Timestamp**: 2026-11-30T02:24:22Z
**Session ID**: Initial handoff created for next agentic work session
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context

This is an independent reproducible quantitative-strategy research project on 2014–2026 US equities, futures, and macro data. All experiments are pre-registered with falsification expectations and promotion gates. **Research phase complete (E001–E043)**. Surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`.

## Key Commands for Next Session

```bash
# Fast convention-robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh
#   or
make check

# Quick full verification (~8 min; 8 experiment drivers + batch_run + validate + E042 n_sim=2)
SEED=42 python3 run_all_verification.py
#   or
make verify-quick

# Extended verification (~21 min; quick + 18 more committed drivers, structural match)
SEED=42 python3 run_all_verification.py --extended
#   or
make verify-extended

# Full verification (~15 min; E042 n_sim=50 + 96-config sensitivity grid)
SEED=42 python3 run_all_verification.py --full
#   or
make verify-full
```

## Important Notes

- **Golden files**: `experiments/*.json` are canonical research artifacts. The verification suite overwrites them while re-running and restores them afterwards.
- **Never leave a verification run half-finished** — it must be completed or restored with `--restore-only`.
- **Seed**: Always use `SEED=42` for reproducibility.
- **Data**: Cached parquet in `data/` (gitignored except pinned vintages).
- **Dependencies**: `pip install -r requirements.txt` (numpy, pandas, scipy, pyarrow, statsmodels, yfinance).

## Next Steps for New Session

1. Run `make check` to verify convention robustness and baseline integrity
2. Run `make verify-quick` for quick full verification
3. Check `ledger/RESEARCH_LEDGER.md` for current research status
4. Review any open issues or tasks from previous sessions

## Files to Reference

- `AGENTS.md` — Project commands & conventions (this file's parent)
- `ledger/RESEARCH_LEDGER.md` — Surviving validated strategies
- `ledger/golden_baseline.json` — SHA-256 fingerprints for golden artifacts
- `scripts/check.sh` — Fast convention-robustness check
- `run_all_verification.py` — Main verification suite

---
*This handoff was created automatically to ensure continuity between agentic work sessions.*