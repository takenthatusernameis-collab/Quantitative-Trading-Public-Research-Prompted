# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-11-29T11:09:23Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` == origin/main (`0 0` ahead/behind), HEAD `3dfccd0d` ("chore(kilo): checkpoint agent session")
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Current state (observed this session)

- `git status --porcelain`: only `src/__pycache__/cache_keys.cpython-312.pyc` modified (a compiled cache artifact, not a source change). No source/ledger/experiment changes.
- `git rev-list --left-right --count origin/main...HEAD`: `0	0` — HEAD in sync with origin/main.
- `.verify_snapshot/ACTIVE.json`: absent — no interrupted verification run pending.
- Research phase complete (E001–E043); surviving strategies in `ledger/RESEARCH_LEDGER.md`; canonical goldens in `experiments/*.json`.
- Prior handoff `HANDOFF_2026-11-29T11-05-27Z_INITIAL_TASK.md` flagged 5 contaminated experiment files (`cointegration_large_liquid`, `dollar_neutral_lowbeta_large_liquid`, `e037_portfolio`, `e042_lead_config_confirmatory`, `pairs_large_liquid`) requiring recovery from commit `c5038332`. HEAD has since advanced (`13da5052` -> `3dfccd0d`) via checkpoint commits, so that task's completion status is **unverified** — re-verify first (task item 1 below).

## Initial task for the next session (CLEAR, prioritized)

**Default: await explicit user instructions.** Do not invent experiments, run verification unprompted, move pre-registered gates, or touch golden/baseline/canonical artifacts without explicit direction.

If autonomous action is required, in order:

1. Confirm no active run: `.verify_snapshot/` must be absent (it is, as of this handoff).
2. Provision deps if needed: `python3 -m pip install -r requirements.txt`.
3. Re-verify the pinned golden baseline: `SEED=42 python3 scripts/check_golden_baseline.py`. If it FAILs on the 5 files above, recover them: `git checkout c5038332 -- experiments/<each file>` (commit `c5038332` is an ancestor of HEAD and its blobs match the pinned sha256 — re-confirm per file before applying).
4. Re-verify: `SEED=42 python3 scripts/check_golden_baseline.py` → expect ALL 107 MATCH.
5. `SEED=42 python3 scripts/check_data_coverage.py` → expect PASS (35 pinned data inputs).
6. `SEED=42 bash scripts/check.sh` → expect PASS (goldens clean + baseline pinned + template valid).
7. Show the recovery diff and **commit only if the user explicitly asks.**
8. Otherwise stop and report state; do not manufacture follow-up handoffs to look busy.

## Guardrails (do not violate)

- Always use `SEED=42`.
- Never re-pin `ledger/golden_baseline.json` or `ledger/data_baseline.json` to silence drift; re-pinning is only for a deliberate code change recorded in `ledger/RESEARCH_LEDGER.md` first (E050 precedent).
- Never commit verification output over canonical goldens. If a run is interrupted, restore with `run_all_verification.py --restore-only` or `git checkout c5038332 -- experiments/` — never plain `git checkout -- experiments/` (that restores whatever HEAD holds).
- Never leave a verification run half-finished.
- Commit only on explicit user request.
- Do not reopen closed items (E049/E050 optimizer determinism; E041/E042 QP drift — closed, artifacts reproduce with 0 diffs).
- Do not create `.github/workflows/` CI gates as an automated agent (template only; maintainer creates via UI).
- Never commit secrets/keys.

## Key references

- `AGENTS.md`, `ledger/RESEARCH_LEDGER.md`, `ledger/golden_baseline.json`, `ledger/data_baseline.json`
- `experiments/*.json`, `scripts/check.sh`, `scripts/check_golden_baseline.py`, `scripts/check_data_coverage.py`, `run_all_verification.py`

## Handoff provenance

- Supersedes `HANDOFF_2026-11-29T11-05-27Z_INITIAL_TASK.md`. This file is the authoritative initial-task message for the next session.
- No code, experiments, ledgers, baselines, or canonical artifacts modified this session. No commit made (HEAD `3dfccd0d` predates this session).
- Durable artifact: `handoff_2026-11-29T11-09-23Z_INITIAL_TASK.md` (repo root). `.handoff.md` repointed to this file.

Handoff written by agent at 2026-11-29T11:09:23Z.
