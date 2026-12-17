# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Timestamp (UTC):** 2026-12-17T22:55:25Z
**Requested:** 2026-12-17T22:53:41Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Branch / HEAD at handoff:** `main` @ `807a3b9a` (`chore(kilo): capture completed workflow run diagnostics`), `0` ahead / `0` behind `origin/main`; working tree clean (apart from the `__pycache__` note below). HEAD moves via `chore(kilo): checkpoint agent session` commits — do not trust the hash blindly.
**Durable artifacts:** this file, `handoff_2026-12-17T22-55-25Z_INITIAL_TASK.md` (repo root), with an identical canonical copy at `ledger/HANDOFF.md`. The pre-existing stable root aliases (`handoff_CURRENT`, `handoff_CURRENT.md`, `handoff_HANDOFF`, `handoff_HANDOFF.md`, `handoff_INITIAL_TASK`, `handoff_INITIAL_TASK.md`, `handoff_LATEST`, `handoff_LATEST.md`, `handoff_NEXT`, `handoff_NEXT.md`, `handoff_next`, `handoff_next.md`, `handoff_latest`, `handoff_latest.md`, `initial_task`, `initial_task.md`, `latest`, `latest.md`, `next`, `next.md`, `next_session`, `next_session.md`) and `.handoff/latest`, `.handoff/latest.md`, `.handoff/next`, `.handoff/next.md` are repointed to this file. No new alias names, no new mirror directories.
**Supersedes:** `handoff_2026-12-17T20-35-13Z_INITIAL_TASK.md` (retained but stale). All earlier handoffs are kept intact.

> **Read this first — loop warning.** This repo carries a documented runaway handoff-refresh loop (ledger E652–E821). The same request was issued at 2026-12-17T20:06:43Z, 20:08:44Z, 20:35:13Z and now 22:53:41Z, and answered by a handoff write each time. This is a one-off refresh at the user's explicit request, made to replace the prior handoffs after HEAD moved and after the previous session's baseline work. The next session must **NOT** manufacture another refresh as a substitute for work, and must **NOT** repeat this handoff without a new user request. Ignore every stale `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` file except this timestamped file and its identical copy at `ledger/HANDOFF.md`. Do the task below (or the user's actual task), report, and stop. No new alias names, no mirror dirs, no ledger entry unless the user asks for bookkeeping.

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything. It is authoritative for commands, golden-file integrity, and reproducibility rules. Then read `ledger/HANDOFF.md` (identical to this file) — ignore every other handoff.
2. Establish a trustworthy baseline:
   - Confirm `git status --short --branch` shows `main...origin/main` and is clean; note the current HEAD (it moves via checkpoint commits).
   - Confirm `.verify_snapshot/` and `.verify_reports/` are absent (no live or interrupted verification run to recover). If `.verify_snapshot/ACTIVE.json` exists, check whether its pid is live before deciding anything.
   - **Dependencies:** a venv now exists at `.venv/` with the pinned requirements installed (Python 3.12.3: numpy 2.5.4, pandas 3.0.6, scipy 1.18.1, pyarrow 26.0.0, statsmodels 0.15.0, yfinance 1.7.0). System `python3` still lacks numpy, so either use `.venv/bin/python` or re-create the venv. `.venv/` is gitignored and is not part of any commit.
   - Re-run the three pure-SHA-256 guards and record results verbatim: `python3 scripts/check_golden_baseline.py`, `python3 scripts/check_goldens_clean.py`, `python3 scripts/check_data_coverage.py`.
   - Run `PATH="$PWD/.venv/bin:$PATH" SEED=42 bash scripts/check.sh` (or `make check`) and record the outcome.
3. **Report the baseline status to the user and stop** if no substantive task accompanies this handoff. The research phase is complete (E001–E043; surviving validated strategies in `ledger/RESEARCH_LEDGER.md`). Do not invent or launch new experiments, and do not run the full verification suite unprompted.
4. Only if the user explicitly asks for verification: `SEED=42 python3 run_all_verification.py` (~8 min), `--extended` (~21 min), or `--full` (E042 `n_sim=50` + 96-config grid). If a run is interrupted, recover with `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout -- experiments/`). Never leave a verification run half-finished and never commit its output.
5. Only if the user explicitly asks for new research: pre-register first (gates, falsification expectations, sensitivity grid) per `AGENTS.md`; goalposts are never moved post-hoc. Sensitivity grids are reported, not gated.

