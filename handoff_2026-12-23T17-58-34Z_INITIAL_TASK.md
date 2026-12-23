# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Timestamp (UTC):** 2026-12-23T17:58:34Z
**Request received (UTC):** 2026-12-23T17:58:34Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Branch / HEAD at handoff:** `main` @ `87556e409ea52130567824e4656204427126a93d` (equal to `origin/main`; `## main...origin/main`, 0 ahead / 0 behind; working tree clean before this handoff's intentional edits). HEAD advances via `chore(kilo): checkpoint agent session` commits — do not trust a hash blindly.

**Durable artifacts:** canonical copy at `ledger/HANDOFF.md`; identical timestamped root artifact at `handoff_2026-12-23T17-58-34Z_INITIAL_TASK.md`. All pre-existing root and `.kilo` aliases (`handoff_CURRENT*`, `handoff_LATEST*`, `handoff_NEXT*`, `handoff_INITIAL_TASK*`, `initial_task*`, `latest*`, `next*`, `next_session*`, `.handoff.md`, `AGENT_HANDOFF.md`, and the `.kilo` equivalents) were repointed from the stale `handoff_2026-12-23T17-57-30Z_INITIAL_TASK.md` / `handoff_2026-12-23T17-52-54Z_INITIAL_TASK.md` files to this new root file. No new alias names, no mirror directories, no `repoint_handoff.py`.

**Supersedes:** `handoff_2026-12-23T17-57-30Z_INITIAL_TASK.md` and its `ledger/HANDOFF.md` revision (HEAD `81ebd510` at that time; HEAD advanced to `87556e40` via checkpoint commit), and the older `handoff_2026-12-23T17-52-54Z_INITIAL_TASK.md` that some aliases still pointed at. All earlier handoffs are kept intact but are stale.

> **Stop condition — read before doing anything:** if the only task supplied to the next session is this handoff request, the task is complete: confirm this handoff exists and is current, re-confirm the clean tree (`git status --short --branch` → `## main...origin/main`, 0 ahead / 0 behind, clean at HEAD `87556e40`), report that the handoff was written, and **stop**. Do not create another handoff, append a ledger research entry, run the verification suite, or invent work. If the user supplies a different substantive task, do that task instead; write a new handoff only at the end and only if requested.

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything. It is authoritative for commands, golden-file integrity, and reproducibility rules. Then read this file or `handoff_2026-12-23T17-58-34Z_INITIAL_TASK.md` (identical). Ignore every other `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` file.
2. Determine whether a substantive task was supplied with this handooff:
   - **If the only task is this handoff:** the task is complete. Re-confirm `git status --short --branch` (clean apart from this handoff's intentional uncommitted artifacts). Report that the handoff was written and stop.
   - **If a different substantive task was supplied:** proceed with that task after the baseline check below. If it is verification, use only the commands in step 4. If it is new research, pre-register first per `AGENTS.md`; goalposts are never moved post-hoc.
3. Baseline check before any dependent work:
   - Confirm `git status --short --branch` and current HEAD (`87556e40`, equal to `origin/main`).
   - **Re-run the three pure-SHA-256 guards and record results verbatim:**
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_golden_baseline.py`
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_goldens_clean.py`
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_data_coverage.py`
   - Provision dependencies in an isolated venv first: system Python 3.12.3 has **no numpy** (`ModuleNotFoundError: No module named 'numpy'`), so `pip install -r requirements.txt` is required before any driver or `check.sh` run. Any check run without dependencies is invalid.
   - Note: `data/panel.parquet` is absent/untracked (known carry-forward).
4. Only on explicit user request for verification: `SEED=42 python3 run_all_verification.py` (~8 min), `--extended` (~21 min), or `--full`. If interrupted, recover with `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout -- experiments/`). Never leave a run half-finished; never commit its output.
5. Only on explicit user request for new research: pre-register first per `AGENTS.md`. Sensitivity grids are reported, not gated.

## Invariants — do not violate (full text in `AGENTS.md`)

- **Seed:** always `SEED=42`. **Convention:** close-to-close primary (v1.2.3), overnight decomposition reported alongside.
- **Goldens:** `experiments/*.json` are canonical (SHA-256 pinned in `ledger/golden_baseline.json`). Never commit verification output; never re-pin as a side effect of a run (`--update` only for a deliberate, ledger-recorded change).
- **Closed — do not reopen:** E049/E050 optimizer determinism (exact KKT active-set enumeration in `src/portfolio_opt.py`) and the E041/E042 ill-conditioned-QP drift. Artifacts reproduce with 0 differences; there is no tolerance violation to silence by re-pinning.
- **Data:** offline reproduction is enforced (`QUANT_RESEARCH_OFFLINE=1` in the suite; `scripts/check_data_coverage.py`). An unpinned input becomes a live yfinance download, which is not bit-reproducible.
- **CI:** `.github/workflows/verification-gate.yml` cannot be created by agents (token lacks `workflows` scope); a maintainer must create it from `.github/workflow-templates/verification-gate.yml` via the GitHub UI.
- **Security:** never commit secrets/keys.

## "Done" criteria for this handoff

1. This canonical copy (`ledger/HANDOFF.md`) and the identical timestamped root artifact `handoff_2026-12-23T17-58-34Z_INITIAL_TASK.md` exist and are readable; both name the current HEAD (`87556e40`) and the clean-tree state.
2. `git status --short --branch` was clean before this handoff. This handoff modifies `ledger/HANDOFF.md`, adds one root file, and repoints pre-existing aliases; those handoff artifacts are intentionally uncommitted (the checkpoint process may commit them).
3. No experiments were run, no goldens/baselines were re-pinned, no verification output was committed, and no new alias names or mirror directories were created.
4. If no substantive task was supplied, the next session reports completion and stops; it does not manufacture another handoff as a substitute for work.

## Provenance of this handoff

- Written at the user's explicit request received 2026-12-23T17:58:34Z (file timestamped 2026-12-23T17:58:34Z); HEAD `87556e40` and clean-tree state confirmed live before writing. Supersedes the 2026-12-23T17:57:30 handoff (HEAD `81ebd510`) and the older `17-52-54` file that some aliases still pointed at.
- Changes made by this session: canonical `ledger/HANDOFF.md` and identical root `handoff_2026-12-23T17-58-34Z_INITIAL_TASK.md`; repointed all pre-existing root and `.kilo` aliases from `17-57-30` / `17-52-54` to the new root file. No ledger research entry appended, no commit made (left for the checkpoint process / explicit direction), no new research or verification run, no new alias names or mirror directories.
