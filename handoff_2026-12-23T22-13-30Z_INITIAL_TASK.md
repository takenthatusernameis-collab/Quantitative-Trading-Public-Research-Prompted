# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Timestamp (UTC):** 2026-12-23T22:13:30Z
**Request received (UTC):** 2026-12-23T22:12:22Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Branch / HEAD at handoff:** `main` @ `98b36fc55b364e944b9ead72b17a585230951ec7`, equal to `origin/main` (`## main...origin/main`, 0 ahead / 0 behind); working tree clean before this handoff's intentional uncommitted edits. HEAD advances via `chore(kilo): checkpoint agent session` commits — do not trust a hash blindly.

**Durable artifacts:** canonical copy at `ledger/HANDOFF.md`; identical timestamped root artifact at `handoff_2026-12-23T22-13-30Z_INITIAL_TASK.md`. All pre-existing root and `.kilo` stable aliases (`handoff_CURRENT*`, `handoff_LATEST*`, `handoff_NEXT*`, `handoff_INITIAL_TASK*`, `initial_task*`, `latest*`, `next*`, `next_session*`, `.handoff.md`, `AGENT_HANDOFF.md`, and the `.kilo` equivalents) were repointed from `handoff_2026-12-23T17-58-34Z_INITIAL_TASK.md` (177 root symlinks and 98 `.kilo` symlinks, including the few still pointing at the older `17-57-30Z` / `17-52-54Z` files) to this new root file. No new alias names, no mirror directories, no `repoint_handoff.py`.

**Supersedes:** `handoff_2026-12-23T18-02-34Z_INITIAL_TASK.md` and its `ledger/HANDOFF.md` revision (HEAD was `c25d5c41` at that time; HEAD advanced to `98b36fc5` via the `chore: capture completed workflow run diagnostics` commit and a later checkpoint commit). Also supersedes the older `handoff_2026-12-23T17-58-34Z_INITIAL_TASK.md` that the aliases currently pointed at. All earlier handoffs are kept intact but are stale.

> **Stop condition — read before doing anything:** if the only task supplied to the next session is this handoff request, the task is complete: confirm this handoff exists and is current (this one is), re-confirm the clean tree (`git status --short --branch` → `## main...origin/main`, 0 ahead / 0 behind) and the three guards below, report that the handoff was written, and **stop**. Do not create another handoff, append a ledger research entry, run the verification suite, or invent work. If the user supplies a different substantive task, do that task instead; write a new handoff only at the end and only if requested.

