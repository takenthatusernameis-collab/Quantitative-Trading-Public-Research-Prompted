# Agentic Work Session Handoff

**Timestamp**: 2026-12-04T08:19:43Z
**Session**: Quantitative Trading Research Repository
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Status

**Research Phase**: COMPLETE (E001–E043)
**Surviving Validated Strategies**: Documented in `ledger/RESEARCH_LEDGER.md`

## Quick Start Commands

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

# Full verification (~15 min)
SEED=42 python3 run_all_verification.py --full
# or
make verify-full
```

## Key Artifacts

- **Golden files**: `experiments/*.json` (canonical research artifacts)
- **Data cache**: `data/` (gitignored except pinned 2026-10-12/2026-10-11 vintages)
- **Fundamentals**: `data/fundamentals/` (pinned per `data/fundamentals_vintages.json`)
- **Ledger**: `ledger/RESEARCH_LEDGER.md` (surviving strategies)
- **Golden baseline**: `ledger/golden_baseline.json` (SHA-256 fingerprints)
- **Data baseline**: `ledger/data_baseline.json` (SHA-256 for cache files)

## Critical Rules

1. **Never leave verification half-finished** - it overwrites `experiments/*.json` and restores after
2. **Recovery**: `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`
3. **Never re-pin goldens** to silence tolerance violations - only for deliberate code changes recorded in ledger
4. **Cache coverage is invariant** - all `data.download()` calls must have pinned cache files
5. **SEED=42** always for reproducibility

## Verification Suite Notes

- `verify-quick`: 8 drivers (E012, E023, E024, E027, E035, E037, E039, E042-lead)
- `verify-extended`: +18 more drivers, structural match with numeric_tol=1e-4
- `--extended` writes `.verify_reports/VERIFICATION_EXTENDED_SUMMARY.json` (gitignored)
- All 18 extended drivers reproduce with 0 differences (measured 2026-11-23T05:17Z)

## Recent Fixes (Ledger Entries)

- **E049**: Optimizer determinism - SLSQP status-gating removed, validated on constraints
- **E050**: Exact KKT active-set enumeration for tangency solver - bit-reproducible artifacts
- **E045/E029**: E029 offline-reproducible since 2026-10-20 (fundamentals pinned)
- **E048**: E030 offline-reproducible since 2026-10-20 (16-ETF panel committed)

## Next Steps for New Session

1. Run `SEED=42 bash scripts/check.sh` to verify environment integrity
2. Check `ledger/RESEARCH_LEDGER.md` for current strategy dispositions
3. Use `make verify-quick` for fast validation before any changes
4. Any new experiment requires pre-registration with gates/falsification expectations

## Repository Structure

```
├── experiments/          # Golden JSON artifacts (committed)
├── data/                 # Parquet cache (gitignored, except vintages)
├── src/                  # Core library code
├── ledger/               # RESEARCH_LEDGER.md, golden_baseline.json, data_baseline.json
├── scripts/              # Verification, check, coverage scripts
└── tests/                # Portfolio optimizer tests
```

---
*This handoff was created automatically at session start. Update as work progresses.*
