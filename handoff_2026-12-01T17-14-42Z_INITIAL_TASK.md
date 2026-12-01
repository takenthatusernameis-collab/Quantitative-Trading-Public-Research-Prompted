# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-12-01T17-14-42Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `db28dd1a4856993c8a2b45146997b9f42853b40a`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Clear Initial Task for Next Session

Default: await explicit user instructions. Do not invent experiments, change gates/outcomes, or modify canonical artifacts unprompted.

1. Confirm no active verification run (`.verify_snapshot/` absent; if live `ACTIVE.json`, recover with `--restore-only`).
2. Run extended reproduction if requested: `SEED=42 python3 run_all_verification.py --extended`.
3. Report status and stop; do not write another handoff as a side effect.

## Guardrails

- `experiments/*.json` are committed goldens; never commit verification output or leave a run half-finished.
- Always `SEED=42`. Close-to-close primary convention.
- Do not re-pin baselines, overwrite goldens, create CI workflows, or commit unless explicitly asked.

## Handoff Provenance

- Supersedes: `handoff_2026-12-01T14-13-27Z_INITIAL_TASK.md`.
- Durable copy: this timestamped file in repo root.