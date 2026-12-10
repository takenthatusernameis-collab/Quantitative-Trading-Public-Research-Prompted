# Agentic Work Session Handoff

**Timestamp**: 2026-12-10T11:06:19Z
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context
Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Quick Start Commands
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

## Key Notes
- **Seed**: Always use `SEED=42` (walk-forward + placebo RNG)
- **Golden files**: `experiments/*.json` are committed artifacts. Verification suite backs them up before re-running and restores them afterward.
- **Do not commit verification output**: If a run is interrupted, restore before committing (`run_all_verification.py --restore-only` or `git checkout -- experiments/`)
- **Data**: Cached parquet in `data/` (gitignored except pinned 2026-10-12 and 2026-10-11 vintages)
- **Dependencies**: `pip install -r requirements.txt` (numpy, pandas, scipy, pyarrow, statsmodels, yfinance)

## Baseline Integrity
- Backup lives in repo-local `.verify_snapshot/` with `ACTIVE.json` marker
- `scripts/check_goldens_clean.py` fails when tracked artifacts under `experiments/` differ from HEAD or stale snapshot pending
- `scripts/check_golden_baseline.py` compares artifacts with SHA-256 pinned in `ledger/golden_baseline.json`
- Never re-pin as side effect of verification — committed golden is authoritative record

## Recent Status
- E041/E042 ill-conditioned-QP drift closed by E050 fix (exact KKT active-set enumeration, commit `72dc947`)
- E029 offline-reproducible since 2026-10-20 (fundamentals pinned in `data/fundamentals/`)
- E030 reproduces with 0 differences since 2026-10-20 (16-ETF panel committed)
- Cache coverage enforced invariant (ledger E048) via `scripts/check_data_coverage.py`

## Next Session Starting Point
Review `ledger/RESEARCH_LEDGER.md` for current disposition of all experiments (E001–E043). The research phase is complete; surviving validated strategies are documented there.