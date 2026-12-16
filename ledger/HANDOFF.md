# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Timestamp (UTC):** 2026-12-16T19-58-35Z
**Requested:** 2026-12-16T19:57:46Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Branch / HEAD at handoff:** `main` @ `7230669075250127d348bafe5108317c8c816536` (`chore(kilo): checkpoint agent session`), in sync with `origin/main` (`## main...origin/main`). HEAD advanced (`d420ce21` -> `72306690`) via a `chore(kilo): checkpoint agent session` commit; no research-content changes, working tree clean.
**Durable artifacts:** this file, `handoff_2026-12-16T19-58-35Z_INITIAL_TASK.md` (repo root), with an identical canonical copy at `ledger/HANDOFF.md`. The pre-existing stable pointers (`handoff_CURRENT`, `handoff_LATEST`, `handoff_NEXT`, `handoff_INITIAL_TASK`, `handoff_HANDOFF` and their `.md` forms) are repointed to this file. No new alias names, no new mirror directories.
**Supersedes:** `handoff_2026-12-16T19-56-24Z_INITIAL_TASK.md` (identical copy at `ledger/HANDOFF.md` until this write). All earlier handoffs are kept intact.

> **Read this first — the loop warning.** This repo carries a documented runaway
> handoff-refresh loop (ledger E652–E821): the same request has repeatedly been
> answered by writing *another* handoff instead of work. Ignore all stale
> `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` files and every other mirror
> symlink. The only authoritative handoffs are this timestamped file and its
> identical copy at `ledger/HANDOFF.md`. (`AGENTS_HANDOFF.md` is also stale —
> it points to a 2026-12-10 file — and must not be used.) This refresh is warranted solely because
> the user explicitly asked for a handoff; it is **not** a substitute for work.
> The next session must **NOT** manufacture another refresh as a substitute for
> work — do the task below (or the user's task), report, and stop. Do not create
> new alias names or mirror dirs, and do not append another ledger handoff entry
> unless the user asks for bookkeeping.

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything. It is authoritative for
   commands, golden-file integrity, and reproducibility rules. Then read
   `ledger/HANDOFF.md` (identical to this file) — ignore every other handoff.
2. Establish a trustworthy baseline (re-verify since HEAD moved via a
   checkpoint commit):
   - Confirm `git status --short --branch` shows `main...origin/main` and is
     clean apart from intended handoff changes; note the current HEAD (HEAD
     moves via `chore(kilo): checkpoint agent session` commits — do not trust
     the hash above blindly).
   - Confirm `.verify_snapshot/` and `.verify_reports/` are absent (no live or
     interrupted verification run to recover). If `.verify_snapshot/ACTIVE.json`
     exists, check whether its pid is live before deciding anything.
   - Provision dependencies in a venv (`.venv/` exists and is gitignored):
     `.venv/bin/pip install -r requirements.txt` if it is missing/stale.
   - Re-run the three pure-SHA-256 guards and record results verbatim:
     `python3 scripts/check_golden_baseline.py`,
     `python3 scripts/check_goldens_clean.py`,
     `python3 scripts/check_data_coverage.py`.
   - Run `PATH="$PWD/.venv/bin:$PATH" SEED=42 bash scripts/check.sh` (or
     `make check`) and record the outcome. Expect exit 0 / "All checks passed".
     Note: check.sh output includes `FAIL experiments/<fixture>.json` lines and
     "verification run in progress"/"interrupted verification run" lines — those
     come from unittest fixtures that simulate malformed artifacts and a stale
     snapshot; they are not real failures. Judge by exit code and the real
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

## State verified first-hand this session (2026-12-16T19:58Z, not timeless)

- HEAD `7230669075250127d348bafe5108317c8c816536` == `origin/main`
  (`## main...origin/main`); `git status --short --branch` clean (this handoff
  refresh being the intended change; HEAD advanced via a checkpoint commit after
  the prior handoff; no research-content changes).
- `.verify_snapshot/` and `.verify_reports/` are absent; no live or stray
  `run_all_verification` / `verify_convention` processes.
- `.venv/` is present (gitignored) with pinned dependencies installed
  (numpy 2.5.4 / pandas 3.0.6 / scipy 1.18.1).
- Live results from this session (not copied from the prior handoff):
  - `check_golden_baseline.py`: ALL 107 pinned golden artifacts match the baseline fingerprint.
  - `check_goldens_clean.py`: ALL committed golden artifacts match HEAD.
  - `check_data_coverage.py`: ALL 35 pinned data inputs are present, tracked and unchanged.
  - `SEED=42 bash scripts/check.sh` exits 0 and ends with `=== All checks passed ===`.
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
  as a side effect of a run (`--update` only for a deliberate, ledger-recorded change).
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

1. Dependencies import cleanly in an isolated venv (`.venv/` present and installed).
2. The three guards and `SEED=42 bash scripts/check.sh` run to completion; exit
   code 0 / "All checks passed" recorded verbatim, with the simulated-fixture
   FAIL lines distinguished from real failures.
3. `git status` clean apart from intended changes; `experiments/` goldens
   byte-identical to HEAD. Restore any `__pycache__` noise instead of committing it.
4. Any failure beyond missing dependencies / the missing `data/panel.parquet`
   input is **reported, not hidden** — no re-pinning, no `--update`, no editing
   goldens/baselines to force green. Stop and surface it.
5. Only then proceed to the user's substantive task, if one was provided.

## Provenance of this handoff

- Written at the user's explicit request received 2026-12-16T19:57:46Z in this
  session (this file timestamped 2026-12-16T19-58-35Z); state above was verified
  live via `git status`/`git rev-parse` and direct runs of the three guards and
  `scripts/check.sh` — not copied from prior handoffs.
- Changes made by this session: created this root file, the identical copy at
  `ledger/HANDOFF.md`, repointed the pre-existing stable symlinks listed above.
  No new alias names, no new mirror directories, no ledger entry appended, no
  commit made (left for the checkpoint process / explicit direction).