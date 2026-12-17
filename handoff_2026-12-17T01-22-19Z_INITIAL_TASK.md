# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Timestamp (UTC):** 2026-12-17T01:22:19Z
**Requested:** 2026-12-17T01:21:45Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Branch / HEAD at handoff:** `main` @ `e46a01185fc69c14fc6b7337505f541b70f7d0c0`, equal to `origin/main` (`e46a01185fc69c14fc6b7337505f541b70f7d0c0`); `git status --short --branch` clean.
**Durable artifacts:** this file (repo root), plus identical canonical copies at `ledger/HANDOFF.md`, `HANDOFF_CURRENT.md`, and `HANDOFF_INITIAL_TASK.md`. Stable pointers (`.handoff.md`, `AGENT_HANDOFF.md`, `HANDOFF`, `CURRENT`, `CURRENT.md`, `handoff__INITIAL_TASK`, `handoff__INITIAL_TASK.md`, `handoff_CURRENT`, `handoff_CURRENT.md`, `handoff_HANDOFF`, `handoff_HANDOFF.md`, `handoff_INITIAL_TASK`, `handoff_INITIAL_TASK.md`, `handoff_LATEST`, `handoff_LATEST.md`, `handoff_NEXT`, `handoff_NEXT.md`, `initial_task`, `initial_task.md`, `latest`, `latest.md`, `next`, `next.md`, `.handoff/latest`, `.handoff/next_session`, `.handoff/next_session.md`, `.handoff/next`, `.handoff/next.md`) repointed to this file. No new alias names, no new mirror directories.
**Supersedes:** prior `handoff_2026-12-17T01-17-53Z_INITIAL_TASK.md` and all earlier handoffs are kept intact; this is the current authoritative handoff.

> **Loop warning.** This repo carries a documented runaway handoff-refresh loop (ledger E652–E821): the same request has repeatedly been answered by writing *another* handoff instead of work. Ignore all stale `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` files and every other mirror symlink. The only authoritative handoffs are this timestamped file and its identical copies above. This refresh is warranted because the user explicitly asked for it. The next session must **NOT** manufacture another refresh as a substitute for work — do the task below (or the user's task), report, and stop. Do not create new alias names or mirror directories, and do not append another ledger handoff entry unless the user asks for bookkeeping.

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything. It is authoritative for commands, golden-file integrity, and reproducibility rules. Then read `ledger/HANDOFF.md` (identical to this file) — ignore every other handoff.
2. Establish a trustworthy baseline:
   - Confirm `git status --short --branch` shows `main...origin/main` and is clean apart from intended changes; note the current HEAD (HEAD moves via `chore(kilo): checkpoint agent session` commits — do not trust the hash above blindly).
   - Confirm `.verify_snapshot/` and `.verify_reports/` are absent (no live or interrupted verification run to recover). If `.verify_snapshot/ACTIVE.json` exists, check whether its pid is live before deciding anything.
   - Provision dependencies in a venv first: numpy was **not** importable in system Python in prior sessions (`ModuleNotFoundError: No module named 'numpy'`, Python 3.12.3), so `pip install -r requirements.txt` is required before any driver/`check.sh` run. Do not draw conclusions from checks run without dependencies.
   - Re-run the three pure-SHA-256 guards and record results verbatim: `python3 scripts/check_golden_baseline.py`, `python3 scripts/check_goldens_clean.py`, `python3 scripts/check_data_coverage.py`. This session already ran all three successfully; re-run after any change if in doubt.
   - Run `SEED=42 bash scripts/check.sh` (or `make check`) and record the outcome.
3. **Report the baseline status to the user and stop** if no substantive task accompanies this handoff. The research phase is complete (E001–E043; surviving validated strategies in `ledger/RESEARCH_LEDGER.md`). Do not invent or launch new experiments, and do not run the full verification suite unprompted.
4. Only if the user explicitly asks for verification:
   `SEED=42 python3 run_all_verification.py` (~8 min),
   `--extended` (~21 min), or `--full` (E042 `n_sim=50` + 96-config grid).
   If a run is interrupted, recover with `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout -- experiments/`). Never leave a verification run half-finished and never commit its output.
