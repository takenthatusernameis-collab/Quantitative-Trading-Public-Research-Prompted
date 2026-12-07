# Agentic Work Session Handoff

**Timestamp**: 2026-12-07T11:51:41Z
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Session**: Initial handoff for next agentic work session

## Project Context

This is an independent reproducible quantitative-strategy research project on 2014–2026 US equities, futures, and macro data. All experiments are pre-registered with falsification expectations and promotion gates. Research phase complete (E001–E043). Surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`.

## Key Commands

```bash
# Fast convention-robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh
#   or
make check

# Quick full verification (~8 min)
SEED=42 python3 run_all_verification.py
#   or
make verify-quick

# Extended verification (~21 min)
SEED=42 python3 run_all_verification.py --extended
#   or
make verify-extended

# Full verification (~15 min)
SEED=42 python3 run_all_verification.py --full
#   or
make verify-full
```

## Important Notes

- **Seed**: Always use `SEED=42` (walk-forward + placebo RNG)
- **Golden files**: `experiments/*.json` are committed artifacts. Verification suite backs them up before re-running and restores them afterward.
- **Data**: Cached parquet in `data/` (gitignored except pinned vintages). E029's fundamentals are separately pinned in `data/fundamentals/`.
- **Do not commit verification output**: If a run is interrupted, restore before committing (`run_all_verification.py --restore-only`).
- **Baseline integrity**: `scripts/check_goldens_clean.py` and `scripts/check_golden_baseline.py` are first-class steps in `scripts/check.sh` that protect the canonical baseline.

## Next Steps for New Session

1. Run `SEED=42 bash scripts/check.sh` to verify environment and baseline integrity
2. Review `ledger/RESEARCH_LEDGER.md` for current research status
3. Check `AGENTS.md` for full project conventions and commands
4. Determine next research task based on ledger disposition

## Active Blockers / Considerations

- CI gate workflow (`.github/workflows/verification-gate.yml`) cannot be created by automated agents - requires maintainer action via GitHub UI
- Template available at `.github/workflow-templates/verification-gate.yml`
- No separate linter configured; use `python3 -m py_compile` on changed files