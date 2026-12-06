# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-12-06T03:42:17Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `568bf529bf08011e1228125c151a4119b02143ac` (in sync with `origin/main`)
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Current state (verified live at handoff)

- `git status --short --branch` → `main...origin/main` in sync; working tree clean (no tracked changes; untracked `__pycache__` noise may appear, safe to ignore).
- `experiments/`, `ledger/`, `data/` → clean; no canonical artifact changed by this session.
- `.verify_snapshot/` and `.verify_reports/` → absent; no interrupted or live verification run pending; nothing to recover.
- Research phase complete (**E001–E043**); dispositions in `ledger/RESEARCH_LEDGER.md`.
- Closed — **do not reopen**: E049/E050 optimizer determinism (exact KKT active-set enumeration) and E041/E042 ill-conditioned-QP residual drift (~1-ulp, ~1e-05). **Do not** re-pin E041/E042 artifacts to silence drift — there is no remaining tolerance violation.

## Initial task for the next session (CLEAR)

**Default: await explicit user instructions.** Do not invent new experiments, change pre-registered gates/outcomes, run verification unprompted, modify golden/baseline artifacts, commit, or write another handoff as a side effect without explicit direction.

Outstanding concrete work, only if asked:

1. **Provision dependencies** — `pip install -r requirements.txt`; confirm numpy/pandas/scipy importable.
2. **Confirm no active verification run** — `.verify_snapshot/` must not exist. If a live `ACTIVE.json` owner exists, recover with `SEED=42 python3 run_all_verification.py --restore-only`; never delete a live snapshot.
3. **Run extended reproduction** — `SEED=42 python3 run_all_verification.py --extended` (≈21 min); confirm all 18 extended drivers reproduce with 0 differences (numeric_tol=1e-4).
4. **Report status to the user and stop.** Do not write another handoff unless explicitly asked.

## Guardrails (from AGENTS.md + ledger)

- Always use **SEED=42** for reproducibility/verification runs.
- Never commit driver verification output over canonical goldens (`experiments/*.json`); never leave a run half-finished. Recover with `--restore-only` (or `git checkout <pinned-commit> -- experiments/<file>`).
- Never re-pin `ledger/golden_baseline.json` / `ledger/data_baseline.json` or run `--update` without explicit intentional re-baseline instruction + ledger justification.
- Do not create `.github/workflows/` CI gates as an automated agent (template exists; maintainer action required).
- Never commit secrets/keys; never log secrets.

## Verification commands (only if explicitly requested)

```bash
pip install -r requirements.txt
SEED=42 bash scripts/check.sh
SEED=42 python3 scripts/check_golden_baseline.py
SEED=42 python3 scripts/check_goldens_clean.py
SEED=42 python3 scripts/check_data_coverage.py
SEED=42 python3 run_all_verification.py --restore-only
SEED=42 python3 verify_convention_robustness.py
```

## Handoff provenance

- **Durable artifact (this session):** `handoff_2026-12-06T03-42-17Z_INITIAL_TASK.md` (repo root).
- **Supersedes (most recent prior):** `handoff_2026-12-06T03-33-07Z_INITIAL_TASK.md`.
- This session created this durable handoff only. No code, experiments, ledgers, baselines, or canonical artifacts were modified.
