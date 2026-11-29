# Handoff Note — 2026-11-29T21:15:40Z

## Project State
- **Repository**: Quantitative-Trading-Public-Research-Prompted
- **Phase**: Research complete (E001–E043)
- **Validated strategies**: Documented in `ledger/RESEARCH_LEDGER.md`
- **Current commit**: Check `git log --oneline -1`

## Verification Commands (SEED=42)
```bash
# Fast convention check (~seconds)
make check

# Quick verification (~8 min, 8 drivers)
make verify-quick

# Extended verification (~21 min, 26 drivers + structural match)
make verify-extended

# Full verification (~15 min, E042 n_sim=50 + 96-config grid)
make verify-full
```

## Key Artifacts
- **Golden baselines**: `experiments/*.json` (canonical, pinned in `ledger/golden_baseline.json`)
- **Data vintages**: `data/vintages.json` (2026-10-12), `data/fundamentals_vintages.json` (E029)
- **Coverage ledger**: `ledger/data_baseline.json` (enforced by `scripts/check_data_coverage.py`)

## Critical Invariants
1. **Never leave verification half-finished** — runs backup to `.verify_snapshot/` with `ACTIVE.json` marker; recover with `--restore-only`
2. **Never commit verification output** — goldens must match `ledger/golden_baseline.json` SHA-256
3. **Cache coverage is mandatory** — every `data.download()` call site must have a committed, SHA-pinned parquet
4. **Optimizer determinism** — `src/portfolio_opt.py` validates on constraints, not solver exit status (tested in `tests/test_portfolio_opt.py`)

## Recent Context
- E050 fix (commit `72dc947`): Exact KKT active-set enumeration for tangency solver → bit-reproducible E041/E042
- E029/E030: Offline-reproducible since 2026-10-20 (pinned fundamentals + 16-ETF panel)
- Last verified: 2026-11-23T05:17Z (numpy 2.5.4, scipy 1.18.1) — all 26 drivers 0-diff at numeric_tol=1e-4

## Next Session Suggested Entry Points
- Run `make verify-quick` to confirm baseline integrity
- Check `ledger/RESEARCH_LEDGER.md` for surviving strategies and promotion status
- Review any open falsification expectations in pre-registered experiment blocks
