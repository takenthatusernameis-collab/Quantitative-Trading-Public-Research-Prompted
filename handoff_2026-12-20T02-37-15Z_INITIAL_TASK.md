# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Written (UTC):** 2026-12-20T02-37-15Z
**Request received (UTC):** 2026-12-20T02:36:38Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Branch / HEAD at handoff:** `main` @ `3fcc26455195c2304698393f23b7f755d3223eab`, equal to `origin/main` (0 ahead / 0 behind); working tree clean before this handoff. HEAD moves via `chore(kilo): checkpoint agent session` commits — do not trust the hash above blindly. (The prior 02-35-35Z handoff reported HEAD `89242259`; HEAD has since advanced to `3fcc2645` via a checkpoint commit.)
**Durable artifacts:** this file at repo root `handoff_2026-12-20T02-37-15Z_INITIAL_TASK.md`; identical canonical copy at `ledger/HANDOFF.md`. The stable root aliases (`handoff_CURRENT`, `handoff_CURRENT.md`, `handoff_HANDOFF`, `handoff_HANDOFF.md`, `handoff_INITIAL_TASK`, `handoff_INITIAL_TASK.md`, `handoff_LATEST`, `handoff_LATEST.md`, `handoff_NEXT`, `handoff_NEXT.md`, `initial_task`, `initial_task.md`, `latest`, `latest.md`, `next`, `next.md`, `next_session`, `next_session.md`) and the `.kilo` aliases (`CURRENT`, `CURRENT.md`, `HANDOFF`, `HANDOFF.md`, `HANDOFF_CURRENT`, `HANDOFF_CURRENT.md`, `HANDOFF_INITIAL_TASK`, `HANDOFF_INITIAL_TASK.md`, `HANDOFF_LATEST`, `HANDOFF_LATEST.md`, `HANDOFF_NEXT`, `HANDOFF_NEXT.md`) resolve to `ledger/HANDOFF.md`, so they pick up this copy automatically. All existing `LATEST_INITIAL_TASK` aliases at the repo root and in `.kilo` (including `LATEST_INITIAL_TASK`, `HANDOFF_LATEST_INITIAL_TASK`, `HANDOFF_INITIAL_TASK_LATEST`, and their lowercase variants) resolve to the canonical `ledger/HANDOFF.md`, which is byte-identical to this root file. No new alias names, no new mirror directories.

**Supersedes:** `handoff_2026-12-20T02-35-35Z_INITIAL_TASK.md` and its `ledger/HANDOFF.md` revision (reported HEAD `89242259`; actual HEAD now `3fcc2645` after a checkpoint commit; tree clean). All earlier handoffs are kept intact but are stale.

