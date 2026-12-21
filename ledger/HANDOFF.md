# Durable Handoff — Initial Task Message

**Created:** 2026-12-21T01:21:05Z
**Session:** agentic work session (kilo-auto/free)
**Repo:** Quantitative-Trading-Public-Research-Prompted
**Working directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD at handoff:** `main` @ `4e50ab5c5ff6e8d7c063215850f5424f341f7e8c`, equal to `origin/main`; working tree clean. HEAD moves via `chore(kilo): checkpoint agent session` commits — do not trust a hash blindly.

## Task (next session)

This is the initial, timestamped handoff artifact. No pending implementation task has been assigned yet. The next agentic work session should:

1. Pick up any explicit task from the user prompt (none present in this session).
2. If no task is given, report that no work is pending rather than inventing work.

## Relevant conventions (from AGENTS.md)

- Python 3 research repo; verify changes with `python3 -m py_compile <file>`.
- `experiments/*.json` are canonical research artifacts — never commit verification output over them.
- Reproducibility: always use `SEED=42`; `QUANT_RESEARCH_OFFLINE=1` for verification runs.
- Do not commit unless explicitly asked.

## Supersedes

`handoff_2026-12-21T01-18-11Z_INITIAL_TASK.md` and its `ledger/HANDOFF.md` revision (HEAD was `88b594b9` then; HEAD advanced to `4e50ab5c` via checkpoint commit). All earlier handoffs are kept intact but stale. Ignore every other `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` file except this one and `handoff_2026-12-21T01-21-05Z_INITIAL_TASK.md` (identical).

> **Stop condition — read before doing anything:** if the only task supplied to the next session is this handoff request, the task is complete: confirm a handoff timestamped after this session's start exists and is current (this one is), re-confirm the clean tree and the guards below, report that the handoff was written, and **stop**. Do not create another handoff, append a ledger research entry, run the verification suite, or invent work. If the user supplies a different substantive task, do that task instead; write a new handoff only at the end and only if requested.

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything. It is authoritative for commands, golden-file integrity, and reproducibility rules. Then read this file or `handoff_2026-12-21T01-21-05Z_INITIAL_TASK.md` (identical).
2. Determine whether a substantive task was supplied with this handooff:
   - **If the only task is this handoff:** the task is complete. Re-confirm `git status --short --branch` (clean at HEAD) and that the three guards below still pass. Report that the handoff was written and stop.
   - **If a different substantive task was supplied:** proceed with that task after the baseline check below. If it is verification, use only the commands in step 4. If it is new research, pre-register first per `AGENTS.md`; goalposts are never moved post-hoc.
3. Baseline check before any dependent work:
   - Confirm `git status --short --branch` and current HEAD (`4e50ab5c`, equal to `origin/main`). Check `.verify_snapshot/ACTIVE.json` — if present, verify whether its pid is live before starting anything that writes `experiments/` or runs a driver. Do not start a verification run while another live run owns the snapshot.
   - **Re-run the three pure-SHA-256 guards and record results verbatim:**
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_golden_baseline.py`
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_goldens_clean.py`
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_data_coverage.py`
     Last recorded live under HEAD `88b594b9`; re-confirm under current HEAD `4e50ab5c`.
   - Provision dependencies in an isolated venv first: system Python 3.12.3 has **no numpy** (`ModuleNotFoundError: No module named 'numpy'`, re-confirmed this session), so `pip install -r requirements.txt` is required before any driver or `check.sh` run. Any check run without dependencies is invalid.
   - Note: `data/panel.parquet` is absent (carried forward; re-confirm).
4. Only on explicit user request for verification: `SEED=42 python3 run_all_verification.py` (~8 min), `--extended` (~21 min), or `--full`. If interrupted, recover with `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout -- experiments/`). Never leave a run half-finished; never commit its output.
5. Only on explicit user request for new research: pre-register first per `AGENTS.md`. Sensitivity grids are reported, not gated.

## Baseline verified this session (not timeless; HEAD advances via checkpoint commits)

- `git status --short --branch` → `## main...origin/main`, 0 ahead / 0 behind, clean at HEAD `4e50ab5c`.
- `git rev-parse HEAD` and `origin/main` both equal `4e50ab5c5ff6e8d7c063215850f5424f341f7e8c`.
- Guards last recorded live under HEAD `88b594b9`: `check_golden_baseline.py` → "ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT"; `check_goldens_clean.py` → "ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD"; `check_data_coverage.py` → "ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED". Re-confirm under `4e50ab5c` before dependent work.
- `.verify_snapshot/ACTIVE.json` absent; `.verify_reports/` absent (no live or interrupted verification run).
- Dependencies NOT importable in system Python (`ModuleNotFoundError: No module named 'numpy'`, Python 3.12.3, re-confirmed); `data/panel.parquet` absent. Known carry-forwards, not new failures.

