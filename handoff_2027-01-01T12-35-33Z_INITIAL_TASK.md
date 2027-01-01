# Agentic Work Session Handoff — 2027-01-01T12-35-33Z

**Timestamp**: 2027-01-01T12-35-33Z
**Request**: "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Project**: Quantitative Trading Public Research (2014–2026 US equities, futures, macro)
**Research phase**: COMPLETE (E001–E043). Surviving validated strategies in `ledger/RESEARCH_LEDGER.md`.

**Refresh type**: Handoff-only refresh. No substantive task was supplied and no experiments or code changes were made. This file supersedes `handoff_2027-01-01T04-07-03Z_INITIAL_TASK.md`; that file remains as history. The baseline and stop condition are unchanged.

---

## STOP CONDITION — read before doing anything

If the only task supplied to the next session is this handoff request:

1. Confirm a handoff timestamped after this session's start exists and is current (this one is).
2. Re-confirm `git status --short --branch` is clean and the three guards below still pass.
3. Report that the handoff was written and **stop**.

Do not create another handoff, append a ledger research entry, run the verification suite, or invent work. If the user supplies a different substantive task, do that task instead; write a new handoff only at the end and only if requested.

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything. Then read `ledger/HANDOFF.md` or this file (identical canonical copy). Ignore every other `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` file and every stale alias; the newest timestamped file at repo root is authoritative.
2. Determine whether a substantive task was supplied with this handoff:
   - If the only task is this handoff: re-confirm the clean tree and the three guards, report completion and stop.
   - If a different substantive task was supplied: proceed with that task after the baseline check below.
3. Baseline check before any dependent work:
   - Confirm `git status --short --branch` and current HEAD. Check `.verify_snapshot/ACTIVE.json` — if present, verify whether its pid is live before starting anything that writes `experiments/`.
   - Re-run the three pure-SHA-256 guards and record results verbatim:
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_golden_baseline.py`
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_goldens_clean.py`
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_data_coverage.py`
   - Provision dependencies in an isolated venv first: system Python 3.12.3 has **no numpy** (`ModuleNotFoundError: No module named 'numpy'`), so `pip install -r requirements.txt` is required before any driver or verification run.
4. Only on explicit user request for verification: `SEED=42 python3 run_all_verification.py` (~8 min), `--extended` (~21 min), or `--full`. If interrupted, recover with `SEED=42 python3 run_all_verification.py --restore-only`. Never leave a run half-finished; never commit its output.
5. Only on explicit user request for new research: pre-register first per `AGENTS.md`. Sensitivity grids are reported, not gated.

## Baseline verified at handoff time (2027-01-01T12:35Z)

- HEAD `a77ecc7a6eb31c1b23677596bb2c186be9a61cbd` == `origin/main`; working tree clean before this handoff.
- `.verify_snapshot/` and `.verify_reports/` absent (no run in progress).
- `check_golden_baseline.py` → `ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT` (exit 0).
- `check_goldens_clean.py` → `ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD` (exit 0).
- `check_data_coverage.py` → `ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED` (exit 0).
- System Python 3.12.3 has no `numpy` (`ModuleNotFoundError`); an isolated venv/`pip install -r requirements.txt` is required before any driver or verification run.

## Initial Task for Next Session (if a substantive task is supplied)

Run the fast convention-robustness + golden-integrity check to confirm the baseline is intact before any work:

```bash
SEED=42 bash scripts/check.sh
# or
make check
```

This is a prerequisite gate — do not proceed to experiment runs until `check.sh` passes.

## Verification Commands

```bash
SEED=42 bash scripts/check.sh                 # fast (~seconds)
SEED=42 python3 run_all_verification.py       # quick (~8 min)
SEED=42 python3 run_all_verification.py --extended  # ~21 min
SEED=42 python3 run_all_verification.py --full      # ~15 min
SEED=42 python3 run_all_verification.py --restore-only   # recover interrupted run
```

## Key Invariants

1. Never leave verification half-finished — recover via `run_all_verification.py --restore-only` or `git checkout -- experiments/`.
2. Seed: always `SEED=42`.
3. Data: cached parquet in `data/`; coverage enforced by `scripts/check_data_coverage.py`.
4. Convention: close-to-close primary; overnight decomposition reported alongside.
5. Golden baseline integrity: never re-pin as a side effect of verification; the committed golden is authoritative.
6. Closed — do not reopen: E049/E050 optimizer determinism and the E041/E042 ill-conditioned-QP drift.
7. CI: `.github/workflows/verification-gate.yml` cannot be created by agents; a maintainer must create it from `.github/workflow-templates/verification-gate.yml` via the GitHub UI.
8. Security: never commit secrets/keys.
9. Handoff discipline: the newest timestamped file at repo root is authoritative; do not chase the refresh spiral. Write a new handoff only for a new substantive task or at the end of substantive work, and only if requested.

## Post-handoff working-tree state

This handoff is intentionally left uncommitted (no commit was requested). The tree is dirty only by the new timestamped handoff file (untracked), the updated `ledger/HANDOFF.md` copy, and repointed generic aliases. Do not revert the aliases to force a clean tree; commit only if the user explicitly asks.

## Loop warning — avoid a refresh spiral

There are thousands of historical handoff files and many aliases. This file is the current one; the stable root aliases and `ledger/HANDOFF.md` were repointed to it. Do not manufacture another refresh as a substitute for work. Write a new handoff only when the user supplies a new substantive task or at the end of substantive work, and only if requested.

## Files to Know

- `AGENTS.md`
- `ledger/HANDOFF.md` (canonical copy of this handoff)
- `ledger/RESEARCH_LEDGER.md`
- `ledger/golden_baseline.json`
- `ledger/data_baseline.json`
- `scripts/check.sh`
- `run_all_verification.py`
- `scripts/check_golden_baseline.py`
- `scripts/check_goldens_clean.py`
- `scripts/check_data_coverage.py`
- `scripts/repoint_handoff.py` (repaints stable aliases to the newest handoff)

## Handoff instruction

Next agentic session: open `AGENTS.md`, then this file (or `ledger/HANDOFF.md`, identical). If the only task supplied is this handoff, re-confirm the clean tree and the three guards, report completion and stop; otherwise act on the user's substantive request. Update `ledger/HANDOFF.md` with any new open items before ending the session.

(End of file)
