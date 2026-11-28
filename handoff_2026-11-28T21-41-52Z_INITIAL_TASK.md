# Agentic Work Session Handoff

**Timestamp**: 2026-11-28T21:41:52Z
**Session ID**: Initial handoff for next agentic work session
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

---

## Project Context

This is an independent reproducible quantitative-strategy research project on 2014–2026 US equities, futures, and macro data. All experiments are pre-registered with falsification expectations and promotion gates.

**Research Phase**: Complete (E001–E043)
**Surviving validated strategies**: Documented in `ledger/RESEARCH_LEDGER.md`

---

## Key Commands for Next Session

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

---

## Important Baseline Integrity Notes

- `experiments/*.json` are canonical research artifacts
- Verification suite overwrites them during re-run and restores afterward
- **Never leave a verification run half-finished** — it must complete or be restored
- Recovery: `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`
- Golden baseline pinned in `ledger/golden_baseline.json` — never re-pin as side effect of verification

---

## Reproducibility Requirements

- **Seed**: Always use `SEED=42` (walk-forward + placebo RNG)
- **Data**: Cached parquet in `data/` (gitignored except pinned vintages)
- **Offline mode**: `QUANT_RESEARCH_OFFLINE=1` enforced during verification
- **Dependencies**: `pip install -r requirements.txt`

---

## Current State

- No active verification run in progress
- Golden artifacts should match `ledger/golden_baseline.json`
- Run `scripts/check.sh` to verify baseline integrity before starting work

---

## Next Steps for New Session

1. Run `SEED=42 bash scripts/check.sh` to verify baseline integrity
2. Check `ledger/RESEARCH_LEDGER.md` for current experiment dispositions
3. Review any open issues or planned work in the repository
4. Proceed with intended research/verification tasks

---

*This handoff was created automatically at session initialization.*