## State verified first-hand this session (2026-12-17T22:55Z, not timeless)

- HEAD `807a3b9a`, `git status --short --branch` = `## main...origin/main` (0/0) before this handoff's own changes.
- `.verify_snapshot/` and `.verify_reports/` are absent — no live or interrupted verification run to recover.
- **All three guards PASS**, verbatim:
  - `python3 scripts/check_golden_baseline.py` → `ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT`
  - `python3 scripts/check_goldens_clean.py` → `ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD`
  - `python3 scripts/check_data_coverage.py` → `ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED`
- `PATH="$PWD/.venv/bin:$PATH" SEED=42 bash scripts/check.sh` → `ALL VERIFICATIONS PASSED` / `=== All checks passed ===` (all experiment-driver imports OK; recorded historical decisions such as E041 PARTIAL 4/5 are expected, not failures).
- Dependencies were **not** provisioned until this session: `.venv/` created and `pip install -r requirements.txt` completed. `data/panel.parquet` is still absent (not needed by `check.sh`; do not assume its presence).
- No substantive task beyond this handoff refresh was given; no new research or full verification-suite run was performed. No code, experiments, ledgers, baselines, or canonical artifacts were modified; no commit was made (left for the checkpoint process / explicit direction).
- **Operational gotcha:** the repo tracks `*.pyc` files under `scripts/__pycache__/`, `src/__pycache__/`, `tests/__pycache__/`. Running Python/check.sh rewrites them and they show as modified in `git status`. After any Python run, restore them with `git checkout -- scripts/__pycache__ src/__pycache__ tests/__pycache__` before committing or declaring the tree clean. (Done this session; tree is clean again.)

## Invariants — do not violate (full text in `AGENTS.md`)

- **Seed:** always `SEED=42`. **Convention:** close-to-close primary (v1.2.3), overnight decomposition reported alongside.
- **Goldens:** `experiments/*.json` are canonical (SHA-256 pinned in `ledger/golden_baseline.json`). Never commit verification output; never re-pin as a side effect of a run (`--update` only for a deliberate, ledger-recorded change).
- **Closed — do not reopen:** E049/E050 optimizer determinism (exact KKT active-set enumeration in `src/portfolio_opt.py`) and the E041/E042 ill-conditioned-QP drift. Artifacts reproduce with 0 differences; there is no tolerance violation to silence by re-pinning.
- **Data:** offline reproduction is enforced (`QUANT_RESEARCH_OFFLINE=1` in the suite; `scripts/check_data_coverage.py`). An unpinned input is a live yfinance download, which is not bit-reproducible.
- **CI:** `.github/workflows/verification-gate.yml` cannot be created by agents (token lacks `workflows` scope); a maintainer must create it from `.github/workflow-templates/verification-gate.yml` via the GitHub UI.
- **Security:** never commit secrets/keys.

## "Done" criteria for the next session's baseline task

1. Dependencies import cleanly (reuse `.venv` or create it).
2. The three guards and `SEED=42 bash scripts/check.sh` run to completion; outcome reported verbatim (pass, or exact failures).
3. `git status` clean apart from intended changes; `experiments/` goldens byte-identical to HEAD. Restore `__pycache__` `.pyc` noise instead of committing it.
4. Any failure beyond missing dependencies / the missing `data/panel.parquet` input is **reported, not hidden** — no re-pinning, no `--update`, no editing goldens/baselines to force green. Stop and surface it.
5. Only then proceed to the user's substantive task, if one was provided.

## Provenance of this handoff

- Written at the user's explicit request received 2026-12-17T22:53:41Z (this file timestamped 2026-12-17T22:55:25Z); all state above was verified live in this session before writing (never re-verified on trust from prior handoffs).
- Changes made by this session: this root file, the identical copy at `ledger/HANDOFF.md`, repointing the pre-existing stable aliases listed above, creating gitignored `.venv/` with pinned deps, and restoring generated `__pycache__` `.pyc` files via `git checkout`. No ledger entry appended, no commit made (left for the checkpoint process / explicit direction).

(End of file)