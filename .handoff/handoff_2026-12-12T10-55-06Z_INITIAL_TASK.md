# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-12-12T10:55:06Z
**Requested:** 2026-12-12T10:51:38Z — "Leave a timestamped clear initial task
message for the next agentic work session in a durable handoff !"
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD at verification:** `main` — `ecd50e223dd1cbac0c72de3a2753273d0fbdbe45`

> Read this file first. It supersedes the previous canonical handoff
> `.handoff/handoff_2026-12-12T10-49-37Z_INITIAL_TASK.md` (the file the
> durable pointers referenced at the start of this session). A stray
> `.handoff/handoff_2026-12-12T10-51-15Z_INITIAL_TASK.md` also exists in
> `.handoff/`; it was never referenced by the durable pointers — ignore it
> like the other stale files. Re-verified live this session at
> 2026-12-12T10:53–10:55Z against HEAD `ecd50e22` — not copied blindly.
> The durable pointers `.handoff.md`, `CURRENT.md`, `CURRENT`, `HANDOFF`
> (symlinks) and `AGENT_HANDOFF.md` (pointer file) are repointed to this file.
> Ignore the thousands of stale `handoff_*`/`HANDOFF_*`/`*_INITIAL_TASK*`
> files and mirror symlinks in the root and `.handoff/`; do not chase them,
> and do not create new mirror names.

## TL;DR — state is GOOD; confirm reproducibility, do not repair or invent work

The research phase (E001–E043) is complete and the committed baseline is
healthy. **The next session's job is to confirm reproducibility, then stop** —
unless the user explicitly directs new work. Do not write another handoff
unprompted, and do not let this file re-trigger the documented
handoff-refresh loop: a handoff is a record, not a deliverable or a task.

## Verified state (live this session, 2026-12-12T10:53Z, HEAD `ecd50e22`)

- **Branch** `main`, HEAD
  `ecd50e223dd1cbac0c72de3a2753273d0fbdbe45`
  (`chore(kilo): checkpoint agent session`, on top of `eb7b4b5a` and
  `8687174b`, which checkpointed the previous 10:49:37Z handoff).
- **Working tree:** clean (tracked files) at session start; the tracked
  `src/__pycache__/cache_keys.cpython-312.pyc` dirtied by the guard runs
  below was restored (`git checkout -- src/__pycache__/cache_keys.cpython-312.pyc`).
  No `experiments/`, `ledger/`, `src/` source, or `scripts/` changes from
  this session.
- **Golden baseline: PASS** — `SEED=42 python3 scripts/check_golden_baseline.py`
  → "ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT" (exit 0).
- **Committed goldens: PASS** — `SEED=42 python3 scripts/check_goldens_clean.py`
  → "ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD" (exit 0).
- **Data coverage: PASS** — `SEED=42 python3 scripts/check_data_coverage.py`
  → "ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED" (exit 0).
- **No interrupted run** — `.verify_snapshot/` and `.verify_reports/` absent;
  no live `ACTIVE.json` owner. Nothing to restore.
- **Environment gap (verified this session):** `numpy` is NOT importable here
  (`ModuleNotFoundError: No module named 'numpy'`). Run
  `python3 -m pip install -r requirements.txt` before any driver,
  `scripts/check.sh`, or the verification suite, and confirm with
  `python3 -c "import numpy, pandas"`. The three guard scripts above are
  stdlib-only and pass without deps (verified this session).

## Initial Task (do these in order, then stop)

Do **not** re-pin artifacts, run `check_golden_baseline.py --update`, overwrite
goldens, commit verification output, write another handoff, or create new
handoff mirror files/symlinks as a side effect — unless the user explicitly
asks. If any guard fails, stop and report the exact output before changing
anything.

1. **Read first:** this file, then `AGENTS.md` in full, then
   `ledger/RESEARCH_LEDGER.md` (surviving validated strategies, E001–E043
   dispositions). Run `git status` and note the starting state.
2. **Confirm no active verification run** — `.verify_snapshot/` must not exist.
   If a live `ACTIVE.json` owner exists, recover with
   `SEED=42 python3 run_all_verification.py --restore-only`; do NOT delete a
   live snapshot.
3. **Provision environment** — `python3 -m pip install -r requirements.txt`;
   confirm `python3 -c "import numpy, pandas"`.
4. **Re-confirm the guards** — run the three PASS commands in Quick Start below.
5. **Fast sanity check (offline, seconds)** — `SEED=42 bash scripts/check.sh`
   → expect PASS (convention robustness + template validation + the guards).
6. **Confirm reproducibility** — `SEED=42 python3 run_all_verification.py`
   (quick, ~8 min), or `--extended` (~21 min) to re-run all 26 committed
   drivers. Expect **0 differences** (E041/E042 tangency-QP drift stays closed
   per ledger E050). If a run is interrupted, recover with `--restore-only`.
