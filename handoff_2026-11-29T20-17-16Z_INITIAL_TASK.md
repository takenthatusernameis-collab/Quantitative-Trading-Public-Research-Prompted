# Agent Handoff — 2026-11-29T21:21:23Z

## Session Context
- **Project**: Quantitative Trading Public Research (2014–2026 US equities, futures, macro)
- **Phase**: Research complete (E001–E043). Surviving strategies in `ledger/RESEARCH_LEDGER.md`
- **Working Directory**: `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
- **Git Status**: Clean (verify with `git status`)

## Key Artifacts
- **Golden Baselines**: `experiments/*.json` (canonical, never modified by verification)
- **Ledger**: `ledger/RESEARCH_LEDGER.md` (dispositions, gates, evidence)
- **Data Vintages**: `data/vintages.json` (2026-10-12), `data/fundamentals_vintages.json` (E029)
- **Verification Scripts**: `scripts/check.sh`, `run_all_verification.py`

## Verification Commands (SEED=42 always)
| Command | Duration | Scope |
|---------|----------|-------|
| `make check` / `SEED=42 bash scripts/check.sh` | ~seconds | Convention robustness + template validation |
| `make verify-quick` / `SEED=42 python3 run_all_verification.py` | ~8 min | 8 drivers + batch/validate + E042 n_sim=2 |
| `make verify-extended` / `SEED=42 python3 run_all_verification.py --extended` | ~21 min | Quick + 18 more drivers, structural match |
| `make verify-full` / `SEED=42 python3 run_all_verification.py --full` | ~15 min | E042 n_sim=50 + 96-config sensitivity grid |

## Critical Invariants (MUST NOT VIOLATE)
1. **Never leave verification half-finished** — `experiments/` gets overwritten mid-run; restore with `--restore-only` or `git checkout -- experiments/`
2. **Never commit verification output** — goldens must be restored before commit
3. **Never re-pin goldens to silence tolerance violations** — re-pin only for deliberate code changes recorded in ledger first (E050 precedent)
4. **Cache coverage is enforced** — `scripts/check_data_coverage.py` validates every `data.download()` call site

## Known State (as of 2026-11-23T05:17Z measurement)
- All 18 extended drivers: **0 differences** (numeric_tol=1e-4)
- E029: Offline-reproducible (fundamentals pinned in `data/fundamentals/`)
- E030: Reproduces with 0 differences (16-ETF panel committed)
- E041/E042: Bit-reproducible via E050 exact active-set enumeration (commit `72dc947`)
- Optimizer: Validates on problem constraints, not solver exit status (`tests/test_portfolio_opt.py`)

## Next Steps (if continuing)
- Run `make check` to verify convention robustness
- Run `make verify-quick` for fast regression
- Check `ledger/RESEARCH_LEDGER.md` for surviving strategy documentation
- No open experiments — research phase is complete