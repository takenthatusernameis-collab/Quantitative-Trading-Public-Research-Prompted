# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Timestamp (UTC):** 2026-12-23T10-49-43Z
**Request received (UTC):** 2026-12-23T10-49-43Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Branch / HEAD at handoff:** `main` @ `40e505df1ddb27c7fe7f36582c46f0226c8de45a` (`chore(kilo): checkpoint agent session`, 2026-12-23T10:48:59Z), equal to `origin/main`; working tree clean before this handoff apart from this handoff's intentional uncommitted edits.

**Durable artifacts:** this canonical copy at `ledger/HANDOFF.md`; identical timestamped root artifact at `handoff_2026-12-23T10-49-43Z_INITIAL_TASK.md`.

**Supersedes:** `handoff_2026-12-23T10-48-47Z_INITIAL_TASK.md` / its `ledger/HANDOFF.md` revision (HEAD `5074c1bf` there, now superseded by `40e505df`).

> **Stop condition — read before doing anything:** if the only task supplied to the next session is this handoff request, the task is complete: confirm this handoff (timestamped 2026-12-23T10-49-43Z) exists and is current, re-confirm the clean tree and the three guards below, report that the handoff was written, and **stop**. Do not create another handoff, append a ledger research entry, run the verification suite, or invent work. If a different substantive task was supplied, do that task instead; write a new handoff only at the end and only if requested.

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything. Then read this file or `ledger/HANDOFF.md` (identical). Ignore every other `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` file.
2. Determine whether a substantive task was supplied:
   - **If only this handoff:** task complete. Re-confirm `git status --short --branch` and the three guards below. Report handoff written and stop.
   - **If a different substantive task:** proceed after the baseline check.
3. Baseline check before any dependent work:
   - Confirm `git status --short --branch` and HEAD (`40e505df`, equal to `origin/main`). Check `.verify_snapshot/ACTIVE.json` and `.verify_reports/` — both absent.
   - Re-run the three pure-SHA-256 guards and record results verbatim:
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_golden_baseline.py`
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_goldens_clean.py`
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_data_coverage.py`
   - Provision dependencies in an isolated venv first: system Python 3.12.3 has no numpy (`ModuleNotFoundError: No module named 'numpy'`), so `pip install -r requirements.txt` is required before any driver or `check.sh` run.
   - Note `data/panel.parquet` is absent/untracked (carried forward).
4. Only on explicit verification request: `SEED=42 python3 run_all_verification.py` (~8 min), `--extended` (~21 min), or `--full`. Recover interrupted with `--restore-only`. Never leave a run half-finished; never commit its output.
5. Only on explicit new-research request: pre-register first per `AGENTS.md`. Sensitivity grids are reported, not gated.

## Baseline verified this session (under HEAD `40e505df`; not timeless — HEAD advances via checkpoint commits)

- `git status --short --branch` → `## main...origin/main`, clean before this handoff.
- `.verify_snapshot/ACTIVE.json` and `.verify_reports/` absent (no live or interrupted verification run).
- `check_golden_baseline.py` → `ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT` (exit 0).
- `check_goldens_clean.py` → `ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD` (exit 0).
- `check_data_coverage.py` → `ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED` (exit 0).
- Dependencies NOT importable in system Python (`ModuleNotFoundError: No module named 'numpy'`, Python 3.12.3); `data/panel.parquet` absent. Known carry-forwards, not new failures.

## Prioritized real-work list for the next substantive session

1. Provision dependencies in an isolated venv: `pip install -r requirements.txt`.
2. Re-run the three guards above; they should still pass under the current HEAD.
3. `SEED=42 bash scripts/check.sh` (or `make check`) for the fast convention-robustness + template validation (~seconds, offline).
4. Only on explicit user request: `run_all_verification.py --quick/--extended/--full`; confirm E041/E042 stay closed without re-pinning.
5. Propose, but do not execute, a handoff-file cleanup. The repo carries a documented runaway handoff-refresh loop (ledger E652–E821) with thousands of handoff artifacts; this refresh adds one root file and updates the existing `handoff_CURRENT` / `handoff_LATEST` / `handoff_INITIAL_TASK` / `latest` / `next` aliases, and creates no new alias names or mirror directories. Treat `ledger/HANDOFF.md` as canonical rather than any alias.

## Invariants — do not violate (full text in `AGENTS.md`)

- **Seed:** always `SEED=42`. **Convention:** close-to-close primary (v1.2.3), overnight decomposition reported alongside.
- **Goldens:** `experiments/*.json` are canonical (SHA-256 pinned in `ledger/golden_baseline.json`). Never commit verification output; never re-pin as a side effect of a run (`--update` only for a deliberate, ledger-recorded change).
- **Closed — do not reopen:** E049/E050 optimizer determinism (exact KKT active-set enumeration in `src/portfolio_opt.py`) and the E041/E042 ill-conditioned-QP drift. Artifacts reproduce with 0 differences; there is no tolerance violation to silence by re-pinning.
- **Data:** offline reproduction is enforced (`QUANT_RESEARCH_OFFLINE=1` in the suite; `scripts/check_data_coverage.py`). An unpinned input becomes a live yfinance download, which is not bit-reproducible.
- **CI:** `.github/workflows/verification-gate.yml` cannot be created by agents (token lacks `workflows` scope); a maintainer must create it from `.github/workflow-templates/verification-gate.yml` via the GitHub UI.
- **Security:** never commit secrets/keys.

## "Done" criteria for this handoff

1. This canonical copy (`ledger/HANDOFF.md`) and the identical timestamped root artifact `handoff_2026-12-23T10-49-43Z_INITIAL_TASK.md` exist and are readable; both name HEAD `40e505df` and the verified baseline above.
2. `git status --short --branch` was clean before this handoff. This handoff modifies `ledger/HANDOFF.md`, adds one root file, and repoints five existing root symlinks; those handoff artifacts are intentionally uncommitted.
3. No experiments were run, no goldens/baselines were re-pinned, no verification output was committed, and no new alias names or mirror directories were created.
4. If no substantive task was supplied, the next session reports completion and stops; it does not manufacture another handoff as a substitute for work.

## Provenance of this handoff

- Written at the user's explicit request received 2026-12-23T10-49-43Z; HEAD `40e505df` and clean-tree state confirmed live before writing. Supersedes the 2026-12-23T10:48:47Z handoff (committed in `40e505df`).
- Changes made by this session: this canonical copy at `ledger/HANDOFF.md` and the identical root file `handoff_2026-12-23T10-49-43Z_INITIAL_TASK.md`, plus repointing the existing aliases `handoff_CURRENT`, `handoff_LATEST`, `handoff_INITIAL_TASK`, `latest`, and `next`. No ledger research entry appended, no commit made, no new research or verification run, no new alias names or mirror directories.
