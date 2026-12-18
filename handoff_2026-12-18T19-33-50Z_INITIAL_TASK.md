# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Timestamp (UTC):** 2026-12-18T19:33:50Z
**Requested:** 2026-12-18T19:33:50Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Branch / HEAD at handoff:** `main` @ `69e9abb6` (`0` ahead / `0` behind `origin/main`; working tree contains only this handoff's intended changes — the new root/ledger handoff copy and repointed pre-existing stable alias symlinks). HEAD moves via `chore(kilo): checkpoint agent session` commits — do not trust the hash above blindly.
**Durable artifacts:** this file, `handoff_2026-12-18T19-33-50Z_INITIAL_TASK.md` (repo root), with an identical canonical copy at `ledger/HANDOFF.md` (also reachable via `.handoff.md` and `AGENT_HANDOFF.md`). The pre-existing stable root aliases (`handoff_CURRENT`, `handoff_CURRENT.md`, `handoff_HANDOFF`, `handoff_HANDOFF.md`, `handoff_INITIAL_TASK`, `handoff_INITIAL_TASK.md`, `handoff_LATEST`, `handoff_LATEST.md`, `handoff_NEXT`, `handoff_NEXT.md`, `initial_task`, `initial_task.md`, `latest`, `latest.md`, `next`, `next.md`, `next_session`, `next_session.md`) and the `.kilo` aliases (`CURRENT`, `CURRENT.md`, `HANDOFF`, `HANDOFF.md`, `HANDOFF_CURRENT`, `HANDOFF_CURRENT.md`, `HANDOFF_INITIAL_TASK`, `HANDOFF_INITIAL_TASK.md`, `HANDOFF_LATEST`, `HANDOFF_LATEST.md`, `HANDOFF_NEXT`, `HANDOFF_NEXT.md`) are repointed to this file. No new alias names, no new mirror directories.
**Supersedes:** `handoff_2026-12-18T19-31-11Z_INITIAL_TASK.md` (retained but stale); all earlier handoffs are kept intact.

> **Read this first — loop warning.** This repo carries a documented runaway handoff-refresh loop (ledger E652–E821). This is a one-off refresh at the user's explicit new request (2026-12-18T19:33:50Z), replacing the 19:31:11Z handoff after HEAD moved to checkpoint commit `69e9abb6`. The next session must **NOT** manufacture another refresh as a substitute for work, and must **NOT** repeat this handoff without a new user request. Ignore every stale `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` file except this timestamped file and its identical copy at `ledger/HANDOFF.md`. Do the task below (or the user's actual task), report, and stop. No new alias names, no mirror dirs, no ledger entry unless the user asks for bookkeeping.

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything. It is authoritative for commands, golden-file integrity, and reproducibility rules. Then read `ledger/HANDOFF.md` (identical to this file) — ignore every other handoff.
2. Establish a trustworthy baseline:
   - Confirm `git status --short --branch` shows `main...origin/main` and is clean apart from this handoff's own changes; note the current HEAD (it moves via checkpoint commits).
   - Confirm `.verify_snapshot/` and `.verify_reports/` are absent (no live or interrupted verification run to recover). If `.verify_snapshot/ACTIVE.json` exists, check whether its pid is live before deciding anything.
   - **Provision dependencies in a venv first:** system Python in prior sessions had no numpy (`ModuleNotFoundError: No module named 'numpy'`, Python 3.12.3); `data/panel.parquet` is also absent. So `pip install -r requirements.txt` is required before any driver/`check.sh` run, and any check run without dependencies is invalid. Do not draw conclusions from checks run without dependencies.
   - Re-run the three pure-SHA-256 guards and record results verbatim: `python3 scripts/check_golden_baseline.py`, `python3 scripts/check_goldens_clean.py`, `python3 scripts/check_data_coverage.py`.
3. **Report the baseline status to the user and stop** if no substantive task accompanies this handoff. The research phase is complete (E001–E043; surviving validated strategies in `ledger/RESEARCH_LEDGER.md`). Do not invent or launch new experiments, and do not run the full verification suite unprompted.
4. Only if the user explicitly asks for verification: `SEED=42 python3 run_all_verification.py` (~8 min), `--extended` (~21 min), or `--full` (E042 `n_sim=50` + 96-config grid). If a run is interrupted, recover with `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout -- experiments/`). Never leave a verification run half-finished and never commit its output.
5. Only if the user explicitly asks for new research: pre-register first (gates, falsification expectations, sensitivity grid) per `AGENTS.md`; goalposts are never moved post-hoc. Sensitivity grids are reported, not gated.

