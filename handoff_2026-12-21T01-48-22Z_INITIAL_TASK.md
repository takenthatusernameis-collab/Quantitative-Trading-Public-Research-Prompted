# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Timestamp (UTC):** 2026-12-21T01:48:22Z
**Request received (UTC):** 2026-12-21T01:48:22Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Branch / HEAD at handoff:** `main` @ `021b365d1f9fa89ddd9fbcc8a7e41508da0b177a`, equal to `origin/main`; working tree clean before this handoff. HEAD advanced from `8ecd36fdd6f44621ea98058ada5a94e43f51cc04` (the 01:44:58Z handoff) to `021b365d` via a checkpoint commit that committed only the prior handoff artifacts; `experiments/` was not touched.

**Durable artifacts:** this identical root artifact at `handoff_2026-12-21T01-48-22Z_INITIAL_TASK.md`; canonical copy at `ledger/HANDOFF.md` (identical). The pre-existing stable root aliases (`handoff_CURRENT*`, `handoff_HANDOFF*`, `handoff_INITIAL_TASK*`, `handoff_LATEST*`, `handoff_NEXT*`, `initial_task*`, `latest*`, `next*`) and pre-existing `.kilo` aliases all point at `ledger/HANDOFF.md`. No new alias names, no mirror directories, no `repoint_handoff.py`.

**Supersedes:** `handoff_2026-12-21T01-44-58Z_INITIAL_TASK.md` and its `ledger/HANDOFF.md` revision (HEAD was `8ecd36fd` then; HEAD advanced to `021b365d` via checkpoint commit). All earlier handoffs are kept intact but stale.

> **Stop condition — read before doing anything:** if the only task supplied to the next session is this handoff request, the task is complete: confirm a handoff timestamped after this session's start exists and is current (this one is), re-confirm the clean tree and the guards below, report that the handoff was written, and **stop**. Do not create another handoff, append a ledger research entry, run the verification suite, or invent work. Repeated handoff-only requests are not new work: after this handoff exists, such a request is satisfied by confirming it and stopping. If the user supplies a different substantive task, do that task instead; write a new handoff only at the end and only if requested.

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything. It is authoritative for commands, golden-file integrity, and reproducibility rules. Then read this file or `handoff_2026-12-21T01-48-22Z_INITIAL_TASK.md` (identical). Ignore every other `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` file.
2. Determine whether a substantive task was supplied with this handooff:
   - **If the only task is this handoff:** the task is complete. Re-confirm `git status --short --branch` (clean at HEAD) and that the three guards below still pass. Report that the handoff was written and stop.
   - **If a different substantive task was supplied:** proceed with that task after the baseline check below. If it is verification, use only the commands in step 4. If it is new research, pre-register first per `AGENTS.md`; goalposts are never moved post-hoc.
3. Baseline check before any dependent work:
   - Confirm `git status --short --branch` and current HEAD (`021b365d`, equal to `origin/main`). Check `.verify_snapshot/ACTIVE.json` — if present, verify whether its pid is live before starting anything that writes `experiments/` or runs a driver. Do not start a verification run while another live run owns the snapshot.
   - **Re-run the three pure-SHA-256 guards and record results verbatim:**
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_golden_baseline.py`
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_goldens_clean.py`
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_data_coverage.py`
     Guards were last re-run live under HEAD `8ecd36fd` (earlier handoff) and all passed; `experiments/` is untouched since, so they should still pass under `021b365d`. Re-confirm live before depending on them.
   - Provision dependencies in an isolated venv first: system Python 3.12.3 has **no numpy** (`ModuleNotFoundError: No module named 'numpy'`, re-confirmed in the prior session), so `pip install -r requirements.txt` is required before any driver or `check.sh` run. Any check run without dependencies is invalid.
   - Note: `data/panel.parquet` is absent (carried forward; re-confirm).
4. Only on explicit user request for verification: `SEED=42 python3 run_all_verification.py` (~8 min), `--extended` (~21 min), or `--full`. If interrupted, recover with `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout -- experiments/`). Never leave a run half-finished; never commit its output.
5. Only on explicit user request for new research: pre-register first per `AGENTS.md`. Sensitivity grids are reported, not gated.

## Baseline verified this session (not timeless; HEAD advances via checkpoint commits)

- `git status --short --branch` → `## main...origin/main`, 0 ahead / 0 behind, clean before this handoff.
- `git rev-parse HEAD` and `origin/main` both equal `021b365d1f9fa89ddd9fbcc8a7e41508da0b177a`.
- Guards last re-run live under HEAD `8ecd36fd` (earlier handoff); all passed; `experiments/` untouched since:
  - `check_golden_baseline.py` → "ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT"
  - `check_goldens_clean.py` → "ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD"
  - `check_data_coverage.py` → "ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED"
