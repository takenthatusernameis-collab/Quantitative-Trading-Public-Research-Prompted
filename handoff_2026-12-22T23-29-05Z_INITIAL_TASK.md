# Agentic Handoff — Initial Task Message

**Created:** 2026-12-22T23-29-05Z
**Session:** Handoff session (explicit user request: leave a timestamped clear initial task message for the next agentic work session in a durable handoff)
**Branch/state:** `main` @ `e30b2a93` ("chore(kilo): checkpoint agent session"), equal to `origin/main`; working tree holds only the prior 23:28:11Z handoff uncommitted, which this refresh replaces (no other modified/untracked). `.verify_snapshot/ACTIVE.json` is absent (no live verification run). The only working-tree changes are this handoff (`ledger/HANDOFF.md`), its identical timestamped root artifact, and repointing of generic aliases to the new root artifact, all intentional and uncommitted.
**Durable artifacts:** canonical copy at `ledger/HANDOFF.md`; identical timestamped root artifact at `handoff_2026-12-22T23-29-05Z_INITIAL_TASK.md`, which is now the target of the generic root aliases (`HANDOFF`, `CURRENT`, `LATEST`, `NEXT_SESSION_INITIAL_TASK` and their `handoff_*.md` variants). This handoff supersedes `handoff_2026-12-22T23-28-11Z_INITIAL_TASK.md` / `ledger/HANDOFF.md` (23:28:11Z) and all earlier handoffs (retained for history).

## Initial task for the next session

Read `AGENTS.md` in full, then read this handoff (or `ledger/HANDOFF.md`, identical).

If the only task supplied is this handoff: re-confirm the clean tree and the three guards below, report that the handoff was written, and stop. Do **not** start new research, modify `experiments/*.json`, re-pin goldens/data baselines, or run full verification unless explicitly requested by the user.

If a substantive request is supplied, act on it following the conventions below, then update this handoff (`ledger/HANDOFF.md`) with any new open items before ending the session.

**Anti-loop warning:** this exact "leave a timestamped handoff" request has been issued repeatedly and the repository documents a runaway handoff-refresh loop (see `handoff_2026-11-30T12-12-46Z_INITIAL_TASK.md`). Each occurrence is an explicit request, so each response should create exactly one handoff and then report; the next session must **not** create another handoff proactively, must not re-run verification "to be safe", and must not re-open closed items. Treat any handoff-only message as: verify, report, stop.

## Project

Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. Research phase complete (E001–E043); surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

## Key conventions (read AGENTS.md fully before acting)

- Always use `SEED=42` for reproducibility.
- `experiments/*.json` are committed golden artifacts; verification drivers back them up and restore them — never commit verification output.
- Cache coverage is enforced: `scripts/check_data_coverage.py` requires every `data.download()` call site's cache file to exist, be git-tracked, and match `ledger/data_baseline.json`. Offline mode `QUANT_RESEARCH_OFFLINE=1`.
- Lint: run `python3 -m py_compile` on changed files (no separate linter configured).
- Dependencies: `pip install -r requirements.txt` (numpy, pandas, scipy, pyarrow, statsmodels, yfinance); cvxpy/cvxopt optional; system Python 3.12.3 has no numpy — provision an isolated venv first.
- Handoff files are durable session notes, not deliverables; do not commit them unless the user asks. The controller's checkpoint commits may include them.

## Verification commands

Provision an isolated venv once with `python3 -m venv .venv && pip install -r requirements.txt` (system Python lacks pandas/numpy), then run the commands with that interpreter's `python3` first on `PATH`.

```
SEED=42 bash scripts/check.sh          # fast convention check (~seconds, offline)
SEED=42 python3 run_all_verification.py --skip-slow   # convention only
SEED=42 python3 run_all_verification.py               # quick full (~8 min)
SEED=42 python3 run_all_verification.py --restore-only # recover goldens if interrupted
```

