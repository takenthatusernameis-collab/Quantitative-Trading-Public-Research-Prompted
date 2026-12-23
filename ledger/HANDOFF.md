# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Timestamp (UTC):** 2026-12-23T03:32:45Z
**Request received (UTC):** 2026-12-23T03:32:33Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Branch / HEAD at handoff:** `main` @ `38688096629acc3b032212ac79dee6ca42608c13`, equal to `origin/main` (`## main...origin/main`, 0 ahead / 0 behind); working tree clean before this handoff apart from this handoff's intentional uncommitted edits (modified `ledger/HANDOFF.md` + new root timestamped artifact). `.verify_snapshot/ACTIVE.json` and `.verify_reports/` are absent (no live or interrupted verification run). HEAD moves via `chore(kilo): checkpoint agent session` commits — do not trust a hash blindly.

**Durable artifacts:** this canonical copy at `ledger/HANDOFF.md`; identical timestamped root artifact at `handoff_2026-12-23T03-32-45Z_INITIAL_TASK.md`. No new alias names, no mirror directories, no `repoint_handoff.py`.

**Supersedes:** `handoff_2026-12-20T18-55-59Z_INITIAL_TASK.md` and its `ledger/HANDOFF.md` revision (HEAD was `c65e48f86dba60198603e8c97b8a96f6b3c9fadc` at that time; HEAD advanced to `38688096` via checkpoint commits). All earlier handoffs are kept intact but are stale.

> **Stop condition — read before doing anything:** if the only task supplied to the next session is this handoff request, the task is complete: confirm a handoff timestamped after this session's start exists and is current (this one is), re-confirm the clean tree and the three guards below, report that the handoff was written, and **stop**. Do not create another handoff, append a ledger research entry, run the verification suite, or invent work. If the user supplies a different substantive task, do that task instead; write a new handoff only at the end and only if requested.

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything. It is authoritative for commands, golden-file integrity, and reproducibility rules. Then read this file or `handoff_2026-12-23T03-32-45Z_INITIAL_TASK.md` (identical). Ignore every other `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` file.
2. Determine whether a substantive task was supplied with this handoff:
   - **If the only task is this handoff:** the task is complete. Re-confirm `git status --short --branch` (clean apart from this handoff's intentional uncommitted artifacts) and that the three guards below still pass. Report that the handoff was written and stop.
   - **If a different substantive task was supplied:** proceed with that task after the baseline check below. If it is verification, use only the commands in step 4. If it is new research, pre-register first per `AGENTS.md`; goalposts are never moved post-hoc.
3. Baseline check before any dependent work:
   - Confirm `git status --short --branch` and current HEAD (`386880`, equal to `origin/main`). Check `.verify_snapshot/ACTIVE.json` — if present, verify whether its pid is live before starting anything that writes `experiments/` or runs a driver. Do not start a verification run while another live run owns the snapshot.
   - **Re-run the three pure-SHA-256 guards and record results verbatim**:
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_golden_baseline.py`
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_goldens_clean.py`
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_data_coverage.py`
   - Provision dependencies in an isolated venv first: system Python 3.12.3 has **no numpy** (`ModuleNotFoundError: No module named 'numpy'`, carried forward), so `pip install -r requirements.txt` is required before any driver or `check.sh` run. Any check run without dependencies is invalid.
   - Note: `data/panel.parquet` is absent/untracked (carried forward).
4. Only on explicit user request for verification: `SEED=42 python3 run_all_verification.py` (~8 min), `--extended` (~21 min), or `--full`. If interrupted, recover with `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout -- experiments/`). Never leave a run half-finished; never commit its output.
5. Only on explicit user request for new research: pre-register first per `AGENTS.md`. Sensitivity grids are reported, not gated.

## Baseline verified this session (not timeless; HEAD advances via checkpoint commits)

- `git status --short --branch` → `## main...origin/main`, 0 ahead / 0 behind, clean at HEAD `386880` before this handoff.
- `.verify_snapshot/ACTIVE.json` absent; `.verify_reports/` absent (no live or interrupted verification run).
- Dependencies NOT importable in system Python (carried forward); `data/panel.parquet` absent. Known carry-forwards, not new failures.

## "Done" criteria for this handoff

1. This canonical copy (`ledger/HANDOFF.md`) and the identical timestamped root artifact `handoff_2026-12-23T03-32-45Z_INITIAL_TASK.md` exist and are readable; both name the current HEAD (`386880`).
2. `git status --short --branch` was clean before this handoff. This handoff modifies `ledger/HANDOFF.md`, adds one root file; those handoff artifacts are intentionally uncommitted.
3. No experiments were run, no goldens/baselines were re-pinned, no verification output was committed, no new alias names or mirror directories were created.
4. If no substantive task was supplied, the next session reports completion and stops; it does not manufacture another handoff as a substitute for work.

## Provenance of this handoff

- Written at the user's explicit request received 2026-12-23T03:32:33Z (this file timestamped 2026-12-23T03:32:45Z); HEAD `386880` and clean-tree state confirmed live before writing. Supersedes the 2026-12-20T18-55-59Z handoff (HEAD `c65e48` at that time).
- Changes made by this session: this canonical copy at `ledger/HANDOFF.md` and the identical root file `handoff_2026-12-23T03-32-45Z_INITIAL_TASK.md`. No ledger research entry appended, no commit made, no new research or verification run, no new alias names or mirror directories.
