# INITIAL TASK — Handoff for Next Agent Session

**Timestamp (UTC): 2026-11-29T02:57:24Z**
**Repository:** Quantitative-Trading-Public-Research-Prompted
**Branch/HEAD:** `main` — `8ba60b7f16941327c92b9f86c8114e80f1fbe500` (== `origin/main`, `0 0` ahead/behind)
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Working Tree:** clean under `experiments/`, `data/`, `ledger/` (only ignored `__pycache__/*.pyc`). No `.verify_snapshot/`, no `.verify_reports/`.

> **Read this first.** This repo is in a documented runaway handoff-refresh loop
> (ledger E652–E778; the large majority of tracked files are handoff artifacts).
> Writing handoffs is **not** the deliverable. There is exactly one real, verified,
> outstanding defect (below). Do **not** manufacture another refresh entry as a
> substitute for fixing it. This file is bookkeeping; the work is not.

## The one real outstanding defect (verified live 2026-11-29T02:57:24Z, HEAD 8ba60b7f)

`SEED=42 python3 scripts/check_golden_baseline.py` **FAILS at HEAD** — 5 of 107
committed artifacts under `experiments/` differ from the SHA-256 pinned in
`ledger/golden_baseline.json`, while `scripts/check_goldens_clean.py` still PASSES
(working tree == HEAD). That combination means a `chore(kilo): checkpoint agent
session` commit captured verification-run output and replaced the canonical
baseline (the AGENTS.md failure mode; precedents `d6042b0`/`9f20def`, `1623923`,
`701ed78`). Same 5 files as E777/E778, still unrecovered:

- `experiments/cointegration_large_liquid.json` (pinned `a411825…4120e2`, actual `33a35b1…d402a6`)
- `experiments/dollar_neutral_lowbeta_large_liquid.json` (pinned `c657c3a…38b2aa3`, actual `d946bdd…4a67b6`)
- `experiments/e037_portfolio.json` (pinned `dcaeb79…d2d7adde7`, actual `4eedc52…d6834`)
- `experiments/e042_lead_config_confirmatory.json` (pinned `fa06eeb…f3c901921`, actual `71c0454…c79f951`)
- `experiments/pairs_large_liquid.json` (pinned `5ab3999…f64ac95d`, actual `07f258d…51b850b`)

**Verified recovery target: `c5038332`** — `git diff --name-only c5038332 HEAD --
experiments/` is *exactly* those 5 files, and each `c5038332` blob hashes to the
pinned SHA-256, so restoring them fully recovers the baseline:

```bash
git checkout c5038332 -- \
  experiments/cointegration_large_liquid.json \
  experiments/dollar_neutral_lowbeta_large_liquid.json \
  experiments/e037_portfolio.json \
  experiments/e042_lead_config_confirmatory.json \
  experiments/pairs_large_liquid.json
SEED=42 python3 scripts/check_golden_baseline.py   # must exit 0 / "ALL 107 ... MATCH"
```

Do **not** re-pin with `--update` to silence this — the committed golden is the
authoritative record (E050 precedent). Re-pin only for a *deliberate* code change
that alters a published number, recorded in the ledger first.

## CLEAR INITIAL TASK (priority order)

1. **Recover the baseline** from `c5038332` (commands above) and confirm
   `check_golden_baseline.py` exits 0. This is the only real work item. It modifies
   canonical artifacts, so it needs explicit user direction — surface it and ask
   rather than doing it unprompted.
2. **Provision deps if needed**: `pip install -r requirements.txt` and confirm
   `python3 -c "import numpy, pandas, scipy, pyarrow, statsmodels"`. (The three
   pure-Python guards above run without them.)
3. **Confirm no re-pin is warranted**: after recovery, re-run
   `check_golden_baseline.py`; if it passes, the E041/E042 tangency-QP drift
   (E049/E050) stays closed with **0 diffs** — do not re-pin.
4. **Optionally** run `SEED=42 bash scripts/check.sh` (or `make check`), and only
   if the user directs it, `SEED=42 python3 run_all_verification.py --extended`.
   Never leave a verification run half-finished; restore with
   `run_all_verification.py --restore-only` if interrupted.
5. **Propose — do not execute — a handoff-file cleanup.** The tree is dominated by
   handoff artifacts; deleting redundant `handoff_*` / `HANDOFF_*` files (keeping
   the canonical `current` / `initial_task` pointers and this latest file) is the
   highest-leverage real improvement, but it is a large destructive change that
   requires explicit approval. Draft the plan; wait.

## Do NOT

- Do not create another timestamped handoff as a substitute for the work above.
- Do not run `repoint_handoff.py`, create mirror directories, or invent new alias
  names (deliberate break of the E740–E778 mirror/repoint explosion).
- Do not re-pin baselines, run the full suite, or modify `experiments/` without
  explicit direction. Do not commit (left uncommitted pending direction).
- Do not re-open closed items (E049/E050 optimizer determinism + exact KKT
  enumeration; E041/E042 ill-conditioned QP drift — closed, 0 diffs).

## State verified this session (2026-11-29T02:57:24Z)

- HEAD `8ba60b7f` == origin/main (`git rev-list --left-right --count` = `0 0`).
- `git status --short experiments/ data/ ledger/` empty; `.verify_snapshot/` and
  `.verify_reports/` absent.
- `check_goldens_clean.py` PASS; `check_data_coverage.py` PASS (35 inputs);
  `check_golden_baseline.py` **FAIL (5 artifacts, above)**.
- Recovery target `c5038332` differs from HEAD on exactly those 5 files.

## Key constraints (from AGENTS.md)

- `experiments/*.json` are committed goldens — never commit verification output or
  leave a run half-finished.
- Golden baseline enforced by `scripts/check_golden_baseline.py` vs
  `ledger/golden_baseline.json`; data coverage by `scripts/check_data_coverage.py`
  vs `ledger/data_baseline.json`.
- Optimizer: validate on problem constraints, not solver exit status
  (`tests/test_portfolio_opt.py`, ledger E049/E050).
- Always `SEED=42`; close-to-close is the v1.2.3 primary convention.

*This handoff was created for the next agentic work session at 2026-11-29T02:57:24Z.*