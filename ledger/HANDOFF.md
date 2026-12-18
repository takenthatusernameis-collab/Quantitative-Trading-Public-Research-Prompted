# Handoff — Agentic Work Session

**Timestamp:** 2026-12-18T08:02:21Z
**Working Directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Project:** Quantitative Trading Public Research (2014–2026 US equities, futures, macro)

---

## Project State

- **Research Phase:** Complete (E001–E043)
- **Validated Strategies:** Documented in `ledger/RESEARCH_LEDGER.md`
- **Current Baseline:** Golden artifacts in `experiments/*.json` are canonical and pinned via `ledger/golden_baseline.json`

---

## Quick Reference Commands

| Task | Command |
|------|---------|
| Fast convention check | `SEED=42 bash scripts/check.sh` or `make check` |
| Quick verification (~8 min) | `SEED=42 python3 run_all_verification.py` or `make verify-quick` |
| Extended verification (~21 min) | `SEED=42 python3 run_all_verification.py --extended` or `make verify-extended` |
| Full verification (~15 min) | `SEED=42 python3 run_all_verification.py --full` or `make verify-full` |
| Restore golden artifacts | `SEED=42 python3 run_all_verification.py --restore-only` |

---

## Critical Integrity Notes

1. **Never leave a verification run half-finished** — it overwrites `experiments/*.json` and restores after. If interrupted, run `--restore-only` or `git checkout -- experiments/`.

2. **Golden baseline is authoritative** — `scripts/check_golden_baseline.py` compares tracked artifacts to SHA-256 fingerprints in `ledger/golden_baseline.json`. Re-pinning requires deliberate ledger entry (see E050 precedent).

3. **Data cache coverage is enforced** — `scripts/check_data_coverage.py` validates every `data.download()` call site. Unpinned inputs fail hard under `QUANT_RESEARCH_OFFLINE=1`.

4. **Optimizer determinicity** — `src/portfolio_opt.py` validates on problem constraints, not solver exit status. E050 exact active-set enumeration makes E041/E042 bit-reproducible.

---

## Next Session Suggested Starting Points

- Run `make check` to verify convention robustness and template validation
- Review `ledger/RESEARCH_LEDGER.md` for surviving strategy dispositions
- Check `experiments/` for current golden artifact state
- Consider `make verify-quick` if baseline integrity needs confirmation

---

*Generated automatically for session continuity. Update this file at session end.*