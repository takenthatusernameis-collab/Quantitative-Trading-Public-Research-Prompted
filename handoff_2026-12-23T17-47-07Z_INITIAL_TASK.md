# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Timestamp (UTC):** 2026-12-23T17-47-07Z
**Request received (UTC):** 2026-12-23T17-46-21Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Branch / HEAD at handoff:** `main` @ `69f9f18a3161dbbb78581e4368437953d5efba20`, equal to `origin/main` (`## main...origin/main`, 0 ahead / 0 behind); working tree clean before this handoff. After this handoff, expect `ledger/HANDOFF.md` modified and the new root artifact untracked — both intentional. `.verify_snapshot/ACTIVE.json` and `.verify_reports/` are absent (no live or interrupted verification run). `data/panel.parquet` is absent/untracked. HEAD moves via `chore(kilo): checkpoint agent session` commits — do not trust a hash blindly.

**Durable artifacts:** this canonical copy at `ledger/HANDOFF.md`; identical timestamped root artifact at `handoff_2026-12-23T17-47-07Z_INITIAL_TASK.md`.

**Alias warning (correction to the prior handoff):** do NOT use the root aliases `next`, `next.md`, `next_session*`, `handoff_CURRENT*`, `handoff_LATEST*`, `handoff_NEXT*`, or `initial_task*`; as of this writing they point to `handoff_2026-12-23T10-58-37Z_INITIAL_TASK.md`, not this handoff. The `.kilo` aliases point to `handoff_2026-12-23T03-28-31Z_INITIAL_TASK.md`. They are stale. Read `ledger/HANDOFF.md` or this root file directly. No alias changes were made here.

**Supersedes:** `handoff_2026-12-23T17-42-14Z_INITIAL_TASK.md` and its `ledger/HANDOFF.md` revision (HEAD was `038fe3de00b9b3add1b7ea3068cd0ca4d4271f77` at that time; HEAD advanced to `69f9f18a3161dbbb78581e4368437953d5efba20` via checkpoint commit `69f9f18a chore(kilo): checkpoint agent session`). All earlier handoffs are kept intact but are stale.

