# Handoff — Agentic Work Session

**Timestamp:** 2026-12-02T11:52:29Z
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Project:** Quantitative Trading Public Research (2014–2026 US equities, futures, macro)

---

## Project Status

**Research phase complete (E001–E043).** Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Quick Commands Reference

| Command | Purpose |
|---------|---------|
| `SEED=42 bash scripts/check.sh` | Fast convention-robustness check (~seconds) |
| `SEED=42 python3 run_all_verification.py` | Quick verification (~8 min, 8 drivers) |
| `SEED=42 python3 run_all_verification.py --extended` | Extended verification (~21 min, 26 drivers) |
| `SEED=42 python3 run_all_verification.py --full` | Full verification (~15 min, n_sim=50 + sensitivity) |
| `SEED=42 python3 run_all_verification.py --restore-only` | Recover golden artifacts after interrupted run |

## Key Integrity Notes

- **Golden files:** `experiments/*.json` are canonical artifacts. Verification overwrites and restores them — never leave a run half-finished.
- **Baseline protection:** `scripts/check_golden_baseline.py` compares tracked artifacts against SHA-256 fingerprints in `ledger/golden_baseline.json`. Re-pinning requires explicit `--update` and ledger entry.
- **Data cache:** Pinned vintages in `data/vintages.json` and `data/fundamentals_vintages.json`. Cache coverage enforced by `scripts/check_data_coverage.py`.
- **Optimizer determinism:** E050 fix (exact KKT active-set enumeration) makes E041/E042 bit-reproducible. Do not re-pin to silence tolerance — no violation remains.

## Next Session Suggestions

1. Run `SEED=42 bash scripts/check.sh` to verify environment health
2. Review `ledger/RESEARCH_LEDGER.md` for current dispositions
3. Consider running `verify-extended` if structural match validation needed
4. Any new experiments require pre-registration with falsification expectations

---

*Generated automatically for session continuity*