# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Timestamp (UTC):** 2026-12-18T07-59-08Z
**Requested:** 2026-12-18T07:59:08Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Branch / HEAD at handoff:** `main` @ `7fd959481684a6ef718623fe84587a31edcc756a`, commit at `2026-12-18T07:59:01Z` (`chore(kilo): checkpoint agent session`), in sync with `origin/main` (0 ahead / 0 behind), working tree clean.
**Durable artifacts:** this timestamped file at repo root; canonical copy at `ledger/HANDOFF.md`; identical mirror at repo root `HANDOFF.md` and `.handoff.md` (both symlinks to `ledger/HANDOFF.md`). All three have the same SHA-256.
**Supersedes:** `handoff_2026-12-18T07-58-10Z_INITIAL_TASK.md` and the 07:58 `ledger/HANDOFF.md` copy, only as the current artifact. All earlier handoffs are kept intact and are not authoritative.

> **Loop warning:** this repo has a documented runaway handoff-refresh loop
> (ledger E652–E821) — the same request repeatedly answered with another
> handoff instead of work. This refresh was made only because the user
> explicitly requested a handoff at `2026-12-18T07:59:08Z`. It is **not** a
> substitute for work. The next session must **NOT** manufacture another
> refresh as a substitute for work. If a substantive task arrives, do that
> task, report, and stop. If no substantive task arrives, report the baseline
> and stop. Do not append another ledger handoff entry unless the user asks
> for bookkeeping.

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything (authoritative for
   commands, golden integrity, and reproducibility). Then read
   `ledger/HANDOFF.md` (identical to this file); ignore every other handoff
   file and mirror symlink.
2. Establish a trustworthy baseline:
   - Confirm `git status --porcelain=v1 --branch` shows `main...origin/main`
     and is clean apart from intended changes. Note the current HEAD; it moves
     via `chore(kilo): checkpoint agent session` commits, so do not trust the
     hash above blindly. Restore `__pycache__/*.pyc` noise instead of
     committing it.
   - Confirm `.verify_snapshot/` and `.verify_reports/` are absent (no live or
     interrupted verification run to recover). If `.verify_snapshot/ACTIVE.json`
     exists, check whether its pid is live before deciding anything.
   - Provision dependencies in an isolated venv first. There is no `.venv/`
     in this tree; prior sessions reported that system Python cannot import
     `numpy` (Python 3.12.3), so `python3 -m venv .venv && .venv/bin/pip install -r requirements.txt`
     is required before any driver or `check.sh` run.
   - Re-run the three pure-SHA-256 guards and record results verbatim:
      `python3 scripts/check_golden_baseline.py`,
      `python3 scripts/check_goldens_clean.py`,
      `python3 scripts/check_data_coverage.py`.
   - Run `PATH="$PWD/.venv/bin:$PATH" SEED=42 bash scripts/check.sh` (or
     `make check`) and record the outcome. Expect exit 0 / "All checks
     passed". Note that `check.sh` output may include `FAIL experiments/<fixture>.json`
     lines and "verification run in progress"/"interrupted verification run"
     lines from unittest fixtures that simulate malformed artifacts and a
     stale snapshot; those are not real failures. Judge by exit code and the
     standalone guards, not by those simulated lines.
3. **Report the baseline status to the user and stop** if no substantive task
   accompanies this handoff. The research phase is complete (E001–E043;
   surviving validated strategies in `ledger/RESEARCH_LEDGER.md`). Do not
   invent or launch new experiments, and do not run the full verification
   suite unprompted.
4. Only on explicit user request for verification:
   `SEED=42 python3 run_all_verification.py` (~8 min), `--extended`
   (~21 min), or `--full` (E042 `n_sim=50` + 96-config grid). If a run is
   interrupted, recover with `SEED=42 python3 run_all_verification.py --restore-only`
   (or `git checkout -- experiments/`). Never leave a verification run
   half-finished and never commit its output.
5. Only on explicit user request for new research: pre-register first
   (gates, falsification expectations, sensitivity grid) per `AGENTS.md`;
   goalposts are never moved post-hoc. Sensitivity grids are reported, not gated.

## State verified first-hand this session (2026-12-18T07-59Z, not timeless)

- `git status --porcelain=v1 --branch` was clean: `## main...origin/main`.
  HEAD was `7fd959481684a6ef718623fe84587a31edcc756a` at `2026-12-18T07:59:01Z`.
- `.verify_snapshot/`, `.verify_reports/`, `.venv/`, and
  `data/panel.parquet` are all **absent**. `data/panel.parquet` is a
  dynamically regenerated panel, not a committed golden; this is a known,
  non-blocking input gap.
- The 07:58 root handoff and `ledger/HANDOFF.md` were inspected; their claimed
  state was consistent with the checks above, but the guards and `check.sh`
  were **not** re-run in this session; this session's task was the handoff
  only.
- Known, non-blocking input gap: `data/panel.parquet` is not present and is
  not git-tracked (drivers regenerate/download it). Not a committed-golden
  drift and not a reason to re-pin.

## Invariants — do not violate (full text in `AGENTS.md`)

- **Seed:** always `SEED=42`. **Convention:** close-to-close primary
  (v1.2.3), overnight decomposition reported alongside.
- **Goldens:** `experiments/*.json` are canonical (SHA-256 pinned in
  `ledger/golden_baseline.json`). Never commit verification output; never
  re-pin as a side effect of a run (`--update` only for a deliberate,
  ledger-recorded change).
- **Closed — do not reopen:** E049/E050 optimizer determinism (exact KKT
  active-set enumeration in `src/portfolio_opt.py`) and the E041/E042
  ill-conditioned-QP drift. Artifacts reproduce with 0 differences; there is
  no tolerance violation to silence by re-pinning.
- **Data:** offline reproduction is enforced (`QUANT_RESEARCH_OFFLINE=1` in
  the suite; `scripts/check_data_coverage.py`). An unpinned input becomes a
  live yfinance download, which is not bit-reproducible.
- **CI:** `.github/workflows/verification-gate.yml` cannot be created by
  agents (token lacks `workflows` scope); a maintainer must create it from
  `.github/workflow-templates/verification-gate.yml` via the GitHub UI.

## "Done" criteria for the next session's baseline task

1. Dependencies import cleanly in an isolated venv (`.venv/` present and
   installed).
2. The three guards and `SEED=42 bash scripts/check.sh` run to completion;
   exit code 0 / "All checks passed" recorded verbatim, with simulated-fixture
   FAIL lines distinguished from real failures.
3. `git status` clean apart from intended changes; `experiments/` goldens
   byte-identical to HEAD. Restore any `__pycache__` noise instead of
   committing it.
4. Any failure beyond missing dependencies / the missing `data/panel.parquet`
   input is **reported, not hidden** — no re-pinning, no `--update`, no
   editing goldens/baselines to force green. Stop and surface it.
5. Only then proceed to the user's substantive task, if one was provided.

## Provenance of this handoff

- Written at the user's explicit request received `2026-12-18T07:59:08Z`; this
  file is timestamped `2026-12-18T07-59-08Z`. State above was checked live in
  this session before writing (git HEAD/status and presence of
  `.verify_snapshot/`, `.verify_reports/`, `.venv/`, `data/panel.parquet`).
- Changes made by this session: created this timestamped root file; copied it
  to `ledger/HANDOFF.md`; root `HANDOFF.md` and `.handoff.md` remain symlinks
  to `ledger/HANDOFF.md` so all three copies are identical. No new alias
  names, no new mirror directories, no ledger entry appended, no commit made
  (left for the checkpoint process / explicit direction).

(End of file)
