# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-12-13T05:38:41Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `c389e234f0a51b513bcab4e7c26ec9fb6ee7f73e` (in sync with `origin/main`)
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Read this first — the loop warning (do not skip)

The ledger and the handoff chain document a **runaway handoff-refresh loop**: the
"leave a timestamped handoff" request has been answered over and over by writing
*another* handoff instead of doing work. This file is **not** the deliverable and
must **not** be used as a substitute for real work. The next session should
**NOT** manufacture another refresh unless explicitly asked. Do the real work,
then stop.

This handoff was written only because the user explicitly requested it in this
session. It is a durable record, not a task to be re-triggered.

## Current state (verified live, first-hand, 2026-12-13T05:38:41Z)

- `git rev-parse HEAD` → `c389e234f0a51b513bcab4e7c26ec9fb6ee7f73e`; `git status --short --branch`
  → `main...origin/main` (in sync). Working tree clean.
- `experiments/`, `ledger/`, `data/` → **clean** (no canonical artifact changed).
- `.verify_snapshot/` and `.verify_reports/` → **absent** (no interrupted or live
  verification run; nothing to recover).
- Research phase complete (**E001–E043**); dispositions in
  `ledger/RESEARCH_LEDGER.md`. Closed — **do not reopen**: E049/E050 optimizer
  determinism (exact KKT active-set enumeration) and E041/E042 ill-conditioned-QP
  residual drift (~1-ulp, ~1e-05). **Do not** re-pin E041/E042 to silence drift —
  there is no remaining tolerance violation.

## Initial task for the next session (CLEAR, prioritized real work)

**Default: await explicit user instructions. Do not invent experiments, change
pre-registered gates/outcomes, run verification unprompted, or modify
golden/baseline artifacts without explicit direction.**

Outstanding verified work (small and concrete), only if asked:

- `make check` (convention robustness + template validation) — fast, offline.
- `SEED=42 python3 run_all_verification.py` — quick full verification (~8 min).
- `SEED=42 python3 run_all_verification.py --extended` — extended verification.
- `SEED=42 python3 run_all_verification.py --full` — full verification
  (E042 n_sim=50 + 96-config sensitivity grid).

If a verification run is interrupted, recover with
`SEED=42 python3 run_all_verification.py --restore-only` (or
`git checkout -- experiments/`).

Do not leave this session's work half-finished: a killed verification run leaves
`.verify_snapshot/ACTIVE.json` behind and `scripts/check_goldens_clean.py` will
fail until recovered.

## Constraints carried forward

- Never re-pin E041/E042 artifacts (ledger E049/E050); no remaining tolerance
  violation to silence.
- Never commit verification output; restore goldens before committing.
- Never reopen closed research (E001–E043) or move goalposts post-hoc.
- Do not manufacture another handoff refresh unless explicitly requested.
