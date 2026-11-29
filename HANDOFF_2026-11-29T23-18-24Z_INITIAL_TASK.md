# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-11-29T23:18:24Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `f7cb39a1d6c8c25e8854595dc8dc0400f78971ea` (`chore(kilo): checkpoint agent session`; `main...origin/main`, up to date)
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Current State (verified live at handoff creation, 2026-11-29T23:18:24Z)

- `git rev-parse HEAD` == `git rev-parse origin/main` == `f7cb39a1…` (0 ahead / 0 behind).
- `git status --short`: only ignored bytecode noise modified (`scripts/__pycache__/*.pyc`, `src/__pycache__/*.pyc`, `tests/__pycache__/*.pyc`). `git diff --name-only HEAD -- experiments/ ledger/ data/` is **empty** — canonical artifacts untouched.
- Research phase complete (**E001–E043**). Dispositions in `ledger/RESEARCH_LEDGER.md`.
- Closed/resolved — **do not reopen**: E049/E050 optimizer determinism, E041/E042 residual ill-conditioned-QP drift. **Do not re-pin** E041/E042 artifacts to silence drift (no remaining tolerance violation exists to silence).

## ⚠️ Repo Hygiene — the handoff-refresh loop (read first)

This repository is in a documented runaway handoff-refresh loop (**ledger E652–E784**): ~94.8% of tracked files are handoff artifacts. **Writing another handoff is not real work.** This handoff exists only because the user explicitly requested a durable handoff; do not perpetuate the loop on your own initiative.

## Initial Task for Next Session (CLEAR)

**Default action: wait for explicit user instructions.** Do not invent experiments, run the full verification suite unprompted, change promotion gates/outcomes, modify golden/baseline artifacts, or write another handoff as a side effect.

**Real task (fix real state, then stop):**

1. **Install dependencies** — `pip install -r requirements.txt` (numpy/pandas currently missing; this is the one real blocker).
2. **Confirm no active verification run** — `.verify_snapshot/` must not exist. If a live `ACTIVE.json` owner exists, recover with `SEED=42 python3 run_all_verification.py --restore-only`; do NOT delete a live snapshot.
3. **Re-confirm the baseline** — `SEED=42 python3 scripts/check_golden_baseline.py` → expect "ALL 107 PINNED GOLDEN ARTIFACTS MATCH".
4. **Confirm data coverage** — `SEED=42 python3 scripts/check_data_coverage.py` (expect 35 pinned inputs present/tracked/unchanged).
5. **Fast sanity check** — `SEED=42 bash scripts/check.sh` (offline, seconds) — only after deps are installed.
6. **Report status to user and await direction.** The baseline is clean; no surgical recovery is needed.

**Do not** re-pin artifacts, run `check_golden_baseline.py --update`, overwrite goldens, or write another handoff as a side effect. Do not commit unless the user explicitly asks.

## Guardrails

- Never commit driver verification output over canonical goldens; never leave a verification run half-finished (recover with `--restore-only`).
- Never re-pin `ledger/golden_baseline.json` or `ledger/data_baseline.json` without explicit, intentional re-baseline instruction.
- Do not reopen closed E049/E050 or E041/E042 drift items.
- Do not create `.github/workflows/` CI gates as an automated agent.
- Do not change pre-registered gates, sensitivity grids, or outcomes without explicit justification and a ledger update.
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention (overnight decomposition reported alongside).
- No separate linter; run `python3 -m py_compile` on changed files.

## Verification Commands (only if explicitly requested)

```bash
pip install -r requirements.txt
SEED=42 bash scripts/check.sh
SEED=42 python3 scripts/check_golden_baseline.py
SEED=42 python3 scripts/check_goldens_clean.py
SEED=42 python3 scripts/check_data_coverage.py
SEED=42 python3 run_all_verification.py --restore-only
SEED=42 python3 verify_convention_robustness.py
```

## Handoff Provenance

- **Durable copy:** this timestamped file in the repo root.
- **Note:** multiple concurrent sessions write handoffs and repoint the `next` / `latest` / `initial_task` symlinks; those pointers may be repointed again by other sessions. This timestamped file is the durable record.

(End of file)