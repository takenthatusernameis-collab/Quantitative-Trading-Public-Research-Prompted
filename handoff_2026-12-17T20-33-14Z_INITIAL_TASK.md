# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Timestamp (UTC):** 2026-12-17T20:33:14Z
**Requested:** 2026-12-17T20:33:02Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Branch / HEAD at handoff:** `main` @ `7d496ab0` (confirm with `git status --short --branch`; HEAD moves via `chore(kilo): checkpoint agent session` commits — do not trust the hash blindly). Working tree clean apart from this handoff's own changes.
**Durable artifacts:** this file, plus an identical copy at `ledger/HANDOFF.md`. Canonical read pointers repointed to this file: `handoff_CURRENT.md`, `handoff_CURRENT`, `handoff_LATEST`, `handoff_NEXT`, `handoff_HANDOFF.md`, `.handoff.md`, `AGENT_HANDOFF.md`, `.handoff/latest`, `.handoff/next_session`.
**Supersedes:** `handoff_2026-12-17T20-31-29Z_INITIAL_TASK.md` (and its copy at `ledger/HANDOFF.md`). All earlier handoffs are kept intact.

> **Read this first — the loop warning.** This repo carries a documented runaway handoff-refresh loop (ledger E652–E821): the same request has repeatedly been answered by writing *another* handoff instead of work. There are now ~3,230 tracked `handoff_*` files plus many stale mirror symlinks; most point at older timestamps (e.g. `20:24Z`, `20:27Z`). **Ignore all of them.** The only authoritative handoffs are this timestamped file and its identical copy at `ledger/HANDOFF.md`, plus the canonical pointers named above. This refresh is warranted only because the user explicitly asked for it. The next session must **NOT** manufacture another refresh as a substitute for work — do the task below (or the user's task), report, and stop. Do not create new alias names or mirror directories, and do not append another ledger entry unless the user asks for bookkeeping.

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything. It is authoritative for commands, golden-file integrity, and reproducibility rules. Then read this file (and `ledger/HANDOFF.md`); ignore every other handoff and mirror symlink.
2. Establish a trustworthy baseline:
   - Confirm `git status --short --branch` shows `main...origin/main` and is clean apart from this handoff's own changes; note the current HEAD.
   - Confirm `.verify_snapshot/` and `.verify_reports/` are absent (no live or interrupted verification run to recover). If `.verify_snapshot/ACTIVE.json` exists, check whether its pid is live before deciding anything.
   - Provision dependencies in a venv first: system Python 3.12.3 does **not** have numpy (`ModuleNotFoundError: No module named 'numpy'`). Use `python3 -m venv .venv && . .venv/bin/activate && pip install -r requirements.txt` before any driver/`check.sh` run. Do not draw conclusions from checks run without dependencies.
   - Re-run the three pure-SHA-256 guards and record results verbatim:
     `python3 scripts/check_golden_baseline.py`,
     `python3 scripts/check_goldens_clean.py`,
     `python3 scripts/check_data_coverage.py`.
   - Run `SEED=42 bash scripts/check.sh` (or `make check`) and record results verbatim. It is fast and offline (~seconds) but will fail until dependencies are installed.
3. **Report the baseline status to the user and stop** if no substantive task accompanies this handoff. The research phase is complete (E001–E043; surviving validated strategies in `ledger/RESEARCH_LEDGER.md`). Do not invent or launch new experiments, and do not run the full verification suite unprompted.
4. Only if the user explicitly asks for verification:
   `SEED=42 python3 run_all_verification.py` (~8 min),
   `--extended` (~21 min), or `--full` (E042 `n_sim=50` + 96-config grid).
   If a run is interrupted, recover with
   `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout -- experiments/`). Never leave a verification run half-finished and never commit its output.
5. Only if the user explicitly asks for new research: pre-register first (gates, falsification expectations, sensitivity grid) per `AGENTS.md`; goalposts are never moved post-hoc. Sensitivity grids are reported, not gated.

## State verified first-hand this session (2026-12-17T20:33Z, not timeless)

- HEAD `7d496ab0` == `origin/main` (`## main...origin/main`) before this handoff's own changes; `git status --short --branch` clean.
- `.verify_snapshot/` and `.verify_reports/` are absent — no live or interrupted verification run to recover.
- `numpy` is **not** importable in system Python (`ModuleNotFoundError`), so `SEED=42 bash scripts/check.sh` was **not** run and its outcome is unknown. The next session must provision a venv and run the guards and `check.sh` before drawing conclusions.
- No substantive task beyond this handoff refresh was given; no new research or verification-suite run was performed here.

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
4. Any failure beyond missing dependencies is **reported, not hidden** — no re-pinning, no `--update`, no editing goldens/baselines to force green. Stop and surface it.
5. Only then proceed to the user's substantive task, if one was provided.

## Provenance of this handoff

- Written at the user's explicit request received 2026-12-17T20:33:02Z in this session (this file timestamped 2026-12-17T20:33:14Z); state above was verified live in this session before writing (never re-verified on trust from prior handoffs).
- Changes made by this session: this root file, the identical copy at `ledger/HANDOFF.md`, and repointing the eight canonical pointers named above to this file. No new alias names, no new mirror directories, no ledger entry appended, no commit made (left for the checkpoint process / explicit direction).
- Historical `handoff_*` files and stale mirror symlinks are untouched; they are clutter and must not be read as authoritative.

(End of file - total 91 lines)