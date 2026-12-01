# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-12-01T04-33-29Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `b6ee04f6dcf4e9f412c5b4c3b7ff78c23f066738`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Read this first — the loop warning (do not skip)

This repository has a long history of `*INITIAL_TASK.md` handoff refreshes. Writing another handoff is **not** the deliverable and must **not** substitute for real work. The next session should **NOT** manufacture another refresh unless explicitly asked. Do the real work below (only if the user asks), then stop.

## Current State (verified live, first-hand, 2026-12-01T04-33-29Z)

- `git status --short` → only `src/__pycache__/cache_keys.cpython-312.pyc` (ignored bytecode) modified; `experiments/`, `data/`, `ledger/` are **clean**.
- `main` HEAD = `4511b416`.
- `.verify_snapshot/` and `.verify_reports/` → **absent** (no interrupted or live verification run; nothing to recover).
- Research phase complete (**E001–E043**); dispositions in `ledger/RESEARCH_LEDGER.md`. Closed — **do not reopen**: E049/E050 optimizer determinism and E041/E042 ill-conditioned-QP residual drift. **Do not** re-pin E041/E042 to silence drift — there is no remaining tolerance violation.

## Initial Task for Next Session (CLEAR, prioritized real work)

**Default: await explicit user instructions. Do not invent experiments, change gates/outcomes, or modify canonical artifacts unprompted.**

Outstanding verified work (small and concrete):

1. **Confirm no active verification run** — `.verify_snapshot/` must not exist. If a live `ACTIVE.json` owner exists, recover with `SEED=42 python3 run_all_verification.py --restore-only`; never delete a live snapshot.
2. **Run the extended reproduction** — `SEED=42 python3 run_all_verification.py --extended` (≈21 min) and confirm all 18 extended drivers reproduce with 0 differences (numeric_tol=1e-4). Only run this if the user explicitly asks; it is long and concurrent sessions may conflict.
3. **Report status to the user and stop.** Do **not** write another handoff as a side effect, and do **not** create/repoint `handoff_CURRENT.md` / `handoff_LATEST.md` pointers unless explicitly asked.

## Guardrails (from AGENTS.md + ledger)

- `experiments/*.json` are committed goldens; never commit verification output or leave a run half-finished. Recover with `--restore-only` (or `git checkout <pinned-commit> -- experiments/<file>`).
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention (overnight reported alongside).
- Optimizer: validate on the problem's constraints, not the solver exit status (`tests/test_portfolio_opt.py`, ledger E049/E050).
- Do **not** re-pin `ledger/golden_baseline.json` / `ledger/data_baseline.json`, run `check_golden_baseline.py --update`, overwrite goldens, create `.github/workflows/` CI gates, or commit — unless the user explicitly asks.

## Verification Commands (only if explicitly requested)

```bash
SEED=42 bash scripts/check.sh                        # fast offline guards
SEED=42 python3 run_all_verification.py --extended   # 18 drivers + structural match
SEED=42 python3 run_all_verification.py --restore-only # recover interrupted run
```