- `.verify_snapshot/ACTIVE.json` absent; `.verify_reports/` absent (no live or interrupted verification run).
- Dependencies NOT importable in system Python (`ModuleNotFoundError: No module named 'numpy'`, Python 3.12.3, re-confirmed in the prior session); `data/panel.parquet` absent. Known carry-forwards, not new failures.

## Prioritized real-work list for the next substantive session

1. Provision dependencies in an isolated venv: `pip install -r requirements.txt`.
2. Re-run the three guards above under current HEAD; they should still pass (experiments/ untouched since the last guard run).
3. `SEED=42 bash scripts/check.sh` (or `make check`) for the fast convention-robustness + template validation (~seconds, offline).
4. Only on explicit user request: `run_all_verification.py --quick/--extended/--full`; confirm E041/E042 stay closed without re-pinning.
5. A handoff-file cleanup was proposed but not executed in the prior handoff (the repo carries a documented runaway handoff-refresh loop, ledger E652–E821, with thousands of handoff artifacts). Do not execute it unless explicitly requested. This refresh adds one root file and updates the canonical copy; it creates no new alias names or mirror directories.

## Invariants — do not violate (full text in `AGENTS.md`)

- **Seed:** always `SEED=42`. **Convention:** close-to-close primary (v1.2.3), overnight decomposition reported alongside.
- **Goldens:** `experiments/*.json` are canonical (SHA-256 pinned in `ledger/golden_baseline.json`). Never commit verification output; never re-pin as a side effect of a run (`--update` only for a deliberate, ledger-recorded change).
- **Closed — do not reopen:** E049/E050 optimizer determinism (exact KKT active-set enumeration in `src/portfolio_opt.py`) and the E041/E042 ill-conditioned-QP drift. Artifacts reproduce with 0 differences; there is no tolerance violation to silence by re-pinning.
- **Data:** offline reproduction is enforced (`QUANT_RESEARCH_OFFLINE=1` in the suite; `scripts/check_data_coverage.py`). An unpinned input becomes a live yfinance download, which is not bit-reproducible.
- **CI:** `.github/workflows/verification-gate.yml` cannot be created by agents (token lacks `workflows` scope); a maintainer must create it from `.github/workflow-templates/verification-gate.yml` via the GitHub UI.
- **Security:** never commit secrets/keys.

## "Done" criteria for this handoff

1. This canonical copy (`ledger/HANDOFF.md`) and the identical timestamped root artifact `handoff_2026-12-21T01-48-22Z_INITIAL_TASK.md` exist and are readable; both name the current HEAD (`021b365d`) and the verified baseline above.
2. `git status --short --branch` was clean at HEAD `021b365d` before this handoff. This handoff modifies `ledger/HANDOFF.md` and adds one root file; those handoff artifacts are intentionally uncommitted unless the controller's checkpoint includes them.
3. No experiments were run, no goldens/baselines were re-pinned, no verification output was committed, and no new alias names or mirror directories were created.
4. If no substantive task was supplied, the next session reports completion and stops; it does not manufacture another handoff as a substitute for work.

## Provenance of this handoff

- Written at the user's explicit request received 2026-12-21T01:48:22Z; HEAD `021b365d` and clean-tree state confirmed live before writing. Supersedes the 2026-12-21T01-44-58Z handoff (HEAD `8ecd36fd` at that time; HEAD advanced to `021b365d` via checkpoint commit).
- Changes made by this session: this canonical copy at `ledger/HANDOFF.md` and the identical root file `handoff_2026-12-21T01-48-22Z_INITIAL_TASK.md`. No ledger research entry appended (per the prior handoff's standing instruction), no commit made (left for the checkpoint process / explicit direction), no new research or verification run, no new alias names or mirror directories.