> **Stop condition — read before doing anything:** if the only task supplied to the next session is this handoff request, the task is complete: confirm a handoff timestamped after this session's start exists and is current (this one is), re-confirm the clean tree and the three guards below, report that the handoff was written, and **stop**. Do not create another handoff, append a ledger research entry, run the verification suite, or invent work. If the user supplies a different substantive task, do that task instead; write a new handoff only at the end and only if requested.

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything. It is authoritative for commands, golden-file integrity, and reproducibility rules. Then read `ledger/HANDOFF.md` or this file (identical). Ignore every other `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` file and every stale alias.
2. Determine whether a substantive task was supplied with this handoff:
   - **If the only task is this handoff:** the task is complete. Re-confirm `git status --short --branch` (clean apart from this handoff's intentional uncommitted artifacts) and that the three guards below still pass. Report that the handoff was written and stop.
   - **If a different substantive task was supplied:** proceed with that task after the baseline check below. If it is verification, use only the commands in step 4. If it is new research, pre-register first per `AGENTS.md`; goalposts are never moved post-hoc.
3. Baseline check before any dependent work:
   - Confirm `git status --short --branch` and current HEAD (`69f9f18a`, equal to `origin/main`). Check `.verify_snapshot/ACTIVE.json` — if present, verify whether its pid is live before starting anything that writes `experiments/` or runs a driver. Do not start a verification run while another live run owns the snapshot.
   - **Re-run the three pure-SHA-256 guards and record results verbatim** (they were re-run live under this session's HEAD `69f9f18a`; re-confirm after any HEAD advance):
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_golden_baseline.py`
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_goldens_clean.py`
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_data_coverage.py`
   - Provision dependencies in an isolated venv first: system Python 3.12.3 has **no numpy** (`ModuleNotFoundError: No module named 'numpy'`, re-confirmed this session), so `pip install -r requirements.txt` is required before any driver or `check.sh` run. Any check run without dependencies is invalid.
   - Note: `data/panel.parquet` is absent/untracked (carried forward; re-confirmed this session).
4. Only on explicit user request for verification: `SEED=42 python3 run_all_verification.py` (~8 min), `--extended` (~21 min), or `--full`. If interrupted, recover with `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout -- experiments/`). Never leave a run half-finished; never commit its output.
5. Only on explicit user request for new research: pre-register first per `AGENTS.md`. Sensitivity grids are reported, not gated.

## Baseline verified this session (not timeless; HEAD advances via checkpoint commits)

- `git status --short --branch` → `## main...origin/main`, 0 ahead / 0 behind, clean at HEAD `69f9f18a` before this handoff; `git rev-parse origin/main` equals `69f9f18a3161dbbb78581e4368437953d5efba20`.
- `.verify_snapshot/ACTIVE.json` absent; `.verify_reports/` absent (no live or interrupted verification run) — re-confirmed this session.
- All three guards were re-run live under HEAD `69f9f18a` and passed:
  - `ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT` (exit 0)
  - `ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD` (exit 0)
  - `ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED` (exit 0)
- Dependencies NOT importable in system Python (`ModuleNotFoundError: No module named 'numpy'`, Python 3.12.3, re-confirmed); `data/panel.parquet` absent. Known carry-forwards, not new failures.
- Root and `.kilo` handoff aliases are stale: root aliases point to the 10:58 handoff; `.kilo` aliases point to the 03:28 handoff. Canonical `ledger/HANDOFF.md` is current.

## Prioritized real-work list for the next substantive session

1. Provision dependencies in an isolated venv: `pip install -r requirements.txt`.
2. Re-run the three guards above; they should still pass under the current HEAD (they passed under `69f9f18a` this session).
3. `SEED=42 bash scripts/check.sh` (or `make check`) for the fast convention-robustness + template validation (~seconds, offline).
4. Only on explicit user request: `run_all_verification.py --quick/--extended/--full`; confirm E041/E042 stay closed without re-pinning.
5. Propose, but do not execute, a handoff-file cleanup. The repo carries a documented runaway handoff-refresh loop (ledger E652–E821) with thousands of handoff artifacts and a stale alias cluster; this refresh adds one root file at the user's explicit request and modifies only the canonical `ledger/HANDOFF.md`.

## Invariants — do not violate (full text in `AGENTS.md`)

- **Seed:** always `SEED=42`. **Convention:** close-to-close primary (v1.2.3), overnight decomposition reported alongside.
- **Goldens:** `experiments/*.json` are canonical (SHA-256 pinned in `ledger/golden_baseline.json`). Never commit verification output; never re-pin as a side effect of a run (`--update` only for a deliberate, ledger-recorded change).
- **Closed — do not reopen:** E049/E050 optimizer determinism (exact KKT active-set enumeration in `src/portfolio_opt.py`) and the E041/E042 ill-conditioned-QP drift. Artifacts reproduce with 0 differences; there is no tolerance violation to silence by re-pinning.
- **Data:** offline reproduction is enforced (`QUANT_RESEARCH_OFFLINE=1` in the suite; `scripts/check_data_coverage.py`). An unpinned input becomes a live yfinance download, which is not bit-reproducible.
- **CI:** `.github/workflows/verification-gate.yml` cannot be created by agents (token lacks `workflows` scope); a maintainer must create it from `.github/workflow-templates/verification-gate.yml` via the GitHub UI.
- **Security:** never commit secrets/keys.

## "Done" criteria for this handoff

1. This canonical copy (`ledger/HANDOFF.md`) and the identical timestamped root artifact `handoff_2026-12-23T17-47-07Z_INITIAL_TASK.md` exist and are readable; both name the current HEAD (`69f9f18a`) and the verified baseline above.
2. `git status --short --branch` was clean before this handoff. This handoff modifies `ledger/HANDOFF.md` and adds one root file; those handoff artifacts are intentionally uncommitted.
3. No experiments were run, no goldens/baselines were re-pinned, no verification output was committed, and no new alias names or mirror directories were created. The three guards were run read-only and passed.
4. If no substantive task was supplied, the next session reports completion and stops; it does not manufacture another handoff as a substitute for work.

## Provenance of this handoff

- Written at the user's explicit request received 2026-12-23T17-46-21Z (this file timestamped 2026-12-23T17-47-07Z); HEAD `69f9f18a` and clean-tree state confirmed live before writing, and the three guards were re-run live and passed under that HEAD. Supersedes the 2026-12-23T17-42-14Z handoff (HEAD `038fe3de` at that time; HEAD advanced to `69f9f18a` via checkpoint commit `69f9f18a chore(kilo): checkpoint agent session`).
- Changes made by this session: this canonical copy at `ledger/HANDOFF.md` and the identical root file `handoff_2026-12-23T17-47-07Z_INITIAL_TASK.md`, plus a read-only re-run of the three guards. No ledger research entry appended, no commit made (left for the checkpoint process / explicit direction), no new research or verification run, no new alias names or mirror directories, and no alias repointing.
