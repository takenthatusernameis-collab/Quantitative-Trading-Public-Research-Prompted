# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-12-01T01:30:25Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `5d8b3cc1bfeba4c770895cb39c9eea647088391e` (`main...origin/main`)
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Current State (at handoff creation, 2026-12-01T01:30:25Z)

- `git status --short --branch`: on `main`, tracking `origin/main`; only untracked/scratch `src/__pycache__/cache_keys.cpython-312.pyc` (ignored build artifact).
- `.verify_snapshot/`: **verify absent** — no interrupted/pending verification run.
- Research phase complete (**E001–E043**). Surviving validated strategies in `ledger/RESEARCH_LEDGER.md`.
- Closed/resolved — **do not reopen** E049/E050 or E041/E042 drift; **do not re-pin** E041/E042.
- Dependency/environment state not re-probed here; confirm `python3 -c "import numpy, pandas"` before running anything that imports them.

## Initial Task for Next Session (CLEAR)

**Default action: wait for explicit user instructions.** Do not invent experiments, run the full verification suite unprompted, change promotion gates/outcomes, or modify golden/baseline artifacts without direction.

1. **Confirm no active verification run** — `.verify_snapshot/` must not exist.
2. **Install dependencies** — `pip install -r requirements.txt` (only if numpy/pandas not importable).
3. **Re-verify the baseline** — `SEED=42 python3 scripts/check_golden_baseline.py`.
4. **Confirm data coverage** — `SEED=42 python3 scripts/check_data_coverage.py`.
5. **Fast sanity check** — `SEED=42 bash scripts/check.sh` (offline).
6. **Report status to user and await direction.**

**Do not** re-pin artifacts, overwrite goldens, or write another handoff as a side effect. Do not commit unless explicitly asked.

## Guardrails

- Never commit driver verification output over canonical goldens.
- Never re-pin `ledger/golden_baseline.json` or `ledger/data_baseline.json` without explicit re-baseline.
- Do not reopen closed E049/E050 or E041/E042 drift items.
- Do not create `.github/workflows/` CI gates as an automated agent.
- Do not change pre-registered gates/outcomes without justification + ledger update.
- Always `SEED=42`. Close-to-close is v1.2.3 primary convention (overnight reported alongside).

## Handoff Provenance

- **Supersedes:** `HANDOFF_2026-11-30T23-23-05Z_INITIAL_TASK.md`.
- **Durable copy:** this file in the repo root.
- **Note:** multiple concurrent agent sessions write handoffs; timestamped file is the durable record.

(End of file)
