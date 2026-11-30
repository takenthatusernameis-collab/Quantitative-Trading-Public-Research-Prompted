# Durable Handoff — Next Agentic Work Session

**Created:** 2026-11-30T11:16:13Z
**Repo:** Quantitative-Trading-Public-Research-Prompted
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Pending initial task (next session)

Run the convention-robustness check and confirm the committed golden baselines are intact before any code change:

```bash
SEED=42 bash scripts/check.sh
```

If `check.sh` passes, proceed with whichever research task is assigned next. Do NOT start from an assumption about what changed — first confirm the working tree matches `HEAD` under `experiments/`.

## Critical context (read before running anything)

- `experiments/*.json` are canonical research artifacts. `run_all_verification.py` backs them up, re-runs drivers, then restores them. **Never leave a verification run half-finished.**
- A half-finished run leaves driver output in `experiments/` instead of goldens. Recover with:
  ```bash
  SEED=42 python3 run_all_verification.py --restore-only
  # or
  git checkout -- experiments/
  ```
- `scripts/check_goldens_clean.py` fails when a tracked artifact under `experiments/` differs from HEAD or when a stale `.verify_snapshot/` is pending.
- `scripts/check_golden_baseline.py` compares every tracked artifact under `experiments/` with the SHA-256 pinned in `ledger/golden_baseline.json`. Replacing an artifact requires re-pinning (`python3 scripts/check_golden_baseline.py --update`) and the change must appear in the diff.
- **Never commit verification output.** If a run is interrupted, restore before committing.
- Research phase is complete (E001–E043); surviving strategies are in `ledger/RESEARCH_LEDGER.md`.
- Quick verification: `SEED=42 python3 run_all_verification.py` (~8 min). Extended: `--extended` (~21 min). Full: `--full` (~15 min).
- Use `SEED=42` for all runs. `QUANT_RESEARCH_OFFLINE=1` is used by the suite — missing cache entries fail hard.
- No separate linter; run `python3 -m py_compile` on changed Python files.

## If blocked

- No new CI workflow can be created by agents (`.github/scripts/kilo-controller.sh` restores/cleans `.github/workflows/`; `GITHUB_TOKEN` lacks workflows push permission). Template: `.github/workflow-templates/verification-gate.yml`.
- Report issues at https://github.com/Kilo-Org/kilocode/issues
