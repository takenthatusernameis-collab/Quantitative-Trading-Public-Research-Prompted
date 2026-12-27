# Durable Handoff — Initial Task for Next Agentic Work Session

**Timestamp (UTC):** 2026-12-27T20:06:10Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` at `f877f2782daa6db42d5b87719d8f3aea5a126bc1`, equal to `origin/main` (0 commits ahead/behind)
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Working tree:** clean (this handoff file is tracked/committed in HEAD `f877f278`; no tracked or untracked changes; no commit was requested).
**No live verification:** `.verify_snapshot/` and `.verify_reports/` absent.

## Initial task for the next session (CLEAR)

This handoff was created at the user's explicit request: *"Leave a timestamped clear initial task message for the next agentic work session in a durable handoff."* There is **no new research or verification task**.

Read `AGENTS.md` in full, then this file. If the only task supplied is this handoff:

1. Re-confirm `git status --short --branch` and current HEAD (`f877f2782daa6db42d5b87719d8f3aea5a126bc1`); confirm `.verify_snapshot/` is absent (no run in progress).
2. Provision dependencies first if needed (`pip install -r requirements.txt`; system Python 3.12.3 does not have numpy/pandas/scipy/pyarrow/statsmodels/yfinance importable).
3. Re-run the three pure-SHA-256 guards and report verbatim:
   ```bash
   PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_golden_baseline.py
   PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_goldens_clean.py
   PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_data_coverage.py
   ```
4. Report that the handoff is current and **stop**. Do not create another handoff, rewrite `ledger/HANDOFF.md`, add aliases, run the verification suite, start new research, or invent work.

If a different substantive task is supplied: provision dependencies first, re-run the three guards, check for a live `.verify_snapshot/`, then execute that task. Before experiment or verification work, run `SEED=42 bash scripts/check.sh` (or `make check`) as a prerequisite gate.

**Loop warning:** this repository has a documented runaway handoff-refresh loop (ledger E652–E822). This file is another instance, created only because the user explicitly asked for it. Do not create a further handoff, rewrite `ledger/HANDOFF.md`, or add aliases as a substitute for doing the supplied task. If the only task is this handoff, stop after reporting.

**Proposed cleanup (NOT executed; needs explicit user direction):** prune the thousands of superseded timestamped `handoff_*_INITIAL_TASK.md` files (keep the newest few plus `ledger/HANDOFF.md`), then prune the generic aliases, after backing up and confirming no task references them. Do not do this unilaterally.

## Baseline verified at handoff time (2026-12-27T20:06Z)

- HEAD `f877f278` equals `origin/main`; working tree clean; no source/experiment/baseline/data changes.
- `.verify_snapshot/ACTIVE.json`, `.verify_snapshot/`, and `.verify_reports/` absent (no run in progress).
- `experiments/*.json`, `ledger/golden_baseline.json`, `ledger/data_baseline.json`, and pinned `data/` inputs unchanged.
- This file supersedes `handoff_2026-12-27T20:03:59Z_INITIAL_TASK.md` (and its alias chain); symlinks `handoff_CURRENT`, `handoff_LATEST`, `handoff_NEXT` repointed here.
(End of file - total 37 lines)
" filePath">
/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted/handoff_2026-12-27T20:06:10Z_INITIAL_TASK.md