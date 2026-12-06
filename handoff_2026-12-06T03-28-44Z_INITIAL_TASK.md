# Agentic Work Session Handoff

**Timestamp**: 2026-12-06T03:28:44Z
**Session ID**: Initial handoff for next agentic session
**Project**: Quantitative-Trading-Public-Research-Prompted
**Branch**: main
**Working tree**: clean (no uncommitted changes)

## Project State Summary

Independent reproducible quantitative-strategy research project on 2014–2026 US equities, futures, and macro data. Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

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

# Full verification (~15 min; E042 n_sim=50 + 96-config sensitivity grid)
SEED=42 python3 run_all_verification.py --full
# or
make verify-full
```

## Critical Baseline Integrity Notes

- **`experiments/*.json` are canonical research artifacts** — verification suite overwrites them during re-run and restores afterward
- **Never leave a verification run half-finished** — use `--restore-only` to recover if interrupted
- **Golden baseline pinned in `ledger/golden_baseline.json`** — do not re-pin without ledger entry
- **Cache coverage enforced** — `scripts/check_data_coverage.py` validates all data inputs
- Always use `SEED=42` (walk-forward + placebo RNG)
- No separate linter; run `python3 -m py_compile` on changed files

## Current Status

- Research phase: **COMPLETE** (E001–E043)
- Verified strategies: Documented in `ledger/RESEARCH_LEDGER.md`
- Reproducibility: SEED=42 enforced across all experiments
- Data: Pinned vintages in `data/` (2026-10-12, 2026-10-11), fundamentals in `data/fundamentals/`
- Working tree: clean

## Next Steps for New Session

1. Run `make check` to verify convention robustness
2. Run `make verify-quick` for fast verification
3. Check `ledger/RESEARCH_LEDGER.md` for current strategy dispositions
4. Any new experiments require pre-registration with falsification expectations

## Important Files

- `AGENTS.md` — Project commands & conventions
- `ledger/RESEARCH_LEDGER.md` — Validated strategy dispositions
- `ledger/golden_baseline.json` — SHA-256 pinned artifact fingerprints
- `data/vintages.json` — Pinned data cache vintages
- `data/fundamentals_vintages.json` — Pinned fundamentals snapshot

---

*This handoff was created automatically at session start. Update as needed during work.*
