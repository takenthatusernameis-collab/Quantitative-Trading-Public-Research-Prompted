# INITIAL TASK — Durable Handoff for Next Agentic Work Session

**Timestamp (UTC):** 2026-12-25T21-15-25Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` — `78b51371006c7032984eda89a562ffb5f855394a` (== `origin/main`), working tree clean
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

## Current state (observed at handoff)

- **Research phase:** complete (E001–E043). Authoritative dispositions and surviving validated strategies are in `ledger/RESEARCH_LEDGER.md`.
- **Verification snapshot:** `.verify_snapshot/` and `.verify_reports/` absent. No interrupted verification pending.
- **Working tree:** clean on `main`, in sync with `origin/main`. No source, experiment, ledger, baseline, or data files changed.
- **Integrity guards pass (run just before this handoff):**
  - `check_golden_baseline.py` → ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT
  - `check_goldens_clean.py` → ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD
  - `check_data_coverage.py` → ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED
- **Dependencies NOT provisioned:** system Python 3.12.3 has no numpy; run `pip install -r requirements.txt` before any driver or verification run.
- **Closed — do not reopen:** E049/E050 (optimizer determinism + exact KKT enumeration) and E041/E042 residual ill-conditioned QP drift (~1-ulp, ~1e-05). Do **not** re-pin E041/E042 artifacts to silence drift.

## Initial task for the next session (CLEAR)

**Default: await explicit user instructions.** Do not invent new experiments, run verification unprompted, change pre-registered gates/outcomes, or modify golden/baseline artifacts without explicit direction.

### Before any substantive work (if requested)

1. `git status --short --branch` — confirm HEAD/remote alignment and note uncommitted files.
2. Confirm `.verify_snapshot/` is absent. If stale/interrupted: `SEED=42 python3 run_all_verification.py --restore-only` (or restore pinned goldens per `AGENTS.md`) **before** other work.
3. Install deps if needed: `pip install -r requirements.txt`.
4. Run `SEED=42 bash scripts/check.sh` (or `make check`) before committing any substantive change.

### If verification / reproduction is explicitly requested

- Always use **`SEED=42`**.
- Scopes (see `AGENTS.md`): `make check` (fast guards), `SEED=42 python3 verify_convention_robustness.py` (read-only), `SEED=42 python3 run_all_verification.py` (quick), `--extended`, `--full`, `--restore-only`.
- Verification overwrites and restores `experiments/*.json`; **never leave a run half-finished** and **never commit verification output** over goldens. Restore if interrupted: `SEED=42 python3 run_all_verification.py --restore-only`.
- Do **not** re-pin `ledger/golden_baseline.json` or `ledger/data_baseline.json` to silence drift.

## Guardrails

- Always use **SEED=42** for reproducibility/verification runs.
- Never commit driver verification output over canonical goldens (`experiments/*.json`).
- Never re-pin `ledger/golden_baseline.json` or `ledger/data_baseline.json` without explicit, intentional re-baseline instruction and ledger justification.
- Do not reopen closed E049/E050 or E041/E042 drift items.
- Do not create `.github/workflows/` CI gates as an automated agent (template: `.github/workflow-templates/verification-gate.yml`; maintainer action required).
- Do not change pre-registered gates, sensitivity grids, falsification expectations, or outcomes without explicit justification and a ledger update.
- Never commit secrets/keys; never log secrets.

## Key references

- `AGENTS.md` — commands, reproducibility, baseline/guard invariants
- `ledger/RESEARCH_LEDGER.md` — dispositions and open items (last research entry E043)
- `ledger/golden_baseline.json`, `ledger/data_baseline.json` — pinned fingerprints
- `experiments/*.json` — canonical research artifacts
- `scripts/check.sh`, `run_all_verification.py`
- `scripts/check_golden_baseline.py`, `check_goldens_clean.py`, `check_data_coverage.py`

## Handoff provenance

- **Durable artifact (this session):** `handoff_2026-12-25T21-15-25Z_INITIAL_TASK.md` (repo root), mirrored to `ledger/HANDOFF.md` and summarized in `kilo_handoff.md`.
- **Supersedes operationally:** prior `HANDOFF_2026-12-25T21-12-31Z_INITIAL_TASK.md`, `handoff_2026-12-25T21-14-02Z_INITIAL_TASK.md` and `handoff_2026-12-25T21-11-47Z_INITIAL_TASK.md` (retained for history).
- This session created this durable handoff only. No code, experiments, ledgers, baselines, or canonical artifacts were modified. No commit was requested.

## Post-handoff working-tree state

This handoff is intentionally left uncommitted (no commit was requested). The working tree is dirty only by the new untracked timestamped handoff file, the updated `ledger/HANDOFF.md` mirror, and the updated `kilo_handoff.md` summary. `experiments/`, `src/`, `scripts/`, and all tracked research artifacts are unchanged; the three SHA guards pass. Do not revert the handoff mirrors to force a clean tree; commit only if the user explicitly asks.

(End of file)