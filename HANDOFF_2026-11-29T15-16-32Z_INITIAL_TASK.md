# Agentic Work Session Handoff

**Timestamp**: 2026-11-29T16:19:14Z
**Session ID**: Initial handoff created for next agentic session
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context

This is an independent reproducible quantitative-strategy research project on 2014–2026 US equities, futures, and macro data. All experiments are pre-registered with falsification expectations and promotion gates. Research phase complete (E001–E043). Surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`.

## Quick Commands Reference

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

## Key Project Conventions

- **Seed**: Always use `SEED=42` (walk-forward + placebo RNG)
- **Convention**: Close-to-close is the v1.2.3 primary convention. Overnight decomposition reported alongside for every strategy.
- **Golden files**: `experiments/*.json` are committed artifacts. Verification suite backs them up before re-running and restores them afterward.
- **Data**: Cached parquet in `data/` (gitignored except pinned 2026-10-12 and 2026-10-11 vintages)
- **Dependencies**: `pip install -r requirements.txt` (numpy, pandas, scipy, pyarrow, statsmodels, yfinance)

## Critical Baseline Integrity Notes

- The backup lives in repo-local `.verify_snapshot/` with `ACTIVE.json` marker
- `scripts/check_goldens_clean.py` fails when tracked artifacts under `experiments/` differ from HEAD or when stale snapshot is pending
- Recovery: `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout -- experiments/`)
- `scripts/check_golden_baseline.py` compares every tracked artifact with SHA-256 fingerprint pinned in `ledger/golden_baseline.json`
- Never re-pin as side effect of running verification suite — committed golden is authoritative record

## Next Session Starting Points

1. Run `SEED=42 bash scripts/check.sh` to verify current state
2. Check `ledger/RESEARCH_LEDGER.md` for surviving validated strategies
3. Review any open items in the ledger (E045, E048, E049, E050 entries)
4. Consider running `make verify-quick` for full verification if baseline is clean

## Important Files to Reference

- `AGENTS.md` - Project commands & conventions (this file's source)
- `ledger/RESEARCH_LEDGER.md` - Validated strategies documentation
- `ledger/golden_baseline.json` - SHA-256 fingerprints of canonical artifacts
- `ledger/data_baseline.json` - SHA-256 fingerprints of data cache entries
- `scripts/check.sh` - Fast convention-robustness check
- `run_all_verification.py` - Main verification suite
- `src/batch_run.py`, `src/validate.py` - Core experiment runners
- `experiments/run_e*.py` - Individual experiment drivers

---

*This handoff was created automatically to provide durable context for the next agentic work session.*