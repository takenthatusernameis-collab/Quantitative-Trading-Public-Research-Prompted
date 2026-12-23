# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Timestamp (UTC):** 2026-12-23T03:36:21Z
**Request received (UTC):** 2026-12-23T03:36:21Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Branch / HEAD at handoff:** `main` @ `19d9c5c94506027c16cd1976dcff6588e0decf97`, equal to `origin/main` (`## main...origin/main`, 0 ahead / 0 behind); working tree clean before this handoff apart from this handoff's intentional uncommitted edits.
**Supersedes:** `handoff_2026-12-20T18-55-59Z_INITIAL_TASK.md` (HEAD `c65e48f8` at that time; HEAD advanced to `19d9c5c9`).

> **Stop condition — read before doing anything:** if the only task supplied to the next session is this handoff request, the task is complete: confirm a handoff timestamped after this session's start exists and is current (this one is), re-confirm the clean tree and the three guards below, report that the handoff was written, and **stop**. Do not create another handoff, append a ledger research entry, run the verification suite, or invent work. If the user supplies a different substantive task, do that task instead; write a new handoff only at the end and only if requested.

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything. It is authoritative for commands, golden-file integrity, and reproducibility rules. Then read this file or `ledger/HANDOFF.md` (identical). Ignore every other `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` file.
2. Determine whether a substantive task was supplied with this handoff:
   - **If the only task is this handoff:** the task is complete. Re-confirm `git status --short --branch` (clean apart from this handoff's intentional uncommitted artifacts) and that the three guards below still pass. Report that the handoff was written and stop.
   - **If a different substantive task was supplied:** proceed with that task after the baseline check below.
3. Baseline check before any dependent work:
   - Confirm `git status --short --branch` and current HEAD (`19d9c5`, equal to `origin/main`).
   - Re-run the three pure-SHA-256 guards:
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_golden_baseline.py`
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_goldens_clean.py`
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_data_coverage.py`
4. Only on explicit user request for verification: `SEED=42 python3 run_all_verification.py` (~8 min), `--extended` (~21 min), or `--full`.
5. Only on explicit user request for new research: pre-register first per `AGENTS.md`. Sensitivity grids are reported, not gated.

## Invariants — do not violate (full text in `AGENTS.md`)

- **Seed:** always `SEED=42`. **Convention:** close-to-close primary (v1.2.3), overnight decomposition reported alongside.
- **Goldens:** `experiments/*.json` are canonical (SHA-256 pinned in `ledger/golden_baseline.json`). Never commit verification output; never re-pin as a side effect of a run.
- **Data:** offline reproduction is enforced (`QUANT_RESEARCH_OFFLINE=1` in the suite; `scripts/check_data_coverage.py`).
- **CI:** `.github/workflows/verification-gate.yml` cannot be created by agents; a maintainer must create it from `.github/workflow-templates/verification-gate.yml` via the GitHub UI.
- **Security:** never commit secrets/keys.

## "Done" criteria for this handoff

1. This canonical copy (`ledger/HANDOFF.md`) and the identical timestamped root artifact `handoff_2026-12-23T03-36-21Z_INITIAL_TASK.md` exist and are readable; both name the current HEAD (`19d9c5`).
2. `git status --short --branch` was clean before this handoff. This handoff modifies `ledger/HANDOFF.md`, adds one root file; those handoff artifacts are intentionally uncommitted.
3. No experiments were run, no goldens/baselines were re-pinned, no verification output was committed.

## Provenance of this handoff

- Written at the user's explicit request received 2026-12-23T03:36:21Z; HEAD `19d9c5` and clean-tree state confirmed live before writing. Supersedes the 2026-12-20T18-55-59Z handoff.
- Changes made by this session: this canonical copy at `ledger/HANDOFF.md` and the identical root file `handoff_2026-12-23T03-36-21Z_INITIAL_TASK.md`. No ledger research entry appended, no commit made.
