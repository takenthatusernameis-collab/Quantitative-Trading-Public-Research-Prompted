# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Timestamp (UTC):** 2026-12-23T17:52:54Z
**Request received (UTC):** 2026-12-23T17:52:13Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Branch / HEAD at handoff:** `main` @ `f7e7d842d32a42149b9be840a0ac4f4e72750462` (2026-12-23T17:52:05Z, `chore(kilo): checkpoint agent session`), equal to `origin/main` (`## main...origin/main`, 0 ahead / 0 behind); working tree clean before this handoff's intentional edits. HEAD advances via `chore(kilo): checkpoint agent session` commits — do not trust a hash blindly.
**Live checks at handoff:** all three guards pass (verbatim below); no `.verify_snapshot/ACTIVE.json` and no `.verify_reports/` (no live/interrupted verification run); system Python 3.12.3 has no numpy; `data/panel.parquet` absent (known carry-forwards).

**Durable artifacts:** canonical copy at `ledger/HANDOFF.md`; identical timestamped root artifact at `handoff_2026-12-23T17-52-54Z_INITIAL_TASK.md`. All pre-existing root and `.kilo` aliases (`handoff_CURRENT*`, `handoff_LATEST*`, `handoff_NEXT*`, `handoff_INITIAL_TASK*`, `initial_task*`, `latest*`, `next*`, `next_session*`, `.handoff.md`, `AGENT_HANDOFF.md`, and the `.kilo` equivalents) were repointed from the stale `handoff_2026-12-23T17-47-55Z_INITIAL_TASK.md` / `handoff_2026-12-23T17-50-02Z_INITIAL_TASK.md` files to this new root file. No new alias names, no mirror directories, no `repoint_handoff.py`.

**Supersedes:** `handoff_2026-12-23T17-50-02Z_INITIAL_TASK.md` and its `ledger/HANDOFF.md` revision (HEAD `d9deed99` at that time; HEAD advanced to `f7e7d842` via checkpoint commit `f7e7d842`), and the older `handoff_2026-12-23T17-47-55Z_INITIAL_TASK.md` that the aliases still pointed at. All earlier handoffs are kept intact but are stale.