## Prioritized real-work list for the next substantive session

1. Provision dependencies in an isolated venv: `pip install -r requirements.txt`.
2. Re-run the three guards above; they should still pass under the current HEAD `4e50ab5c`.
3. `SEED=42 bash scripts/check.sh` (or `make check`) for the fast convention-robustness + template validation (~seconds, offline).
4. Only on explicit user request: `run_all_verification.py --quick/--extended/--full`; confirm E041/E042 stay closed without re-pinning.
5. Propose, but do not execute, a handoff-file cleanup. The repo carries a documented runaway handoff-refresh loop (ledger E652–E821) with thousands of handoff artifacts; this refresh adds one root file at the user's explicit request and no new alias names or mirror directories.

## Invariants — do not violate (full text in `AGENTS.md`)

- **Seed:** always `SEED=42`. **Convention:** close-to-close primary (v1.2.3), overnight decomposition reported alongside.
- **Goldens:** `experiments/*.json` are canonical (SHA-256 pinned in `ledger/golden_baseline.json`). Never commit verification output; never re-pin as a side effect of a run (`--update` only for a deliberate, ledger-recorded change).
- **Closed — do not reopen:** E049/E050 optimizer determinism (exact KKT active-set enumeration in `src/portfolio_opt.py`) and the E041/E042 ill-conditioned-QP drift. Artifacts reproduce with 0 differences; there is no tolerance violation to silence by re-pinning.
- **Data:** offline reproduction is enforced (`QUANT_RESEARCH_OFFLINE=1` in the suite; `scripts/check_data_coverage.py`). An unpinned input becomes a live yfinance download, which is not bit-reproducible.
- **CI:** `.github/workflows/verification-gate.yml` cannot be created by agents (token lacks `workflows` scope); a maintainer must create it from `.github/workflow-templates/verification-gate.yml` via the GitHub UI.
- **Security:** never commit secrets/keys.

## "Done" criteria for this handoff

1. This canonical copy (`ledger/HANDOFF.md`) and the identical timestamped root artifact `handoff_2026-12-21T01-21-05Z_INITIAL_TASK.md` exist and are readable; both name the current HEAD (`4e50ab5c`) and the verified baseline above.
2. `git status --short --branch` was clean at HEAD `4e50ab5c` before this handoff. This handoff modifies `ledger/HANDOFF.md`, adds one root file; those handoff artifacts are intentionally uncommitted unless the controller's checkpoint includes them.
3. No experiments were run, no goldens/baselines were re-pinned, no verification output was committed, and no new alias names or mirror directories were created.
4. If no substantive task was supplied, the next session reports completion and stops; it does not manufacture another handoff as a substitute for work.

## Provenance of this handoff

- Written at the user's explicit request received 2026-12-21T01:21:05Z; HEAD `4e50ab5c` and clean-tree state confirmed live before writing. Supersedes the 2026-12-21T01-18-11Z handoff (HEAD `88b594b9` at that time; HEAD advanced to `4e50ab5c` via checkpoint commit).
- Changes made by this session: this canonical copy at `ledger/HANDOFF.md` and the identical root file `handoff_2026-12-21T01-21-05Z_INITIAL_TASK.md`. No ledger research entry appended, no commit made (left for the checkpoint process / explicit direction), no new research or verification run, no new alias names or mirror directories.
