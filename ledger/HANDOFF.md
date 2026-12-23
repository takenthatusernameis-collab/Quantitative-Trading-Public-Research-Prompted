# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Timestamp (UTC):** 2026-12-23T03:28:31Z
**Request received (UTC):** 2026-12-23T03:26:15Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Branch / HEAD at handoff:** `main` @ `c8e7fe1ff8a3a6b6217de8c415de09648eb57c18` ("chore: capture completed workflow run diagnostics"), equal to `origin/main`; working tree clean before this handoff apart from this handoff's intentional uncommitted edits (modified `ledger/HANDOFF.md` + new root timestamped artifact + repointed generic aliases). `.verify_snapshot/ACTIVE.json` and `.verify_reports/` are absent (no live or interrupted verification run). HEAD moves via `chore(kilo): checkpoint agent session` commits — do not trust a hash blindly.

**Durable artifacts:** this canonical copy at `ledger/HANDOFF.md`; identical timestamped root artifact at `handoff_2026-12-23T03-28-31Z_INITIAL_TASK.md`. Generic stable aliases (`handoff_CURRENT`, `handoff_LATEST`, `handoff_NEXT_SESSION_INITIAL_TASK`, `initial_task`, `next_session`, and their variants) and the generic aliases under `HANDOFFS/`, `handoff/`, and `.kilo/` are repointed to the new root artifact via `python3 scripts/repoint_handoff.py <root-handoff-filename>`; historical timestamped files are untouched. No new alias names or mirror directories were created.

**Supersedes:** `handoff_2026-12-22T23-33-55Z_INITIAL_TASK.md` / `ledger/HANDOFF.md` (23:33:55Z) and all earlier handoffs (retained for history).

> **Stop condition — read before doing anything:** if the only task supplied to the next session is this handoff request, the task is complete: confirm the handoff exists and is current, re-confirm the clean tree and the three guards below, report that the handoff was written, and **stop**. Do not create another handoff, append a ledger research entry, run the verification suite, or invent work. If the user supplies a different substantive task, do that task instead; write a new handoff only at the end and only if requested.

## Anti-loop warning

This exact "leave a timestamped handoff" request has been issued repeatedly, and the repository documents a runaway handoff-refresh loop (see `handoff_2026-11-30T12-12-46Z_INITIAL_TASK.md`). Each occurrence is an explicit request, so each response should create exactly one handoff and then report. The next session must **not** create another handoff proactively, must not re-run verification "to be safe", and must not re-open closed items. Treat any handoff-only message as: verify, report, stop.

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything. It is authoritative for commands, golden-file integrity, and reproducibility rules. Then read this file or `ledger/HANDOFF.md` (identical). Ignore every other `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` file; they are history.
2. Determine whether a substantive task was supplied with this handoff:
   - **If the only task is this handoff:** the task is complete. Re-confirm `git status --short --branch` (clean apart from this handoff's intentional uncommitted artifacts) and that the three guards below still pass. Report that the handoff was written and stop.
   - **If a different substantive task was supplied:** proceed with that task after the baseline check below. If it is verification, use only the commands in step 4. If it is new research, pre-register first per `AGENTS.md`; goalposts are never moved post-hoc.
3. Baseline check before any dependent work:
   - Confirm `git status --short --branch` and current HEAD (`c8e7fe1ff8a3a6b6217de8c415de09648eb57c18`, equal to `origin/main`). Check `.verify_snapshot/ACTIVE.json` — if present, verify whether its pid is live before starting anything that writes `experiments/` or runs a driver. Do not start a verification run while another live run owns the snapshot.
   - **Re-run the three pure-SHA-256 guards and record results verbatim** (re-confirm under current HEAD `c8e7fe1ff8a3a6b6217de8c415de09648eb57c18`):
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_golden_baseline.py`
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_goldens_clean.py`
     `PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_data_coverage.py`
   - Provision dependencies in an isolated venv first: system Python 3.12.3 has **no numpy** (`ModuleNotFoundError: No module named 'numpy'`), so `pip install -r requirements.txt` is required before any driver or `check.sh` run. Any check run without dependencies is invalid.
   - Note: `data/panel.parquet` is absent/untracked (carried forward; re-confirmed this session).
4. Only on explicit user request for verification: `SEED=42 python3 run_all_verification.py` (~8 min), `--extended` (~21 min), or `--full`. If interrupted, recover with `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout -- experiments/`). Never leave a run half-finished; never commit its output.
5. Only on explicit user request for new research: pre-register first per `AGENTS.md`. Sensitivity grids are reported, not gated.