## Guards re-verified at handoff time (all passing, 2026-12-22T23-29-05Z)

- `python3 scripts/check_golden_baseline.py` — ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT
- `python3 scripts/check_goldens_clean.py` — ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD
- `python3 scripts/check_data_coverage.py` — ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED

Environment note: the system Python 3.12.3 has no pandas/numpy, so `scripts/check.sh` (which runs `tests.test_data_coverage`) exits 1 under it even though the repo is healthy. Provision an isolated venv from `requirements.txt` and run the script with that interpreter's `python3` first on `PATH`; with pinned deps it exits 0 with "All checks passed". The three guard scripts themselves pass under the system Python.

## Known gotchas

- Do not create `.github/workflows/verification-gate.yml` — CI gate cannot be created by automated agents; template at `.github/workflow-templates/verification-gate.yml` requires maintainer via GitHub UI.
- `scripts/check.sh` and its unit tests require pandas/numpy/scipy/pyarrow; system Python lacks them. Use a venv from `requirements.txt` (pinned versions) before running it.
- `scripts/check_goldens_clean.py` fails if a tracked artifact under `experiments/` differs from HEAD; restore with `run_all_verification.py --restore-only` or `git checkout -- experiments/`.
- Do not re-pin goldens or data baselines to silence a verification failure; a deliberate published-number change must be recorded in the ledger first (see E050 precedent).
- Do not run verification as a side effect of a handoff refresh; it can leave the working tree dirty with driver output if interrupted.
- Handoff files at the repo root and `ledger/HANDOFF.md` are durable session notes. `ledger/HANDOFF.md` is the canonical content; the root timestamped artifact is an identical copy and the generic root aliases are repointed via `python3 scripts/repoint_handoff.py <root-handoff-filename>`. Prefer updating `ledger/HANDOFF.md` over repointing 600+ ledger aliases (they already resolve to it); accept the root alias/symlink diff if a new timestamped root artifact must become the pointer target.
- Guard runs can touch generated `src/__pycache__/*.pyc` files that are tracked; restore them with `git checkout -- <pyc>` to keep the tree clean.
- `kilo_handoff.md` at the repo root is a legacy 2026-12-21T23:50:52Z pointer, not authoritative; use `ledger/HANDOFF.md` (or this file).

## State notes

- HEAD is `e30b2a93` (equals `origin/main`); the tree was clean at handoff time apart from this handoff. This 23:29:05Z handoff is the latest; the 23:28:11Z handoff is superseded.
- `research_state/workflow_run_diagnostics.jsonl` is the diagnostics capture from the latest commit; no open or failed workflow item requires action at handoff time. It is not a research artifact.
- No open verification run, no uncommitted research artifacts, no pending research items or blockers at handoff time.
- Working tree will show this handoff as modified/untracked (plus repointed generic aliases); that is expected and intentional. Do not "fix" it by restoring `ledger/HANDOFF.md` to HEAD.

## Handoff instruction

Next agentic session: open `AGENTS.md`, then read this file (or `ledger/HANDOFF.md`, identical). If the only task supplied is this handoff, re-confirm the clean tree and the three guards, report completion and stop; otherwise act on the user's substantive request. Update `ledger/HANDOFF.md` with any new open items before ending the session.

## Handoff provenance

- **Primary (this file):** `ledger/HANDOFF.md` (canonical; ledger aliases resolve here).
- **Timestamped root artifact:** `handoff_2026-12-22T23-29-05Z_INITIAL_TASK.md` (identical copy; root generic aliases repointed to it).
- **Supersedes:** `handoff_2026-12-22T23-28-11Z_INITIAL_TASK.md`, `ledger/HANDOFF.md` (23:28:11Z), `handoff_2026-12-22T23-26-45Z_INITIAL_TASK.md`, and all earlier handoffs (retained for history).
- Written by the handoff session at 2026-12-22T23-29-05Z.
