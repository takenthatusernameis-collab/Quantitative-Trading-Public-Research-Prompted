# Initial Task Message — Next Agentic Work Session

**Timestamp:** 2026-12-09T22:27:25Z
**Working directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD at handoff:** main @ 5c669175
**Supersedes:** `.handoff/handoff_2026-12-09T22-22-33Z_INITIAL_TASK.md` (and all earlier handoff files — see "Handoff hygiene" below)

## INITIAL TASK FOR THE NEXT SESSION — DO THIS FIRST

1. Read `AGENTS.md` in full. It is the authoritative project command/convention
   reference and overrides anything summarized here.
2. Install dependencies, then verify the baseline (see "Verified state" —
   this environment currently lacks them and `check.sh` FAILS without them):
   ```bash
   pip install -r requirements.txt
   SEED=42 bash scripts/check.sh     # fast; must pass before trusting any result
   git status --porcelain            # expect clean except your own changes
   ```
3. Read `ledger/RESEARCH_LEDGER.md` for strategy dispositions. The research
   phase is COMPLETE (E001–E043); there is no open experiment unless the user
   specifies one. Do not invent new research directions, move goalposts, or
   re-pin golden artifacts on your own initiative.
4. Only then take the user's actual task. If the user gives no task beyond
   this handoff, report baseline status (check result, HEAD, clean tree) and stop.

## Verified state at handoff time (2026-12-09T22:27:25Z)

- Research phase complete (E001–E043). Surviving validated strategies are in
  `ledger/RESEARCH_LEDGER.md`. Golden artifacts are `experiments/*.json`,
  SHA-256-pinned in `ledger/golden_baseline.json`.
- `SEED=42 bash scripts/check.sh` was run in this session and FAILED
  (exit 1): `ModuleNotFoundError` for pandas/numpy/scipy — dependencies are
  NOT installed in this environment, so 3 of 13 tests errored. This is an
  environment gap, not (on current evidence) a code regression. First action
  of the next session is the `pip install` + re-run in step 2 above; do not
  report the suite green until `check.sh` actually passes.
- Optimizer determinism is fixed (ledger E049/E050, exact KKT active-set
  enumeration, commit 72dc947): E041/E042 artifacts reproduce with 0
  differences. Do NOT re-pin them to "silence" drift — there is none.
- Data inputs are pinned and the suite runs offline (`QUANT_RESEARCH_OFFLINE=1`);
  cache coverage is enforced by `scripts/check_data_coverage.py` (ledger E048).
  E029 fundamentals pinned in `data/fundamentals/`; E030 16-ETF panel committed.

## Key commands

```bash
SEED=42 bash scripts/check.sh                              # fast check (~seconds)
SEED=42 python3 run_all_verification.py                    # verify-quick (~8 min)
SEED=42 python3 run_all_verification.py --extended         # +18 drivers (~21 min)
SEED=42 python3 run_all_verification.py --full             # E042 n_sim=50 + grid (~15 min)
SEED=42 python3 run_all_verification.py --restore-only     # recover goldens after a killed run
SEED=42 python3 experiments/run_e042.py --n-sim 50         # min-var confirmatory (PARTIAL)
```

## Critical conventions (from AGENTS.md — binding)

- NEVER leave a verification run half-finished: it overwrites
  `experiments/*.json` and restores them afterwards, via the gitignored
  `.verify_snapshot/` (with `ACTIVE.json` pid marker). Recover with
  `--restore-only` or `git checkout -- experiments/`.
- NEVER commit verification output, and never re-pin goldens
  (`scripts/check_golden_baseline.py --update`) as a side effect of a run.
  Re-pinning is only for a deliberate, ledger-recorded code change.
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention;
  overnight decomposition is reported alongside for every strategy.
- Pre-register new experiments (gates + falsification expectations) before
  execution; sensitivity grids are reported, not gated. Record negative
  results honestly (REJECTED / PARTIAL) in the ledger.
- Ignore `.github/workflows/` cleanup behaviour described in AGENTS.md:
  the CI gate workflow cannot be created by automated agents; the template
  is at `.github/workflow-templates/verification-gate.yml`.

## Handoff hygiene

This repo root and `.handoff/` contain thousands of legacy timestamped
handoff files. Ignore them. The authoritative pointers are the symlinks
`CURRENT.md`, `.handoff.md`, and `HANDOFF.md` (repo root) and
`.handoff/CURRENT.md`, all retargeted at handoff time to this file.
When you finish your session, leave your own handoff the same way: write a
new `.handoff/handoff_<UTC-timestamp>_INITIAL_TASK.md` stating verified
facts (not boilerplate), then retarget those pointer symlinks to it.
