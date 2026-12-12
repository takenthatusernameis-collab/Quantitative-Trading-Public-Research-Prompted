# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-12-12T11:24:30Z
**Requested:** 2026-12-12T11:24:30Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `856a9555` (in sync with `origin/main`)

## Read this first — loop warning (do not skip)

A prior handoff warned that the "leave a timestamped handoff" request has been
answered over and over by writing *another* handoff instead of doing work. This
file is **not** the deliverable and must **not** be used as a substitute for
real work. The next session should **NOT** manufacture another refresh unless
explicitly asked. Do the real work, then stop. This file was written only
because the user explicitly requested it in this session.

## TL;DR — state is GOOD; confirm reproducibility, do not repair or invent work

Research phase (E001–E043) is complete; committed baseline healthy at HEAD
`856a9555`. The next session's job: provision deps if missing, confirm the
guards, confirm reproducibility (quick + extended), then **stop** unless the
user explicitly directs new work. Do not re-pin artifacts, run `--update`,
overwrite goldens, commit verification output, or create new handoff
mirror files/symlinks unless the user asks.

## Verified state (live this session, HEAD `856a9555`)

- Branch `main`, HEAD `856a9555`; working tree clean (no tracked changes;
  only untracked `__pycache__` bytecode noise may appear, safe to ignore).
- `experiments/`, `ledger/`, `data/` → **clean** (no canonical artifact changed).
- No interrupted run — `.verify_snapshot/` absent (no live `ACTIVE.json`
  owner). Nothing to restore.
- Environment gap: `numpy`/`pandas` are NOT importable here
  (`ModuleNotFoundError`). Run `python3 -m pip install -r requirements.txt`
  before any driver/check.sh/verification, and confirm
  `python3 -c "import numpy, pandas"`. The guard scripts are stdlib-only.

## Initial Task (do these in order, then stop)

Do not re-pin artifacts, run `--update`, overwrite goldens, commit verification
output, or create new handoff mirror files/symlinks unless the user asks. If a
guard fails, stop and report exact output before changing anything.

1. **Read first:** this file, then `AGENTS.md`, then
   `ledger/RESEARCH_LEDGER.md`. Run `git status`; note starting state.
2. **Confirm no active run** — `.verify_snapshot/` must not exist. If a live
   `ACTIVE.json` owner exists, recover with
   `SEED=42 python3 run_all_verification.py --restore-only`; do NOT delete a
   live snapshot.
3. **Provision environment** — `python3 -m pip install -r requirements.txt`;
   confirm `python3 -c "import numpy, pandas"`.
4. **Re-confirm the guards** — `check_golden_baseline.py`, `check_goldens_clean.py`,
   `check_data_coverage.py` (all should PASS).
5. **Fast sanity (offline)** — `SEED=42 bash scripts/check.sh` → expect PASS.
6. **Confirm reproducibility** — `SEED=42 python3 run_all_verification.py`
   (~8 min) or `--extended` (~21 min). Expect **0 differences** (tangency-QP
   drift closed per ledger E050). If interrupted, recover with `--restore-only`.
7. **If clean, say so and stop** — research genuinely done (E001–E043). Do not
   invent experiments, run verification unprompted beyond these steps, or
   manufacture further tasks/handoffs.
8. **Only if the user explicitly asks:** open new pre-registered experiment
   (E044+) per conventions — gates/falsification/grid before execution; never
   re-pin a published number without a ledger entry first (E050 precedent).

## Key Constraints (from AGENTS.md)

- `experiments/*.json` are committed goldens — committed golden is authoritative,
  not latest re-run. Never re-pin to silence drift; never commit verification
  output; never leave a verification run half-finished. Recovery:
  `run_all_verification.py --restore-only`.
- Golden baseline: `check_golden_baseline.py` vs `ledger/golden_baseline.json`
  (107 artifacts). Data coverage: `check_data_coverage.py` vs
  `ledger/data_baseline.json` (35 inputs). Unpinned input = live network
  download; yfinance not bit-reproducible; suite runs offline
  (`QUANT_RESEARCH_OFFLINE=1`).
- Optimizer validates on constraints, not solver exit status (E049/E050 closed).
  Do not re-open E049/E050 or E041/E042 drift; 0 diffs expected.
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention (overnight
  decomposition reported alongside).
- CI workflow cannot be created by agents; use local `make check`/`make verify*`.
- No separate linter; run `python3 -m py_compile` on changed files.

## Quick Start Commands

```bash
python3 -m pip install -r requirements.txt   # if deps missing
SEED=42 python3 scripts/check_golden_baseline.py    # PASS (107/107)
SEED=42 python3 scripts/check_goldens_clean.py      # PASS
SEED=42 python3 scripts/check_data_coverage.py      # PASS (35 inputs)
SEED=42 bash scripts/check.sh                        # fast offline sanity
SEED=42 python3 run_all_verification.py              # quick repro (~8 min)
SEED=42 python3 run_all_verification.py --extended   # all 26 drivers (~21 min)
SEED=42 python3 run_all_verification.py --restore-only  # recover if interrupted
```

## Handoff Context

Created at the user's explicit request
("Leave a timestamped clear initial task message for the next agentic work
session in a durable handoff !", 2026-12-12T11:24:30Z). This timestamped file
in `.handoff/` is the record; repoint the five durable pointers here (no new
mirror names). Baseline state **healthy** at HEAD `856a9555`. No golden/data
baseline re-pinned, no verification suite run (deps not provisioned), no
verification output committed, no new research, no commit by this session.
Changes limited to this handoff file and pointer repoints. Next session:
confirm reproducibility and stop, not write another handoff unprompted.

*This handoff was created for the next agentic work session.*
