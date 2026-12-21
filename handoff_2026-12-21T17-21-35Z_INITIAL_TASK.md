# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Timestamp (UTC):** 2026-12-21T17:21:35Z
**Request received (UTC):** 2026-12-21T17:21:35Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Branch / HEAD at handoff:** `main` @ `94591070e0377095c7eb7ce65c7af615d831fe3e`, equal to `origin/main` (`## main...origin/main`, 0 ahead / 0 behind); working tree clean before this handoff apart from this handoff's intentional uncommitted edits (modified `ledger/HANDOFF.md` + new root timestamped artifact). `.verify_snapshot/ACTIVE.json` and `.verify_reports/` are absent (no live or interrupted verification run). HEAD moves via `chore(kilo): checkpoint agent session` commits — do not trust a hash blindly.

**Durable artifacts:** this canonical copy at `ledger/HANDOFF.md`; identical timestamped root artifact at `handoff_2026-12-21T17-21-35Z_INITIAL_TASK.md`. The pre-existing stable root aliases (`handoff_CURRENT`, `handoff_CURRENT.md`, `handoff_HANDOFF`, `handoff_HANDOFF.md`, `handoff_INITIAL_TASK`, `handoff_INITIAL_TASK.md`, `handoff_LATEST`, `handoff_LATEST.md`, `handoff_NEXT`, `handoff_NEXT.md`, `initial_task`, `initial_task.md`, `latest`, `latest.md`, `next`, `next.md`, `next_session`, `next_session.md`, `.handoff.md`, `AGENT_HANDOFF.md`) and the pre-existing `.kilo` canonical aliases (`CURRENT`, `CURRENT.md`, `HANDOFF`, `HANDOFF.md`, `HANDOFF_CURRENT`, `HANDOFF_CURRENT.md`, `HANDOFF_INITIAL_TASK`, `HANDOFF_INITIAL_TASK.md`, `HANDOFF_INITIAL_TASK_LATEST.md`, `HANDOFF_LATEST`, `HANDOFF_LATEST.md`, `HANDOFF_NEXT`, `HANDOFF_NEXT.md`, plus the other pre-existing `HANDOFF_*` symlinks) remain pointed at `ledger/HANDOFF.md`. No new alias names, no mirror directories, no `repoint_handoff.py`.

**Supersedes:** `handoff_2026-12-21T17-20-41Z_INITIAL_TASK.md` and its `ledger/HANDOFF.md` revision (that copy was written at HEAD `3fafbfa66c22812d6022eb8ba9efe8cf0f852f85`; HEAD advanced to `94591070e0377095c7eb7ce65c7af615d831fe3e` via a checkpoint commit). All earlier handoffs are kept intact but are stale.

