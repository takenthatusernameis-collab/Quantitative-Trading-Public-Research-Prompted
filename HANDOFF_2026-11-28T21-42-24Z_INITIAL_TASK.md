# Handoff - Agentic Work Session

**Timestamp:** 2026-11-29T01:51:43Z
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Context
Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. All experiments are pre-registered with falsification expectations and promotion gates. **Research phase complete (E001–E043).** Surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`.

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

## Key Notes for Next Session
- Golden files in `experiments/*.json` are canonical research artifacts - verification overwrites and restores them
- **Never leave a verification run half-finished** - use `--restore-only` to recover if interrupted
- Seed is always `SEED=42` for reproducibility
- Data cached in `data/` (gitignored except pinned vintages)
- E029 fundamentals are separately pinned in `data/fundamentals/` per `data/fundamentals_vintages.json`
- Cache coverage is enforced invariant - `scripts/check_data_coverage.py` validates all download call sites
- Optimizer determinism fixed via E050 exact active-set enumeration (bit-reproducible across environments)

## Recent Verification Status
- All 18 extended drivers reproduce with 0 differences (measured 2026-11-23T05:17Z)
- E041/E042 ill-conditioned-QP drift closed by E050 fix
- E029 offline-reproducible since 2026-10-20
- E030 reproduces with 0 differences since 2026-10-20 (panel committed)

## CI / Automation
- CI gate template at `.github/workflow-templates/verification-gate.yml` (maintainer must create via GitHub UI)
- Local equivalents: `make check`, `make verify`, `make verify-full`