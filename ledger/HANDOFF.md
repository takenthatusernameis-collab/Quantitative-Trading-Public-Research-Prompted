# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Timestamp (UTC):** 2026-12-18T08-04-19Z
**Requested:** 2026-12-18T08:02:56Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Branch / HEAD at handoff:** `main` @ `f926f376a3bc414e9a52d421ab96003615e067b9`, commit at `2026-12-18T08:02:49Z` (`chore(kilo): checkpoint agent session`), in sync with `origin/main` (0 ahead / 0 behind), working tree clean.
**Durable artifacts:** this timestamped file at repo root; canonical copy at `ledger/HANDOFF.md`; identical mirrors at repo root `HANDOFF.md` and `.handoff.md` (both symlinks to `ledger/HANDOFF.md`). All three copies have the same SHA-256 as this file after the copy below.
**Supersedes:** `handoff_2026-12-18T07-59-08Z_INITIAL_TASK.md` and the 08:02 `ledger/HANDOFF.md` copy, only as the current artifact. All earlier handoffs are kept intact and are not authoritative.

> **Loop warning:** this repo has a documented runaway handoff-refresh loop
> (ledger E652–E821) — the same request repeatedly answered with another
> handoff instead of work. This refresh was made only because the user
> explicitly requested a handoff at `2026-12-18T08:02:56Z`. It is **not** a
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
2. The baseline was **verified first-hand in this session** (2026-12-18T08-04Z),
   so the next session does not need to redo the dependency install unless
   `.venv/` has been removed:
   - Dependencies are installed in `.venv/` (gitignored): numpy 2.5.4,
     pandas/scipy/pyarrow/statsmodels per `requirements.txt`.
   - The three pure-SHA-256 guards passed, verbatim:
     - `python3 scripts/check_golden_baseline.py` →
       `ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT` (exit 0)
     - `python3 scripts/check_goldens_clean.py` →
       `ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD` (exit 0)
     - `python3 scripts/check_data_coverage.py` →
       `ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED` (exit 0)
   - `PATH="$PWD/.venv/bin:$PATH" SEED=42 bash scripts/check.sh` completed
     with exit 0 and printed `ALL VERIFICATIONS PASSED` / `All checks passed`.
     This includes the E024 8/8 decomposition and the E042 PARTIAL 4/5
     (G2 placebo-significance fails; not promoted) as recorded.
   - `check.sh` regenerates `__pycache__` noise under tracked directories;
     those `.pyc` files are restored with
     `git checkout -- scripts/__pycache__ src/__pycache__ tests/__pycache__`
     after a check run so the tree stays clean. Do not commit them.
   - `.verify_snapshot/` and `.verify_reports/` are absent (no live or
     interrupted verification run). If `ledger/HANDOFF.md` is being used after
     any run, re-check for `.verify_snapshot/ACTIVE.json` before trusting the
     tree.
   - Known, non-blocking gap: `data/panel.parquet` is absent and gitignored
     (dynamically regenerated panel, not a committed golden). It is not
     committed-golden drift and not a reason to re-pin.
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

## State verified first-hand this session (2026-12-18T08-04Z, not timeless)

- `git status --porcelain=v1 --branch` was clean: `## main...origin/main`.
  HEAD was `f926f376a3bc414e9a52d421ab96003615e067b9` at
  `2026-12-18T08:02:49Z`. HEAD moves via `chore(kilo): checkpoint agent
  session` commits, so do not trust the hash above blindly.
- The three guards and `check.sh` were **re-run and passed** in this session
  (not just read from a prior handoff). `check.sh` used a freshly created
  isolated `.venv/`; system Python 3.12.3 lacks `numpy`.
- After `check.sh`, 12 tracked `__pycache__/*.pyc` files were modified; they
  were restored from HEAD, and `git status` was re-confirmed clean.
- `.verify_snapshot/`, `.verify_reports/`, and `data/panel.parquet` are all
  absent. `.venv/` exists and is gitignored.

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

1. Baseline as listed in START HERE §2 is true at handoff time (guards pass,
   `check.sh` exit 0, clean tree), or is re-established after any verification
   run using `--restore-only`.
2. `git status` clean apart from intended changes; `experiments/` goldens
   byte-identical to HEAD. Restore any `__pycache__` noise instead of
   committing it.
3. Any failure beyond missing dependencies / the missing `data/panel.parquet`
   input is **reported, not hidden** — no re-pinning, no `--update`, no
   editing goldens/baselines to force green. Stop and surface it.
4. Only then proceed to the user's substantive task, if one was provided.

## Provenance of this handoff

- Written at the user's explicit request received `2026-12-18T08:02:56Z`; this
  file is timestamped `2026-12-18T08-04-19Z`. State above was checked live in
  this session before writing (git HEAD/status, guard outputs, `check.sh`
  exit code, presence/absence of `.verify_snapshot/`, `.verify_reports/`,
  `.venv/`, and `data/panel.parquet`).
- Changes made by this session: created this timestamped root file; copied it
  to `ledger/HANDOFF.md`; confirmed root `HANDOFF.md` and `.handoff.md` are
  symlinks to `ledger/HANDOFF.md` so all three copies are identical. Created
  `.venv/` and installed dependencies (gitignored). Restored 12 tracked
  `__pycache__/*.pyc` files. No new alias names, no new mirror directories,
  no ledger entry appended, no commit made (left for the checkpoint process
  / explicit direction).

(End of file)