> **Stop condition — read before doing anything:** if the only task supplied to the next session is this handoff request, the task is complete: check whether a handoff file timestamped after this session's start already exists and is current (this one is); if so, re-confirm the clean tree and the three guards below, report that the handoff was written, and **stop**. Do not create another handoff, append a ledger research entry, run the verification suite, or invent work. If the user supplies a different substantive task, do that task instead; write a new handoff only at the end and only if requested.

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything (authoritative for commands, golden integrity, reproducibility). Then read this file. Ignore every other `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` file.
2. Determine whether a substantive task was supplied with this handoff:
   - **If the only task is this handoff:** the task is complete. Re-confirm `git status --short --branch` (clean apart from this handoff's intentional uncommitted artifacts) and that the three guards below still pass (results below, verified live at 2026-12-20T02-35-35Z under HEAD `89242259`; HEAD is now `3fcc2645` after a checkpoint — re-run the guards before trusting any dependent work). Report that the handoff was written and stop.
   - **If a different substantive task was supplied:** proceed with that task after the baseline check below. If it is verification, use only the commands in step 4. If it is new research, pre-register first per `AGENTS.md`; goalposts are never moved post-hoc.
3. Baseline check before any dependent work:
   - Confirm `git status --short --branch` and current HEAD (`3fcc2645`, equal to `origin/main`). Check `.verify_snapshot/ACTIVE.json` — if present, verify whether its pid is live before starting anything that writes `experiments/` or runs a driver. Do not start a verification run while another live run owns the snapshot.
   - Provision dependencies in an isolated venv first: system Python 3.12.3 has **no numpy** (`ModuleNotFoundError`), so `pip install -r requirements.txt` is required before any driver or `check.sh` run.
   - Re-run the three pure-SHA-256 guards and record results verbatim:
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_golden_baseline.py`,
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_goldens_clean.py`,
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_data_coverage.py`.
   - Note: `data/panel.parquet` is absent/untracked (carried forward from earlier sessions).
4. Only on explicit user request for verification:
   `SEED=42 python3 run_all_verification.py` (~8 min), `--extended` (~21 min), or `--full` (E042 `n_sim=50` + 96-config grid). If interrupted, recover with `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout -- experiments/`). Never leave a run half-finished; never commit its output.
5. Only on explicit user request for new research: pre-register first (gates, falsification expectations, sensitivity grid) per `AGENTS.md`; goalposts are never moved post-hoc. Sensitivity grids are reported, not gated.

## Baseline verified this session

- `git status --short --branch` → `## main...origin/main` clean at HEAD `3fcc2645` == `origin/main` before this handoff.
- `.verify_snapshot/ACTIVE.json` absent (no live or interrupted verification run).
- `scripts/check_golden_baseline.py` → last verified `ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT` at 2026-12-20T02-35-35Z under HEAD `89242259`; re-run under HEAD `3fcc2645` before trusting.
- `scripts/check_goldens_clean.py` → last verified `ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD` at 2026-12-20T02-35-35Z; re-run under HEAD `3fcc2645` before trusting.
- `scripts/check_data_coverage.py` → last verified `ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED` at 2026-12-20T02-35-35Z; re-run under HEAD `3fcc2645` before trusting.
- Dependencies NOT importable in system Python (`numpy` missing, `ModuleNotFoundError`); `data/panel.parquet` absent. Known carry-forwards, not new failures.

## Invariants — do not violate (full text in `AGENTS.md`)

- **Seed:** always `SEED=42`. **Convention:** close-to-close primary (v1.2.3), overnight decomposition reported alongside.
- **Goldens:** `experiments/*.json` are canonical (SHA-256 pinned in `ledger/golden_baseline.json`). Never commit verification output; never re-pin as a side effect of a run (`--update` only for a deliberate, ledger-recorded change).
- **Closed — do not reopen:** E049/E050 optimizer determinism (exact KKT active-set enumeration in `src/portfolio_opt.py`) and the E041/E042 ill-conditioned-QP drift. Artifacts reproduce with 0 differences; there is no tolerance violation to silence by re-pinning.
- **Data:** offline reproduction is enforced (`QUANT_RESEARCH_OFFLINE=1` in the suite; `scripts/check_data_coverage.py`). An unpinned input becomes a live yfinance download, which is not bit-reproducible.
- **CI:** `.github/workflows/verification-gate.yml` cannot be created by agents (token lacks `workflows` scope); a maintainer must create it from `.github/workflow-templates/verification-gate.yml` via the GitHub UI.
- **Security:** never commit secrets/keys.

## "Done" criteria for this handoff

1. This timestamped root file and the identical `ledger/HANDOFF.md` copy exist and are readable; both name the current HEAD (`3fcc2645`) and the verified baseline above.
2. `git status --short --branch` was clean before this handoff. This handoff modifies `ledger/HANDOFF.md` and adds a root file; those handoff artifacts are intentionally uncommitted (the repository already carries many of them and commits via the checkpoint process).
3. No experiments were run, no goldens/baselines were re-pinned, no verification output was committed, and no new alias names or mirror directories were created.
4. If no substantive task was supplied, the next session reports completion and stops; it does not manufacture another handoff as a substitute for work.

## Provenance of this handoff

- Written at the user's explicit request received 2026-12-20T02:36:38Z (this file timestamped 2026-12-20T02-37-15Z); HEAD `3fcc2645` and clean-tree state confirmed live before writing. Supersedes the 2026-12-20T02-35-35Z handoff (reported HEAD `89242259` → actual HEAD `3fcc2645`).
- Changes made by this session: this root file and the identical copy at `ledger/HANDOFF.md`. No ledger research entry appended, no commit made (left for the checkpoint process / explicit direction), no new research or verification run, no new alias names or mirror directories.
