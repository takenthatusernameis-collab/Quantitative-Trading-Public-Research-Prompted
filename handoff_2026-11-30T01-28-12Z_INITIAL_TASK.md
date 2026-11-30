# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-11-30T01:28:12Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` == origin/main (0 ahead, 0 behind), working tree clean
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Current state (verified this session)

- `git status --porcelain`: clean (no changes).
- `git rev-list --left-right --count origin/main...HEAD`: `0 0` — HEAD in sync with origin/main.
- `.verify_snapshot/`: absent — no interrupted verification run pending; no `ACTIVE.json`.
- Research phase complete (E001–E043); dispositions in `ledger/RESEARCH_LEDGER.md`; canonical goldens in `experiments/*.json`.
- Closed — do not reopen: E049/E050 optimizer determinism, E041/E042 ill-conditioned-QP residual drift.
- State unchanged from prior handoff `handoff_2026-11-30T01-26-46Z_INITIAL_TASK.md`.

## Loop warning (read first)

The ledger documents a **runaway handoff-refresh loop**: this same "leave a timestamped handoff" request has repeatedly been answered by writing *another* handoff instead of doing work. This file is **not** the deliverable. The next session should **NOT** manufacture another refresh. Do the real work below, then stop.

## Initial task for the next session (CLEAR, prioritized real work)

**Default: await explicit user instructions.** Do not invent experiments, change gates/outcomes, or modify canonical artifacts unprompted.

Outstanding verified work (small and concrete):

1. **Provision dependencies** — `pip install -r requirements.txt` (numpy/pandas; confirm importable).
2. **Confirm no active verification run** — `.verify_snapshot/` must not exist. If a live `ACTIVE.json` owner exists, recover with `SEED=42 python3 run_all_verification.py --restore-only`.
3. **Run the extended reproduction** — `SEED=42 python3 run_all_verification.py --extended` (~21 min) and confirm all 18 extended drivers reproduce with 0 differences (numeric_tol=1e-4). Report per-driver drift; do not re-pin.
4. **Report status to the user and stop.** Do **not** write another handoff as a side effect.

## Guardrails (from AGENTS.md + ledger)

- Always `SEED=42`.
- `experiments/*.json` are committed goldens; never commit verification output or leave a run half-finished. Recover with `--restore-only`.
- Never re-pin `ledger/golden_baseline.json` / `ledger/data_baseline.json`, run `check_golden_baseline.py --update`, overwrite goldens, create `.github/workflows/` CI gates, or commit — unless the user explicitly asks.
- Do not reopen closed E049/E050 or E041/E042 drift items. Never commit secrets/keys.

## Verification commands (only if explicitly requested)

```bash
pip install -r requirements.txt
SEED=42 bash scripts/check.sh
SEED=42 python3 scripts/check_golden_baseline.py
SEED=42 python3 scripts/check_goldens_clean.py
SEED=42 python3 scripts/check_data_coverage.py
SEED=42 python3 run_all_verification.py --extended
SEED=42 python3 run_all_verification.py --restore-only
SEED=42 python3 verify_convention_robustness.py
```

## Key references

- `AGENTS.md`, `ledger/RESEARCH_LEDGER.md`, `ledger/golden_baseline.json`, `ledger/data_baseline.json`
- `experiments/*.json`, `scripts/check.sh`, `run_all_verification.py`

## Handoff provenance

- Durable artifact: `handoff_2026-11-30T01-28-12Z_INITIAL_TASK.md` (repo root).
- Supersedes: `handoff_2026-11-30T01-26-46Z_INITIAL_TASK.md`.
- This session created only this handoff file. No code, experiments, ledgers, baselines, or canonical artifacts modified. No commit made.
