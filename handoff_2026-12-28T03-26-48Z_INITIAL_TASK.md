# Durable Handoff — Initial Task for Next Agentic Work Session

**Timestamp:** 2026-12-28T03-26-48Z
**HEAD:** `3a420544` (`chore: capture completed workflow run diagnostics`), == `origin/main`
**Branch:** `main`
**Working tree:** clean; no live verification (`.verify_snapshot/ACTIVE.json` and `.verify_reports/` absent)
**Research phase:** CLOSED (E001–E043; surviving validated strategies in `ledger/RESEARCH_LEDGER.md`)
**Dependencies:** NOT importable in system Python 3.12.3 (`numpy` → `ModuleNotFoundError`). Run `pip install -r requirements.txt` before any driver or verification run.

This file supersedes `handoff_2026-12-28T03-25-36Z_INITIAL_TASK.md` (and the `ledger/HANDOFF.md` / `kilo_handoff.md` mirrors of that content). The newest timestamped `handoff_*_INITIAL_TASK.md` at repo root is authoritative; ignore every other file and stale alias.

---

## STOP CONDITION — read before doing anything

If the only task supplied to the next session is this handoff:

1. Confirm `git status --short --branch` and the three guards below still pass (they passed at this handoff's timestamp).
2. Report that the handoff was written and **stop**.

Do not create another handoff, append a ledger research entry, run the verification suite, or invent work. If the user supplies a different substantive task, do that task instead; write a new handoff only at the end and only if requested.

## Loop control — avoid a refresh spiral

This is a refresh written only because a new handoff request arrived. Do not refresh again merely because a prior handoff exists; create one only when a new substantive task arrives or at the end of substantive work, and only if requested. When writing, repoint generic aliases and sync mirrors (below), but do not revert them to force a clean tree; committing handoff files is optional and only if explicitly requested.

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything. Then read this file (canonical) or `ledger/HANDOFF.md` (mirror). Ignore every other `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` file and every stale alias; the newest timestamped file at repo root is authoritative.
2. Determine whether a substantive task was supplied with this handoff:
   - If the only task is this handoff: re-confirm the clean tree and the three guards, report completion and stop.
   - If a different substantive task was supplied: proceed with that task after the baseline check below.
3. Baseline check before any dependent work:
   - Confirm `git status --short --branch` and current HEAD; check `.verify_snapshot/ACTIVE.json` — if present, verify whether its pid is live before starting anything that writes `experiments/`.
   - Re-run the three pure-SHA-256 guards and record results verbatim:
     ```
     PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_golden_baseline.py
     PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_goldens_clean.py
     PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_data_coverage.py
     ```
   - Provision dependencies first: system Python 3.12.3 has **no numpy**; use an isolated venv or `pip install -r requirements.txt`.
4. Only on explicit user request for verification: `SEED=42 python3 run_all_verification.py` (~8 min quick), `--extended` (~21 min, 26 drivers), or `--full` (~15 min). Recover with `SEED=42 python3 run_all_verification.py --restore-only` if interrupted. Never leave a run half-finished; never commit its output.
5. Only on explicit user request for new research: pre-register first per `AGENTS.md`; sensitivity grids are "reported, not gated"; a config clearing grid gates needs a dedicated pre-registered confirmatory run with a full placebo before promotion.

## Baseline verified at handoff time (2026-12-28T03-26Z)

- HEAD `3a420544` == `origin/main`; working tree clean.
- `.verify_snapshot/` and `.verify_reports/` absent (no run in progress).
- `scripts/check_golden_baseline.py` → `ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT`
- `scripts/check_goldens_clean.py` → `ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD`
- `scripts/check_data_coverage.py` → `ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED`
- `data/panel.parquet` absent/untracked (carried forward); do not treat as missing tracked input.

## Scheduled loop status (new since 2026-12-27T23-57Z)

The scheduled Kilo agent-loop workflow run `52189850366` (`.github/workflows/main.yml`, started 2026-12-27T23:43:17Z, completed 2026-12-27T23:57:37Z) finished with conclusion `success`, but its 16 started sessions yielded only 13 completions and 3 failures: the model provider refused requests due to the per-API-key daily limit (`$250.03 of $250.00` used, reset 2026-12-28T00:00Z). One meaningful project-progress checkpoint (`58b706c1`, `chore(kilo): checkpoint agent session`) was committed; the log capture was committed in HEAD `3a420544`. The next session should confirm provider/key health before launching any scheduled loop; this has no effect on repository integrity or the closed research phase. Do not re-open E049/E050 or the research phase because of that provider limit.

## Initial Task for Next Session (if a substantive task is supplied)

Run the fast convention-robustness + golden-integrity check to confirm the baseline is intact before any work:

```bash
SEED=42 bash scripts/check.sh
# or
make check
```

This is a prerequisite gate — do not proceed to experiment runs until `check.sh` passes. Note: `check.sh` includes `verify_convention_robustness.py` and tests that need the dependency stack; system Python lacks numpy, so provision it first.

## Verification Commands

```bash
SEED=42 bash scripts/check.sh                 # fast (~seconds): goldens clean, golden baseline, data coverage, optimizer determinism
SEED=42 python3 run_all_verification.py       # quick (~8 min)
SEED=42 python3 run_all_verification.py --extended # ~21 min, 26 drivers, numeric_tol=1e-4
SEED=42 python3 run_all_verification.py --full      # ~15 min, E042 n_sim=50 + 96-config grid
SEED=42 python3 run_all_verification.py --restore-only   # recover interrupted run
```

## Key Invariants

1. Never leave verification half-finished — recover via `run_all_verification.py --restore-only` or `git checkout -- experiments/`.
2. Seed: always `SEED=42`.
3. Data: cached parquet in `data/`; coverage enforced by `scripts/check_data_coverage.py`.
4. Convention: close-to-close is v1.2.3 primary; overnight decomposition reported alongside.
5. Golden baseline integrity: never re-pin as a side effect of verification; the committed golden is authoritative.
6. Closed — do not reopen: E049/E050 optimizer determinism and the E041/E042 ill-conditioned-QP drift (0 differences after the E050 exact active-set solver, commit `72dc947`).
7. CI: `.github/workflows/verification-gate.yml` cannot be created by agents; a maintainer must create the real workflow from `.github/workflow-templates/verification-gate.yml` via the GitHub UI.
8. Security: never commit secrets/keys.
9. Durability: timestamped file at repo root + `ledger/HANDOFF.md` and `kilo_handoff.md` mirrors + repointed generic aliases; no substantive change = no new handoff.

## Post-handoff working-tree state

This handoff is intentionally left uncommitted (no commit was requested). The tree is dirty only by the new timestamped handoff file, the `ledger/HANDOFF.md` / `kilo_handoff.md` mirror copies, and repointed generic aliases; `experiments/`, `src/`, `scripts/`, and all tracked research artifacts are unchanged; the three SHA guards pass. Do not revert the aliases to force a clean tree; commit only if the user explicitly asks.

## Files to Know

- `AGENTS.md`
- `handoff_2026-12-28T03-26-48Z_INITIAL_TASK.md` (this file, authoritative)
- `ledger/HANDOFF.md` (mirror, identical)
- `kilo_handoff.md` (mirror, identical)
- `ledger/RESEARCH_LEDGER.md`
- `ledger/golden_baseline.json`
- `ledger/data_baseline.json`
- `scripts/check.sh`
- `scripts/repoint_handoff.py <new-handoff>` (repoint generic aliases; run from repo root)
- `run_all_verification.py`
- `scripts/check_golden_baseline.py`, `scripts/check_goldens_clean.py`, `scripts/check_data_coverage.py`

## Handoff instruction

Next agentic session: open `AGENTS.md`, then this file (or `ledger/HANDOFF.md`, identical). If the only task supplied is this handoff, re-confirm the clean tree and the three guards, report completion and stop; otherwise act on the user's substantive request. Update `ledger/HANDOFF.md` with any new open items before ending the session.

(End of file)
