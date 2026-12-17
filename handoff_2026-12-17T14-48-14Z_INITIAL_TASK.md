# Agentic Work Session Handoff

**Timestamp**: 2026-12-17T20:08:13Z
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Project**: Quantitative Trading Public Research (2014–2026 US equities, futures, macro)

## Project State

- **Research Phase**: Complete (E001–E043)
- **Surviving Strategies**: Documented in `ledger/RESEARCH_LEDGER.md`
- **Current Baseline**: Golden artifacts in `experiments/*.json` are canonical and pinned via `ledger/golden_baseline.json` SHA-256 fingerprints
- **Data Vintages**: 2026-10-12 (primary) and 2026-10-11 (E026/E028/E029/E030/E034/E036/E037) pinned in `data/vintages.json`; E029 fundamentals in `data/fundamentals/` per `data/fundamentals_vintages.json`

## Verification Commands (SEED=42 required)

```bash
# Fast convention check (~seconds)
make check

# Quick verification (~8 min, 8 drivers + validate + E042 n_sim=2)
make verify-quick

# Extended verification (~21 min, +18 drivers, structural match)
make verify-extended

# Full verification (~15 min, E042 n_sim=50 + 96-config sensitivity)
make verify-full
```

## Critical Integrity Notes

1. **Never leave verification half-finished** — it overwrites `experiments/*.json` and restores after. Use `--restore-only` to recover if interrupted.
2. **Golden baseline protection**: `scripts/check_golden_baseline.py` compares working tree to pinned SHA-256 in `ledger/golden_baseline.json`. Re-pinning requires deliberate ledger entry first.
3. **Cache coverage invariant**: All driver data inputs must be committed and SHA-256 pinned in `ledger/data_baseline.json` (ledger E048). Unpinned = live yfinance download = non-reproducible.
4. **Optimizer determinacy**: `src/portfolio_opt.py` validates on problem constraints, not solver exit status (ledger E049). E050 exact active-set enumeration makes E041/E042 bit-reproducible.

## Key Files to Review

- `AGENTS.md` — Full project commands, conventions, reproducibility rules
- `ledger/RESEARCH_LEDGER.md` — Experiment dispositions and decisions
- `scripts/check.sh` — Convention robustness + golden baseline checks
- `run_all_verification.py` — Main verification orchestrator
- `experiments/` — Committed golden artifacts (JSON)

## Next Session Suggestions

- Run `make check` to verify convention robustness and baseline integrity
- Run `make verify-quick` for fast regression check
- Check `ledger/RESEARCH_LEDGER.md` for any pending confirmatory runs
- Review sensitivity grids in surviving strategies for promotion candidates