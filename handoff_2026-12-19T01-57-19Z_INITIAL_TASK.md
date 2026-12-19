# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Timestamp (UTC):** 2026-12-19T01:57:19Z
**Requested:** 2026-12-19T01:57:15Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Branch / HEAD at handoff:** `main` @ `ca21329e` (`main...origin/main`, 0 ahead / 0 behind; working tree clean apart from this handoff's intended changes — the new root/ledger handoff copy and repointed stable alias symlinks). HEAD moves via `chore(kilo): checkpoint agent session` commits — do not trust the hash above blindly.
**Durable artifacts:** this file, `handoff_2026-12-19T01-57-19Z_INITIAL_TASK.md` (repo root), with an identical canonical copy at `ledger/HANDOFF.md` (also reachable via `.handoff.md`, `.handoff`, `AGENT_HANDOFF.md`). The pre-existing stable root aliases (`handoff_CURRENT`, `handoff_CURRENT.md`, `handoff_HANDOFF`, `handoff_HANDOFF.md`, `handoff_INITIAL_TASK`, `handoff_INITIAL_TASK.md`, `handoff_LATEST`, `handoff_LATEST.md`, `handoff_NEXT`, `handoff_NEXT.md`, `initial_task`, `initial_task.md`, `latest`, `latest.md`, `next`, `next.md`, `next_session`, `next_session.md`) and the `.kilo` aliases (`CURRENT`, `CURRENT.md`, `HANDOFF`, `HANDOFF.md`, `HANDOFF_CURRENT`, `HANDOFF_CURRENT.md`, `HANDOFF_INITIAL_TASK`, `HANDOFF_INITIAL_TASK.md`, `HANDOFF_LATEST`, `HANDOFF_LATEST.md`, `HANDOFF_NEXT`, `HANDOFF_NEXT.md`) are repointed to this file via the correct relative paths (`../handoff_2026-12-19T01-57-19Z_INITIAL_TASK.md` from inside `.kilo`). No new alias names, no new mirror directories.

> **Read this first — loop warning.** This repo carries a documented runaway handoff-refresh loop (ledger E652–E821). This is a one-off refresh at the user's explicit new request (2026-12-19T01:57:15Z), replacing the 2026-12-18T23:12:38Z handoff after HEAD moved from `8da602f1` to `ca21329e` via checkpoint commits. The next session must **NOT** manufacture another refresh as a substitute for work, and must **NOT** repeat this handoff without a new user request. Ignore every stale `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` file except this timestamped file and its identical copy at `ledger/HANDOFF.md`. Do the task below (or the user's actual task), report, and stop. No new alias names, no mirror dirs, no ledger entry unless the user asks for bookkeeping.

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything. It is authoritative for commands, golden-file integrity, and reproducibility rules. Then read `ledger/HANDOFF.md` (identical to this file) — ignore every other handoff.
2. Establish a trustworthy baseline:
   - Confirm `git status --short --branch` shows `main...origin/main` and is clean apart from this handoff's own changes; note the current HEAD (it moves via checkpoint commits).
   - Confirm `.verify_snapshot/` and `.verify_reports/` are absent (no live or interrupted verification run to recover). If `.verify_snapshot/ACTIVE.json` exists, check whether its pid is live before deciding anything.
   - **Provision dependencies in a venv first:** system Python in prior sessions had no numpy (`ModuleNotFoundError: No module named 'numpy'`, Python 3.12.3); `data/panel.parquet` is also absent and gitignored/not tracked. So `pip install -r requirements.txt` is required before any driver/`check.sh` run, and any check run without dependencies is invalid. If a driver requires `data/panel.parquet`, generate it through the project's data pipeline/README before relying on the result. Do not draw conclusions from checks run without dependencies or without that input.
   - Re-run the three pure-SHA-256 guards and record results verbatim: `python3 scripts/check_golden_baseline.py`, `python3 scripts/check_goldens_clean.py`, `python3 scripts/check_data_coverage.py`.
