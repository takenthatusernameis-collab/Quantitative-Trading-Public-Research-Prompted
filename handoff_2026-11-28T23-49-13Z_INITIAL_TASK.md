# INITIAL TASK — Handoff for Next Agentic Work Session

**Timestamp (UTC): 2026-11-28T23:49:13Z**
**Repository:** Quantitative-Trading-Public-Research-Prompted
**Branch/HEAD:** main — `43a5cc40f4acbcb53648846fb6418a683689a859` (== origin/main, `0 0`)
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Working Tree:** clean for `experiments/`, `data/`, `ledger/` (only untracked `src/__pycache__/*.pyc` bytecode). No `.verify_snapshot/`, no `.verify_reports/`.

---

## ⚠️ LEAD FINDING — GOLDEN BASELINE IS BROKEN AT HEAD (UNRESOLVED)

`SEED=42 python3 scripts/check_golden_baseline.py` **FAILS (exit 1)** at HEAD `43a5cc40`:
**5 of 107** committed artifacts under `experiments/` differ from the SHA-256 pinned in
`ledger/golden_baseline.json`, while `scripts/check_goldens_clean.py` still **PASSES**
(working tree == HEAD). That combination is the AGENTS.md failure mode: a
`chore(kilo): checkpoint agent session` commit captured verification-run output and
replaced the canonical baseline (precedents `d6042b0`/`9f20def`, `1623923`, `701ed78`).
First reported in ledger **E777** (2026-11-27T20:44:50Z); **still unfixed 22 checkpoint
commits later.**

Drifted artifacts (pinned → actual):
- `experiments/cointegration_large_liquid.json` — `a4118252…` → `33a35b18…`
- `experiments/dollar_neutral_lowbeta_large_liquid.json` — `c657c3af…` → `d946bdd6…`
- `experiments/e037_portfolio.json` — `dcaeb797…` → `4eedc526…`
- `experiments/e042_lead_config_confirmatory.json` — `fa06eeb8…` → `71c04548…`
- `experiments/pairs_large_liquid.json` — `5ab39998…` → `07f258de…`

### Verified recovery target: `c5038332` (2026-11-24 02:05:45Z)
Re-verified this session: `git show c5038332:experiments/<file> | sha256sum` reproduces
**all five pinned hashes exactly**, and `git diff --stat c5038332 HEAD -- experiments/`
shows **only those 5 files differ**. Therefore:

```bash
git checkout c5038332 -- experiments/     # restores the canonical baseline
SEED=42 python3 scripts/check_golden_baseline.py   # must print ALL 107 ... MATCH (exit 0)
```

Do **NOT** run `check_golden_baseline.py --update` to "silence" this — the committed
golden is authoritative (E050 precedent). Re-pin only for a *deliberate* code change that
alters a published number, recorded in the ledger first.

---

## CLEAR INITIAL TASK — prioritized real work (do this, not another handoff refresh)

1. **Recover the baseline** from `c5038332` (commands above) and confirm
   `check_golden_baseline.py` exits 0. This is the one concrete, verified, unfinished task.
2. **Provision dependencies**: `pip install -r requirements.txt` — this session (and E765–E777)
   could not import `numpy`/`pandas`, so the full suite was never runnable.
3. **Run `SEED=42 python3 run_all_verification.py --extended`** (~21 min) and confirm all 18
   extended drivers reproduce with 0 differences and that the E041/E042 tangency-QP drift
   stays **closed without re-pinning** (E050 exact KKT active-set enumeration).
4. **Only after 1–3**: refresh this handoff if the user asks again, and record a ledger entry.
   Do **not** manufacture an "E778-style" handoff refresh as a substitute for the work above.

Do **not** re-run the full suite before the baseline is recovered, and do not commit
verification output.

---

## State verified this session (2026-11-28T23:49Z)

- HEAD `43a5cc40` == origin/main (`git rev-list --left-right --count origin/main...HEAD` = `0 0`).
- 22 `chore(kilo): checkpoint agent session` commits since the previous handoff
  (`19869a95` → `43a5cc40`).
- `scripts/check_goldens_clean.py` → **PASS** (exit 0): ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD.
- `scripts/check_golden_baseline.py` → **FAIL** (exit 1): 5 artifacts differ (see above).
- `scripts/check_data_coverage.py` → **PASS**: ALL 35 PINNED DATA INPUTS PRESENT, TRACKED, UNCHANGED.
- `.verify_snapshot/` and `.verify_reports/` absent (no interrupted run to recover).
- Dependencies **NOT importable** (`numpy`/`pandas` → `ModuleNotFoundError`); run
  `pip install -r requirements.txt` before any verification.
- Research phase remains **closed** (E001–E043); surviving validated strategies are in
  `ledger/RESEARCH_LEDGER.md`. Handoff refreshes run through E777.

## Note on the handoff-file explosion (context, not a task)

This repo is in an E652–E777 **runaway handoff-refresh loop**: ~94% of git-tracked files
are `handoff`-prefixed (thousands of near-duplicate `HANDOFF_*` / `handoff_*` files, mirror
directories, and alias symlinks). This handoff deliberately **breaks that pattern**: it
creates exactly one timestamped file and repoints only the two generic "latest" aliases
in place — no new mirror directories, no new alias names, no `repoint_handoff.py` run.
A future session may *propose* (but not execute without user approval) a cleanup of the
redundant handoff files.

## Key Constraints (from AGENTS.md)

- `experiments/*.json` are committed goldens — verification backs them up and restores them;
  never commit verification output or leave a run half-finished (recover with
  `run_all_verification.py --restore-only` or `git checkout <good-commit> -- experiments/`).
- Golden baseline enforced by `scripts/check_golden_baseline.py` vs `ledger/golden_baseline.json`;
  data coverage by `scripts/check_data_coverage.py` vs `ledger/data_baseline.json`.
- Optimizer: validate on problem constraints, not solver exit status (`tests/test_portfolio_opt.py`,
  ledger E049/E050). E041/E042 ill-conditioned-QP drift is closed; do not re-pin to silence it.
- Always use `SEED=42`. Close-to-close is the v1.2.3 primary convention.

## First Steps (verify state)

```bash
git log -1 --format="%H"                         # expect 43a5cc40… == origin/main
git status --short experiments/ data/ ledger/    # expect empty
SEED=42 python3 scripts/check_golden_baseline.py # expect FAIL until step 1 recovery is done
pip install -r requirements.txt                  # deps missing this session
```