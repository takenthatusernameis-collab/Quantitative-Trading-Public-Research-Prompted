# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Timestamp:** 2027-01-02T15-46-45Z
**Requested:** "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Project:** Quantitative Trading Public Research (2014–2026 US equities, futures, macro)
**Research phase:** COMPLETE (E001–E043). Surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`.

This file is the authoritative initial-task message for the next session. It supersedes
`handoff_2027-01-02T15-45-29Z_INITIAL_TASK.md` and every earlier `handoff_*` / `HANDOFF_*` /
`*_INITIAL_TASK*` file. Do not use any other handoff file.

---

## STOP CONDITION — read before doing anything

If the only task supplied to the next session is this handoff request:

1. Confirm this file is the newest timestamped handoff and that `ledger/HANDOFF.md` matches it byte-for-byte.
2. Re-confirm `git status --short --branch` and that the three guards below still pass.
3. Report that the handoff was written and **stop**.

Do not create another handoff, append a ledger research entry, run the verification suite, or invent work. If the user supplies a different substantive task, do that task instead; write a new handoff only at the end of substantive work and only if requested.

This stop condition closes the refresh spiral. This handoff is the final handoff for the current request. The next session must not manufacture another refresh as a substitute for work.

---

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything (authoritative for commands, golden integrity, reproducibility). Then read `ledger/HANDOFF.md` or this file (identical canonical copy). Ignore every other handoff file and stale alias; the newest timestamped file at repo root is authoritative.
2. Determine whether a substantive task was supplied:
   - If the only task is this handoff: re-confirm the clean tree and the three guards, report completion, and stop.
   - If a different substantive task was supplied: proceed with that task after the baseline check below.
3. Baseline check before any dependent work:
   - Confirm `git status --short --branch`, current HEAD, and that `.verify_snapshot/ACTIVE.json` is absent or its pid is not live before writing `experiments/`.
   - Re-run the three pure-SHA-256 guards and record results verbatim:
     ```
     PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_golden_baseline.py
     PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_goldens_clean.py
     PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_data_coverage.py
     ```
     These were re-run and passed on 2027-01-02T15-46-45Z.
   - Provision dependencies in an isolated venv before any driver or verification run: system Python 3.12.3 has **no numpy** (`ModuleNotFoundError: No module named 'numpy'`), so `pip install -r requirements.txt` is required first. The venv at `/tmp/kilo-venv` already has them installed.
4. Only on explicit user request for verification: `SEED=42 python3 run_all_verification.py` (~8 min), `--extended` (~21 min), or `--full`. If interrupted, recover with `SEED=42 python3 run_all_verification.py --restore-only`. Never leave a run half-finished; never commit its output.
5. Only on explicit user request for new research: pre-register first per `AGENTS.md`. Sensitivity grids are "reported, not gated."

## Baseline verified at handoff time (2027-01-02T15-46-45Z)

- HEAD `17f2db0378dae85959939cbc13ac9b8272146a8a` (`chore(kilo): checkpoint agent session`); branch `main` in sync with `origin/main` (0 ahead / 0 behind).
- `.verify_snapshot/` absent (no verification run in progress).
- `check_golden_baseline.py` → `ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT` (exit 0).
- `check_goldens_clean.py` → `ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD` (exit 0).
- `check_data_coverage.py` → `ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED` (exit 0).
- This handoff then adds the new root file, the byte-identical `ledger/HANDOFF.md` copy, and repoints the stable generic aliases; those are the expected tree changes. No `experiments/`, data, or ledger research content is modified.
- Tracked `__pycache__/*.pyc` entries appear as `M` in `git status` from runtime bytecode refreshes; they are not source or research artifacts and do not affect the guards. Do not revert them or re-pin goldens/data in response.
- The controller may create `chore(kilo): checkpoint agent session` commits after this handoff is written. Re-check HEAD rather than assuming the hash above is still current.

### Fast check verified in isolated venv (2027-01-02T15-43-18Z, re-verified guards 15-46-45Z)

With dependencies installed in `/tmp/kilo-venv` (`python3 -m venv /tmp/kilo-venv && /tmp/kilo-venv/bin/pip install -r requirements.txt`), `PATH=/tmp/kilo-venv/bin:$PATH SEED=42 bash scripts/check.sh` exited **0** and printed `All checks passed`. The `FAIL ... experiments/d.json`, `b.json`, `x.json`, ... and `data/panel.parquet` lines in that output are intentional negative-test fixtures (malformed artifacts / simulated missing-cache and interrupted-snapshot cases), not repo damage: the real tree stayed clean and all three guards still pass. Do not run `git checkout -- experiments/` or re-pin anything in response to those lines. System Python alone cannot run `check.sh` (no pandas/numpy); use the venv.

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
5. Golden baseline integrity: never re-pin as a side effect of verification; the committed golden is authoritative. Re-pinning only for a deliberate recorded code change.
6. Closed — do not reopen: E049/E050 optimizer determinism and the E041/E042 ill-conditioned-QP drift (artifacts reproduce 0 diffs).
7. CI: `.github/workflows/verification-gate.yml` cannot be created by agents; a maintainer must create it from `.github/workflow-templates/verification-gate.yml` via the GitHub UI.
8. Security: never commit secrets/keys.
9. Handoff discipline: the newest timestamped file at repo root is authoritative; do not chase the refresh spiral. Write a new handoff only when the user supplies a new substantive task or at the end of substantive work, and only if requested. For this request, this file is final; the next session should not write another unless given a different substantive task.

## Post-handoff working-tree state

This handoff is intentionally left uncommitted (no commit was requested). At handoff time the guards pass; this handoff adds the new root file, the modified tracked `ledger/HANDOFF.md` copy, and repoints stable generic aliases (expected `M`/`??` entries under `.handoff/`, `.kilo/`, `handoff/`, `HANDOFFS/`, and root, plus the pre-existing tracked `__pycache__` bytecode changes). The checkpoint process may create `chore(kilo): checkpoint agent session` commits. Do not revert aliases or bytecode to force a clean tree; commit only if the user explicitly asks.

## Loop warning — avoid a refresh spiral

There are many historical handoff files and many aliases. This file is the current one; the stable root aliases and `ledger/HANDOFF.md` are repointed/synced to it. Do not manufacture another refresh as a substitute for work. Write a new handoff only when the user supplies a new substantive task or at the end of substantive work, and only if requested. This handoff's STOP CONDITION is the operative guard against another refresh.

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
- `scripts/repair_broken_handoff.py` (repairs broken timestamped pointers after target deletion)

## Handoff Procedure (for the session that follows this one)

Only applicable if this handoff is superseded by a genuinely new substantive task:

1. Write `handoff_<UTC-TIMESTAMP>Z_INITIAL_TASK.md` at the repo root (`YYYY-MM-DDTHH-MM-SSZ`, colons replaced by hyphens).
2. Copy it byte-identically to `ledger/HANDOFF.md`.
3. Repoint stable aliases: `python3 scripts/repoint_handoff.py handoff_<UTC-TIMESTAMP>Z_INITIAL_TASK.md`. Do not run `scripts/repair_broken_handoff.py` unless a pointer is genuinely unresolvable; it exits 1 and prints a long BAD list for historical symlinks pointing to older but existing handoffs and changes nothing — treat that exit 1 as a verification-loop false positive.
4. Do not create new alias names or new mirror directories. Do not re-pin goldens/data or modify `experiments/` unless the task requires it and it is recorded in the ledger first.
5. Report and stop unless the user supplied a different substantive task.

(End of file)