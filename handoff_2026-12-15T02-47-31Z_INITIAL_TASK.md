# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Timestamp (UTC):** 2026-12-15T02:47:31Z
**Requested:** 2026-12-15T02:47:08Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Branch / HEAD at handoff:** `main` @ `2551f699170e0f614095cedfb365237b7cf9f71a` (`chore(kilo): checkpoint agent session`), in sync with `origin/main` (0 ahead / 0 behind)
**Durable artifacts:** this file, `handoff_2026-12-15T02-47-31Z_INITIAL_TASK.md` (repo root), with an identical canonical copy at `ledger/HANDOFF.md`. Pre-existing stable pointers (`.handoff.md`, `CURRENT.md`, `current.md`, `AGENT_HANDOFF.md`, `HANDOFF`, `handoff__INITIAL_TASK.md`, and `.handoff/next_session.md`) are symlinks repointed to this file.
**Supersedes:** `handoff_2026-12-15T02-46-42Z_INITIAL_TASK.md` (identical copy at `ledger/HANDOFF.md` until this write). All earlier handoffs are kept intact.

> **Read this first — the loop warning.** This repo carries a documented runaway
> handoff-refresh loop (ledger E652–E821): the same request has repeatedly been
> answered by writing *another* handoff instead of work — including several
> handoffs within minutes today (02:38:53Z, 02:39:45Z, 02:40:29Z, 02:41:16Z,
> 02:42:14Z, 02:42:42Z, 02:43:25Z, 02:45:10Z, 02:46:42Z, and this one at
> 02:47:31Z). Ignore all stale `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*`
> files and every other mirror symlink (many dangling or pointing at older
> revisions). The only authoritative handoffs are this timestamped file and
> its identical copy at `ledger/HANDOFF.md`. This file exists only because the
> user explicitly asked for it again in this session. The next session must
> **NOT** manufacture another refresh as a substitute for work — do the task
> below (or the user's task), report, and stop. Do not create new alias names
> or mirror dirs, and do not append another ledger handoff entry unless the
> user asks for bookkeeping.

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything. It is authoritative for
   commands, golden-file integrity, and reproducibility rules. Then read
   `ledger/HANDOFF.md` (identical to this file) — ignore every other handoff.
2. Establish a trustworthy baseline:
   - Confirm `git status --short --branch` shows `main...origin/main` and is
     clean apart from this handoff's own changes; note the current HEAD (HEAD
     moves via `chore(kilo): checkpoint agent session` commits — do not trust
     the hash above blindly).
   - Confirm `.verify_snapshot/` and `.verify_reports/` are absent (no live or
     interrupted verification run to recover). If `.verify_snapshot/ACTIVE.json`
     exists, check whether its pid is live before deciding anything.
   - Provision dependencies in a venv first: numpy was **not** importable in
     system Python this session (`ModuleNotFoundError: No module named 'numpy'`,
     Python 3.12.3), so `pip install -r requirements.txt` is required before
     any driver/`check.sh` run. Do not draw conclusions from checks run without
     dependencies.
   - Re-run the three pure-SHA-256 guards and record results verbatim:
     `python3 scripts/check_golden_baseline.py`,
     `python3 scripts/check_goldens_clean.py`,
     `python3 scripts/check_data_coverage.py`.
   - Run `SEED=42 bash scripts/check.sh` (or `make check`) and record the outcome.
3. **Report the baseline status to the user and stop** if no substantive task
   accompanies this handoff. The research phase is complete (E001–E043;
   surviving validated strategies in `ledger/RESEARCH_LEDGER.md`). Do not invent
   or launch new experiments, and do not run the full verification suite unprompted.
4. Only if the user explicitly asks for verification:
   `SEED=42 python3 run_all_verification.py` (~8 min),
   `--extended` (~21 min), or `--full` (E042 `n_sim=50` + 96-config grid).
   If a run is interrupted, recover with
   `SEED=42 python3 run_all_verification.py --restore-only` (or
   `git checkout -- experiments/`). Never leave a verification run half-finished
   and never commit its output.
