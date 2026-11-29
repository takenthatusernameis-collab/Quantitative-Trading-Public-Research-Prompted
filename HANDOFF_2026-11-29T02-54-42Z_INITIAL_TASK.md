# INITIAL TASK — Handoff for Next Agent Session

**Timestamp (UTC): 2026-11-29T02:54:42Z**
**Repository:** Quantitative-Trading-Public-Research-Prompted
**Branch/HEAD:** main — `689ae1e3a9a42c83f19a47b816f9619ebc2633d9` (== origin/main, `0 0`)
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Working Tree:** clean for `experiments/`, `data/`, `ledger/` (only ignored `__pycache__/*.pyc`). No `.verify_snapshot/`, no `.verify_reports/`.

> **Read this first.** This repo is in a documented runaway handoff-refresh loop
> (ledger E652–E778; ~9,633 of 10,175 tracked files = ~94.7% are handoff
> artifacts). Writing handoffs is **not** the deliverable. There is exactly one
> real, verified, outstanding defect (below). Do **not** manufacture an E780-style
> refresh as a substitute for fixing it. This file is bookkeeping; the work is not.

## The one real outstanding defect (verified 2026-11-29T02:54:42Z)

`SEED=42 python3 scripts/check_golden_baseline.py` **FAILS at HEAD** — 5 of 107
committed artifacts under `experiments/` differ from the SHA-256 pinned in
`ledger/golden_baseline.json`, while `scripts/check_goldens_clean.py` still PASSES
(working tree == HEAD). That combination means a `chore(kilo): checkpoint agent
session` commit captured verification-run output and replaced the canonical
baseline (the AGENTS.md failure mode; precedents `d6042b0`/`9f20def`, `1623923`,
`701ed78`). Same 5 files as E777/E778, still unrecovered:

- `experiments/cointegration_large_liquid.json`
- `experiments/dollar_neutral_lowbeta_large_liquid.json`
- `experiments/e037_portfolio.json`
- `experiments/e042_lead_config_confirmatory.json`
- `experiments/pairs_large_liquid.json`

**Verified recovery target: `c5038332`** — `git diff --name-only c5038332 HEAD --
experiments/` is *exactly* those 5 files, so restoring them fully recovers the
baseline:

```bash
git checkout c5038332 -- \
  experiments/cointegration_large_liquid.json \
  experiments/dollar_neutral_lowbeta_large_liquid.json \
  experiments/e037_portfolio.json \
  experiments/e042_lead_config_confirmatory.json \
  experiments/pairs_large_liquid.json
SEED=42 python3 scripts/check_golden_baseline.py   # must exit 0
```

Do **not** re-pin with `--update` to silence this — the committed golden is the
authoritative record (E050 precedent). Re-pin only for a *deliberate* code change
that alters a published number, recorded in the ledger first.

## CLEAR INITIAL TASK (priority order)

1. **Recover the baseline** from `c5038332` (commands above) and confirm
   `check_golden_baseline.py` exits 0. This is the only real work item. It
   modifies canonical artifacts, so it needs explicit user direction — do not do
   it unprompted if that direction is absent; surface it and ask.
2. **Provision deps** if needed: `pip install -r requirements.txt` (numpy/pandas
   were not importable in recent sessions; the three pure-Python guards above run
   without them).
3. **Confirm no re-pin is warranted**: re-run `check_golden_baseline.py`; if it
   passes after recovery, the E041/E042 tangency-QP drift (E049/E050) stays closed
   with **0 diffs** — do not re-pin.
4. **Optionally** run `SEED=42 python3 run_all_verification.py --extended` (or
   `SEED=42 bash scripts/check.sh` / `make check`) only if the user directs it.
   Never leave a verification run half-finished; restore with
   `run_all_verification.py --restore-only` if interrupted.
5. **Propose — do not execute — a handoff-file cleanup.** ~94.7% of the tracked
   tree is handoff artifacts. A cleanup (deleting redundant `handoff_*` /
   `HANDOFF_*` files, keeping the canonical `current`/`initial_task` pointers and
   this latest file) is the highest-leverage real improvement, but it is a large
   destructive change that requires explicit approval. Draft the plan; wait.

## Do NOT

- Do not create another timestamped handoff as a substitute for the work above.
- Do not run `repoint_handoff.py`, create mirror directories, or invent new alias
  names (deliberate break of the E740–E778 mirror/repoint explosion). Only the
  small canonical `current` / `initial_task` symlinks were repointed in place.
- Do not re-pin baselines, run the full suite, or modify `experiments/` without
  explicit direction. Do not commit (left uncommitted pending direction).
- Do not re-open closed items (E049/E050 optimizer determinism + exact KKT
  enumeration; E041/E042 ill-conditioned QP drift — closed, 0 diffs).

## State verified this session (2026-11-29T02:54:42Z)

- HEAD `689ae1e3` == origin/main (`git rev-list --left-right --count` = `0 0`).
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