## State verified first-hand this session (2026-12-18T19:33:50Z, not timeless)

- HEAD `69e9abb6` with `git status --short --branch` clean (`## main...origin/main`, 0 ahead / 0 behind). A run-time `__pycache__` byte-flip (`src/__pycache__/cache_keys.cpython-312.pyc`) was detected and restored with `git checkout`; it is not committed and not part of the baseline.
- `.verify_snapshot/` and `.verify_reports/` are absent — no live or interrupted verification run to recover.
- Re-run all three guards at 19:33:50Z; all passed first-hand:
  - `check_golden_baseline.py` → `ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT`
  - `check_goldens_clean.py` → `ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD`
  - `check_data_coverage.py` → `ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED`
- Dependencies are **still not provisioned**: `python3 -c "import numpy"` raises `ModuleNotFoundError: No module named 'numpy'` (Python 3.12.3); `data/panel.parquet` is absent. The next session must install dependencies in a venv before running `check.sh` or any driver. `SEED=42 bash scripts/check.sh` was **not** run this session (it needs dependencies); its result is therefore not claimed. Note: the three guards above are pure-SHA-256 and pass without numpy, so their pass is valid; any pandas/numpy-dependent check is not.
- No substantive task beyond this handoff refresh was given; no new research or verification-suite run was performed here. No research ledger entry was appended, no code, experiments, golden/baseline artifacts, or canonical research data were modified; `ledger/HANDOFF.md` was rewritten only as this handoff's identical canonical copy. No commit was made (left for the checkpoint process / explicit direction).

## Invariants — do not violate (full text in `AGENTS.md`)

- **Seed:** always `SEED=42`. **Convention:** close-to-close primary (v1.2.3), overnight decomposition reported alongside.
- **Goldens:** `experiments/*.json` are canonical (SHA-256 pinned in `ledger/golden_baseline.json`). Never commit verification output; never re-pin as a side effect of a run (`--update` only for a deliberate, ledger-recorded change).
- **Closed — do not reopen:** E049/E050 optimizer determinism (exact KKT active-set enumeration in `src/portfolio_opt.py`) and the E041/E042 ill-conditioned-QP drift. Artifacts reproduce with 0 differences; there is no tolerance violation to silence by re-pinning.
- **Data:** offline reproduction is enforced (`QUANT_RESEARCH_OFFLINE=1` in the suite; `scripts/check_data_coverage.py`). An unpinned input is a live yfinance download, which is not bit-reproducible. All 35 pinned inputs currently match.
- **CI:** `.github/workflows/verification-gate.yml` cannot be created by agents (token lacks `workflows` scope); a maintainer must create it from `.github/workflow-templates/verification-gate.yml` via the GitHub UI.
- **Security:** never commit secrets/keys.

## "Done" criteria for the next session's baseline task

1. Dependencies import cleanly in an isolated venv.
2. The three guards and `SEED=42 bash scripts/check.sh` run to completion; outcome reported verbatim (pass, or exact failures).
3. `git status` clean apart from intended changes; `experiments/` goldens byte-identical to HEAD. Restore any `__pycache__` noise instead of committing it.
4. Any failure beyond missing dependencies / the missing `data/panel.parquet` input is **reported, not hidden** — no re-pinning, no `--update`, no editing goldens/baselines to force green. Stop and surface it.
5. Only then proceed to the user's substantive task, if one was provided.

## Provenance of this handoff

- Written at the user's explicit request received 2026-12-18T19:33:50Z (this file timestamped 2026-12-18T19:33:50Z); HEAD had moved via checkpoint commit `69e9abb6` since the 19:31:11Z handoff, and the 19:31:11Z handoff's `ledger/HANDOFF.md` copy was stale/differently shortened. Supersedes the 19:31:11Z handoff.
- Changes made by this session: this root file, the identical copy at `ledger/HANDOFF.md`, `AGENT_HANDOFF.md` (a symlink to `ledger/HANDOFF.md`) resolves to it via that copy, and repointing the pre-existing stable root and `.kilo` aliases listed above to this file. The tracked alias symlinks and `ledger/HANDOFF.md` therefore show as modified in the working tree; no commit was made (left for the checkpoint process / explicit direction). No new alias names, no new mirror directories, no ledger entry appended. Restored one tracked `__pycache__` byte-flip before finishing.
