# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-12-10T11:54:07Z
**Requested:** 2026-12-10T11:53:42Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff!"
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Branch / HEAD at creation:** `main` — `b2dcd137` (== `origin/main`, 0 ahead / 0 behind)

> Read this file first, then `AGENTS.md`. This file is the canonical handoff for the
> next session. Root pointers `.handoff.md`, `CURRENT.md`, `HANDOFF`, `HANDOFF.md`,
> `current.md`, `handoff__INITIAL_TASK.md`, `.handoff/CURRENT.md` and the text
> pointers `AGENT_HANDOFF.md` / `AGENTS_HANDOFF.md` were repointed to this file by
> the session that created it. Ignore every other `handoff_*` / `HANDOFF_*` file and
> mirror symlink in the root and `.handoff/` — they are stale clutter (including
> broken internal mirrors such as `.handoff/next`, `.handoff/latest`,
> `.handoff/initial_task`, whose targets resolve to a non-existent `.handoff/.handoff/…`).

## TL;DR — baseline is healthy; confirm reproducibility, then stop

Research phase E001–E043 is complete. The next session's job is to confirm the
committed baseline still reproduces, then stop. Do not repair, re-pin, or invent
new work unless the user explicitly directs it.

## Verified state (live this session, HEAD `b2dcd137`)

- **Branch** `main` at `b2dcd137`, equal to `origin/main`.
- **Working tree:** only `src/__pycache__/cache_keys.cpython-312.pyc` differs from
  HEAD (bytecode only; no `src/`, `scripts/`, `experiments/`, or `ledger/` changes).
- **Guards PASS** (run this session, stdlib-only):
  `check_golden_baseline.py` → all 107 pinned artifacts match;
  `check_goldens_clean.py` → committed goldens match HEAD;
  `check_data_coverage.py` → all 35 pinned data inputs present/tracked/unchanged.
- **Environment gap:** `numpy`/`pandas` are NOT importable here
  (`ModuleNotFoundError: No module named 'numpy'`). Install deps before
  `scripts/check.sh` or any verification run.
- **No interrupted run:** `.verify_snapshot/` and `.verify_reports/` absent; no
  live `ACTIVE.json` owner. Nothing to restore.

## Initial task for the next session (in order, then stop)

Do not re-pin artifacts, run any `--update` re-pin flag, overwrite goldens, write
another handoff, or commit unless the user explicitly asks. If a guard fails,
stop and report the exact output before changing anything.

1. **Confirm no live verification run.** `.verify_snapshot/` must not exist. If a
   live `ACTIVE.json` owner exists, recover with
   `SEED=42 python3 run_all_verification.py --restore-only`; never delete a live snapshot.
2. **Provision deps:** `python3 -m pip install -r requirements.txt`, then confirm
   `python3 -c "import numpy, pandas"`.
3. **Re-run the three guards** (Quick Start below); expect PASS.
4. **Fast check:** `SEED=42 bash scripts/check.sh` → expect PASS.
5. **Confirm reproducibility:** `SEED=42 python3 run_all_verification.py`
   (quick, ~8 min) or `--extended` (~21 min, all committed drivers).
   Expect **0 differences** — E041/E042 tangency-QP drift stays closed (ledger E050).
   If interrupted, recover with `--restore-only`; never commit verification output.
6. **If clean, say the research is done (E001–E043) and stop.** Do not invent
   experiments to look busy.
7. **Propose (do not execute) a handoff-clutter cleanup:** ~7,900 handoff-like
   files in the root plus ~1,400 entries in `.handoff/`, with disagreeing/broken
   mirror pointers. Draft a removal/consolidation plan for approval. Do NOT run
   deletions unreviewed, and do NOT run `scripts/repoint_handoff.py` (it hardcodes
   an absolute repo path and its per-directory targets point at the wrong place).
8. **Only if the user explicitly asks for new research:** pre-register a new
   experiment (E044+) with gates, falsification expectations, and sensitivity
   grid stated before execution, per `AGENTS.md`. Never re-pin a published
   number without a ledger entry first (E050 precedent).

## Constraints (from `AGENTS.md`)

- `experiments/*.json` are committed goldens; the committed golden is the
  authoritative record, not the latest re-run. Never commit verification output;
  never leave a verification run half-finished.
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention (overnight
  decomposition reported alongside).
- Optimizer results are validated on the problem's constraints, never on solver
  exit status (`tests/test_portfolio_opt.py`; ledger E049/E050). Do not re-open
  E049/E050 or E041/E042 drift — closed, 0 differences expected.
- The CI workflow (`.github/workflows/verification-gate.yml`) cannot be created
  by automated agents (no `workflows` push permission); use the local
  `make check` / `make verify*` equivalents.

## Quick Start

```bash
python3 -m pip install -r requirements.txt                 # deps missing in this env
SEED=42 python3 scripts/check_golden_baseline.py           # PASS — 107 artifacts
SEED=42 python3 scripts/check_goldens_clean.py             # PASS — tree == HEAD
SEED=42 python3 scripts/check_data_coverage.py             # PASS — 35 inputs
SEED=42 bash scripts/check.sh                              # fast offline sanity check
SEED=42 python3 run_all_verification.py                    # quick repro (~8 min)
SEED=42 python3 run_all_verification.py --extended         # all drivers (~21 min)
SEED=42 python3 run_all_verification.py --restore-only     # recover goldens after interruption
```

Key artifacts: `experiments/*.json` (107 pinned in `ledger/golden_baseline.json`),
`ledger/RESEARCH_LEDGER.md`, `ledger/data_baseline.json` (35 inputs),
`run_all_verification.py`, `scripts/check.sh`, `src/batch_run.py`, `src/validate.py`.

## Handoff context

Created at the user's explicit request on 2026-12-10T11:53:42Z. This session
changed only handoff pointers: it created this file and repointed the existing
root symlinks, `.handoff/CURRENT.md`, `AGENT_HANDOFF.md`, and `AGENTS_HANDOFF.md`
to it (no new mirror names created). No source, golden, data, or ledger changes;
no re-pin; no verification suite run (deps missing); no new research. The
pre-existing `src/__pycache__/cache_keys.cpython-312.pyc` bytecode diff was
already present. Next session: confirm reproducibility and stop.