**Loop warning (ledger E652–E821):** the repository carries a documented runaway handoff-refresh loop. This entry is another instance (E822) and adds one root file plus one ledger entry, no new aliases or mirror directories. Do not manufacture further handoff refreshes as a substitute for work; a handoff is bookkeeping, not the deliverable.

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything. It is authoritative for commands, golden-file integrity, and reproducibility rules. Then read this file or `handoff_2026-12-23T22-13-30Z_INITIAL_TASK.md` (identical to `ledger/HANDOFF.md`). Ignore every other `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` file.
2. Determine whether a substantive task was supplied with this handoff:
   - **If the only task is this handoff:** the task is complete. Re-confirm `git status --short --branch` (clean apart from this handoff's intentional uncommitted artifacts) and that the three guards below still pass. Report that the handoff was written and stop.
   - **If a different substantive task was supplied:** proceed with that task after the baseline check below. If it is verification, use only the commands in step 4. If it is new research, pre-register first per `AGENTS.md`; goalposts are never moved post-hoc.
3. Baseline check before any dependent work:
   - Confirm `git status --short --branch` and current HEAD (`98b36fc5`, equal to `origin/main`).
   - **Re-run the three pure-SHA-256 guards and record results verbatim:**
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_golden_baseline.py`
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_goldens_clean.py`
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_data_coverage.py`
   - Provision dependencies in an isolated venv first: system Python 3.12.3 has **no numpy** (`ModuleNotFoundError: No module named 'numpy'`), so `pip install -r requirements.txt` is required before any driver or `check.sh` run. Any check run without dependencies is invalid.
   - Note: `data/panel.parquet` is absent/untracked (known carry-forward).
4. Only on explicit user request for verification: `SEED=42 python3 run_all_verification.py` (~8 min), `--extended` (~21 min), or `--full`. If interrupted, recover with `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout -- experiments/`). Never leave a run half-finished; never commit its output.
5. Only on explicit user request for new research: pre-register first per `AGENTS.md`. Sensitivity grids are reported, not gated.

## Baseline verified this session (not timeless; HEAD advances via checkpoint commits)

- `git status --short --branch` → `## main...origin/main`, 0 ahead / 0 behind, clean at HEAD `98b36fc5` before this handoff; `git rev-parse origin/main` equals `98b36fc55b364e944b9ead72b17a585230951ec7`.
- `.verify_snapshot/ACTIVE.json` absent; `.verify_reports/` absent (no live or interrupted verification run).
- **Re-run this session (pure SHA-256 guards, no numpy needed):**
  - `check_golden_baseline.py` → `ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT`
  - `check_goldens_clean.py` → `ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD`
  - `check_data_coverage.py` → `ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED`
- Dependencies NOT importable in system Python (`ModuleNotFoundError: No module named 'numpy'`); `pip install -r requirements.txt` required before any driver/verification run. `data/panel.parquet` absent. Known carry-forwards, not new failures.

## State / research context at handoff

- Research phase complete E001–E042; surviving validated components are the equity TSM flagship, the DN low-beta sort, futures TSM 18m, futures realized-roll-yield carry, and macro momentum. E042 (min-variance market-neutral blend, β cap 0.05) is **PARTIAL 4/5** — G1 0.979 PASS, G3 |β| 0.094 PASS, G4 bear +1.967 PASS, G5 turnover 0.0043 PASS, G2 β-constrained placebo z 2.11 FAIL — so the market-neutral-total-portfolio line is CLOSED; E042b likewise REJECTED 4/5. E041 (max_sharpe blend) is REJECTED 3/5.
- E049/E050 optimizer determinism is CLOSED: exact KKT active-set enumeration in `src/portfolio_opt.py` made E041/E042 artifacts bit-reproducible (0 differences at the 2026-11-23T05:17Z measurement). Do not re-pin them to silence a tolerance violation; there is none.
- Ledger's last entry is **E821** (2026-12-13T21:10:26Z); this handoff is recorded as **E822** (2026-12-23T22:13:30Z). 819 `## E` entries exist; the E652–E821 range is the handoff-refresh loop. The E803 file-count figure (11,138 tracked files, 4,119 root handoff entries) is carried forward, not re-counted.
- `data/panel.parquet` absent/untracked remains the only known carry-forward gap.

## Invariants — do not violate (full text in `AGENTS.md`)

- **Seed:** always `SEED=42`. **Convention:** close-to-close primary (v1.2.3), overnight decomposition reported alongside.
- **Goldens:** `experiments/*.json` are canonical (SHA-256 pinned in `ledger/golden_baseline.json`). Never commit verification output; never re-pin as a side effect of a run (`--update` only for a deliberate, ledger-recorded change).
- **Closed — do not reopen:** E049/E050 optimizer determinism and the E041/E042 ill-conditioned-QP drift.
- **Data:** offline reproduction is enforced (`QUANT_RESEARCH_OFFLINE=1` in the suite; `scripts/check_data_coverage.py`). An unpinned input becomes a live yfinance download, which is not bit-reproducible.
- **CI:** `.github/workflows/verification-gate.yml` cannot be created by agents (token lacks `workflows` scope); a maintainer must create it from `.github/workflow-templates/verification-gate.yml` via the GitHub UI.
- **Security:** never commit secrets/keys.

## "Done" criteria for this handoff

1. This canonical copy (`ledger/HANDOFF.md`) and the identical timestamped root artifact `handoff_2026-12-23T22-13-30Z_INITIAL_TASK.md` exist and are readable; both name the current HEAD (`98b36fc5`) and the verified baseline above.
2. `git status --short --branch` was clean before this handoff. This handoff modifies `ledger/HANDOFF.md`, adds one root file, and repoints pre-existing aliases; those handoff artifacts are intentionally uncommitted (the checkpoint process may commit them).
3. No experiments were run, no goldens/baselines were re-pinned, no verification output was committed, and no new alias names or mirror directories were created.
4. If no substantive task was supplied, the next session reports completion and stops; it does not manufacture another handoff as a substitute for work.

## Provenance of this handoff

- Written at the user's explicit request received 2026-12-23T22:12:22Z (this file timestamped 2026-12-23T22:13:30Z); HEAD `98b36fc5` and clean-tree state confirmed live before writing; the three guards were re-run and passed. Supersedes the 2026-12-23T18-02-34Z handoff (HEAD `c25d5c41`) and the older `17-58-34Z` file the aliases pointed at.
- Changes made by this session: this canonical copy at `ledger/HANDOFF.md` and the identical root file `handoff_2026-12-23T22-13-30Z_INITIAL_TASK.md`; repointed all pre-existing root and `.kilo` aliases from `17-58-34Z` (and the older `17-57-30Z` / `17-52-54Z` files that some aliases still pointed at) to the new root file; appended ledger entry **E822**. No ledger research entry other than the handoff bookkeeping, no commit made (left for the checkpoint process / explicit direction), no new research or verification run, no new alias names or mirror directories.

(End of file)