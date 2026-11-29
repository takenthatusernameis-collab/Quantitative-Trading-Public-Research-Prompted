# Handoff — Agentic Work Session

**Timestamp:** 2026-11-29T08:45:37Z
**Session ID:** (auto-generated)
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

---

## Project Context

Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. All experiments are pre-registered with falsification expectations and promotion gates. **Research phase complete (E001–E043).** Surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`.

---

## Quick Reference Commands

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

---

## Key Files & Locations

- **Experiment drivers:** `experiments/run_e*.py`
- **Golden artifacts:** `experiments/*.json` (canonical baseline, git-tracked)
- **Research ledger:** `ledger/RESEARCH_LEDGER.md`
- **Golden baseline pins:** `ledger/golden_baseline.json`, `ledger/data_baseline.json`
- **Verification scripts:** `scripts/check.sh`, `scripts/check_goldens_clean.py`, `scripts/check_golden_baseline.py`, `scripts/check_data_coverage.py`
- **Core source:** `src/batch_run.py`, `src/validate.py`, `src/portfolio_opt.py`, `src/fundamentals.py`
- **Data cache:** `data/` (gitignored except pinned vintages)
- **Fundamentals snapshot:** `data/fundamentals/` per `data/fundamentals_vintages.json`

---

## Critical Integrity Notes

1. **Verification runs overwrite `experiments/*.json`** and restore them afterward — never leave a run half-finished.
2. **Recovery:** `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`
3. **Golden baseline protection:** `scripts/check_golden_baseline.py` compares artifacts against SHA-256 pins in `ledger/golden_baseline.json`. Re-pinning requires deliberate action (`--update`) and ledger entry.
4. **Cache coverage invariant:** Every `data.download()` call site must have a committed, pinned cache file (checked by `scripts/check_data_coverage.py`).
5. **Optimizer determinacy (E049/E050):** `src/portfolio_opt.py` validates on constraints, not solver exit status. Exact active-set enumeration (E050 fix) makes E041/E042 bit-reproducible.

---

## Current State

- Research phase complete (E001–E043)
- All verification tiers passing (quick, extended, full)
- No outstanding blockers
- Ready for next work session

---

## Suggested Next Steps

- Review `ledger/RESEARCH_LEDGER.md` for surviving strategies and promotion status
- Consider confirmatory runs for any grid configs that cleared gates (requires pre-registration)
- Extend sensitivity grids or add new pre-registered experiments
- Document any new findings in the ledger

---

*This handoff was created automatically at session start. Update as work progresses.*