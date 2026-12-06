# Agentic Work Session Handoff

**Timestamp**: 2026-12-06T03:32:36Z
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Project**: Quantitative Trading Public Research (2014–2026 US equities, futures, macro)

## Project State

- **Research Phase**: Complete (E001–E043)
- **Surviving Strategies**: Documented in `ledger/RESEARCH_LEDGER.md`
- **Golden Artifacts**: `experiments/*.json` (canonical baseline, pinned by SHA-256 in `ledger/golden_baseline.json`)
- **Data Cache**: Pinned vintages in `data/` (2026-10-12, 2026-10-11) and `data/fundamentals/` per `data/fundamentals_vintages.json`

## Verification Commands

```bash
# Fast convention-robustness check (~seconds)
SEED=42 bash scripts/check.sh
# or
make check

# Quick full verification (~8 min)
SEED=42 python3 run_all_verification.py
# or
make verify-quick

# Extended verification (~21 min, structural match)
SEED=42 python3 run_all_verification.py --extended
# or
make verify-extended

# Full verification (~15 min, E042 n_sim=50 + 96-config grid)
SEED=42 python3 run_all_verification.py --full
# or
make verify-full

# Convention robustness only (reads JSONs, no writes)
SEED=42 python3 verify_convention_robustness.py
# or
make verify
```

## Critical Integrity Notes

1. **Never leave verification half-finished** — it overwrites `experiments/*.json` and restores after. If interrupted, run `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`
2. **Golden baseline is pinned** — `scripts/check_golden_baseline.py` compares against `ledger/golden_baseline.json` SHA-256s. Never re-pin as side effect of verification.
3. **Cache coverage enforced** — `scripts/check_data_coverage.py` requires all driver data inputs to be committed and SHA-256 pinned in `ledger/data_baseline.json`
4. **Optimizer determinism** — `src/portfolio_opt.py` validates on problem constraints, not solver exit status (ledger E049). E050 exact active-set enumeration makes E041/E042 bit-reproducible.

## Key Files to Review

- `AGENTS.md` — Project commands & conventions
- `ledger/RESEARCH_LEDGER.md` — Experiment outcomes (E001–E043)
- `ledger/golden_baseline.json` — Pinned SHA-256 of canonical artifacts
- `ledger/data_baseline.json` — Pinned SHA-256 of data cache files
- `scripts/check.sh` — Fast validation pipeline
- `run_all_verification.py` — Full verification suite

## Next Session Suggestions

- Run `make check` to verify baseline integrity
- Run `make verify-quick` for full reproduction check
- Review `ledger/RESEARCH_LEDGER.md` for surviving strategy details
- Check `.verify_reports/VERIFICATION_EXTENDED_SUMMARY.json` if extended run was performed