3. **Report the baseline status to the user and stop** if no substantive task accompanies this handoff. The research phase is complete (E001–E043; surviving validated strategies in `ledger/RESEARCH_LEDGER.md`). Do not invent or launch new experiments, and do not run the full verification suite unprompted.
4. Only if the user explicitly asks for verification: `SEED=42 python3 run_all_verification.py` (~8 min), `--extended` (~21 min), or `--full` (E042 `n_sim=50` + 96-config grid). If a run is interrupted, recover with `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout -- experiments/`). Never leave a verification run half-finished and never commit its output.
5. Only if the user explicitly asks for new research: pre-register first (gates, falsification expectations, sensitivity grid) per `AGENTS.md`; goalposts are never moved post-hoc. Sensitivity grids are reported, not gated.

## State verified first-hand this session (2026-12-19T01:57:19Z, not timeless)

- HEAD `ca21329e` with `git status --short --branch` clean (`## main...origin/main`, 0 ahead / 0 behind).
- `.verify_snapshot/` and `.verify_reports/` were absent (no live/interrupted run).
- The three guards pass, verbatim:
  - `python3 scripts/check_golden_baseline.py` → `ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT` (exit 0)
  - `python3 scripts/check_goldens_clean.py` → `ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD` (exit 0)
  - `python3 scripts/check_data_coverage.py` → `ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED` (exit 0)
- Dependency state **still not provisioned**: system `python3` lacks numpy/pandas/scipy (`ModuleNotFoundError: No module named 'numpy'`, Python 3.12.3) and `data/panel.parquet` is absent (gitignored, not tracked). `SEED=42 bash scripts/check.sh` was **not** run this session; its result is not claimed.
- No substantive task beyond this handoff refresh was given; no new research or verification-suite run was performed here. No research ledger entry was appended, no code, experiments, golden/baseline artifacts, or canonical research data were modified; `ledger/HANDOFF.md` was rewritten only as this handoff's identical canonical copy. No commit was made (left for the checkpoint process / explicit direction).

## Invariants — do not violate (full text in `AGENTS.md`)

- **Seed:** always `SEED=42`. **Convention:** close-to-close primary (v1.2.3), overnight decomposition reported alongside.
- **Goldens:** `experiments/*.json` are canonical (SHA-256 pinned in `ledger/golden_baseline.json`). Never commit verification output; never re-pin as a side effect of a run (`--update` only for a deliberate, ledger-recorded change).
- **Closed — do not reopen:** E049/E050 optimizer determinism (exact KKT active-set enumeration in `src/portfolio_opt.py`) and the E041/E042 ill-conditioned-QP drift. Artifacts reproduce with 0 differences; there is no tolerance violation to silence by re-pinning.
- **Data:** offline reproduction is enforced (`QUANT_RESEARCH_OFFLINE=1` in the suite; `scripts/check_data_coverage.py`). An unpinned input is a live yfinance download, which is not bit-reproducible. All 35 pinned inputs currently match.
- **CI:** `.github/workflows/verification-gate.yml` cannot be created by agents (token lacks `workflows` scope); a maintainer must create it from `.github/workflow-templates/verification-gate.yml` via the GitHub UI.
- **Security:** never commit secrets/keys.

## "Done" criteria for the next session's baseline task

1. Dependencies import cleanly in an isolated venv (and `data/panel.parquet` is present/generated if a check requires it).
2. The three guards and `SEED=42 bash scripts/check.sh` run to completion; outcome reported verbatim (pass, or exact failures).
3. `git status` clean apart from intended changes; `experiments/` goldens byte-identical to HEAD. Restore any `__pycache__` noise instead of committing it.
4. Any failure beyond missing dependencies / the missing `data/panel.parquet` input is **reported, not hidden** — no re-pinning, no `--update`, no editing goldens/baselines to force green. Stop and surface it.
5. Only then proceed to the user's substantive task, if one was provided.

## Provenance of this handoff

- Written at the user's explicit request received 2026-12-19T01:57:15Z (this file timestamped 2026-12-19T01:57:19Z); supersedes the 2026-12-18T23:12:38Z handoff. HEAD had moved from `8da602f1` to `ca21329e` via checkpoint commits.
- Changes made by this session: this root file, the identical copy at `ledger/HANDOFF.md` (`.handoff.md` and `.handoff` resolve to it via that copy), repointing the pre-existing stable root and `.kilo` aliases listed above to this file, and repairing the previously dangling `.kilo` aliases (their relative targets did not exist inside `.kilo`). The tracked alias symlinks and `ledger/HANDOFF.md` therefore show as modified in the working tree; no commit was made (left for the checkpoint process / explicit direction). No new alias names, no new mirror directories, no ledger entry appended.