> **Stop condition — read before doing anything:** if the only task supplied to the next session is this handoff request, the task is complete: confirm a handoff timestamped after this session's start exists and is current (this one is), re-confirm the clean tree and the three guards below, report that the handoff was written, and **stop**. Do not create another handoff, append a ledger research entry, run the verification suite, or invent work. If the user supplies a different substantive task, do that task instead; write a new handoff only at the end and only if requested.

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything. It is authoritative for commands, golden-file integrity, and reproducibility rules. Then read this file or `handoff_2026-12-21T17-21-35Z_INITIAL_TASK.md` (identical). Ignore every other `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` file.
2. Determine whether a substantive task was supplied with this handoff:
   - **If the only task is this handoff:** the task is complete. Re-confirm `git status --short --branch` (clean apart from this handoff's intentional uncommitted artifacts) and that the three guards below still pass. Report that the handoff was written and stop.
   - **If a different substantive task was supplied:** proceed with that task after the baseline check below. If it is verification, use only the commands in step 4. If it is new research, pre-register first per `AGENTS.md`; goalposts are never moved post-hoc.
3. Baseline check before any dependent work:
   - Confirm `git status --short --branch` and current HEAD (`94591070e0377095c7eb7ce65c7af615d831fe3e`, equal to `origin/main`). Check `.verify_snapshot/ACTIVE.json` — if present, verify whether its pid is live before starting anything that writes `experiments/` or runs a driver. Do not start a verification run while another live run owns the snapshot.
   - **Re-run the three pure-SHA-256 guards and record results verbatim** (all three passed this session under HEAD `94591070e0377095c7eb7ce65c7af615d831fe3e`):
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_golden_baseline.py` → `ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT` (exit 0)
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_goldens_clean.py` → `ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD` (exit 0)
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_data_coverage.py` → `ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED` (exit 0)
   - Provision dependencies in an isolated venv first: system Python 3.12.3 has **no numpy** (`ModuleNotFoundError: No module named 'numpy'`, re-confirmed this session), so `pip install -r requirements.txt` is required before any driver or `check.sh` run. Any check run without dependencies is invalid.
   - Note: `data/panel.parquet` is absent/untracked (carried forward; re-confirmed this session).
4. Only on explicit user request for verification: `SEED=42 python3 run_all_verification.py` (~8 min), `--extended` (~21 min), or `--full`. If interrupted, recover with `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout -- experiments/`). Never leave a run half-finished; never commit its output.
5. Only on explicit user request for new research: pre-register first per `AGENTS.md`. Sensitivity grids are reported, not gated.

## Baseline verified this session (not timeless; HEAD advances via checkpoint commits)

- `git status --short --branch` → `## main...origin/main`, 0 ahead / 0 behind, clean at HEAD `94591070e0377095c7eb7ce65c7af615d831fe3e` before this handoff; `git rev-parse origin/main` equals `94591070e0377095c7eb7ce65c7af615d831fe3e`.
- `.verify_snapshot/ACTIVE.json` absent; `.verify_reports/` absent (no live or interrupted verification run) — re-confirmed this session.
- The three guards were re-run this session under HEAD `94591070e0377095c7eb7ce65c7af615d831fe3e` and all passed with the exact outputs recorded above (golden baseline: 107/107; goldens-clean: all committed match HEAD; data coverage: 35/35).
- Dependencies were provisioned in an isolated venv (`pip install -r requirements.txt`); system Python 3.12.3 alone cannot import numpy. `data/panel.parquet` absent. Known carry-forwards, not new failures.

## Prioritized real-work list for the next substantive session

1. Provision dependencies in an isolated venv: `pip install -r requirements.txt`.
2. The three guards were already re-confirmed passing this session; re-run only if HEAD moves or `experiments/` changes.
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

1. This canonical copy (`ledger/HANDOFF.md`) and the identical timestamped root artifact `handoff_2026-12-21T17-21-35Z_INITIAL_TASK.md` exist and are readable; both name the current HEAD (`94591070e0377095c7eb7ce65c7af615d831fe3e`) and the verified baseline above, including the three passing guard outputs.
2. `git status --short --branch` was clean before this handoff. This handoff modifies `ledger/HANDOFF.md`, adds one root file; those handoff artifacts are intentionally uncommitted.
3. No experiments were run, no goldens/baselines were re-pinned, no verification output was committed, and no new alias names or mirror directories were created.
4. If no substantive task was supplied, the next session reports completion and stops; it does not manufacture another handoff as a substitute for work.

## Provenance of this handoff

- Written at the user's explicit request received 2026-12-21T17:21:35Z (this file timestamped 2026-12-21T17:21:35Z); HEAD `94591070e0377095c7eb7ce65c7af615d831fe3e` and clean-tree state confirmed live before writing, and the three guards re-run and passed this session. Supersedes the 2026-12-21T17-20-41Z handoff (written at HEAD `3fafbfa66c22812d6022eb8ba9efe8cf0f852f85`; HEAD advanced to `94591070e0377095c7eb7ce65c7af615d831fe3e` via checkpoint commit).
- Changes made by this session: this canonical copy at `ledger/HANDOFF.md` and the identical root file `handoff_2026-12-21T17-21-35Z_INITIAL_TASK.md`. No ledger research entry appended, no commit made (left for the checkpoint process / explicit direction), no new research or verification run, no new alias names or mirror directories.
