# Agentic Work Session Handoff

**Timestamp**: 2026-11-30T06:35:54Z
**Session ID**: Initial handoff
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context
Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Quick Commands
```bash
# Fast convention-robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh

# Quick full verification (~8 min)
SEED=42 python3 run_all_verification.py

# Extended verification (~21 min)
SEED=42 python3 run_all_verification.py --extended

# Full verification (~15 min)
SEED=42 python3 run_all_verification.py --full
```

## Key Artifacts
- **Golden files**: `experiments/*.json` (committed canonical baselines)
- **Ledger**: `ledger/RESEARCH_LEDGER.md` (validated strategies)
- **Data cache**: `data/` (gitignored parquet, pinned vintages in `data/vintages.json`)
- **Fundamentals**: `data/fundamentals/` (pinned for E029 offline reproducibility)

## Verification Integrity Rules
1. Never leave a verification run half-finished — goldens are backed up to `.verify_snapshot/` and restored after
2. Run `scripts/check.sh` before committing — it validates goldens match HEAD and checks golden baseline SHA-256s
3. If `check.sh` reports mismatch, fix before committing (do not capture verification output as new baseline)
4. Recovery: `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`

## Reproducibility
- **Seed**: Always `SEED=42`
- **Convention**: Close-to-close primary (v1.2.3), overnight decomposition reported alongside
- **Dependencies**: `pip install -r requirements.txt` (cvxpy/cvxopt optional)

## Recent Status (2026-11-23)
- All 18 extended drivers reproduce with 0 differences (numeric_tol=1e-4)
- E041/E042 bit-reproducible via E050 exact active-set enumeration fix
- E029, E030 offline-reproducible with pinned data
- Cache coverage enforced via `scripts/check_data_coverage.py`

## Next Session Starting Point
Run `SEED=42 bash scripts/check.sh` to verify environment integrity before any work.