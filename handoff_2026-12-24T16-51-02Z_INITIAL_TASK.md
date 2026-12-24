# Durable Handoff — Next Agentic Work Session

**Created:** 2026-12-24T16:51:02Z

## Open Task

Continue quantitative-strategy research verification.

Recommended entry point: re-run the convention check to confirm the working tree is clean before any experiment work:

```bash
SEED=42 bash scripts/check.sh
```

Or the full quick verification:

```bash
SEED=42 python3 run_all_verification.py
```

## Key Constraints (read AGENTS.md first)

- `experiments/*.json` are canonical research artifacts — never commit verification output. If a verification run is interrupted, restore with `python3 run_all_verification.py --restore-only`.
- Golden artifacts must match `ledger/golden_baseline.json`; re-pinning requires `--update` and a ledger entry.
- Data inputs must be pinned per `ledger/data_baseline.json` (offline mode enforced: `QUANT_RESEARCH_OFFLINE=1`).
- Use `SEED=42` for all runs.
- No separate linter; run `python3 -m py_compile` on changed files.

## Next Steps (suggested)

1. Run `scripts/check.sh` to confirm convention robustness and golden cleanliness.
2. Review `ledger/RESEARCH_LEDGER.md` for surviving strategies (E001–E043 complete).
3. If extending research, add a pre-registered experiment driver with gates, falsification expectations, and sensitivity grid; run via `experiments/run_e###.py`.
4. Update `ledger/RESEARCH_LEDGER.md` with any promotion decisions (REJECTED / PARTIAL / confirmed).

## Context

- Research phase E001–E043 complete; surviving strategies documented in `ledger/RESEARCH_LEDGER.md`.
- Optional deps: `cvxpy`/`cvxopt`; optimizer falls back to `scipy.optimize`.
- CI gate workflow cannot be created by automated agents; see `.github/workflow-templates/verification-gate.yml`.
" filePath="/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted/handoff_2026-12-24T16-51-02Z_INITIAL_TASK.md