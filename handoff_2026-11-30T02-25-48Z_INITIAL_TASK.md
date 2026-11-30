# Agentic Work Session Handoff

**Timestamp**: 2026-11-30T02:27:06Z
**Session ID**: Initial session
**Project**: Quantitative Trading Public Research (2014–2026 US equities, futures, macro)

---

## Project Status Summary

**Research Phase**: Complete (E001–E043)
**Validated Strategies**: Documented in `ledger/RESEARCH_LEDGER.md`
**Golden Artifacts**: `experiments/*.json` (canonical baselines, pinned via `ledger/golden_baseline.json`)
**Data Vintages**:
- 2026-10-12 (pinned in `data/vintages.json`)
- 2026-10-11 (committed for E026/E028/E029/E030/E034/E036/E037)
- E029 fundamentals pinned separately in `data/fundamentals/` per `data/fundamentals_vintages.json`

---

## Verification Commands (SEED=42 required)

| Command | Duration | Scope |
|---------|----------|-------|
| `make check` / `SEED=42 bash scripts/check.sh` | ~seconds | Convention robustness + template validation |
| `make verify` / `SEED=42 python3 verify_convention_robustness.py` | ~seconds | Convention only (reads JSONs, no writes) |
| `make verify-quick` / `SEED=42 python3 run_all_verification.py` | ~8 min | 8 drivers + batch_run + validate + E042 n_sim=2 |
| `make verify-extended` / `SEED=42 python3 run_all_verification.py --extended` | ~21 min | Quick + 18 more drivers, structural match |
| `make verify-full` / `SEED=42 python3 run_all_verification.py --full` | ~15 min | E042 n_sim=50 + 96-config sensitivity grid |

---

## Critical Integrity Rules

1. **Never leave verification half-finished** — it overwrites `experiments/*.json` and restores after. If killed, recover with `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`
2. **Golden baseline protection** — `scripts/check_goldens_clean.py` and `scripts/check_golden_baseline.py` (both in `scripts/check.sh`) guard against accidental baseline replacement
3. **Cache coverage invariant** — `scripts/check_data_coverage.py` requires every `data.download()` call site to have a committed, SHA-256-pinned cache file
4. **Offline reproducibility** — Verification runs with `QUANT_RESEARCH_OFFLINE=1`; missing cache = hard fail
5. **No verification output commits** — Restore goldens before committing

---

## Key Files for Next Session

- `ledger/RESEARCH_LEDGER.md` — Surviving strategies, decisions, gates
- `ledger/golden_baseline.json` — SHA-256 fingerprints of canonical artifacts
- `ledger/data_baseline.json` — SHA-256 fingerprints of pinned data caches
- `data/vintages.json` — Primary data vintage (2026-10-12)
- `data/fundamentals_vintages.json` — E029 fundamentals snapshot
- `src/portfolio_opt.py` — Optimizer with exact KKT active-set (E050 fix)
- `tests/test_portfolio_opt.py` — Validates solver on constraints, not exit status

---

## Next Session Suggested Focus

- [ ] Run `make check` to verify baseline integrity
- [ ] Run `make verify-quick` for fast verification
- [ ] Review `ledger/RESEARCH_LEDGER.md` for surviving strategies
- [ ] Consider confirmatory runs for any grid configs that cleared gates (requires dedicated pre-registration + placebo)
- [ ] Check for any new data requirements (run `scripts/check_data_coverage.py`)

---

## Reproducibility Notes

- **Seed**: Always `SEED=42` (walk-forward + placebo RNG)
- **Convention**: Close-to-close primary (v1.2.3), overnight decomposition reported alongside
- **Dependencies**: `pip install -r requirements.txt` (cvxpy/cvxopt optional; scipy fallback)
- **Extended drivers now bit-reproducible** (0 differences at 2026-11-23T05:17Z measurement, numpy 2.5.4, scipy 1.18.1) after E050 exact-solver fix

---

*This handoff is durable across sessions. Update it at session end with completed work, blockers, and next priorities.*