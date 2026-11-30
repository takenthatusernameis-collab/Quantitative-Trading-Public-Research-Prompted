# Handoff — Next Agentic Work Session

**Timestamp:** 2026-11-30T23:28:09Z
**Working Directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Project:** Quantitative Trading Public Research (E001–E043 complete)

---

## Project Status

- **Research Phase:** Complete (E001–E043)
- **Validated Strategies:** Documented in `ledger/RESEARCH_LEDGER.md`
- **Current Baseline:** `experiments/*.json` are canonical artifacts (pinned SHA-256 in `ledger/golden_baseline.json`)

---

## Verification Commands

| Command | Duration | Purpose |
|---------|----------|---------|
| `SEED=42 bash scripts/check.sh` | ~seconds | Convention robustness + template validation (offline) |
| `SEED=42 python3 run_all_verification.py` | ~8 min | Quick verification (8 drivers + batch + validate + E042 n_sim=2) |
| `SEED=42 python3 run_all_verification.py --extended` | ~21 min | Extended (26 drivers + structural match) |
| `SEED=42 python3 run_all_verification.py --full` | ~15 min | Full (E042 n_sim=50 + 96-config sensitivity) |
| `SEED=42 python3 verify_convention_robustness.py` | ~seconds | Convention only (reads JSONs, no writes) |
| `SEED=42 python3 run_all_verification.py --restore-only` | ~seconds | Restore golden artifacts after interrupted run |

---

## Critical Integrity Notes

1. **Never leave verification half-finished** — it overwrites `experiments/*.json` and restores after. If killed, recover with `--restore-only` or `git checkout -- experiments/`
2. **Golden baseline is authoritative** — `ledger/golden_baseline.json` pins SHA-256. Never re-pin to silence tolerance violations (see ledger E050 precedent)
3. **Cache coverage is enforced** — `scripts/check_data_coverage.py` requires every `data.download()` call site to have a pinned cache file matching `ledger/data_baseline.json`
4. **E029/E030/E041 are bit-reproducible** — E029 fundamentals pinned in `data/fundamentals/`, E030 16-ETF panel committed, E041 fixed by exact KKT active-set solver (commit `72dc947`)

---

## Key Files to Know

- `AGENTS.md` — Project commands & conventions (this file's source)
- `ledger/RESEARCH_LEDGER.md` — Surviving validated strategies
- `ledger/golden_baseline.json` — Pinned SHA-256 of canonical artifacts
- `ledger/data_baseline.json` — Pinned SHA-256 of data cache files
- `scripts/check.sh` — Fast pre-commit gate (runs py_compile, convention check, golden baseline check)
- `src/portfolio_opt.py` — Optimizer with exact active-set enumeration (E050 fix)
- `tests/test_portfolio_opt.py` — Validates solver on constraints, not exit status

---

## Next Steps (if continuing)

- Run `SEED=42 bash scripts/check.sh` to verify working tree integrity
- Run `SEED=42 python3 run_all_verification.py` for quick verification
- Check `ledger/RESEARCH_LEDGER.md` for surviving strategies and promotion gates
- Any new experiment requires pre-registration with falsification expectations

---

*Generated automatically for durable handoff between agentic sessions.*