# Handoff - Agentic Work Session

**Timestamp:** 2026-12-05T00:05:03Z
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Project:** Quantitative Trading Public Research (2014–2026 US equities, futures, macro)

---

## Project Status

**Research Phase:** Complete (E001–E043)
**Validated Strategies:** Documented in `ledger/RESEARCH_LEDGER.md`
**Baseline Integrity:** Golden artifacts in `experiments/*.json` are canonical and protected by verification suite

---

## Quick Commands Reference

| Command | Purpose | Duration |
|---------|---------|----------|
| `SEED=42 make check` | Convention robustness + template validation | ~seconds |
| `SEED=42 make verify-quick` | 8 experiment drivers + batch/validate + E042 n_sim=2 | ~8 min |
| `SEED=42 make verify-extended` | Quick + 18 more drivers, structural match | ~21 min |
| `SEED=42 make verify-full` | E042 n_sim=50 + 96-config sensitivity grid | ~15 min |

---

## Critical Notes for Next Session

1. **Never leave verification half-finished** — it overwrites `experiments/*.json` and restores on completion. If interrupted, run `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`

2. **Golden baseline is pinned** in `ledger/golden_baseline.json` (SHA-256). Do not re-pin without ledger entry.

3. **Data cache coverage enforced** — all `data.download()` call sites must have committed parquet files matching `ledger/data_baseline.json`. Update with `python3 scripts/check_data_coverage.py --update`

4. **Optimizer determinicity fixed** (ledger E050) — exact KKT active-set enumeration in `src/portfolio_opt.py` makes E041/E042 bit-reproducible. Tests in `tests/test_portfolio_opt.py` enforce this.

5. **CI workflow cannot be created by agents** — template at `.github/workflow-templates/verification-gate.yml`, maintainer must create via GitHub UI.

---

## Key Files to Review

- `AGENTS.md` — Full project conventions and commands
- `ledger/RESEARCH_LEDGER.md` — Experiment dispositions and decisions
- `scripts/check.sh` — Pre-verification gate (run before committing)
- `run_all_verification.py` — Main verification orchestrator

---

## Next Steps (Suggested)

- [ ] Run `SEED=42 make check` to verify working tree integrity
- [ ] Run `SEED=42 make verify-quick` for fast regression check
- [ ] Review any ledger updates needed for new experiments
- [ ] Check `scripts/check_golden_baseline.py` output for baseline drift

---

*This handoff was created automatically at session start. Update as work progresses.*