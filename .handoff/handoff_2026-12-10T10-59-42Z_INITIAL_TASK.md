# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-12-10T10:59:42Z
**Requested:** 2026-12-10T10:59:42Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff!"
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `3b27da37` (== `origin/main`, 0 ahead / 0 behind)

> Read this file first. It is the canonical handoff: repo-root `.handoff.md` now points here.
> Every fact below was re-verified live this session against HEAD `3b27da37` with the
> stdlib-only guard scripts — not copied from older handoffs. This supersedes
> `.handoff/handoff_2026-12-09T22-48-40Z_INITIAL_TASK.md` (the old `.handoff.md` target),
> the root `handoff_2026-12-10T10-49-37Z_INITIAL_TASK.md`, and all other `CURRENT`/`latest`/
> `next*` mirror symlinks in the root and `.handoff/` — those are stale clutter left by
> repeated same-request sessions (10:36Z, 10:49Z, …). Do not chase them; use this file.

## TL;DR — state is GOOD; confirm reproducibility, do not repair or invent work

The research phase (E001–E043) is complete and the committed baseline is healthy.
**The next session's only job is to confirm reproducibility, then stop** — unless the
user explicitly directs new work.

## Verified state (live this session, HEAD `3b27da37`)

- **Branch** `main`, HEAD `3b27da37` == `origin/main` (`0 0` ahead/behind).
- **Golden baseline: PASS.** `SEED=42 python3 scripts/check_golden_baseline.py` →
  "ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT" (exit 0).
  - The broken-baseline state described in the 2026-11-28T08-33-34Z handoff (5 files
    differing from `ledger/golden_baseline.json`, recovery from `c5038332`) is **resolved
    and must not be acted on** — it no longer reproduces at HEAD.
- **Working tree vs HEAD (goldens): PASS.** `SEED=42 python3 scripts/check_goldens_clean.py` →
  "ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD" (exit 0).
- **Data coverage: PASS.** `SEED=42 python3 scripts/check_data_coverage.py` →
  "ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED" (exit 0).
- **No interrupted run:** `.verify_snapshot/` and `.verify_reports/` are absent; no live
  `ACTIVE.json` owner. Nothing to restore.
- **Working tree:** only `src/__pycache__/cache_keys.cpython-312.pyc` differs from HEAD
  (bytecode only; no `experiments/`, `ledger/`, `src/` source, or `scripts/` changes).
- **Environment gap:** `numpy`/`pandas` are **NOT importable** here
  (`ModuleNotFoundError: No module named 'numpy'`). Install deps before any driver,
  `scripts/check.sh`, or verification run. The three guard scripts above are stdlib-only
  and were run without deps.

## Initial Task (do these in order, then stop)

Do **not** re-pin artifacts, run `check_golden_baseline.py --update`, overwrite goldens,
or write another handoff as a side effect. Do **not** commit unless the user explicitly asks.

1. **Confirm no active verification run** — `.verify_snapshot/` must not exist. If a live
   `ACTIVE.json` owner exists, recover with
   `SEED=42 python3 run_all_verification.py --restore-only`; do NOT delete a live snapshot.
2. **Provision environment** — `python3 -m pip install -r requirements.txt`; confirm
   `python3 -c "import numpy, pandas"`.
3. **Re-confirm the guards** — run the three PASS commands above
   (`check_golden_baseline.py`, `check_goldens_clean.py`, `check_data_coverage.py`).
   If any now fails, stop and report the exact output before changing anything.
4. **Fast sanity check (offline, seconds)** — `SEED=42 bash scripts/check.sh` → expect PASS.
5. **Confirm reproducibility** — `SEED=42 python3 run_all_verification.py` (quick, ~8 min),
   or `--extended` (~21 min, all 26 committed drivers). Expect **0 differences**
   (E041/E042 tangency-QP drift stays closed per ledger E050). If a run is interrupted,
   recover with `--restore-only`; never commit verification output.
6. **If the run is clean, the research is genuinely done (E001–E043).** Say so and stop;
   do not invent new experiments to look busy.
7. **Propose (do not execute) a handoff-file cleanup.** The tree is ~97% handoff clutter
   (thousands of `handoff_*`/`HANDOFF_*` files plus mirror symlinks in root and `.handoff/`).
   Draft a removal/consolidation plan and surface it for approval. Do **not** run deletions
   unreviewed, do **not** run `scripts/repoint_handoff.py`, and do **not** create new mirror
   directories or symlinks.
8. **Only if the user explicitly asks for new research:** open a new pre-registered
   experiment (E044+) per project conventions (gates, falsification expectations,
   sensitivity grid stated before execution). Never re-pin a published number without a
   ledger entry first (E050 precedent).

## Key Constraints (from AGENTS.md)

- `experiments/*.json` are committed goldens — the committed golden is the authoritative
  record, not the latest re-run. Never re-pin to silence drift; never commit verification
  output; never leave a verification run half-finished.
- Golden baseline: `scripts/check_golden_baseline.py` vs `ledger/golden_baseline.json`
  (107 artifacts). Data coverage: `scripts/check_data_coverage.py` vs
  `ledger/data_baseline.json` (35 inputs). Both PASS at HEAD `3b27da37`.
- Optimizer: validate on the problem's constraints, not the solver exit status
  (`tests/test_portfolio_opt.py`, ledger E049/E050). Do not re-open E049/E050 or the
  E041/E042 ill-conditioned-QP drift — closed; artifacts reproduce with 0 diffs.
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention (overnight
  decomposition reported alongside).
- CI workflow cannot be created by automated agents (no `workflows` push permission);
  use local `make check` / `make verify*` equivalents.

## Quick Start Commands

```bash
python3 -m pip install -r requirements.txt                # deps missing here
SEED=42 python3 scripts/check_golden_baseline.py          # PASS (107 artifacts)
SEED=42 python3 scripts/check_goldens_clean.py            # PASS (tree == HEAD)
SEED=42 python3 scripts/check_data_coverage.py            # PASS (35 inputs)
SEED=42 bash scripts/check.sh                             # fast offline sanity check
SEED=42 python3 run_all_verification.py                   # quick repro (~8 min)
SEED=42 python3 run_all_verification.py --extended        # all 26 drivers (~21 min)
SEED=42 python3 run_all_verification.py --restore-only    # recover goldens if a run is interrupted
```

## Key Artifacts

- Golden files: `experiments/*.json` (107 pinned in `ledger/golden_baseline.json`)
- Ledger: `ledger/RESEARCH_LEDGER.md` (surviving validated strategies, E001–E043 dispositions)
- Pinned data: `ledger/data_baseline.json` (35 inputs)
- Orchestration: `run_all_verification.py`, `scripts/check.sh`, `src/batch_run.py`, `src/validate.py`

## Handoff Context

Created at the user's explicit request ("leave a timestamped clear initial task message for
the next agentic work session in a durable handoff"). This timestamped file in `.handoff/`
is the record; root `.handoff.md` was repointed to it as the single durable pointer (no new
mirror symlinks created). Baseline state is **healthy** at HEAD `3b27da37` — all three guards
PASS, no interrupted run, no recovery needed. No golden/data baseline re-pinned, no
verification suite run, no verification output committed, no new research performed, and no
commit made by this session. The next session should confirm reproducibility and stop, not
write another handoff.

*This handoff was created for the next agentic work session.*
