# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-11-28T21:50:18Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main`, HEAD `b322da4b` ("chore(kilo): checkpoint agent session")
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Current state (verified this session)

- `git status --short`: ` M src/__pycache__/cache_keys.cpython-312.pyc` (pycache noise; no source/artifact changes).
- Research phase complete (E001–E043 per AGENTS.md); surviving validated strategies in `ledger/RESEARCH_LEDGER.md`; canonical goldens in `experiments/*.json`.
- `.verify_snapshot/` absent — no interrupted verification run pending.
- Dependencies not provisioned this session.
- Closed — do not reopen: E049/E050 (optimizer determinism + exact KKT enumeration) and E041/E042 residual ill-conditioned QP drift (~1-ulp, ~1e-05). Do **not** re-pin E041/E042 artifacts to silence drift.

## Initial task for the next session (CLEAR, prioritized)

**Default: await explicit user instructions.** Do not invent experiments, run verification unprompted, move pre-registered gates, or touch golden/baseline/canonical artifacts without explicit direction.

If autonomous action is required, in order:

1. Verify and stop: confirm `git status --short --branch` cleanliness and HEAD/remote alignment; if clean, report state and stop.
2. Reproduce (real work): `pip install -r requirements.txt`, then `SEED=42 python3 run_all_verification.py --extended`. Report per-driver drift; do not re-pin.
3. Revisit E041/E042 QP drift only if step 2 shows a new structural difference.
4. Cleanup: propose (do not execute) `.gitignore` + `git rm --cached` plan for handoff/pycache accumulation; let user decide.
5. Pre-registered research only if explicitly requested (`pre_registered` block, falsification, sensitivity grid before execution).

## Guardrails

- Always use `SEED=42`.
- Never commit driver verification output over canonical goldens (`experiments/*.json`).
- Never re-pin `ledger/golden_baseline.json` or `ledger/data_baseline.json` without explicit re-baseline instruction.
- Do not reopen closed E049/E050 or E041/E042 drift items.
- Do not create `.github/workflows/` CI gates as an automated agent (template: `.github/workflow-templates/verification-gate.yml`; maintainer action required).
- Never commit secrets/keys; never log secrets.
- Do not manufacture another handoff refresh to look busy.

## Key references

- `AGENTS.md`, `ledger/RESEARCH_LEDGER.md`, `ledger/golden_baseline.json`, `ledger/data_baseline.json`
- `experiments/*.json`, `scripts/check.sh`, `run_all_verification.py`

## Handoff provenance

- Durable artifact (this session): `handoff_2026-11-28T21-50-18Z_INITIAL_TASK.md` (repo root).
- Supersedes operationally prior `HANDOFF_*` / `handoff_*` artifacts (retained for history).
- This session created this durable handoff only. No code, experiments, ledgers, baselines, or canonical artifacts modified. No commit made by this session (HEAD `b322da4b` predates this session).
