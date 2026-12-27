# Durable Handoff — Initial Task for Next Agentic Work Session

**Timestamp (UTC):** 2026-12-27T15-39-20Z
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Branch/HEAD:** `main` at `b1cdfc3ee6fd895fb3da06a72d3df37984b7a9e4` (checkpoint commit), equal to `origin/main` (0 commits ahead/behind)
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Working tree:** clean before this handoff's writes; this handoff, its canonical copy at `ledger/HANDOFF.md`, and generic aliases are uncommitted (no commit was requested).
**No live verification:** `.verify_snapshot/` and `.verify_reports/` absent.

## Initial task for the next session (CLEAR)

This handoff was created at the user's explicit request: *"Leave a timestamped clear initial task message for the next agentic work session in a durable handoff."* There is **no new research or verification task**.

Read `AGENTS.md` in full, then this file. If the only task supplied is this handoff:

1. Re-confirm `git status --short --branch` and current HEAD (`b1cdfc3ee6fd895fb3da06a72d3df37984b7a9e4`); confirm `.verify_snapshot/` is absent (no run in progress).
2. Provision dependencies first (`pip install -r requirements.txt`; numpy/pandas/scipy/pyarrow/statsmodels/yfinance are NOT importable in system Python 3.12.3).
3. Re-run the three pure-SHA-256 guards and report verbatim:
   ```bash
   PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_golden_baseline.py
   PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_goldens_clean.py
   PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_data_coverage.py
   ```
4. Report that the handoff is current and **stop**. Do not create another handoff, run the verification suite, start new research, or invent work.

If a different substantive task is supplied: provision dependencies first, re-run the three guards, check for a live `.verify_snapshot/`, then execute that task. Before experiment or verification work, run `SEED=42 bash scripts/check.sh` (or `make check`) as a prerequisite gate.

**Loop warning:** this repository has a documented runaway handoff-refresh loop (ledger E652–E822). This file exists only because the user asked for it. Do not create a further handoff, rewrite `ledger/HANDOFF.md`, or add aliases as a substitute for doing the supplied task. If the only task is this handoff, stop after reporting.

## Baseline verified at handoff time (2026-12-27T15-39Z)

- HEAD `b1cdfc3e` equals `origin/main`; working tree clean before this handoff's writes. The prior handoff at `2026-12-27T15-38-14Z` referenced `56aa0097`; HEAD advanced to `b1cdfc3e` (a checkpoint commit). This file supersedes that one.
- The three pure-SHA-256 guards all pass (no numpy needed):
  - `check_golden_baseline.py` → ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT
  - `check_goldens_clean.py` → ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD
  - `check_data_coverage.py` → ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED
- `.verify_snapshot/ACTIVE.json`, `.verify_snapshot/`, and `.verify_reports/` absent (no run in progress).
- A `SEED=42 bash scripts/check.sh` run during this refresh emitted a transient stale-snapshot/progress warning from a concurrent run; after it finished, `git status` shows no `experiments/` or `data/` changes, `.verify_snapshot/`/`.verify_reports/` are absent, and the three guards pass.
- `experiments/*.json`, `ledger/golden_baseline.json`, `ledger/data_baseline.json`, and pinned `data/` inputs unchanged.
- Research phase CLOSED (E001–E043); surviving validated strategies are in `ledger/RESEARCH_LEDGER.md` (last entry E822). E042 is PARTIAL 4/5 (G2 β-constrained placebo z 2.11 < 3.0; market-neutral-total-portfolio line CLOSED), E042b REJECTED 4/5, E041 REJECTED 3/5. E049/E050 optimizer determinism is closed; E041/E042 ill-conditioned-QP drift is closed under exact KKT active-set enumeration. No open research task.
- This session created this durable handoff only; no code, experiments, ledger entries, baselines, or pinned data were modified. Tracked changes are limited to the canonical `ledger/HANDOFF.md` copy of this handoff and repointing generic handoff aliases to it (all uncommitted).

## Key invariants

1. Seed: always `SEED=42`.
2. Never leave verification half-finished — recover via `run_all_verification.py --restore-only` or `git checkout -- experiments/`.
3. Never commit driver verification output over canonical goldens (`experiments/*.json`).
4. Never re-pin `ledger/golden_baseline.json` or `ledger/data_baseline.json` to silence drift — re-pin only for a deliberate code change recorded in the ledger first (E050 precedent).
5. CI workflow `.github/workflows/verification-gate.yml` cannot be created by agents; a maintainer must create it via the GitHub UI from `.github/workflow-templates/verification-gate.yml`.
6. Security: never commit secrets/keys; never log secrets.
7. Closed — do not reopen: E049/E050 optimizer determinism; E041/E042 ill-conditioned-QP drift (~1-ulp).

## Key references

- `AGENTS.md` — commands, reproducibility, baseline/guard invariants
- `ledger/RESEARCH_LEDGER.md` — dispositions and open items (last entry E822)
- `ledger/HANDOFF.md` — canonical copy of this handoff (tracked; update in place on refresh)
- `ledger/golden_baseline.json`, `ledger/data_baseline.json` — pinned fingerprints
- `experiments/*.json` — canonical research artifacts
- `scripts/check.sh`, `scripts/repoint_handoff.py`, `run_all_verification.py`

## Supersession

This file supersedes `handoff_2026-12-27T15-38-14Z_INITIAL_TASK.md` and its copy at `ledger/HANDOFF.md` (both retained for history). The newest timestamped `handoff_*_INITIAL_TASK.md` at repo root is authoritative. This session created this durable handoff only; no code, experiments, ledger entries, baselines, or pinned data were modified.

## Verification commands

```bash
SEED=42 bash scripts/check.sh                 # fast guards (~seconds)
SEED=42 python3 run_all_verification.py       # quick (~8 min)
SEED=42 python3 run_all_verification.py --extended # ~21 min, 26 drivers
SEED=42 python3 run_all_verification.py --full      # ~15 min
SEED=42 python3 run_all_verification.py --restore-only   # recover interrupted run
```

## Handoff instruction

Next agentic session: open `AGENTS.md`, then this file. If the only task supplied is this handoff, re-confirm the clean tree, the current HEAD, and the three guards, report completion, and stop; otherwise act on the user's substantive request.