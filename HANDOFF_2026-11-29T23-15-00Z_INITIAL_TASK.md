# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-11-29T23:15:00Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `fc9f60fdd62bc8c63c4f40d37f333bd12902c92b` (`main...origin/main`)
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Current State (verified live at handoff creation, 2026-11-29T23:15:00Z)

- `git status --short --branch`: only `__pycache__/*.pyc` bytecode noise modified; no research artifacts changed.
- `.verify_snapshot/` and `.verify_reports/`: not in use by this session.
- Research phase complete (**E001–E043**); dispositions in `ledger/RESEARCH_LEDGER.md`.
- Closed/resolved — **do not reopen** E049/E050 or E041/E042 residual ill-conditioned-QP drift; **do not re-pin** E041/E042 artifacts.

## Initial Task for Next Session (CLEAR)

**Default action: wait for explicit user instructions.** Do not invent experiments, run the full verification suite unprompted, change promotion gates/outcomes, or modify golden/baseline artifacts without direction.

**If dependencies are missing**, install first: `pip install -r requirements.txt` (numpy/pandas). Then, only if requested:
1. Confirm no active verification run (`.verify_snapshot/` absent or recover with `--restore-only`).
2. `SEED=42 python3 scripts/check_golden_baseline.py` → expect "ALL 107 PINNED GOLDEN ARTIFACTS MATCH".
3. `SEED=42 python3 scripts/check_data_coverage.py`.
4. `SEED=42 bash scripts/check.sh`.
5. Report status and await direction.

**Do not** re-pin artifacts, overwrite goldens, or commit unless explicitly asked.

## Guardrails

- Never commit driver verification output over canonical goldens.
- Never re-pin `ledger/golden_baseline.json` or `ledger/data_baseline.json` without explicit instruction.
- Do not reopen closed E049/E050 or E041/E042 drift items.
- Do not create `.github/workflows/` CI gates as an automated agent.
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention (overnight reported alongside).

## Handoff Provenance

- **Supersedes (most recent prior handoff seen at creation time):** `HANDOFF_2026-11-29T23-14-42Z_INITIAL_TASK.md`.
- **Durable copy:** this file in the repo root.

(End of file)
