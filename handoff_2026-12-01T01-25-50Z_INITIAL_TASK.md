# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-12-01T01:25:50Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Loop warning

Do not manufacture another handoff as a substitute for real work. Do the real
work, then stop. This file is the durable record; timestamped file wins over
any repointed `handoff_CURRENT.md`/`handoff_LATEST.md` symlink.

## Initial Task for Next Session (CLEAR)

**Default: await explicit user instructions. Do not invent experiments, change
gates/outcomes, or modify canonical artifacts unprompted.**

Outstanding work:
1. Provision deps: `pip install -r requirements.txt` (confirm numpy/pandas importable).
2. Confirm no active verification run (`.verify_snapshot/` absent; recover with
   `SEED=42 python3 run_all_verification.py --restore-only` if live).
3. Run extended reproduction: `SEED=42 python3 run_all_verification.py --extended`
   (≈21 min); confirm all 18 extended drivers reproduce with 0 differences.
4. Report status and stop. Do not write another handoff as a side effect.

## Guardrails
- `experiments/*.json` are committed goldens; never commit verification output.
- Always `SEED=42`. Close-to-close primary (overnight alongside).
- Do not re-pin golden/data baselines, create CI workflows, or commit unless
  explicitly asked.

## Handoff Provenance
- Supersedes most recent prior handoff seen at creation:
  `handoff_2026-12-01T01-23-24Z_INITIAL_TASK.md`.
- Durable copy: this timestamped file in repo root.
- This session did not touch ledger, artifacts, or commit.
