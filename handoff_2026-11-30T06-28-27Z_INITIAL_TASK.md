# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-11-30T06:28:27Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `d420d920a39c971ec05dd96be9cabe757d94067d` (`main...origin/main`)
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Current State (verified live at handoff creation, 2026-11-30T06:28:27Z)

- `git status --short --branch`: only tracked `__pycache__/*.pyc` bytecode noise (ignored-class, not research artifacts); no experiment/golden changes.
- `.verify_snapshot/` and `.verify_reports/`: absent — no interrupted/pending verification run, no live owner (not checked here but no snapshot dirs observed).
- Research phase complete (**E001–E043**). Dispositions in `ledger/RESEARCH_LEDGER.md`.
- Closed/resolved — **do not reopen** E049/E050 or E041/E042 residual ill-conditioned-QP drift; **do not re-pin** E041/E042 artifacts.

## Initial Task for Next Session (CLEAR)

**Default action: wait for explicit user instructions.** Do not invent experiments, run the full verification suite unprompted, change promotion gates/outcomes, or modify golden/baseline artifacts without direction.

1. **Confirm no active verification run** — `.verify_snapshot/` must not exist; if a live `ACTIVE.json` owner exists, recover with `SEED=42 python3 run_all_verification.py --restore-only`; do NOT delete a live snapshot.
2. **Re-verify the baseline** — `SEED=42 python3 scripts/check_golden_baseline.py` → expect "ALL 107 PINNED GOLDEN ARTIFACTS MATCH".
3. **Confirm data coverage** — `SEED=42 python3 scripts/check_data_coverage.py` (expect 35 pinned inputs present/tracked/unchanged).
4. **Fast sanity check** — `SEED=42 bash scripts/check.sh` (offline, seconds) — only if deps installed.
5. **Report status to user and await direction.** Baseline is clean; no surgical recovery needed.

**Do not** re-pin artifacts, run `check_golden_baseline.py --update`, overwrite goldens, or write another handoff as a side effect. Do not commit unless the user explicitly asks.

## Guardrails

- Never commit driver verification output over canonical goldens.
- Never re-pin `ledger/golden_baseline.json` or `ledger/data_baseline.json` without explicit, intentional re-baseline instruction.
- Do not reopen closed E049/E050 or E041/E042 drift items.
- Do not create `.github/workflows/` CI gates as an automated agent.
- Do not change pre-registered gates, sensitivity grids, or outcomes without explicit justification and a ledger update.
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention (overnight reported alongside).

## Verification Commands (only if explicitly requested)

```bash
SEED=42 bash scripts/check.sh
SEED=42 python3 scripts/check_golden_baseline.py
SEED=42 python3 scripts/check_goldens_clean.py
SEED=42 python3 scripts/check_data_coverage.py
SEED=42 python3 run_all_verification.py --restore-only
SEED=42 python3 verify_convention_robustness.py
```

## Handoff Provenance

- **Supersedes (most recent prior handoff seen at creation time):** `handoff_2026-11-29T21-18-05Z_INITIAL_TASK.md`.
- **Durable copy:** this file in the repo root.
- **Note:** multiple concurrent agent sessions write handoffs; timestamped file is the durable record.

(End of file)
