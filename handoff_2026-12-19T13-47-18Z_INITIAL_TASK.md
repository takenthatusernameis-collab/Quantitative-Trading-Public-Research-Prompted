# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Timestamp (UTC):** 2026-12-19T13:47:18Z
**Requested:** 2026-12-19T13:47:18Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Branch / HEAD at handoff:** `main` @ `fdb55ce4` (`chore(kilo): checkpoint agent session`; `main...origin/main`, 0 ahead / 0 behind). HEAD moves via `chore(kilo): checkpoint agent session` commits — do not trust the hash blindly.
**Durable artifacts:** this timestamped root copy; identical canonical copy at `ledger/HANDOFF.md`; identical mirror at repo root `HANDOFF.md`.
**Supersedes:** `handoff_2026-12-19T13-47-00Z_INITIAL_TASK.md` (its copy at `ledger/HANDOFF.md` until this write). All earlier handoffs kept intact.

> **Loop warning.** This repo carries a documented runaway handoff-refresh loop (ledger E652–E821). This is a state-only refresh at the user's explicit re-request (2026-12-19T13:47:18Z), not a new work item. The next session must **NOT** manufacture another refresh as a substitute for work, and must **NOT** repeat this handoff without a new user request or a new substantive task. Ignore every other `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` file; the only authoritative handoffs are this timestamped file and its identical copies at `ledger/HANDOFF.md` and `HANDOFF.md`. Do the task below (or the user's actual task), report, and stop. No new alias names, no mirror dirs, no ledger entry unless the user asks for bookkeeping.

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything. It is authoritative for commands, golden-file integrity, and reproducibility rules. Then read this file and its identical copies at `ledger/HANDOFF.md` and `HANDOFF.md`; ignore every other handoff.
2. Establish a trustworthy baseline:
   - Confirm `git status --short --branch` shows `main...origin/main` and is clean apart from this handoff's own edits and the stray `src/__pycache__/cache_keys.cpython-312.pyc` (regenerated build artifact); restore that pycache noise (`git checkout -- src/__pycache__/cache_keys.cpython-312.pyc`) rather than committing it.
   - Confirm `.verify_snapshot/` and `.verify_reports/` are absent (no live or interrupted verification run to recover). If `.verify_snapshot/ACTIVE.json` exists, check whether its pid is live before deciding anything.
   - **Dependencies:** a project venv exists and works — `.venv/bin/python` imports numpy 2.5.4, pandas, scipy, pyarrow, statsmodels, and yfinance. System `python3` (3.12.3) lacks numpy (`ModuleNotFoundError: No module named 'numpy'`), so use `.venv/bin/python` (or activate `.venv`) for any driver/`check.sh` run; a check run without dependencies is invalid. `data/panel.parquet` is absent (gitignored/not tracked), while individual pinned parquet caches in `data/` are present. If a driver requires `data/panel.parquet`, generate it through the project's data pipeline/README before relying on the result. Do not draw conclusions from checks run without dependencies or without that input.
   - Re-run the three pure-SHA-256 guards and record results verbatim: `python3 scripts/check_golden_baseline.py`, `python3 scripts/check_goldens_clean.py`, `python3 scripts/check_data_coverage.py`. (Last reported pass at 13:45:36Z per the superseded handoff; re-run them if the tree changed.)
   - Run `SEED=42 bash scripts/check.sh` (or `make check`) if a check is required; record outcome verbatim.
3. **Report the baseline status to the user and stop** if no substantive task accompanies this handoff. The research phase is complete (E001–E043; surviving validated strategies in `ledger/RESEARCH_LEDGER.md`). Do not invent or launch new experiments, and do not run the full verification suite unprompted.
4. Only if the user explicitly asks for verification: `SEED=42 python3 run_all_verification.py` (~8 min), `--extended` (~21 min), or `--full` (E042 `n_sim=50` + 96-config grid). Use `.venv/bin/python` if the system python lacks deps. If a run is interrupted, recover with `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout -- experiments/`). Never leave a verification run half-finished and never commit its output.
5. Only if the user explicitly asks for new research: pre-register first (gates, falsification expectations, sensitivity grid) per `AGENTS.md`; goalposts are never moved post-hoc. Sensitivity grids are reported, not gated.

