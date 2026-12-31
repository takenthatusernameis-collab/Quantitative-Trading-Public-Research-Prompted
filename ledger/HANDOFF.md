# Durable Handoff — Initial Task

## Timestamp
2026-12-31T23:30:53Z

## Context
Repository: `Quantitative-Trading-Public-Research-Prompted`
Working directory: `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`

Research phase complete (E001–E043). Surviving validated strategies documented in `ledger/RESEARCH_LEDGER.md`.

Baseline re-verified immediately before this handoff (2026-12-31T23:30:53Z):
- `check_golden_baseline.py`: ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT
- `check_goldens_clean.py`: ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD
- `check_data_coverage.py`: ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED

No `.verify_snapshot/` or `.verify_reports/` pending; HEAD `494af0e8` (`chore: capture completed workflow run diagnostics`). This handoff is intentionally left uncommitted with its `ledger/HANDOFF.md` mirror and repointed generic alias symlinks (609 symlinks); no research artifacts, `experiments/`, `src/`, or `scripts/` are modified. This handoff supersedes `handoff_2026-12-31T18-21-09Z_INITIAL_TASK.md`. All older handoff files are retained history — do not re-count, clean up, or "fix" them.

## Initial task for next session
If the only task supplied with this handoff is this handoff (no substantive work request):

1. Read `AGENTS.md` in full before touching anything, then this file (canonical) or `ledger/HANDOFF.md` (mirror). Ignore every other `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` file and every stale alias; the newest timestamped file at repo root is authoritative.
2. Confirm `git status --short --branch`, current HEAD, and that no live verification owns `.verify_snapshot/ACTIVE.json`.
3. Re-run the three pure-SHA guards and record results verbatim (no numpy needed):
   ```bash
   PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_golden_baseline.py
   PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_goldens_clean.py
   PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_data_coverage.py
   ```
4. Provision dependencies if needed — system Python 3.12.3 has **no numpy/pandas/scipy**:
   ```bash
   python3 -m venv .venv && . .venv/bin/activate && pip install -r requirements.txt
   ```
   Then run the fast gate:
   ```bash
   SEED=42 bash scripts/check.sh
   #   or
   make check
   ```
5. Report that the handoff was written and **stop**.

Do not create another handoff, append a ledger research entry, run the full verification suite, or invent work. If the user supplies a different substantive task, do that after the baseline check; if the user explicitly requests a new handoff, write one at the end and only then.

If a substantive task was supplied instead: proceed with that task after the baseline check below.

## Verification suite (only on explicit request for deeper validation)
Quick full verification (~8 min):
```bash
SEED=42 python3 run_all_verification.py
```
Extended (~21 min, 26 drivers):
```bash
SEED=42 python3 run_all_verification.py --extended
```
Full (~15 min, E042 n_sim=50 + 96-config grid):
```bash
SEED=42 python3 run_all_verification.py --full
```
Recover after interruption: `SEED=42 python3 run_all_verification.py --restore-only` (or `git checkout -- experiments/`).

## Critical constraints (read AGENTS.md fully before touching anything)
- `experiments/*.json` are canonical research artifacts. Verification overwrites them while re-running drivers and restores them afterwards — **never leave a verification run half-finished**.
- **Do not commit verification output** — if a run is interrupted, the working tree holds driver output instead of goldens. Restore before committing.
- Replacing an artifact requires re-pinning it (`python3 scripts/check_golden_baseline.py --update`), which puts the replacement in the diff. Never re-pin as a side effect of running the suite. The committed golden is authoritative; re-pinning only for a deliberate change, recorded in the ledger first.
- Data coverage is an enforced invariant: `scripts/check_data_coverage.py` resolves every `data.download()` call site statically and requires each cache file exists, is git-tracked, and matches the SHA-256 pinned in `ledger/data_baseline.json`. The suite re-executes every driver with `QUANT_RESEARCH_OFFLINE=1`.
- Lint/format: no separate linter; run `python3 -m py_compile` on changed files.
- Durability: timestamped file at repo root + `ledger/HANDOFF.md` mirror + repointed generic alias symlinks. No substantive change = no new handoff (but an explicit handoff request does warrant one).

## CI gate note
The intended CI gate (`.github/workflows/verification-gate.yml`) cannot be created by automated agents — a maintainer must create it via the GitHub UI. Template at `.github/workflow-templates/verification-gate.yml` with instructions in `VERIFICATION_GATE_TEMPLATE.md`.

## Dependencies
`pip install -r requirements.txt` (numpy, pandas, scipy, pyarrow, statsmodels, yfinance). cvxpy/cvxopt optional; portfolio optimizer falls back to scipy.optimize when absent. **System Python has no numpy/pandas/scipy** — provision an isolated venv before any driver, `check.sh`, or verification run.

## Relevant files
- `AGENTS.md` — project commands & conventions (read before acting)
- `ledger/RESEARCH_LEDGER.md` — surviving validated strategies
- `ledger/golden_baseline.json` — SHA-256 fingerprints of committed artifacts
- `ledger/data_baseline.json` — SHA-256 fingerprints of pinned data caches
- `scripts/check.sh` — convention-robustness check + template validation
- `scripts/check_goldens_clean.py` — working tree vs HEAD
- `scripts/check_golden_baseline.py` — artifacts vs pinned fingerprints
- `scripts/check_data_coverage.py` — data cache coverage invariant
- `run_all_verification.py` — full verification suite
- `experiments/*.json` — committed experiment artifacts (do not modify directly)
- `scripts/repoint_handoff.py <new-handoff>` — repoint generic aliases (run from repo root; do not pass `--help`, it is treated as a filename)
- `scripts/repair_broken_handoff.py <new-handoff>` — repair stale broken aliases

## Handoff instruction
Next agentic session: open `AGENTS.md`, then this file (or `ledger/HANDOFF.md`, identical). If the only task supplied is this handoff, re-confirm the clean tree and the three guards, provision deps if needed, run the fast check, report completion and stop; otherwise act on the user's substantive request, or write a new handoff if explicitly requested. Update `ledger/HANDOFF.md` with any new open items before ending the session. Do not manufacture another handoff as a substitute for work.

---

End of handoff. Next session: state your intended task, then begin.