7. **If the run is clean, the research is genuinely done (E001–E043).** Say so
   and stop; do not invent new experiments to look busy, do not run
   verification unprompted beyond the steps above, and do not manufacture
   further tasks or handoffs.
8. **Propose (do not execute) a handoff-file cleanup.** The tree is ~97%
   handoff clutter (thousands of `handoff_*`/`HANDOFF_*` entries, a `.handoff/`
   symlink index, and many `CURRENT`/`next*`/`latest*` pointers, most stale).
   Draft a removal/consolidation plan — keeping this file's convention: one
   timestamped canonical file in `.handoff/` plus the five pointers listed
   above — and surface it for approval. Do **not** run deletions unreviewed,
   do **not** run `scripts/repoint_handoff.py`, and do **not** create new
   mirror directories or symlinks.
9. **Only if the user explicitly asks for new research:** open a new
   pre-registered experiment (E044+) per project conventions — gates,
   falsification expectations, and sensitivity grid stated *before* execution;
   goalposts never moved post-hoc. Never re-pin a published number without a
   ledger entry first (E050 precedent).

## Key Constraints (from AGENTS.md)

- `experiments/*.json` are committed goldens — the committed golden is the
  authoritative record, not the latest re-run. Never re-pin to silence drift;
  never commit verification output; never leave a verification run
  half-finished. Recovery: `run_all_verification.py --restore-only`.
- Golden baseline: `scripts/check_golden_baseline.py` vs
  `ledger/golden_baseline.json` (107 artifacts). Data coverage:
  `scripts/check_data_coverage.py` vs `ledger/data_baseline.json` (35 inputs).
  An unpinned data input is a live network download — yfinance is not
  bit-reproducible; the suite runs offline (`QUANT_RESEARCH_OFFLINE=1`).
- Optimizer: validate on the problem's constraints, not the solver exit status
  (`tests/test_portfolio_opt.py`, ledger E049/E050). Closed — do not re-open
  E049/E050 or the E041/E042 ill-conditioned-QP drift; artifacts reproduce
  with 0 diffs. Do not re-pin them to "silence" a tolerance violation.
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention (overnight
  decomposition reported alongside for every strategy).
- Pre-registration: gates/falsification/grid before execution. Sensitivity
  grids are "reported, not gated"; a grid winner needs a dedicated
  pre-registered confirmatory run with full placebo before promotion.
  Negative results (REJECTED/PARTIAL) are recorded honestly.
- CI workflow cannot be created by automated agents (no `workflows` push
  permission; controller cleans `.github/workflows/`). A maintainer must use
  the template at `.github/workflow-templates/verification-gate.yml`; use
  local `make check` / `make verify*` equivalents meanwhile.
- No separate linter configured; run `python3 -m py_compile` on changed files.

## Quick Start Commands

```bash
python3 -m pip install -r requirements.txt                # if deps missing
SEED=42 python3 scripts/check_golden_baseline.py          # PASS (107/107)
SEED=42 python3 scripts/check_goldens_clean.py            # PASS (tree == HEAD)
SEED=42 python3 scripts/check_data_coverage.py            # PASS (35 inputs)
SEED=42 bash scripts/check.sh                             # fast offline sanity check
SEED=42 python3 run_all_verification.py                   # quick repro (~8 min)
SEED=42 python3 run_all_verification.py --extended        # all 26 drivers (~21 min)
SEED=42 python3 run_all_verification.py --full            # E042 n_sim=50 + 96-config grid
SEED=42 python3 run_all_verification.py --restore-only    # recover goldens if interrupted
```

## Key Artifacts

- Golden files: `experiments/*.json` (107 pinned in `ledger/golden_baseline.json`)
- Ledger: `ledger/RESEARCH_LEDGER.md` (E001–E043 dispositions, surviving strategies)
- Pinned data: `ledger/data_baseline.json` (35 inputs); `data/vintages.json`
- Orchestration: `run_all_verification.py`, `scripts/check.sh`,
  `src/batch_run.py`, `src/validate.py`

## Handoff Context

Created at the user's explicit request ("Leave a timestamped clear initial
task message for the next agentic work session in a durable handoff !",
2026-12-12T10:51:38Z). This timestamped file in `.handoff/` is the record;
the five durable pointers listed at the top are repointed to it (no new
mirror names created). Baseline state is **healthy** at HEAD `ecd50e22`
(guards re-run live this session, all PASS). No golden/data baseline
re-pinned, no verification suite run (deps not provisioned in this
environment), no verification output committed, no new research performed,
and no commit made by this session. Changes from this session are limited
to this handoff file and the pointer repoints. The next session should
confirm reproducibility and stop, not write another handoff unprompted.

*This handoff was created for the next agentic work session.*
