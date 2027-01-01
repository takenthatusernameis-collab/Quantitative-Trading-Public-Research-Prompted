# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Timestamp:** 2027-01-01T20-30-59Z
**Requested:** "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Project:** Quantitative Trading Public Research (2014–2026 US equities, futures, macro)
**Research phase:** COMPLETE (E001–E043). Surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`.

This file is the authoritative initial-task message for the next session. It supersedes `handoff_2027-01-01T12-46-08Z_INITIAL_TASK.md` (and every earlier `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` file) as the newest timestamped artifact. Do not use any other handoff file.

---

## STOP CONDITION — read before doing anything

If the only task supplied to the next session is this handoff request:

1. Confirm this file is the newest timestamped handoff and that `ledger/HANDOFF.md` matches it byte-for-byte.
2. Re-confirm `git status --short --branch` is clean and the three guards below still pass.
3. Report that the handoff was written and **stop**.

Do not create another handoff, append a ledger research entry, run the verification suite, or invent work. If the user supplies a different substantive task, do that task instead; write a new handoff only at the end and only if requested.

This stop condition is deliberate: it closes the refresh spiral. This is the final handoff for the current request. The next session must not manufacture another refresh as a substitute for work.

---

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything (it is authoritative for commands, golden integrity, and reproducibility). Then read `ledger/HANDOFF.md` or this file (identical canonical copy). Ignore every other handoff file and stale alias; the newest timestamped file at repo root is authoritative.
2. Determine whether a substantive task was supplied:
   - If the only task is this handoff: re-confirm the clean tree and the three guards, report completion, and stop.
   - If a different substantive task was supplied: proceed with that task after the baseline check below.
3. Baseline check before any dependent work:
   - Confirm `git status --short --branch` and current HEAD. Check `.verify_snapshot/ACTIVE.json` — if present, verify whether its pid is live before starting anything that writes `experiments/`.
   - Re-run the three pure-SHA-256 guards and record results verbatim:
     ```
     PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_golden_baseline.py
     PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_goldens_clean.py
     PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_data_coverage.py
     ```
   - Provision dependencies in an isolated venv before any driver or verification run: system Python 3.12.3 has **no numpy** (`ModuleNotFoundError: No module named 'numpy'`), so `pip install -r requirements.txt` is required first.
4. Only on explicit user request for verification: `SEED=42 python3 run_all_verification.py` (~8 min), `--extended` (~21 min), or `--full`. If interrupted, recover with `SEED=42 python3 run_all_verification.py --restore-only`. Never leave a run half-finished; never commit its output.
5. Only on explicit user request for new research: pre-register first per `AGENTS.md`. Sensitivity grids are "reported, not gated."

---

## Baseline verified at handoff time (2027-01-01T20-30-59Z)

- HEAD `8e4b6d4ebb2b0a70045f95b9ffedaef20c6cbe52` (`chore: capture completed workflow run diagnostics`, 2027-01-01T20:27:26Z) == `origin/main`; branch `main` in sync (0 ahead / 0 behind).
- Working tree clean (`git status --short --branch` → `## main...origin/main`, no changes).
- `.verify_snapshot/` and `.verify_reports/` absent (no verification run in progress).
- `check_golden_baseline.py` → `ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT` (exit 0).
- `check_goldens_clean.py` → `ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD` (exit 0).
- `check_data_coverage.py` → `ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED` (exit 0).
- System Python 3.12.3 has no `numpy`; an isolated venv + `pip install -r requirements.txt` is required before any driver or verification run.

**Supersession note:** the prior handoff (`2027-01-01T12:46:08Z`) recorded HEAD `afdff112` and a dirty tree (untracked handoff file, modified `ledger/HANDOFF.md`, repointed aliases). That state is stale. The checkpoint commit `8e4b6d4e` advanced HEAD and captured the tree, so the tree is clean and HEAD is now `8e4b6d4e`. Do not treat the prior handoff's dirty-tree note as current.

---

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
9. Handoff discipline: the newest timestamped file at repo root is authoritative; do not chase the refresh spiral. Write a new handoff only for a new substantive task or at the end of substantive work, and only if requested. For this request, this file is final; the next session should not write another unless given a different substantive task.

## Post-handoff working-tree state

This handoff is intentionally left uncommitted (no commit was requested). The tree was clean at baseline time; this handoff adds the untracked root file and the modified tracked `ledger/HANDOFF.md` copy, and repoints the stable generic aliases (expected `M` entries under `.handoff/`, `.kilo/`, `handoff/`, `HANDOFFS/`, and root). The checkpoint process may create `chore(kilo): checkpoint agent session` commits. Do not revert aliases to force a clean tree; commit only if the user explicitly asks.

## Loop warning — avoid a refresh spiral

There are thousands of historical handoff files and many aliases. This file is the current one; the stable root aliases and `ledger/HANDOFF.md` are repointed/synced to it. Do not manufacture another refresh as a substitute for work. Write a new handoff only when the user supplies a new substantive task or at the end of substantive work, and only if requested. This handoff's STOP CONDITION is the operative guard against another refresh.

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
3. Repoint stable aliases: `python3 scripts/repoint_handoff.py handoff_<UTC-TIMESTAMP>Z_INITIAL_TASK.md`, then `python3 scripts/repair_broken_handoff.py <new-file>` if needed. Note: `repair_broken_handoff.py` exits 1 and prints a long BAD list when historical symlinks point to older but existing handoffs; it reports `repaired=0` and changes nothing. Treat that exit 1 as a verification-loop false positive, not breakage.
4. Do not create new alias names or new mirror directories. Do not re-pin goldens/data or modify `experiments/` unless the task requires it and it is recorded in the ledger first.
5. Report and stop unless the user supplied a different substantive task.

(End of file)