> **Stop condition — read before doing anything:** if the only task supplied to the next session is this handoff request, the task is complete: confirm this handoff exists and is current, re-confirm the clean tree and the three guards, report that the handoff was written, and **stop**. Do not create another handoff, append a ledger research entry, run the verification suite, or invent work. If the user supplies a different substantive task, do that task instead; write a new handoff only at the end and only if requested.

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything. It is authoritative for commands, golden-file integrity, and reproducibility rules. Then read this file or `handoff_2026-12-23T17-52-54Z_INITIAL_TASK.md` (identical). Ignore every other `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` file.
2. Determine whether a substantive task was supplied with this handoff:
   - **If the only task is this handoff:** the task is complete. Re-confirm `git status --short --branch` (clean apart from this handoff's intentional uncommitted artifacts) and that the three guards below still pass. Report that the handoff was written and stop.
   - **If a different substantive task was supplied:** proceed with that task after the baseline check below. If it is verification, use only the commands in step 4. If it is new research, pre-register first per `AGENTS.md`; goalposts are never moved post-hoc.
3. Baseline check before any dependent work:
   - Confirm `git status --short --branch` and current HEAD (`f7e7d842`, equal to `origin/main`). Check `.verify_snapshot/ACTIVE.json` — if present, verify whether its pid is live before starting anything that writes `experiments/` or runs a driver. Do not start a verification run while another live run owns the snapshot.
   - **Re-run the three pure-SHA-256 guards and record results verbatim** (previous sessions recorded them under older HEADs; re-confirm under current HEAD `f7e7d842`):
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_golden_baseline.py`
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_goldens_clean.py`
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_data_coverage.py`
   - Provision dependencies in an isolated venv first: system Python 3.12.3 has **no numpy** (`ModuleNotFoundError: No module named 'numpy'`, re-confirmed this session), so `pip install -r requirements.txt` is required before any driver or `check.sh` run. Any check run without dependencies is invalid.
   - Note: `data/panel.parquet` is absent/untracked (carried forward; re-confirmed this session).
4. Only on explicit user request for verification: `SEED=42 python3 run_all_verification.py` (~8 min), `--extended` (~21 min), or `--full`. If interrupted, recover with `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout -- experiments/`). Never leave a run half-finished; never commit its output.
5. Only on explicit user request for new research: pre-register first per `AGENTS.md`. Sensitivity grids are reported, not gated.

## Baseline verified this session (live, HEAD f7e7d842 — not timeless; HEAD advances via checkpoint commits)

- `git status --short --branch` → `## main...origin/main`, 0 ahead / 0 behind, clean at HEAD `f7e7d842` before this handoff; `git rev-parse origin/main` equals `f7e7d842d32a42149b9be840a0ac4f4e72750462`.
- Guards (verbatim, rc=0):
  - `check_golden_baseline.py` → `ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT`
  - `check_goldens_clean.py` → `ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD`
  - `check_data_coverage.py` → `ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED`
- `.verify_snapshot/ACTIVE.json` and `.verify_reports/` absent — no live or interrupted verification run.
- Dependencies NOT importable in system Python (`ModuleNotFoundError: No module named 'numpy'`, Python 3.12.3, re-confirmed); `data/panel.parquet` absent. Known carry-forwards, not new failures.

## Prioritized real-work list for the next substantive session

1. Provision dependencies in an isolated venv: `pip install -r requirements.txt`.
2. Re-run the three guards above; they should still pass under the current HEAD.
3. `SEED=42 bash scripts/check.sh` (or `make check`) for the fast convention-robustness + template validation (~seconds, offline).
4. Only on explicit user request: `run_all_verification.py --quick/--extended/--full`; confirm E041/E042 stay closed without re-pinning.
5. Propose, but do not execute, a handoff-file cleanup. The repo carries a documented runaway handoff-refresh loop (ledger E652–E821) with thousands of handoff artifacts; this refresh adds one root file, makes `ledger/HANDOFF.md` identical to it, and repoints the pre-existing aliases — no new names, no mirror directories.

## Invariants — do not violate (full text in `AGENTS.md`)

- **Seed:** always `SEED=42`. **Convention:** close-to-close primary (v1.2.3), overnight decomposition reported alongside.
- **Goldens:** `experiments/*.json` are canonical (SHA-256 pinned in `ledger/golden_baseline.json`). Never commit verification output; never re-pin as a side effect of a run (`--update` only for a deliberate, ledger-recorded change).
- **Closed — do not reopen:** E049/E050 optimizer determinism (exact KKT active-set enumeration in `src/portfolio_opt.py`) and the E041/E042 ill-conditioned-QP drift. Artifacts reproduce with 0 differences; there is no tolerance violation to silence by re-pinning.
- **Data:** offline reproduction is enforced (`QUANT_RESEARCH_OFFLINE=1` in the suite; `scripts/check_data_coverage.py`). An unpinned input becomes a live yfinance download, which is not bit-reproducible.
- **CI:** `.github/workflows/verification-gate.yml` cannot be created by agents (token lacks `workflows` scope); a maintainer must create it from `.github/workflow-templates/verification-gate.yml` via the GitHub UI.
- **Security:** never commit secrets/keys.

## "Done" criteria for this handoff

1. This canonical copy (`ledger/HANDOFF.md`) and the identical timestamped root artifact `handoff_2026-12-23T17-52-54Z_INITIAL_TASK.md` exist and are readable; both name the current HEAD (`f7e7d842`) and the verified baseline above.
2. `git status --short --branch` was clean before this handoff. This handoff modifies `ledger/HANDOFF.md`, adds one root file, and repoints pre-existing aliases; those handoff artifacts are intentionally uncommitted (the checkpoint process may commit them).
3. No experiments were run, no goldens/baselines were re-pinned, no verification output was committed, and no new alias names or mirror directories were created.
4. If no substantive task was supplied, the next session reports completion and stops; it does not manufacture another handoff as a substitute for work.

## Provenance of this handoff

- Written at the user's explicit request received 2026-12-23T17:52:13Z (file timestamped 2026-12-23T17:52:54Z); HEAD `f7e7d842` and clean-tree state confirmed live before writing, and the three guards re-run live and passing. Supersedes the 2026-12-23T17-50-02Z handoff (HEAD `d9deed99`) and the older `17-47-55` file that the aliases still pointed at.
- Changes made by this session: canonical `ledger/HANDOFF.md` and identical root `handoff_2026-12-23T17-52-54Z_INITIAL_TASK.md`; repointed all pre-existing root and `.kilo` aliases from `17-47-55` / `17-50-02` to the new root file. No ledger research entry appended, no commit made (left for the checkpoint process / explicit direction), no new research or verification run, no new alias names or mirror directories.