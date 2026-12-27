# Durable Handoff — Initial Task for Next Agentic Work Session

**Timestamp (UTC):** 2026-12-27T15-47-59Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` at `4355ef23a6f721eedcae7f49b7749ed3d4bb2f0e`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Working tree:** clean in source, experiments, ledger baselines, and pinned data after restoring 7 modified tracked `__pycache__/*.pyc` files to HEAD. The only modifications are this handoff, its canonical copy at `ledger/HANDOFF.md`, and repointed pre-existing handoff aliases (all uncommitted; no commit was requested).
**No live verification:** `.verify_snapshot/` and `.verify_reports/` absent.

## Initial task for the next session (CLEAR)

This handoff was created at the user's explicit request: *"Leave a timestamped clear initial task message for the next agentic work session in a durable handoff."* There is **no new research or verification task**.

Read `AGENTS.md` in full, then this file. If the only task supplied is this handoff:

1. Re-confirm `git status --short --branch` and current HEAD (`4355ef23a6f721eedcae7f49b7749ed3d4bb2f0e`); confirm `.verify_snapshot/` is absent (no run in progress).
2. Provision dependencies first if needed (`pip install -r requirements.txt`).
3. Re-run the three pure-SHA-256 guards and report verbatim:
   ```bash
   PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_golden_baseline.py
   PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_goldens_clean.py
   PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_data_coverage.py
   ```
4. Report that the handoff is current and **stop**. Do not create another handoff, rewrite `ledger/HANDOFF.md`, add aliases, run the verification suite, start new research, or invent work.

If a different substantive task is supplied: provision dependencies first, re-run the three guards, check for a live `.verify_snapshot/`, then execute that task. Before experiment or verification work, run `SEED=42 bash scripts/check.sh` (or `make check`) as a prerequisite gate.

**Loop warning:** this repository has a documented runaway handoff-refresh loop. Do not create a further handoff, rewrite `ledger/HANDOFF.md`, or add aliases as a substitute for doing the supplied task. If the only task is this handoff, stop after reporting.

## Baseline verified at handoff time (2026-12-27T15-47Z)

- HEAD `4355ef23` equals `origin/main`; no source/experiment/baseline/data changes (7 modified tracked `__pycache__/*.pyc` files were restored to HEAD). The only working-tree changes are this handoff, its canonical copy, and repointed aliases. This file supersedes `handoff_2026-12-27T15-46-22Z_INITIAL_TASK.md`.
- Research phase CLOSED (E001–E043); surviving validated strategies are in `ledger/RESEARCH_LEDGER.md`. No open research task.

## Key invariants

1. Seed: always `SEED=42`.
2. Never leave verification half-finished — recover via `run_all_verification.py --restore-only` or `git checkout -- experiments/`.
3. Never commit driver verification output over canonical goldens (`experiments/*.json`).
4. Never re-pin `ledger/golden_baseline.json` or `ledger/data_baseline.json` to silence drift.
5. CI workflow `.github/workflows/verification-gate.yml` cannot be created by agents.
6. Security: never commit secrets/keys; never log secrets.

## Handoff instruction

Next agentic session: open `AGENTS.md`, then this file. If the only task supplied is this handoff, re-confirm the clean tree, the current HEAD, and the three guards, report completion, and stop; otherwise act on the user's substantive request.
" filePath">
/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted/handoff_2026-12-27T15-47-59Z_INITIAL_TASK.md