5. Only if the user explicitly asks for new research: pre-register first
   (gates, falsification expectations, sensitivity grid) per `AGENTS.md`;
   goalposts are never moved post-hoc. Sensitivity grids are reported, not gated.

## State verified first-hand this session (2026-12-15T02:47:20Z–02:47:26Z, not timeless)

- HEAD `2551f699170e0f614095cedfb365237b7cf9f71a` == `origin/main` (0 ahead / 0 behind); `git status --short --branch`
  clean (`## main...origin/main`) before this handoff's own changes.
- Baseline CLEAN, re-confirmed first-hand this session
  (`PYTHONDONTWRITEBYTECODE=1`, no numpy needed):
  `check_golden_baseline.py` → `ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT` (exit 0);
  `check_goldens_clean.py` → `ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD` (exit 0);
  `check_data_coverage.py` → `ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED` (exit 0);
  `git diff --name-only HEAD -- experiments/ data/` empty.
- numpy **not** importable in system Python this session
  (`ModuleNotFoundError: No module named 'numpy'`, Python 3.12.3);
  dependencies not provisioned in a venv this session. `scripts/check.sh`
  was therefore not run this session — the next session must provision deps
  and run it.
- `.verify_snapshot/` and `.verify_reports/` absent (no live or interrupted
  verification run).
- `data/panel.parquet` absent and not git-tracked (re-confirmed this session;
  `git ls-files data/panel.parquet` empty); carry-forward note from E811
  applies — surface it if a driver needs it, do not silently treat it as a
  regression.
- No substantive task was given with this handoff, and no new research or
  verification-suite run was performed here.

## Invariants — do not violate (full text in `AGENTS.md`)

- **Seed:** always `SEED=42`. **Convention:** close-to-close primary (v1.2.3),
  overnight decomposition reported alongside.
- **Goldens:** `experiments/*.json` are canonical (SHA-256 pinned in
  `ledger/golden_baseline.json`). Never commit verification output; never re-pin
  as a side effect of a run (`--update` only for a deliberate, ledger-recorded change).
- **Closed — do not reopen:** E049/E050 optimizer determinism (exact KKT
  active-set enumeration in `src/portfolio_opt.py`) and the E041/E042
  ill-conditioned-QP drift. Artifacts reproduce with 0 differences; there is no
  tolerance violation to silence by re-pinning.
- **Data:** offline reproduction is enforced (`QUANT_RESEARCH_OFFLINE=1` in the
  suite; `scripts/check_data_coverage.py`). An unpinned input becomes a live
  yfinance download, which is not bit-reproducible.
- **CI:** `.github/workflows/verification-gate.yml` cannot be created by agents
  (token lacks `workflows` scope); a maintainer must create it from
  `.github/workflow-templates/verification-gate.yml` via the GitHub UI.

## "Done" criteria for the next session's baseline task

1. Dependencies import cleanly in an isolated venv.
2. The three guards and `SEED=42 bash scripts/check.sh` run to completion; outcome
   reported verbatim (pass, or exact failures).
3. `git status` clean apart from intended changes; `experiments/` goldens
   byte-identical to HEAD. Restore any `__pycache__` noise instead of committing it.
4. Any failure beyond missing dependencies / the missing `data/panel.parquet`
   input is **reported, not hidden** — no re-pinning, no `--update`, no editing
   goldens/baselines to force green. Stop and surface it.
5. Only then proceed to the user's substantive task, if one was provided.

## Provenance of this handoff

- Written at the user's explicit request received 2026-12-15T02:47:08Z in this
  session (this file timestamped 2026-12-15T02:47:31Z); state above was verified
  live in this session before writing (never re-verified on trust from prior
  handoffs, including the superseded 2026-12-15T02-46-42Z handoff under a
  minute earlier, and HEAD had since moved to `2551f699...` via a checkpoint
  commit capturing that prior handoff).
- Changes made by this session: this root file, the identical copy at
  `ledger/HANDOFF.md`, and repointing the pre-existing stable symlinks listed
  above to this file. No new alias names, no new mirror directories, no ledger
  entry appended, no commit made (left for the checkpoint process / explicit
  direction).
