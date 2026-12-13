# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-12-13T02:28:16Z
**Requested:** 2026-12-13T02:27:06Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` @ `34130b3031f171c17fc5739b325a70be99018649`, in sync with `origin/main` (0 ahead / 0 behind)
**Supersedes:** `.handoff/handoff_2026-12-13T02:20:16Z_INITIAL_TASK.md` (2026-12-13T02:20:16Z)
**Canonical in-place copy:** `ledger/HANDOFF.md` (updated in place this session, same initial task)

## Read this first — anti-loop notice (do not skip)

This exact request has been answered repeatedly, most recently 7 minutes
before this session (2026-12-13T02:20:16Z). The ledger documents the resulting
**runaway handoff-refresh loop**: first-hand count this session,
**8,325 of 11,113 tracked files (~75%)** match `handoff*`/`HANDOFF*`/`.handoff/`
patterns (E801 session: 10,580 of 10,858, ~97%). This file is bookkeeping,
**not** the deliverable, and must not be used as a substitute for real work.
The next session must **NOT** manufacture another handoff refresh, add
alias/symlink names, run any repoint script, or append a ledger entry for a
handoff — unless the user explicitly asks again. Deliberately, **no ledger
E-entry was added this session** (previous refreshes added E652–E802).
Do the real work below, report, and stop.

## TL;DR — state is GOOD; confirm reproducibility, do not repair or invent work

Research phase (**E001–E043**) is complete and closed out (E040). The next
session's only job: provision deps if missing, re-confirm the baseline guards,
run the fast check and extended verification, **then stop** unless the user
explicitly directs new work. Do not re-pin artifacts, run `--update`,
overwrite goldens, commit verification output, or invent experiments.

## Verified state (first-hand this session, 2026-12-13T02:28:16Z, HEAD `34130b30`)

- Working tree clean before this handoff (`git status --short` empty apart
  from this file, `ledger/HANDOFF.md`, and the five canonical pointer
  repoints); `main...origin/main` in sync (0/0).
- `.verify_snapshot/` absent, `.verify_reports/` absent — no live or
  interrupted verification run; nothing to recover.
- **Baseline guards re-run live this session — all PASS** (pure SHA-256
  comparisons, no numpy needed):
  - `check_golden_baseline.py` → ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT
  - `check_goldens_clean.py` → ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD
  - `check_data_coverage.py` → ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED
- **Not run this session:** `scripts/check.sh` and the verification suite —
  dependencies are NOT importable here (`numpy` → `ModuleNotFoundError`).
  Run `python3 -m pip install -r requirements.txt` first next session.
- Close-out status (ledger E040, `ledger/RESEARCH_LEDGER.md:3821`): novelty
  search exhausted on free public data; all other experiments REJECTED or
  DATA-INFEASIBLE. Surviving validated strategies: TSM Pure equity flagship
  (E010/E015, c2c Sharpe 1.724), Dollar-Neutral Low-Beta Sort (E012/E013,
  1.053, β≈0), Futures TSM 18m (E018, 0.841), Futures Carry / realized roll
  yield (E017/E018, 0.523, near-significant), Macro Momentum Brooks 2017
  (E022, 0.006 c2c / 0.428 overnight, crisis diversifier).

## Initial Task for the next session (do these in order, then stop)

1. **Read first:** this file, then `AGENTS.md`. Run `git status`; note the
   starting state. If a guard later fails, stop and report the exact output
   before changing anything.
2. **Confirm no active run** — `.verify_snapshot/` must not exist. If a live
   `ACTIVE.json` owner exists, recover with
   `SEED=42 python3 run_all_verification.py --restore-only`; never delete a
   live snapshot.
3. **Provision dependencies** — `python3 -m pip install -r requirements.txt`;
   confirm `python3 -c "import numpy, pandas, scipy"`.
4. **Re-confirm the guards** — re-run `check_golden_baseline.py`,
   `check_goldens_clean.py`, `check_data_coverage.py` (all PASS at
   2026-12-13T02:28:16Z; re-run them, don't trust this file).
5. **Fast sanity check (offline)** — `SEED=42 bash scripts/check.sh` → PASS.
6. **Run real verification** — `SEED=42 python3 run_all_verification.py --extended`
   (~21 min; quick mode `run_all_verification.py` ~8 min is acceptable if
   time-boxed). Expect **0 differences** across all 18 extended drivers
   (numeric_tol=1e-4); the E041/E042 tangency-QP drift is closed (E049/E050)
   — confirm it stays closed **without re-pinning**. If the run is
   interrupted, recover with `--restore-only` before anything else.
7. **Report status to the user and stop.** If clean, the research is
   genuinely done (E001–E043) — say so. Do not invent experiments, and do
   not write another handoff as a side effect. (Cleanup of the ~8,325
   tracked handoff artifacts may be *proposed* to the user — never executed
   unreviewed.)
8. **Only if the user explicitly asks for new research:** open a new
   pre-registered experiment (E044+) per project conventions — gates,
   falsification expectations, and sensitivity grid before execution; never
   re-pin a published number without a ledger entry first (E050 precedent).

## Guardrails (from AGENTS.md + ledger)

- `experiments/*.json` are committed goldens; the committed golden is the
  authoritative record, not the latest re-run. Never commit verification
  output or leave a run half-finished; recover with `--restore-only`
  (or `git checkout <pinned-commit> -- experiments/<file>`).
- Do **not** re-pin `ledger/golden_baseline.json` / `ledger/data_baseline.json`,
  run any `--update` guard, or overwrite goldens unless explicitly asked.
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention
  (overnight decomposition reported alongside); mixed-convention portfolios
  are prohibited.
- E049/E050 are **closed** (optimizer validates on problem constraints, not
  solver exit status; exact KKT active-set enumeration). Do not re-open
  E041/E042 drift or re-pin to silence it — there is no remaining violation.
- Data coverage is an enforced invariant: every `data.download()` input is
  pinned/tracked (`check_data_coverage.py`); the suite runs offline
  (`QUANT_RESEARCH_OFFLINE=1`), so a missing cache fails hard. E029
  fundamentals and the 2026-10-11/2026-10-12 vintages are pinned.
- CI workflow (`.github/workflows/`) cannot be created by automated agents;
  use local `make check` / `make verify*`. No separate linter — run
  `python3 -m py_compile` on changed files.

## Quick Start Commands

```bash
python3 -m pip install -r requirements.txt            # deps (missing in fresh envs)
SEED=42 python3 scripts/check_golden_baseline.py      # PASS: 107/107 goldens match
SEED=42 python3 scripts/check_goldens_clean.py        # PASS: working tree == HEAD
SEED=42 python3 scripts/check_data_coverage.py        # PASS: 35 pinned inputs
SEED=42 bash scripts/check.sh                         # fast offline sanity (~seconds)
SEED=42 python3 run_all_verification.py               # quick reproducibility (~8 min)
SEED=42 python3 run_all_verification.py --extended    # 18 drivers (~21 min), expect 0 diffs
SEED=42 python3 run_all_verification.py --restore-only  # recover goldens if interrupted
```

## This session's footprint (2026-12-13T02:27:06Z request)

Created only because the user explicitly requested it. Changes limited to:
this timestamped file, the in-place update of canonical `ledger/HANDOFF.md`,
`AGENT_HANDOFF.md`, and repointing the four existing canonical symlinks
(`HANDOFF`, `CURRENT`, `CURRENT.md`, `.handoff.md`) to this file — no new
alias names, no mirror dirs, no repoint script, no ledger entry. No golden
or data baseline re-pinned, no `check.sh`/verification suite run (deps not
provisioned here), no verification output committed, no new research, no
commit made by this session.

*Durable across sessions. Bookkeeping, not the deliverable — the deliverable
is confirming reproducibility and stopping.*
