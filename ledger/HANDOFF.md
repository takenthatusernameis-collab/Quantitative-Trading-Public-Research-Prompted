# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Timestamp (UTC):** 2026-12-17T01-16-05Z
**Requested:** 2026-12-17T01:14:48Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Branch / HEAD at handoff:** `main` @ `5ffb3d561380d8a3d8a35c82822a18c341b82df9`, in sync with `origin/main` (`## main...origin/main`, 0 ahead 0 behind); `git status --porcelain=v1 --branch` clean apart from this handoff write. No research-content changes since the prior handoff.
**Durable artifacts:** this file, `handoff_2026-12-17T01-16-05Z_INITIAL_TASK.md` (repo root), with byte-identical copies in `ledger/HANDOFF.md` and the standard mirror directories (`handoff/`, `HANDOFFS/`, `.handoff/`, `.kilo/`, `.kilo/handoff/`). The pre-existing stable pointers (`handoff_CURRENT`, `handoff_LATEST`, `handoff_NEXT`, `handoff_INITIAL_TASK`, `handoff_HANDOFF` and their `.md` forms) are repointed to this file via `scripts/repoint_handoff.py` /
`scripts/repair_broken_handoff.py`, with a final explicit repoint of the stable aliases. No new alias names, no new mirror directories.
**Supersedes:** `handoff_2026-12-17T01-12-20Z_INITIAL_TASK.md` (and its `ledger/HANDOFF.md` copy) only as the current durable artifact. All earlier handoffs are kept intact and are not authoritative.

> **Read this first — loop notice.** This repo carries a documented runaway
> handoff-refresh loop (ledger E652–E821): the same request has repeatedly been
> answered by writing *another* handoff instead of work. This refresh is
> warranted solely because the user explicitly asked for a handoff at
> 2026-12-17T01:14:48Z; it is **not** a substitute for work. The next session
> must **NOT** manufacture another refresh as a substitute for work. If a
> substantive task arrives, do that task, report, and stop. If no substantive
> task arrives, report the baseline and stop — do not create another handoff
> solely to satisfy a handoff prompt. Leave a new timestamped handoff only if
> you make substantive changes or the user explicitly asks for one.

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything. It is authoritative for
   commands, golden-file integrity, and reproducibility rules. Then read this
   file and `ledger/HANDOFF.md` (byte-identical). Ignore every other handoff
   file and mirror symlink; the prior `handoff_2026-12-17T01-12-20Z...` is
   superseded only as the current artifact.
2. Establish a trustworthy baseline (HEAD may move via checkpoint commits):
   - Confirm `git status --porcelain=v1 --branch` shows `main...origin/main` and
     is clean apart from intended changes; note the current HEAD (do not trust
     the hash above blindly). Restore `__pycache__/*.pyc` noise rather than
     committing it.
   - Confirm `.verify_snapshot/` and `.verify_reports/` are absent (no live or
     interrupted verification run to recover). If `.verify_snapshot/ACTIVE.json`
     exists, check whether its pid is live before deciding anything.
   - Provision dependencies in a venv (`.venv/` does NOT exist here):
     `python3 -m venv .venv && .venv/bin/pip install -r requirements.txt`.
   - Re-run the three pure-SHA-256 guards and record results verbatim:
     `python3 scripts/check_golden_baseline.py`,
     `python3 scripts/check_goldens_clean.py`,
     `python3 scripts/check_data_coverage.py`.
   - Run `PATH="$PWD/.venv/bin:$PATH" SEED=42 bash scripts/check.sh` (or
     `make check`) and record the outcome. Expect exit 0 / "All checks passed".
     Note: `check.sh` output includes `FAIL experiments/<fixture>.json` lines
     and "verification run in progress"/"interrupted verification run" lines
     from unittest fixtures that simulate malformed artifacts and a stale
     snapshot; those are not real failures. Judge by exit code and the real
     standalone guards above, not by those simulated lines.
