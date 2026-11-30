# Agentic Work Session Handoff

**Timestamp:** 2026-11-30T23:23:40Z
**Session:** Initial task message for next agentic work session
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Project Status

- **Research Phase:** Complete (E001–E043)
- **Validated Strategies:** Documented in `ledger/RESEARCH_LEDGER.md`
- **Golden Artifacts:** Committed in `experiments/*.json`
- **Data Vintages:** Pinned (2026-10-12, 2026-10-11) with SHA-256 in `ledger/data_baseline.json`
- **Fundamentals Snapshot:** Pinned in `data/fundamentals/` per `data/fundamentals_vintages.json`

## Quick Commands

```bash
# Fast convention check (~seconds)
SEED=42 bash scripts/check.sh
# or
make check

# Quick verification (~8 min, 8 drivers)
SEED=42 python3 run_all_verification.py
# or
make verify-quick

# Extended verification (~21 min, 26 drivers + structural match)
SEED=42 python3 run_all_verification.py --extended
# or
make verify-extended

# Full verification (~15 min, E042 n_sim=50 + 96-config grid)
SEED=42 python3 run_all_verification.py --full
# or
make verify-full

# Restore golden artifacts after interrupted run
SEED=42 python3 run_all_verification.py --restore-only
```

## Critical Integrity Notes

1. **Never leave verification half-finished** — it overwrites `experiments/*.json` and restores after. Use `--restore-only` if interrupted.
2. **Golden baseline pinned in `ledger/golden_baseline.json`** — `scripts/check_golden_baseline.py` enforces this. Re-pin only with `--update` after ledger entry.
3. **Data coverage enforced** — `scripts/check_data_coverage.py` requires all driver download sites to have committed, SHA-256-pinned cache files.
4. **Optimizer determinism (E049/E050)** — Exact KKT active-set enumeration in `src/portfolio_opt.py` makes E041/E042 bit-reproducible. Do not re-pin to silence tolerance.

## Current Ledger Entries

- E045: E029 offline-reproducible (fundamentals pinned)
- E048: E030 panel committed, golden re-pinned
- E049: Optimizer defect root-caused (SLSQP status-gating)
- E050: Exact solver fix landed (commit `72dc947`), 0-diff reproduction confirmed 2026-11-23

## Next Session Guidance

- Run `make check` first to verify baseline integrity
- Use `SEED=42` for all reproducibility
- Check `ledger/RESEARCH_LEDGER.md` for surviving strategies and dispositions
- Any new experiment requires pre-registration with gates/falsification expectations
- Negative results (REJECTED/PARTIAL) are recorded honestly