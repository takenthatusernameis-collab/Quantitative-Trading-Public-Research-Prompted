# Agentic Work Session Handoff

**Timestamp**: 2026-12-13T20:38:26Z
**Session ID**: Initial handoff for next agentic work session
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Status

**Quantitative Trading Research Repository** — Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data.

**Research Phase**: Complete (E001–E043)
**Surviving Validated Strategies**: Documented in `ledger/RESEARCH_LEDGER.md`

## Quick Commands Reference

```bash
# Fast convention-robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh
# or
make check

# Quick full verification (~8 min; 8 experiment drivers + batch_run + validate + E042 n_sim=2)
SEED=42 python3 run_all_verification.py
# or
make verify-quick

# Extended verification (~21 min; quick + 18 more committed drivers, structural match)
SEED=42 python3 run_all_verification.py --extended
# or
make verify-extended

# Full verification (~15 min; E042 n_sim=50 + 96-config sensitivity grid)
SEED=42 python3 run_all_verification.py --full
# or
make verify-full

# Convention robustness only (reads JSONs, no writes)
SEED=42 python3 verify_convention_robustness.py
# or
make verify

# Skip slow batch/regression steps (convention only)
SEED=42 python3 run_all_verification.py --skip-slow

# Recover golden artifacts after interrupted verification
SEED=42 python3 run_all_verification.py --restore-only
```

## Key Integrity Rules

1. **Golden files** (`experiments/*.json`) are canonical artifacts — verification suite backs them up and restores them
2. **Never leave verification half-finished** — use `--restore-only` if interrupted
3. **Seed**: Always use `SEED=42` for reproducibility
4. **Data cache**: Pinned vintages in `data/` (gitignored except 2026-10-11/2026-10-12 vintages)
5. **Baseline integrity**: `scripts/check_golden_baseline.py` compares artifacts against SHA-256 in `ledger/golden_baseline.json`

## Recent Verification Status (as of 2026-11-23T05:17Z)

- **All 18 extended drivers reproduce with 0 differences** (numeric_tol=1e-4)
- E029: Offline-reproducible since 2026-10-20 (fundamentals pinned)
- E030: Reproduces with 0 differences since 2026-10-20 (16-ETF panel committed)
- E041/E042: Bit-reproducible via E050 exact active-set enumeration fix (commit 72dc947)

## Next Session Suggestions

- Run `make check` to verify current state
- Run `make verify-quick` for fast validation
- Check `ledger/RESEARCH_LEDGER.md` for surviving strategies and their statuses
- Review `scripts/check_golden_baseline.py` if any golden file changes are contemplated

---

*This handoff was created automatically at session initialization.*
