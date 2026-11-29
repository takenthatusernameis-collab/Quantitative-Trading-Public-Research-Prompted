# Agentic Work Session Handoff

**Timestamp:** 2026-11-29T03:40:22Z
**Session:** Initial handoff for next agentic work session
**Project:** Quantitative Trading Public Research (2014–2026 US equities, futures, macro)

## Project State

- **Research Phase:** Complete (E001–E043)
- **Surviving Validated Strategies:** Documented in `ledger/RESEARCH_LEDGER.md`
- **Golden Artifacts:** `experiments/*.json` (canonical baselines, pinned in `ledger/golden_baseline.json`)
- **Data Cache:** `data/` (gitignored except pinned vintages 2026-10-12 and 2026-10-11)
- **E029 Fundamentals:** Pinned in `data/fundamentals/` per `data/fundamentals_vintages.json`

## Key Verification Commands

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

# Convention robustness only (reads JSONs, no writes)
SEED=42 python3 verify_convention_robustness.py
#   or
make verify
```

## Individual Experiment Commands

```bash
SEED=42 python3 src/batch_run.py --universe large_liquid
SEED=42 python3 src/validate.py  --universe large_liquid
SEED=42 python3 experiments/run_e025.py    # cointegration stat-arb (REJECTED)
SEED=42 python3 experiments/run_e041.py    # market-neutral portfolio (REJECTED)
SEED=42 python3 experiments/run_e042.py --n-sim 50  # min-var confirmatory (PARTIAL)
```

## Critical Integrity Rules (from AGENTS.md)

1. **Never leave verification half-finished** — `run_all_verification.py` backs up goldens to `.verify_snapshot/` with `ACTIVE.json` marker. If killed, recover with `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`

2. **Golden baseline protection** — `scripts/check_goldens_clean.py` and `scripts/check_golden_baseline.py` (both in `scripts/check.sh`) guard against accidental baseline replacement. Fix mismatches **before** committing.

3. **Cache coverage invariant** — `scripts/check_data_coverage.py` requires every `data.download()` call site to have a committed, SHA-256-pinned cache file. Unpinned inputs fail hard under `QUANT_RESEARCH_OFFLINE=1`.

4. **Optimizer determinism** — `src/portfolio_opt.py` validates on problem constraints, not solver exit status (ledger E049). E050 exact active-set enumeration made E041/E042 bit-reproducible (0 differences measured 2026-11-23).

5. **Do not re-pin to silence tolerance violations** — Only re-pin (`python3 scripts/check_golden_baseline.py --update`) for deliberate code changes recorded in ledger first (E050 precedent).

## Current Status

- All 18 extended drivers reproduce with 0 differences (measured 2026-11-23T05:17Z, numpy 2.5.4, scipy 1.18.1)
- E029, E030, E041, E042 are bit-reproducible
- No outstanding drift or tolerance violations

## Next Steps for New Session

1. Run `make check` to verify environment integrity
2. Run `make verify-quick` for fast validation
3. Check `ledger/RESEARCH_LEDGER.md` for current strategy dispositions
4. Any new experiments must follow pre-registration protocol with falsification expectations

---
*This handoff was created automatically at session start. Update as work progresses.*