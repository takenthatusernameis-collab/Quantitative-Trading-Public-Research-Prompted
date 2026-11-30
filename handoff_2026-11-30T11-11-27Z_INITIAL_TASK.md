# Agentic Work Session Handoff (current)

**Timestamp**: 2026-11-30T11:15:34Z
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Durable record**: `.handoff/2026-11-30T11-15-34Z_INITIAL_TASK.md`

## Project Context
Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. All experiments are pre-registered with falsification expectations and promotion gates. **Research phase complete (E001–E043).** Surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`.

## Quick Start Commands
```bash
SEED=42 bash scripts/check.sh        # fast convention + template check (offline)
make check                           # equivalent
SEED=42 python3 run_all_verification.py   # quick full verification (~8 min)
make verify-quick                    # equivalent
```

## Key Artifacts
- **Golden files**: `experiments/*.json` (canonical research artifacts)
- **Ledger**: `ledger/RESEARCH_LEDGER.md` (validated strategies)
- **Data cache**: `data/` (gitignored except pinned vintages)
- **Verification snapshot**: `.verify_snapshot/` (gitignored recovery mechanism)

## Important Notes
- Always use `SEED=42` for reproducibility.
- Never commit verification output into `experiments/`; restore interrupted runs with `run_all_verification.py --restore-only`.
- `scripts/check.sh` runs py_compile + tests + golden-baseline + data-coverage checks.

## Next Steps for New Session
1. `SEED=42 bash scripts/check.sh`
2. Review `ledger/RESEARCH_LEDGER.md` for strategy status and open gates.
3. `make verify-quick` (or `--extended`/`--full`) for verification.