## Baseline verified this session (not timeless; HEAD advances via checkpoint commits)

- `git status --short --branch` → `## main...origin/main`, 0 ahead / 0 behind, clean at HEAD `c8e7fe1ff8a3a6b6217de8c415de09648eb57c18` before this handoff; `git rev-parse origin/main` equals that SHA.
- `.verify_snapshot/ACTIVE.json` absent; `.verify_reports/` absent (no live or interrupted verification run) — re-confirmed this session.
- Dependencies NOT importable in system Python (`ModuleNotFoundError: No module named 'numpy'`, Python 3.12.3, carried forward); `data/panel.parquet` absent/untracked (re-confirmed this session). Known carry-forwards, not new failures.
- The three guards pass under the system Python (pure SHA-256, no dependencies): 107/107 goldens match the baseline fingerprint; all committed goldens match HEAD; all 35 pinned data inputs are present, tracked, and unchanged.

## Prioritized real-work list for the next substantive session

1. Provision dependencies in an isolated venv: `pip install -r requirements.txt`.
2. Re-run the three guards above; they should still pass under the current HEAD.
3. `SEED=42 bash scripts/check.sh` (or `make check`) for the fast convention-robustness + template validation (~seconds, offline).
4. Only on explicit user request: `run_all_verification.py --quick/--extended/--full`; confirm E041/E042 stay closed without re-pinning.
5. Propose, but do not execute, a handoff-file cleanup. The repo carries a documented runaway handoff-refresh loop (ledger E652–E821) with thousands of handoff artifacts; this refresh adds one root file at the user's explicit request and no new alias names or mirror directories.

## Invariants — do not violate (full text in `AGENTS.md`)

- **Seed:** always `SEED=42`. **Convention:** close-to-close primary (v1.2.3), overnight decomposition reported alongside.
- **Goldens:** `experiments/*.json` are canonical (SHA-256 pinned in `ledger/golden_baseline.json`). Never commit verification output; never re-pin as a side effect of a run (`--update` only for a deliberate, ledger-recorded change).
- **Closed — do not reopen:** E049/E050 optimizer determinism (exact KKT active-set enumeration in `src/portfolio_opt.py`) and the E041/E042 ill-conditioned-QP drift. Artifacts reproduce with 0 differences; there is no tolerance violation to silence by re-pinning.
- **Data:** offline reproduction is enforced (`QUANT_RESEARCH_OFFLINE=1` in the suite; `scripts/check_data_coverage.py`). An unpinned input becomes a live yfinance download, which is not bit-reproducible.
- **CI:** `.github/workflows/verification-gate.yml` cannot be created by agents (token lacks `workflows` scope); a maintainer must create it from `.github/workflow-templates/verification-gate.yml` via the GitHub UI.
- **Security:** never commit secrets/keys.

## "Done" criteria for this handoff

1. This canonical copy (`ledger/HANDOFF.md`) and the identical timestamped root artifact `handoff_2026-12-23T03-28-31Z_INITIAL_TASK.md` exist and are readable; both name the current HEAD (`c8e7fe1ff8a3a6b6217de8c415de09648eb57c18`) and the verified baseline above.
2. `git status --short --branch` was clean before this handoff. This handoff modifies `ledger/HANDOFF.md`, adds one root file, and repoints generic aliases; those handoff artifacts are intentionally uncommitted.
3. No experiments were run, no goldens/baselines were re-pinned, no verification output was committed, and no new alias names or mirror directories were created.
4. If no substantive task was supplied, the next session reports completion and stops; it does not manufacture another handoff as a substitute for work.

## Handoff instruction

Next agentic session: open `AGENTS.md`, then read this file (or `ledger/HANDOFF.md`, identical). If the only task supplied is this handoff, re-confirm the clean tree and the three guards, report completion and stop; otherwise act on the user's substantive request. Update `ledger/HANDOFF.md` with any new open items before ending the session.

## Provenance of this handoff

- Written at the user's explicit request received 2026-12-23T03:26:15Z; this file timestamped 2026-12-23T03:28:31Z; HEAD `c8e7fe1ff8a3a6b6217de8c415de09648eb57c18` and clean-tree state confirmed live before writing. Supersedes the 2026-12-22T23-33:55Z handoff.
- Changes made by this session: canonical `ledger/HANDOFF.md`, identical root artifact `handoff_2026-12-23T03-28-31Z_INITIAL_TASK.md`, and repointing of generic aliases to the new root artifact via `scripts/repoint_handoff.py`. No ledger research entry appended, no commit made (left for the checkpoint process / explicit direction), no new research or verification run, no new alias names or mirror directories.

(End of file)