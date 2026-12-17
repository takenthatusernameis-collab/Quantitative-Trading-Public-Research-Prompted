# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Timestamp (UTC):** 2026-12-17T23:08:22Z
**Requested:** 2026-12-17T23:08:22Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Branch / HEAD at handoff:** `main` @ `fe2070ef` (`chore(kilo): checkpoint agent session`), `## main...origin/main`, working tree clean apart from this handoff's own changes. HEAD moves via `chore(kilo): checkpoint agent session` commits — do not trust the hash above blindly.
**Durable artifact:** this file, `handoff_2026-12-17T23-08-22Z_INITIAL_TASK.md` (repo root). Prior handoffs are kept intact and are not authoritative.
**Supersedes:** `handoff_2026-12-17T20-12-17Z_INITIAL_TASK.md` only as the current durable artifact.

> **Read this first — loop warning.** This repo carries a documented runaway handoff-refresh loop (ledger E652–E821): the same request has repeatedly been answered by writing *another* handoff instead of work. Ignore every other `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` file. The only authoritative handoff is this timestamped file. This refresh is warranted because the user explicitly asked for it at 2026-12-17T23:08:22Z; it is **not** a substitute for work. The next session must **NOT** manufacture another refresh as a substitute for work. If a substantive task arrives, do that task, report, and stop. If no substantive task arrives, report the baseline and stop — do not create another handoff solely to satisfy a handoff prompt. Leave a new timestamped handoff only if you make substantive changes or the user explicitly asks for one.

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything. It is authoritative for commands, golden-file integrity, and reproducibility rules. Then read this file. Ignore every other handoff file.
2. Establish a trustworthy baseline (HEAD may move via checkpoint commits):
   - Confirm `git status --short --branch` shows `main...origin/main` and is clean apart from intended changes; note the current HEAD (do not trust any hash above blindly). Restore `__pycache__/*.pyc` noise rather than committing it.
   - Confirm `.verify_snapshot/` and `.verify_reports/` are absent (no live or interrupted verification run to recover). If `.verify_snapshot/ACTIVE.json` exists, check whether its pid is live before deciding anything.
   - Dependencies were provisioned in a venv (`.venv/` present at `2026-12-17T22:54`, `numpy 2.5.4` importable). System Python has **no** numpy (`ModuleNotFoundError: No module named 'numpy'`, Python 3.12.3), so run checks/drivers with `PATH="$PWD/.venv/bin:$PATH"`.
   - Re-run the three pure-SHA-256 guards and record results verbatim: `python3 scripts/check_golden_baseline.py`, `python3 scripts/check_goldens_clean.py`, `python3 scripts/check_data_coverage.py`.
   - Run `PATH="$PWD/.venv/bin:$PATH" SEED=42 bash scripts/check.sh` (or `make check`) and record the outcome. Expect exit 0 / "All checks passed". Note: `check.sh` output includes `FAIL experiments/<fixture>.json` lines and "verification run in progress"/"interrupted verification run" lines from unittest fixtures that simulate malformed artifacts and a stale snapshot; those are not real failures. Judge by exit code and the real standalone guards above, not by those simulated lines.
3. **Report the baseline status to the user and stop** if no substantive task accompanies this handoff. The research phase is complete (E001–E043; surviving validated strategies in `ledger/RESEARCH_LEDGER.md`). Do not invent or launch new experiments, and do not run the full verification suite unprompted.
4. Only if the user explicitly asks for verification: `SEED=42 python3 run_all_verification.py` (~8 min), `--extended` (~21 min), or `--full` (E042 `n_sim=50` + 96-config grid). If a run is interrupted, recover with `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout -- experiments/`). Never leave a verification run half-finished and never commit its output.
5. Only if the user explicitly asks for new research: pre-register first (gates, falsification expectations, sensitivity grid) per `AGENTS.md`; goalposts are never moved post-hoc. Sensitivity grids are reported, not gated.

## State verified first-hand this session (2026-12-17T23:08Z, not timeless)

- HEAD `fe2070ef` on `main`, `## main...origin/main`, `git status --short --branch` clean before this handoff's own changes.
- `.verify_snapshot/` and `.verify_reports/` are absent — no live or interrupted verification run to recover.
- `.venv/` IS present (created `2026-12-17T22:54`) and `numpy 2.5.4` imports cleanly in it. System Python lacks numpy.
- `data/panel.parquet` is NOT present in the working tree and is not git-tracked (dynamically regenerated panel; drivers re-download it). Not a committed-golden drift and not a reason to re-pin.
- No substantive task beyond this handoff refresh was given; no new research, no full verification suite, and no commit were performed in this session.

## Invariants — do not violate (full text in `AGENTS.md`)

- **Seed:** always `SEED=42`. **Convention:** close-to-close primary (v1.2.3), overnight decomposition reported alongside.
- **Goldens:** `experiments/*.json` are canonical (SHA-256 pinned in `ledger/golden_baseline.json`). Never commit verification output; never re-pin as a side effect of a run (`--update` only for a deliberate, ledger-recorded change).
- **Closed — do not reopen:** E049/E050 optimizer determinism (exact KKT active-set enumeration in `src/portfolio_opt.py`) and the E041/E042 ill-conditioned-QP drift. Artifacts reproduce with 0 differences; there is no tolerance violation to silence by re-pinning.
- **Data:** offline reproduction is enforced (`QUANT_RESEARCH_OFFLINE=1` in the suite; `scripts/check_data_coverage.py`). An unpinned input is a live yfinance download, which is not bit-reproducible.
- **CI:** `.github/workflows/verification-gate.yml` cannot be created by agents (token lacks `workflows` scope); a maintainer must create it from `.github/workflow-templates/verification-gate.yml` via the GitHub UI.

## "Done" criteria for the next session's baseline task

1. Dependencies import cleanly in an isolated venv (`.venv/` present and installed).
2. The three guards and `SEED=42 bash scripts/check.sh` run to completion; exit code 0 / "All checks passed" recorded verbatim, with the simulated-fixture FAIL lines distinguished from real failures.
3. `git status` clean apart from intended changes; `experiments/` goldens byte-identical to HEAD. Restore any `__pycache__` noise instead of committing it.
4. Any failure beyond missing dependencies / the missing `data/panel.parquet` input is **reported, not hidden** — no re-pinning, no `--update`, no editing goldens/baselines to force green. Stop and surface it.
5. Only then proceed to the user's substantive task, if one was provided.

## Provenance of this handoff

- Written at the user's explicit request received 2026-12-17T23:08:22Z in this session (this file timestamped 2026-12-17T23-08-22Z); state above noted via direct inspection, not copied from prior handoffs (inherited repo context aside).
- Changes made by this session: created this root file only. No new alias names, no new mirror directories, no ledger entry appended, no commit made (left for the checkpoint process / explicit direction).
