# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Timestamp (UTC):** 2026-12-18T15:09:22Z
**Requested:** 2026-12-18T15:09:22Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Branch / HEAD at handoff:** `main` @ `d3d01e79` (`chore(kilo): checkpoint agent session`), in sync with `origin/main` (0 ahead / 0 behind), working tree clean before this handoff's own changes. HEAD moves via `chore(kilo): checkpoint agent session` commits — do not trust the hash above blindly.
**Durable artifacts:** canonical `ledger/HANDOFF.md` (this file, rewritten in place). The root `handoff_2026-12-18T15-02-57Z_INITIAL_TASK.md` is the immediately preceding revision (identical to the previous canonical copy); it is superseded and retained for history only. No new root handoff, no new alias names, no new mirror directories.
**Supersedes:** `handoff_2026-12-18T15-02-57Z_INITIAL_TASK.md` and the 2026-12-18T15:02:57Z revision of `ledger/HANDOFF.md`. All earlier handoffs are kept intact.

> **Loop warning — this is the same recurring request (ledger E652–E821).** The
> repo has a documented runaway handoff-refresh loop: the same message has
> been answered repeatedly with another handoff instead of work. This is one
> final in-place refresh of the canonical handoff. The next session must
> **NOT** create another root handoff, repoint aliases to a new file, or
> append a ledger entry for this same request. If this exact request arrives
> again with no new substantive task, read this file, confirm it is current
> at 2026-12-18T15:09:22Z, and report/stop. Only produce a new handoff if the
> user supplies a new substantive task or explicitly asks for a refresh with a
> new timestamp. Do all the task below (or the user's task), report, and stop.

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything (authoritative for
   commands, golden integrity, reproducibility). Then read
   `ledger/HANDOFF.md` (this file). Ignore every other handoff; the stable
   aliases (`CURRENT`, `HANDOFF`, `latest`, `next`, `.handoff/*`, etc.) were
   repointed in place to this canonical file — verify with `readlink` if
   unsure.
2. Establish a trustworthy baseline (all verified first-hand this session):
   - `git status --short --branch` → `## main...origin/main`, clean apart
     from this handoff's own changes; HEAD `d3d01e79`; in sync. Note that
     HEAD moves via checkpoint commits.
   - `.verify_snapshot/` and `.verify_reports/` are absent (no live or
     interrupted verification run to recover).
   - The three pure-SHA-256 guards pass, verbatim:
     - `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_golden_baseline.py`
       → `ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT` (exit 0)
     - `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_goldens_clean.py`
       → `ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD` (exit 0)
     - `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_data_coverage.py`
       → `ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED` (exit 0)
   - Dependencies are **not** provisioned: `python3 -c "import numpy"`
     → `ModuleNotFoundError: No module named 'numpy'` (Python 3.12.3);
     `data/panel.parquet` is absent. `pip install -r requirements.txt` in a
     venv is required before any driver/`check.sh` run. `SEED=42 bash
     scripts/check.sh` was **not** run, because a check without dependencies
     is invalid and must not be treated as a pass/fail signal.
3. **Report the baseline status to the user and stop** if no substantive task
   accompanies this handoff. Research phase is complete (E001–E043; surviving
   validated strategies in `ledger/RESEARCH_LEDGER.md`). Do not invent or
   launch new experiments; do not run the full verification suite unprompted.
4. Only on explicit user request for verification:
   `SEED=42 python3 run_all_verification.py` (~8 min), `--extended`
   (~21 min), or `--full` (E042 `n_sim=50` + 96-config grid). If interrupted,
   recover with `SEED=42 python3 run_all_verification.py --restore-only`
   (or `git checkout -- experiments/`). Never leave a run half-finished and
   never commit its output.
5. Only on explicit user request for new research: pre-register first
   (gates, falsification expectations, sensitivity grid) per `AGENTS.md`;
   goalposts are never moved post-hoc. Sensitivity grids are reported, not gated.

## State and provenance

- Last substantive commit before this handoff: `da07603a` "chore: capture
  completed workflow run diagnostics" (adds
  `research_state/workflow_run_diagnostics.jsonl`, 305 lines; CI diagnostics
  only, not a research result). HEAD is `d3d01e79` after later checkpoint
  commits.
- No code, experiments, goldens, baselines, or ledger research entries were
  modified; no commit was made (left for the checkpoint process / explicit
  direction).
- Changes made by this session: `ledger/HANDOFF.md` rewritten in place at
  2026-12-18T15:09:22Z; pre-existing stable root aliases and `.handoff/*`
  symlinks repointed in place to this canonical file. No new root handoff,
  no new alias names, no new mirror directories, no ledger entry appended.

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
- **Security:** never commit secrets/keys.

## "Done" criteria for the next session's baseline task

1. Dependencies import cleanly in an isolated venv.
2. The three guards and `SEED=42 bash scripts/check.sh` run to completion;
   outcome reported verbatim (pass, or exact failures).
3. `git status` clean apart from intended changes; `experiments/` goldens
   byte-identical to HEAD. Restore any `__pycache__` noise instead of
   committing it.
4. Any failure beyond missing dependencies / the missing `data/panel.parquet`
   input is **reported, not hidden** — no re-pinning, no `--update`, no
   editing goldens/baselines to force green. Stop and surface it.
5. Only then proceed to the user's substantive task, if one was provided.