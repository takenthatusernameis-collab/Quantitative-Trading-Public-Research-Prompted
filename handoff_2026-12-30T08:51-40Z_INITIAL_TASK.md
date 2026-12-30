# Durable Handoff — Initial Task for Next Agentic Work Session

## Timestamp
2026-12-30T08:51:40Z

## Assigned To
Next agentic work session (Kilo)

## Working Directory
/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Task
The request that produced this handoff: "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff." This file is that durable artifact. It is intended to be the last handoff unless a substantive task or an explicit new request arrives.

## Status
COMPLETE — baseline re-verified at HEAD `5904945927cfbbdcd26ceb4c55ef73574d76d99c` (2026-12-30T08:51:40Z), `== origin/main` (0 ahead / 0 behind), branch `main`. Working tree clean at baseline. No live verification (`.verify_snapshot/` and `.verify_reports/` absent). Next session: read this file and follow the STOP CONDITION if no substantive task was supplied.

## Baseline Re-verified This Session (2026-12-30T08:51:40Z, pure SHA-256, no numpy)
- HEAD `5904945927cfbbdcd26ceb4c55ef73574d76d99c` == `origin/main` (`git rev-list --left-right --count origin/main...HEAD` = `0 0`); branch `main`. HEAD advanced from `ea6173d7` to `59049459` only via a harness checkpoint commit `chore(kilo): checkpoint agent session`; no research or code change.
- Working tree clean at baseline (`git status --short --branch` showed only `## main...origin/main`).
- `check_golden_baseline.py` → ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT
- `check_goldens_clean.py` → ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD
- `check_data_coverage.py` → ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED
- `.verify_snapshot/ACTIVE.json` and `.verify_reports/` absent.
- Dependencies NOT importable in system Python 3.12.3 (`numpy` → `ModuleNotFoundError`). Run `pip install -r requirements.txt` or use an isolated venv before any driver, `check.sh`, or verification run.

## Research Context
Research phase closed (E001–E043); surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`. E042 is PARTIAL 4/5 and the market-neutral-total-portfolio line is CLOSED; E041 REJECTED 3/5; E049/E050 determinism is closed (exact KKT active-set enumeration, 0 differences at the 2026-11-23 measurement). See `ledger/RESEARCH_LEDGER.md` and `ledger/PRIORITIZATION.md`.

## Loop warning
Do not manufacture another handoff refresh as a substitute for work. This file is bookkeeping for one explicit refresh request, not the deliverable. Only create a new handoff when a substantive task completes or the user explicitly asks. Prior timestamped handoffs (including `handoff_2026-12-30T08-49-38Z_INITIAL_TASK.md` and all earlier ones) are historical; ignore them. A new checkpoint commit may advance HEAD without changing any content — always verify by SHA-256 guards, not by guessing the HEAD SHA.

## STOP CONDITION — read before doing anything
If the only task supplied to the next session is this handoff:
1. Confirm `git status --short --branch`, current HEAD, and the three guards below still pass.
2. Report that the handoff was written and **stop**.

Do not create another handoff, append a ledger research entry, run the verification suite, or invent work. If the user supplies a different substantive task, do that instead; write a new handoff only at the end and only if requested.

## START HERE — clear initial task for the next session
1. Read `AGENTS.md` in full before touching anything. Then read this file (canonical) or `ledger/HANDOFF.md` (mirror). Ignore every other `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` file and every stale alias; the newest timestamped file at repo root is authoritative.
2. Determine whether a substantive task was supplied with this handoff.
   - If the only task is this handoff: re-confirm the clean tree and the three guards, report completion and stop.
   - If a different substantive task was supplied: proceed with that task after the baseline check below.
3. Baseline check before any dependent work:
   - Confirm `git status --short --branch`, current HEAD, and check `.verify_snapshot/ACTIVE.json` — if present, verify whether its pid is live before starting anything that writes `experiments/`.
   - Re-run the three pure-SHA-256 guards and record results verbatim (no numpy needed):
     ```
     PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_golden_baseline.py
     PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_goldens_clean.py
     PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_data_coverage.py
     ```
   - Provision dependencies first: system Python 3.12.3 has **no numpy**; use an isolated venv or `pip install -r requirements.txt`.
4. Only on explicit user request for verification: `SEED=42 python3 run_all_verification.py` (~8 min quick), `--extended` (~21 min, 26 drivers), or `--full` (~15 min, E042 n_sim=50 + 96-config grid). Recover with `SEED=42 python3 run_all_verification.py --restore-only` if interrupted. Never leave a run half-finished; never commit its output. `QUANT_RESEARCH_OFFLINE=1` is used by the suite; cache coverage is enforced.
5. Only on explicit user request for new research: pre-register first per `AGENTS.md`; sensitivity grids are "reported, not gated"; a config clearing grid gates needs a dedicated pre-registered confirmatory run with a full placebo before promotion.

## Initial Task for Next Session (if a substantive task is supplied)
Run the fast convention-robustness + golden-integrity check to confirm the baseline is intact before any work:

```bash
SEED=42 bash scripts/check.sh
# or
make check
```

This is a prerequisite gate — do not proceed to experiment runs until `check.sh` passes. Note: `check.sh` needs the dependency stack; system Python lacks numpy, so provision it first (e.g. `python3 -m venv .venv && . .venv/bin/activate && pip install -r requirements.txt`).

## Verification Commands
```bash
SEED=42 bash scripts/check.sh                    # fast (~seconds): goldens clean, golden baseline, data coverage, optimizer determinism
SEED=42 python3 run_all_verification.py           # quick (~8 min)
SEED=42 python3 run_all_verification.py --extended # ~21 min, 26 drivers, numeric_tol=1e-4
SEED=42 python3 run_all_verification.py --full     # ~15 min, E042 n_sim=50 + 96-config grid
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
9. Durability: timestamped file at repo root + `ledger/HANDOFF.md` / `kilo_handoff.md` mirrors + repointed generic aliases; no substantive change = no new handoff.

## Post-handoff working-tree state
This handoff is intentionally left uncommitted (no commit was requested). The tree will be dirty only by the new timestamped handoff file, the `ledger/HANDOFF.md` / `kilo_handoff.md` mirror copies, and repointed generic aliases; `experiments/`, `src/`, `scripts/`, and all tracked research artifacts are unchanged. Do not revert the aliases to force a clean tree; commit only if the user explicitly asks.

## Files to Know
- `AGENTS.md`
- `handoff_2026-12-30T08:51-40Z_INITIAL_TASK.md` (this file, authoritative)
- `ledger/HANDOFF.md` (mirror, identical)
- `kilo_handoff.md` (mirror, identical)
- `ledger/RESEARCH_LEDGER.md`
- `ledger/golden_baseline.json`
- `ledger/data_baseline.json`
- `scripts/check.sh`
- `scripts/repoint_handoff.py <new-handoff>` (repoint generic aliases; run from repo root; do **not** pass `--help` — it is treated as a filename)
- `run_all_verification.py`
- `scripts/check_golden_baseline.py`, `scripts/check_goldens_clean.py`, `scripts/check_data_coverage.py`

## Handoff instruction
Next agentic session: open `AGENTS.md`, then this file (or `ledger/HANDOFF.md`, identical). If the only task supplied is this handoff, re-confirm the clean tree and the three guards, report completion and stop; otherwise act on the user's substantive request. Update `ledger/HANDOFF.md` with any new open items before ending the session.

(End of file)