3. **Report the baseline status to the user and stop** if no substantive task
   accompanies this handoff. The research phase is complete (E001–E043;
   surviving validated strategies in `ledger/RESEARCH_LEDGER.md`). Do not invent
   or launch new experiments, and do not run the full verification suite
   unprompted.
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

## State verified first-hand this session (2026-12-17T01:16Z, not timeless)

- HEAD `5ffb3d561380d8a3d8a35c82822a18c341b82df9` == `origin/main`
  (`## main...origin/main`, 0 ahead 0 behind); `git status --porcelain=v1`
  clean (this handoff refresh being the intended change; no research-content
  changes).
- `.verify_snapshot/` and `.verify_reports/` are absent; no live or stray
  `run_all_verification` / `verify_convention` processes; no
  `.verify_snapshot/ACTIVE.json`.
- `.venv/` is NOT present in this environment. The pure-SHA-256 guards
  were run with system python: `check_golden_baseline.py` exit 0,
  "ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT"; and
  `check_goldens_clean.py` exit 0, "ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD".
  `check_data_coverage.py` and `check.sh` have not been re-run in this session;
  provision a venv before running them.
- Known, non-blocking input gap: `data/panel.parquet` is not present in the
  working tree and is not git-tracked (dynamically regenerated panel; drivers
  re-download it). Not a committed-golden drift and not a reason to re-pin.
- No substantive task beyond this handoff refresh was given; no new research,
  no full verification suite, and no commit were performed in this session.

## Invariants — do not violate (full text in `AGENTS.md`)

- **Seed:** always `SEED=42`. **Convention:** close-to-close primary (v1.2.3),
  overnight decomposition reported alongside.
- **Goldens:** `experiments/*.json` are canonical (SHA-256 pinned in
  `ledger/golden_baseline.json`). Never commit verification output; never re-pin
  as a side effect of a run (`--update` only for a deliberate, ledger-recorded
  change).
- **Closed — do not reopen:** E049/E050 optimizer determinism (exact KKT
  active-set enumeration in `src/portfolio_opt.py`) and the E041/E042
  ill-conditioned-QP drift. Artifacts reproduce with 0 differences; there is no
  tolerance violation to silence by re-pinning.
- **Data:** offline reproduction is enforced (`QUANT_RESEARCH_OFFLINE=1` in the
  suite; `scripts/check_data_coverage.py`). An unpinned input is a live yfinance
  download, which is not bit-reproducible.
- **CI:** `.github/workflows/verification-gate.yml` cannot be created by agents
  (token lacks `workflows` scope); a maintainer must create it from
  `.github/workflow-templates/verification-gate.yml` via the GitHub UI.

## "Done" criteria for the next session's baseline task

1. Dependencies import cleanly in an isolated venv (`.venv/` present and
   installed).
2. The three guards and `SEED=42 bash scripts/check.sh` run to completion;
   exit code 0 / "All checks passed" recorded verbatim, with the simulated-fixture
   FAIL lines distinguished from real failures.
3. `git status` clean apart from intended changes; `experiments/` goldens
   byte-identical to HEAD. Restore any `__pycache__` noise instead of committing it.
4. Any failure beyond missing dependencies / the missing `data/panel.parquet`
   input is **reported, not hidden** — no re-pinning, no `--update`, no editing
   goldens/baselines to force green. Stop and surface it.
5. Only then proceed to the user's substantive task, if one was provided.

## Provenance of this handoff

- Written at the user's explicit request received 2026-12-17T01:14:48Z in this
  session (this file timestamped 2026-12-17T01-16-05Z); the state above was
  verified live via `git status`/`git rev-parse`, the two guard runs
  (`check_golden_baseline.py`, `check_goldens_clean.py`), and direct inspection — not copied from prior handoffs (inherited repo
  context aside).
- Changes made by this session: created this root file, byte-identical copies in
  `ledger/HANDOFF.md` and the standard mirror directories, and repointed the
  stable symlinks listed above. No new alias names, no new mirror directories,
  no ledger entry appended, no commit made (left for the checkpoint process /
  explicit direction).
