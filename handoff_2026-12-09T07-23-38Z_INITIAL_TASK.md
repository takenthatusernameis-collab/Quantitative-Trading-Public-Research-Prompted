# Agentic Work Session Handoff

**Timestamp**: 2026-12-09T07:23:38Z
**Session ID**: Initial handoff for next agentic work session
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Previous handoff**: handoff_2026-12-09T07-21-21Z_INITIAL_TASK.md

## Project Context

Independent reproducible quantitative-strategy research repo covering 2014–2026 US equities, futures, and macro data. All experiments pre-registered with falsification expectations and promotion gates.

**Research phase complete (E001–E043)**. Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Key Commands

```bash
# Fast convention-robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh
# or
make check

# Quick full verification (~8 min; 8 drivers + batch_run + validate + E042 n_sim=2)
SEED=42 python3 run_all_verification.py
# or
make verify-quick

# Extended verification (~21 min; quick + 18 committed drivers, structural match)
SEED=42 python3 run_all_verification.py --extended
# or
make verify-extended

# Full verification (~15 min; E042 n_sim=50 + 96-config sensitivity grid)
SEED=42 python3 run_all_verification.py --full
# or
make verify-full
```

## Important Notes for Next Session

1. **Baseline Integrity**: `experiments/*.json` are canonical research artifacts. Verification suite overwrites them while re-running and restores afterward. A verification run must never be left half-finished.
2. **Reproducibility**: Always use `SEED=42`.
3. **Golden Files**: Committed artifacts in `experiments/`. Suite backs them up and restores after run — baseline never modified by verification.
4. **Data**: Cached parquet in `data/` (gitignored except pinned 2026-10-12 and 2026-10-11 vintages). E029 fundamentals pinned in `data/fundamentals/` per `data/fundamentals_vintages.json`.
5. **Cache Coverage**: Enforced invariant. `scripts/check_data_coverage.py` resolves every `data.download()` call site; each cache file must exist, be git-tracked, and match SHA-256 pinned in `ledger/data_baseline.json`. Suite runs with `QUANT_RESEARCH_OFFLINE=1`.
6. **CI workflow cannot be created by automated agents** — template at `.github/workflow-templates/verification-gate.yml`; maintainer must create via GitHub UI.
7. **Lint**: run `python3 -m py_compile` on changed files; no separate linter configured.

## Next Steps for New Session

- Run `SEED=42 bash scripts/check.sh` to verify environment integrity
- Review `ledger/RESEARCH_LEDGER.md` for current research status
- Check `experiments/` for committed golden artifacts
- Run verification suite as needed (`make verify-quick`, `make verify-extended`, `make verify-full`)

## Durable Handoff Symlinks

- `handoff_next` / `handoff_current` / `handoff_latest` / `handoff_initial_task` -> this file
- Prior handoff preserved at `handoff_2026-12-09T07-21-21Z_INITIAL_TASK.md`