## State verified first-hand this session (2026-12-19T13:47:18Z, not timeless)

- HEAD `fdb55ce4` (`chore(kilo): checkpoint agent session`); `git status --short --branch` shows `main...origin/main` with 0 ahead / 0 behind and only stray `src/__pycache__/cache_keys.cpython-312.pyc` modified apart from this handoff's own edits.
- `.verify_snapshot/` and `.verify_reports/` are absent (no live/interrupted run).
- Dependencies: `.venv/bin/python` works (numpy 2.5.4, pandas, scipy, pyarrow, statsmodels, yfinance); system `python3` lacks numpy. `data/panel.parquet` is absent; individual pinned parquet caches in `data/` are present.
- The three SHA-256 guards were **not re-run this session** (last reported pass at 13:45:36Z per the superseded handoff); the next session should re-run them if the tree changed.
- No substantive task beyond this handoff refresh was given; no new research or verification-suite run was performed here. No research ledger entry was appended, no code, experiments, golden/baseline artifacts, or canonical research data were modified. No commit was made (left for the checkpoint process / explicit direction).

## Invariants — do not violate (full text in `AGENTS.md`)

- **Seed:** always `SEED=42`. **Convention:** close-to-close primary (v1.2.3), overnight decomposition reported alongside.
- **Goldens:** `experiments/*.json` are canonical (SHA-256 pinned in `ledger/golden_baseline.json`). Never commit verification output; never re-pin as a side effect of a run (`--update` only for a deliberate, ledger-recorded change).
- **Closed — do not reopen:** E049/E050 optimizer determinism (exact KKT active-set enumeration in `src/portfolio_opt.py`) and the E041/E042 ill-conditioned-QP drift. Artifacts reproduce with 0 differences; there is no tolerance violation to silence by re-pinning.
- **Data:** offline reproduction is enforced (`QUANT_RESEARCH_OFFLINE=1` in the suite; `scripts/check_data_coverage.py`). An unpinned input is a live yfinance download, which is not bit-reproducible. All 35 pinned inputs currently match.
- **CI:** `.github/workflows/verification-gate.yml` cannot be created by agents (token lacks `workflows` scope); a maintainer must create it from `.github/workflow-templates/verification-gate.yml` via the GitHub UI.
- **Security:** never commit secrets/keys.

## "Done" criteria for the next session's baseline task

1. Dependencies import cleanly in an isolated venv (`.venv/bin/python` already works); `data/panel.parquet` is present/generated if a check requires it.
2. The three guards and `SEED=42 bash scripts/check.sh` run to completion; outcome reported verbatim (pass, or exact failures). `check.sh` still needs `data/panel.parquet` if a check requires it.
3. `git status` clean apart from intended changes; `experiments/` goldens byte-identical to HEAD. Restore any `__pycache__` noise instead of committing it.
4. Any failure beyond missing dependencies / the missing `data/panel.parquet` input is **reported, not hidden** — no re-pinning, no `--update`, no editing goldens/baselines to force green. Stop and surface it.
5. Only then proceed to the user's substantive task, if one was provided.

## Provenance of this handoff

- Written at the user's explicit re-request received 2026-12-19T13:47:18Z; this copy timestamped 2026-12-19T13:47:18Z. It updates the canonical `ledger/HANDOFF.md` and root mirror `HANDOFF.md` from 2026-12-19T13:45:24Z/13:47:00Z (superseding them), after HEAD remained at `fdb55ce4` and no substantive task was assigned.
- Changes made by this session: rewrote the canonical `ledger/HANDOFF.md` and root `HANDOFF.md`, created the timestamped root copy `handoff_2026-12-19T13-47-18Z_INITIAL_TASK.md` with identical contents, and refreshed the recorded state (HEAD `fdb55ce4`, guard results finding). No new alias names, no new mirror directories, no ledger entry appended, no commit.
