# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Timestamp (UTC):** 2026-12-23T10:45:05Z
**Request received (UTC):** 2026-12-23T10:45:05Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Branch / HEAD at handoff:** `main` @ `7c2a028ea3fee8e3fc9dbf8d4ee6f7e06103840d`, equal to `origin/main`; working tree clean before this handoff apart from this handoff's intentional uncommitted edits.

**Durable artifacts:** this canonical copy at `ledger/HANDOFF.md`; identical timestamped root artifact at `handoff_2026-12-23T10-45-05Z_INITIAL_TASK.md`.

**Supersedes:** `handoff_2026-12-23T10-43-57Z_INITIAL_TASK.md` (HEAD `877da9f8` at that time; HEAD advanced to `7c2a028e`). All earlier handoffs kept intact but stale.

> **Stop condition — read before doing anything:** if the only task supplied to the next session is this handoff request, the task is complete: confirm a handoff timestamped after this session's start exists and is current (this one is), re-confirm the clean tree and the three guards below, report that the handoff was written, and **stop**. Do not create another handoff, append a ledger research entry, run the verification suite, or invent work.

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything. It is authoritative for commands, golden-file integrity, and reproducibility rules. Then read this file or `ledger/HANDOFF.md` (identical). Ignore every other `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` file.
2. Determine whether a substantive task was supplied:
   - **If only this handoff:** task complete. Re-confirm `git status --short --branch` (clean apart from this handoff's intentional uncommitted artifacts) and the three guards below. Report handoff written and stop.
   - **If a different substantive task:** proceed after baseline check. Verification only via commands in step 4; new research pre-register first per `AGENTS.md`.
3. Baseline check:
   - Confirm `git status --short --branch` and HEAD (`7c2a028e`, equal to `origin/main`). Check `.verify_snapshot/ACTIVE.json` — if present, verify pid live before anything writing `experiments/`.
   - Re-run three pure-SHA-256 guards:
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_golden_baseline.py`
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_goldens_clean.py`
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_data_coverage.py`
   - Provision deps in isolated venv first (system Python 3.12.3 has no numpy).
   - Note `data/panel.parquet` absent/untracked.
4. Only on explicit verification request: `SEED=42 python3 run_all_verification.py` (~8 min), `--extended` (~21 min), or `--full`. Recover interrupted with `--restore-only`.
5. Only on explicit new-research request: pre-register first per `AGENTS.md`.

## Invariants — do not violate (full text in `AGENTS.md`)

- Seed `SEED=42`; convention close-to-close primary (v1.2.3).
- Goldens canonical (SHA-256 pinned in `ledger/golden_baseline.json`); never commit verification output; never re-pin as side effect.
- Closed: E049/E050 optimizer determinism; E041/E042 drift. Do not reopen.
- Data offline reproduction enforced (`QUANT_RESEARCH_OFFLINE=1`).
- CI workflow cannot be created by agents.
- Never commit secrets.

## Done criteria for this handoff

1. `ledger/HANDOFF.md` and `handoff_2026-12-23T10-45-05Z_INITIAL_TASK.md` exist, readable, name HEAD `7c2a028e`.
2. Clean tree before handoff; only handoff artifacts intentionally uncommitted.
3. No experiments run, no goldens/baselines re-pinned, no verification output committed.
4. If no substantive task supplied, next session reports completion and stops.

## Provenance

Written at user's explicit request received 2026-12-23T10:45:05Z; HEAD `7c2a028e` and clean-tree state confirmed live before writing. Supersedes `handoff_2026-12-23T10-43-57Z_INITIAL_TASK.md`. Changes: canonical copy at `ledger/HANDOFF.md` and identical root file `handoff_2026-12-23T10-45-05Z_INITIAL_TASK.md`. No ledger research entry, no commit, no new research/verification run, no new alias names or mirror directories.
