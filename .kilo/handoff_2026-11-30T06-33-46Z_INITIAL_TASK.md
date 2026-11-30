# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-11-30T06:33:46Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Initial Task for Next Session (CLEAR)

Default: await explicit user instructions. Do not invent experiments, change gates/outcomes, or modify canonical artifacts unprompted.

1. Confirm no active verification run — `.verify_snapshot/` must not exist; recover with `SEED=42 python3 run_all_verification.py --restore-only` if a live `ACTIVE.json` owner exists (never delete a live snapshot).
2. Run `SEED=42 bash scripts/check.sh` (fast offline guards) before any code change.
3. Report status and stop. Do not write another handoff as a side effect.

## Guardrails

- `experiments/*.json` are committed goldens; never commit verification output or leave a run half-finished.
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention.
- Do not re-pin golden/data baselines, overwrite goldens, create CI workflows, or commit unless explicitly asked.
- Optimizer validates on problem constraints, not solver exit status (ledger E049/E050).