5. Only if the user explicitly asks for new research: pre-register first (gates, falsification expectations, sensitivity grid) per `AGENTS.md`; goalposts are never moved post-hoc. Sensitivity grids are reported, not gated.

## State verified first-hand this session (2026-12-17T01:22Z, not timeless)

- HEAD `e46a01185fc69c14fc6b7337505f541b70f7d0c0` == `origin/main`; `git status --short --branch` clean.
- `.verify_snapshot/` and `.verify_reports/` are absent — no live or interrupted verification run to recover.
- The three guards were run this session and passed:
  - `python3 scripts/check_golden_baseline.py` → `ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT`, exit 0.
  - `python3 scripts/check_goldens_clean.py` → `ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD`, exit 0.
  - `python3 scripts/check_data_coverage.py` → `ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED`, exit 0.
- System Python lacks numpy: `ModuleNotFoundError: No module named 'numpy'` (Python 3.12.3). `SEED=42 bash scripts/check.sh` was **not** run this session; no conclusion about the full check is drawn.
- No substantive task beyond this handoff refresh was given; no new research or full verification-suite run was performed here.

## Invariants — do not violate (full text in `AGENTS.md`)

- **Seed:** always `SEED=42`. **Convention:** close-to-close primary (v1.2.3), overnight decomposition reported alongside.
- **Goldens:** `experiments/*.json` are canonical (SHA-256 pinned in `ledger/golden_baseline.json`). Never commit verification output; never re-pin as a side effect of a run (`--update` only for a deliberate, ledger-recorded change).
- **Closed — do not reopen:** E049/E050 optimizer determinism (exact KKT active-set enumeration in `src/portfolio_opt.py`) and the E041/E042 ill-conditioned-QP drift. Artifacts reproduce with 0 differences; there is no tolerance violation to silence by re-pinning.
- **Data:** offline reproduction is enforced (`QUANT_RESEARCH_OFFLINE=1` in the suite; `scripts/check_data_coverage.py`). An unpinned input is a live yfinance download, which is not bit-reproducible.
- **CI:** `.github/workflows/verification-gate.yml` cannot be created by agents (token lacks `workflows` scope); a maintainer must create it from `.github/workflow-templates/verification-gate.yml` via the GitHub UI.

## "Done" criteria for the next session's baseline task

1. Dependencies import cleanly in an isolated venv.
2. The three guards and `SEED=42 bash scripts/check.sh` run to completion; outcome reported verbatim (pass, or exact failures).
3. `git status` clean apart from intended changes; `experiments/` goldens byte-identical to HEAD. Restore any `__pycache__` noise instead of committing it.
4. Any failure beyond missing dependencies / the missing `data/panel.parquet` input is **reported, not hidden** — no re-pinning, no `--update`, no editing goldens/baselines to force green. Stop and surface it.
5. Only then proceed to the user's substantive task, if one was provided.

## Provenance of this handoff

- Written at the user's explicit request received 2026-12-17T01:21:45Z in this session (this file timestamped 2026-12-17T01:22:19Z); state above was verified live in this session before writing (never re-verified on trust from prior handoffs).
- Changes made by this session: this root file, the identical copies at `ledger/HANDOFF.md`, `HANDOFF_CURRENT.md`, and `HANDOFF_INITIAL_TASK.md`, and repointing the pre-existing stable symlinks listed above. A symlink-following `cp` during pointer repair briefly duplicated this content into the prior `handoff_2026-12-17T01-17-53Z_INITIAL_TASK.md`; that file was restored to its prior content, so the working tree's handoff delta is this new file, the canonical copies, and the repointed symlinks. No new alias names, no new mirror directories, no ledger entry appended, no commit made (left for the checkpoint process / explicit direction).
