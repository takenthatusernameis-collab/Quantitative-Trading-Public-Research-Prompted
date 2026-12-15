# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Timestamp (UTC):** 2026-12-15T22:21:12Z
**Requested:** 2026-12-15T22:20:53Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Branch / HEAD at handoff:** `main` @ `7fd4151cd1ce28638fb3fd3c69772440f42b9f1a`, equal to `origin/main` (0 ahead / 0 behind), working tree clean apart from this handoff's own changes. HEAD moves via `chore(kilo): checkpoint agent session` commits — do not trust this hash blindly next session.
**Durable artifacts:** this file, `handoff_2026-12-15T22-21-12Z_INITIAL_TASK.md` (repo root), with an identical canonical copy at `ledger/HANDOFF.md`. Pre-existing stable pointers that already pointed at the predecessor handoff (`.handoff.md`, `AGENT_HANDOFF.md`, `CURRENT`, `CURRENT.md`, `current`, `current.md`, `HANDOFF`, `handoff__INITIAL_TASK`, `handoff__INITIAL_TASK.md`, `handoff_INITIAL_TASK.md`, `handoff_CURRENT.md`, `handoff_LATEST.md`, `.handoff/next_session`, `.handoff/next_session.md`, `.handoff/latest`, `.handoff/latest.md`, `.handoff/next`, `.handoff/next.md`) are repointed to this file in place; no new alias names, no new mirror directories.
**Supersedes:** `handoff_2026-12-15T22-20-23Z_INITIAL_TASK.md` (identical copy at `ledger/HANDOFF.md` until this write). All earlier handoffs are kept intact.

> **Loop warning:** this repo has a documented runaway handoff-refresh loop (ledger E652–E821) — the same request repeatedly answered with another handoff instead of work. Ignore all stale `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` files and mirror symlinks. The only authoritative handoffs are this timestamped file and its identical copy at `ledger/HANDOFF.md`. This file exists only because the user explicitly asked again at 2026-12-15T22:20:53Z (under a minute after the predecessor at 22:20:23Z, after which HEAD had moved via a checkpoint commit to `7fd4151c`). The next session must **NOT** manufacture another refresh as a substitute for work: do the task below (or the user's task), report, and stop. Do not append another ledger handoff entry unless the user asks for bookkeeping.

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything (authoritative for commands, golden integrity, reproducibility). Then read `ledger/HANDOFF.md` (identical to this file); ignore every other handoff.
2. Establish a trustworthy baseline:
   - Confirm `git status --short --branch` shows `main...origin/main`, clean apart from this handoff's own changes. Note current HEAD.
   - Confirm `.verify_snapshot/` and `.verify_reports/` are absent. If `.verify_snapshot/ACTIVE.json` exists, check whether its pid is live before deciding anything.
   - Provision dependencies in a venv first: numpy was **not** importable in system Python this session (`ModuleNotFoundError: No module named 'numpy'`), so `pip install -r requirements.txt` is required before any driver/`check.sh` run.
   - Re-run the three pure-SHA-256 guards and record results verbatim: `python3 scripts/check_golden_baseline.py`, `python3 scripts/check_goldens_clean.py`, `python3 scripts/check_data_coverage.py`.
   - Run `SEED=42 bash scripts/check.sh` (or `make check`); record outcome. This was **not** run this session (deps not provisioned) — the next session must do it.
3. **Report the baseline status to the user and stop** if no substantive task accompanies this handoff. Research phase is complete (E001–E043; surviving validated strategies in `ledger/RESEARCH_LEDGER.md`). Do not invent or launch new experiments; do not run the full verification suite unprompted.
4. Only on explicit user request for verification: `SEED=42 python3 run_all_verification.py` (~8 min), `--extended` (~21 min), or `--full` (E042 `n_sim=50` + 96-config grid). If interrupted, recover with `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout -- experiments/`). Never leave a run half-finished and never commit its output.
5. Only on explicit user request for new research: pre-register first (gates, falsification expectations, sensitivity grid) per `AGENTS.md`; goalposts are never moved post-hoc. Sensitivity grids are reported, not gated.

## State verified first-hand this session (2026-12-15T22:21Z, not timeless)

- HEAD `7fd4151cd1ce28638fb3fd3c69772440f42b9f1a` == `origin/main` (0 ahead / 0 behind); `git status --short --branch` clean (`## main...origin/main`) before this handoff's own changes.
- Baseline CLEAN, re-confirmed first-hand (`PYTHONDONTWRITEBYTECODE=1`):
  `check_golden_baseline.py` → `ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT` (exit 0);
  `check_goldens_clean.py` → `ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD` (exit 0);
  `check_data_coverage.py` → `ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED` (exit 0);
  `git diff --name-only HEAD -- experiments/ data/` empty.
- numpy **not** importable in system Python this session; dependencies not provisioned in a venv, so `scripts/check.sh` was not run. The next session must provision deps and run it.
- `.verify_snapshot/` and `.verify_reports/` absent (no live or interrupted verification run).
- `data/panel.parquet` absent and not git-tracked; carry-forward note from E811 applies — surface it if a driver needs it, do not silently treat it as a regression.
- No substantive task was given with this handoff, and no new research or verification-suite run was performed here.

## Invariants — do not violate (full text in `AGENTS.md`)

- **Seed:** always `SEED=42`. **Convention:** close-to-close primary (v1.2.3), overnight decomposition reported alongside.
- **Goldens:** `experiments/*.json` are canonical (SHA-256 pinned in `ledger/golden_baseline.json`). Never commit verification output; never re-pin as a side effect of a run (`--update` only for a deliberate, ledger-recorded change).
- **Closed — do not reopen:** E049/E050 optimizer determinism (exact KKT active-set enumeration in `src/portfolio_opt.py`) and the E041/E042 ill-conditioned-QP drift. Artifacts reproduce with 0 differences; there is no tolerance violation to silence by re-pinning.
- **Data:** offline reproduction is enforced (`QUANT_RESEARCH_OFFLINE=1` in the suite; `scripts/check_data_coverage.py`). An unpinned input becomes a live yfinance download, which is not bit-reproducible.
- **CI:** `.github/workflows/verification-gate.yml` cannot be created by agents (token lacks `workflows` scope); a maintainer must create it from `.github/workflow-templates/verification-gate.yml` via the GitHub UI.

## "Done" criteria for the next session's baseline task

1. Dependencies import cleanly in an isolated venv.
2. The three guards and `SEED=42 bash scripts/check.sh` run to completion; outcome reported verbatim (pass, or exact failures).
3. `git status` clean apart from intended changes; `experiments/` goldens byte-identical to HEAD. Restore any `__pycache__` noise instead of committing it.
4. Any failure beyond missing dependencies / the missing `data/panel.parquet` input is **reported, not hidden** — no re-pinning, no `--update`, no editing goldens/baselines to force green. Stop and surface it.
5. Only then proceed to the user's substantive task, if one was provided.

## Provenance of this handoff

- Written at the user's explicit request received 2026-12-15T22:20:53Z in this session (this file timestamped 2026-12-15T22:21:12Z); state above was verified live in this session before writing, never re-verified on trust from prior handoffs (including the superseded 2026-12-15T22-20-23Z handoff, after which HEAD had moved via a checkpoint commit to `7fd4151c`).
- Changes made by this session: this root file, the identical copy at `ledger/HANDOFF.md`, and repointing the pre-existing stable symlinks listed above to this file. No new alias names, no new mirror directories, no ledger entry appended, no commit made (left for the checkpoint process / explicit direction).
