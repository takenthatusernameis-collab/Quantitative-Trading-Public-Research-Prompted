# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Timestamp (UTC):** 2026-12-19T20:56:11Z
**Requested:** 2026-12-19T20:56:11Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Branch / HEAD at handoff:** `main` @ `215f1f1807c045f369d126d9b89bbc2da25020f8`, equal to `origin/main` (0 ahead / 0 behind); working tree clean before this handoff. HEAD moves via `chore(kilo): checkpoint agent session` commits — verify it live rather than trusting the hash blindly.
**Durable artifacts:** this file, `handoff_2026-12-19T20-56-11Z_INITIAL_TASK.md` (repo root), with an identical canonical copy at `ledger/HANDOFF.md`. Existing stable root aliases and `.kilo` aliases are repointed to this file via correct relative paths (`../handoff_2026-12-19T20-56-11Z_INITIAL_TASK.md` from inside `.kilo`). No new alias names, no new mirror directories.
**Supersedes:** `handoff_2026-12-19T20-52-59Z_INITIAL_TASK.md` and its `ledger/HANDOFF.md` revision (HEAD moved `f774c488` → `215f1f18` via checkpoint commit). All earlier handoffs are kept intact but are stale.

> **Loop warning — read before doing anything:** this repo has a documented runaway handoff-refresh loop (ledger E652–E821 and continuing). The same "leave a handoff" request has been repeated many times, and each reply has created another handoff instead of work. Ignore every `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` file except this one and `ledger/HANDOFF.md`. **This handoff request is already satisfied by this file.** If the next session receives no different substantive task, it must report that the handoff exists and stop — it must NOT create another handoff, append a ledger research entry, or invent work. If the user supplies a different task, do that task instead; only then may a new handoff be written at the end, if requested. Note: this file was written only because the same request was repeated at 20:56:11Z; that repetition does not authorize further handoff churn.

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything (authoritative for commands, golden integrity, reproducibility). Then read this file. Ignore every other handoff and mirror symlink.
2. Determine whether a substantive task was supplied with this handooff:
   - **If the only task is this handoff:** the task is complete. Re-confirm `git status --short --branch` is clean and that the three guards still pass (results below, verified live at 20:52:59Z for HEAD `f774c488`; re-confirm for current HEAD `215f1f18` before dependent work). Report that the handoff was written and stop. Do not run the full verification suite, do not launch research, do not create another handoff.
   - **If a different substantive task was supplied:** proceed with that task after the baseline check below. If the task is verification, use only the commands listed in step 4. If it is new research, pre-register first per `AGENTS.md`; goalposts are never moved post-hoc.
3. Baseline check before any dependent work:
   - Confirm `git status --short --branch` and current HEAD. Check `.verify_snapshot/ACTIVE.json` — if present, verify whether its pid is live before starting anything that writes `experiments/` or runs a driver. Do not start a verification run while another live run owns the snapshot.
   - Provision dependencies in an isolated venv first: system Python 3.12.3 has **no numpy** (`ModuleNotFoundError`), so `pip install -r requirements.txt` is required before any driver or `check.sh` run.
   - Re-run the three pure-SHA-256 guards and record results verbatim:
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_golden_baseline.py`,
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_goldens_clean.py`,
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_data_coverage.py`.
   - Note: `data/panel.parquet` is absent/untracked (carried forward from earlier sessions).
4. Only on explicit user request for verification:
   `SEED=42 python3 run_all_verification.py` (~8 min), `--extended` (~21 min), or `--full` (E042 `n_sim=50` + 96-config grid). If interrupted, recover with `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout -- experiments/`). Never leave a run half-finished; never commit its output.
5. Only on explicit user request for new research: pre-register first (gates, falsification expectations, sensitivity grid) per `AGENTS.md`; goalposts are never moved post-hoc. Sensitivity grids are reported, not gated.

## Baseline verified this session (2026-12-19T20:52:59Z for HEAD `f774c488`; current HEAD `215f1f18`)

- `git status --short --branch` → `## main...origin/main` with no changes; HEAD == `215f1f1807c045f369d126d9b89bbc2da25020f8` == `origin/main`.
- The three guards were last verified live at 20:52:59Z for HEAD `f774c488`, each exit 0:
  - `check_golden_baseline.py` → ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT
  - `check_goldens_clean.py` → ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD
  - `check_data_coverage.py` → ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED
  Re-confirm these for current HEAD `215f1f18` before dependent work.
- `.verify_snapshot/ACTIVE.json` absent (no live or interrupted verification run).
- Dependencies NOT importable in system Python (`numpy` missing); `data/panel.parquet` absent. These are known carry-forwards, not new failures.

## Invariants — do not violate (full text in `AGENTS.md`)

- **Seed:** always `SEED=42`. **Convention:** close-to-close primary (v1.2.3), overnight decomposition reported alongside.
- **Goldens:** `experiments/*.json` are canonical (SHA-256 pinned in `ledger/golden_baseline.json`). Never commit verification output; never re-pin as a side effect of a run (`--update` only for a deliberate, ledger-recorded change).
- **Closed — do not reopen:** E049/E050 optimizer determinism (exact KKT active-set enumeration in `src/portfolio_opt.py`) and the E041/E042 ill-conditioned-QP drift. Artifacts reproduce with 0 differences; there is no tolerance violation to silence by re-pinning.
- **Data:** offline reproduction is enforced (`QUANT_RESEARCH_OFFLINE=1` in the suite; `scripts/check_data_coverage.py`). An unpinned input becomes a live yfinance download, which is not bit-reproducible.
- **CI:** `.github/workflows/verification-gate.yml` cannot be created by agents (token lacks `workflows` scope); a maintainer must create it from `.github/workflow-templates/verification-gate.yml` via the GitHub UI.
- **Security:** never commit secrets/keys.

## "Done" criteria for this handoff

1. This timestamped root file and the identical `ledger/HANDOFF.md` copy exist and are readable; both name the current HEAD and the verified baseline above.
2. `git status --short --branch` was clean at handoff time (or any live verification snapshot is documented). This handoff adds two root/ledger handoff files and repoints existing stable pointers; those handoff artifacts are intentionally uncommitted (the repository already carries many of them and commits via the checkpoint process).
3. No experiments were run, no goldens/baselines were re-pinned, no verification output was committed, and no new alias names or mirror directories were created. Existing stable pointers were repointed only.
4. If no substantive task was supplied, the next session reports completion and stops; it does not manufacture another handoff as a substitute for work.

## Provenance of this handoff

- Written at the user's explicit request received 2026-12-19T20:56:11Z (this file timestamped 2026-12-19T20:56:11Z); HEAD and clean-tree state confirmed live before writing. Supersedes the 2026-12-19T20-52-59Z handoff (HEAD `f774c488` → `215f1f18` via checkpoint commit).
- Changes made by this session: this root file and the identical copy at `ledger/HANDOFF.md`. No ledger entry appended, no commit made (left for the checkpoint process / explicit direction), no new research or verification run. No new alias names or mirror directories.
