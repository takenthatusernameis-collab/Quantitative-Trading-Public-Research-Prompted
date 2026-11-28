# Agentic Work Session Handoff

**Timestamp**: 2026-11-28T22:51:26Z
**Session ID**: Initial handoff created for next agentic session
**Project**: Quantitative-Trading-Public-Research-Prompted
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

---

## Project State Summary

**Research Phase**: Complete (E001–E043)
**Validated Strategies**: Documented in `ledger/RESEARCH_LEDGER.md`
**Current Status**: All experiments pre-registered with falsification expectations and promotion gates

---

## Key Commands for Next Session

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

---

## Important Baseline Integrity Notes

1. **`experiments/*.json`** are canonical research artifacts
2. Verification suite overwrites them during re-run and restores afterward
3. **Never leave a verification run half-finished** - it corrupts the baseline
4. Recovery: `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`
5. Golden baseline pinned in `ledger/golden_baseline.json` - do not re-pin without ledger entry

---

## Reproducibility Requirements

- **Seed**: Always use `SEED=42` (walk-forward + placebo RNG)
- **Data**: Cached parquet in `data/` (gitignored except pinned vintages)
- **Offline mode**: `QUANT_RESEARCH_OFFLINE=1` enforced during verification
- **Dependencies**: `pip install -r requirements.txt`

---

## Convention & Discipline

- **Pre-registration**: Every experiment has pre-registered JSON block with gates/falsification expectations
- **Multiple-testing**: Sensitivity grids are "reported, not gated"
- **Negative results**: Recorded honestly (REJECTED / PARTIAL) with evidence
- **Close-to-close** is v1.2.3 primary convention; overnight decomposition reported alongside

---

## Next Session Suggested Starting Points

1. Run `make check` to verify current state
2. Review `ledger/RESEARCH_LEDGER.md` for surviving validated strategies
3. Check for any pending verification runs that need restoration
4. Consider extending research with new pre-registered experiments (E044+)

---

*This handoff was created automatically to ensure continuity between agentic work sessions.*