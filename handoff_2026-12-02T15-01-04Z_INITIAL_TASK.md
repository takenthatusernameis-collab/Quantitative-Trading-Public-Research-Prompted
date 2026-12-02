# Agent Handoff — 2026-12-02T15:55:37Z

## Session Context
- **Project**: Quantitative Trading Public Research (2014–2026 US equities, futures, macro)
- **Phase**: Research complete (E001–E043). Surviving validated strategies in `ledger/RESEARCH_LEDGER.md`
- **Working Directory**: `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
- **Git Status**: Clean repo, verification suite available

## Key Commands
```bash
# Fast convention check (~seconds)
SEED=42 bash scripts/check.sh
# Quick verification (~8 min)
SEED=42 python3 run_all_verification.py
# Extended verification (~21 min)
SEED=42 python3 run_all_verification.py --extended
# Full verification (~15 min + sensitivity grid)
SEED=42 python3 run_all_verification.py --full
# Convention robustness only
SEED=42 python3 verify_convention_robustness.py
```

## Critical Integrity Notes
- **Never leave verification half-finished**: `run_all_verification.py` backs up `experiments/*.json` to `.verify_snapshot/` and restores after. If killed, recover with `--restore-only`.
- **Golden baseline protection**: `scripts/check_golden_baseline.py` compares `experiments/` SHA-256s against `ledger/golden_baseline.json`. Re-pinning requires deliberate ledger entry.
- **Cache coverage enforced**: `scripts/check_data_coverage.py` validates all driver download sites are pinned in `ledger/data_baseline.json`.

## Recent State
- E042 confirmatory (min-var, n_sim=50): PARTIAL
- E041 market-neutral portfolio: REJECTED (3/5 gates)
- E025 cointegration stat-arb: REJECTED
- E050 exact KKT active-set solver landed (commit `72dc947`) — E041/E042 now bit-reproducible (0 diffs at 2026-11-23 measurement)

## Next Steps (if continuing)
1. Run `SEED=42 python3 run_all_verification.py --extended` to validate all 26 committed drivers
2. Check `ledger/RESEARCH_LEDGER.md` for promotion candidates requiring confirmatory runs
3. Any new experiment requires pre-registration with falsification expectations before execution

---
*Generated for durable handoff to next agentic session*