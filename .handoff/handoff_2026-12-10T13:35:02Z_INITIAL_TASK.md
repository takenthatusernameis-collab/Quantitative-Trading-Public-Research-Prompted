# INITIAL TASK — Next Agentic Work Session

**Timestamp**: 2026-12-10T13:35:02Z
**Task origin**: User message at 2026-12-10T13:35:02Z — *"Leave a timestamped clear initial task message for the next agentic work session in a durable handoff!"*
**Project**: Quantitative-Trading-Public-Research-Prompted
**Working directory**: `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**This file**: `.handoff/handoff_2026-12-10T13:35:02Z_INITIAL_TASK.md` (identical
copy at repo root: `2026-12-10T13-23-57Z_INITIAL_TASK.md`) — also reachable via
the durable pointers `CURRENT.md`, `CURRENT`, `current.md`, `.handoff.md`,
`HANDOFF`, `handoff__INITIAL_TASK.md`, `AGENT_HANDOFF.md`,
`AGENTS_HANDOFF.md` (root) and `.handoff/CURRENT.md`,
`.handoff/HANDOFF_CURRENT.md`, `.handoff/handoff_current.md`,
`.handoff/LATEST`, `.handoff/NEXT_HANDOFF.md` (all repointed to this file at
handoff time). Supersedes `handoff_2026-12-10T13:16:15Z_INITIAL_TASK.md`
(2026-12-10T13:16:15Z), which answered the identical request 7 minutes
earlier; the intervening change was only checkpoint commit `5d4f044b`.

---

## 1. Your first task (read this before doing anything else)

1. Read `AGENTS.md` in full — it is the authoritative commands/conventions document for this repo.
2. Read `ledger/RESEARCH_LEDGER.md` for the surviving validated strategies and their promotion status.
3. Run `git status` and note the starting state (see §3).
4. If `pandas` is not installed in your environment (it was not, in the
   session that wrote this handoff — see §3), run
   `pip install -r requirements.txt` first. Then run the fast offline check
   and report its result before starting any new work:
   ```bash
   SEED=42 bash scripts/check.sh        # or: make check
   ```
5. Then wait for / take the user's next instruction. **Do not invent a new experiment.**
   Research phase is complete (E001–E043); any new experiment must be
   pre-registered (gates, falsification expectations, sensitivity grid) *before*
   execution, per `AGENTS.md`. Goalposts are never moved post-hoc.

## 2. Repo in one paragraph

Independent, reproducible quantitative-strategy research on 2014–2026 US
equities, futures, and macro data. All experiments are pre-registered with
falsification expectations and promotion gates. Research phase complete
(E001–E043); surviving validated strategies are in `ledger/RESEARCH_LEDGER.md`.
Primary convention: close-to-close (v1.2.3), with overnight decomposition
reported alongside for every strategy. Always use `SEED=42`.

## 3. State at handoff time (2026-12-10T13:35:02Z)

- Branch: `main`; HEAD: `5d4f044b chore(kilo): checkpoint agent session`
  (recent history is a series of Kilo checkpoint commits).
- Working tree before this handoff: one pre-existing modified file,
  `M src/__pycache__/cache_keys.cpython-312.pyc` — a `.pyc` artifact, not a
  source change. Ignore it or restore it (`git checkout -- src/__pycache__/`);
  do not commit it as part of any real change.
- This handoff session made **no code, data, or `experiments/*.json` changes** —
  its only deliverables are this file (plus its root copy and the repointed
  CURRENT pointers). No verification suite was run, so no baseline changed.
- `SEED=42 bash scripts/check.sh` **was run** in this session (2026-12-10,
  `/usr/bin/python3` 3.12.3): it exited **1**, but every repo-integrity gate
  passed — `ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD`,
  `ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT`,
  `ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED`, committed
  JSON artifacts parse OK, and the schema/golden unit tests pass. The exit 1
  is purely environmental: `pandas` (and numpy/scipy) are **not installed**
  in this environment, so 3 tests in `tests/test_data_coverage.py` error with
  `ModuleNotFoundError: No module named 'pandas'` (Ran 13 tests, errors=3).
  The `FAIL ... data/panel.parquet` / tmp-dir lines after that are the
  expected-negative fixtures of those same tests, not real failures.
  → Next session: `pip install -r requirements.txt`, then re-run
  `scripts/check.sh` and expect a clean pass; do not treat the above as
  baseline corruption.

## 4. Commands (from `AGENTS.md`)

```bash
# Fast convention-robustness check + template validation (~seconds, offline)
SEED=42 bash scripts/check.sh            # or: make check

# Quick full verification (~8 min; 8 drivers + batch_run + validate + E042 n_sim=2)
SEED=42 python3 run_all_verification.py  # or: make verify-quick

# Extended verification (~21 min; quick + 18 more committed drivers, structural match)
SEED=42 python3 run_all_verification.py --extended   # or: make verify-extended

# Full verification (~15 min; E042 n_sim=50 + 96-config sensitivity grid)
SEED=42 python3 run_all_verification.py --full       # or: make verify-full

# Convention robustness only (reads JSONs, no writes)
SEED=42 python3 verify_convention_robustness.py      # or: make verify

# Recover golden artifacts after an interrupted verification run
SEED=42 python3 run_all_verification.py --restore-only

# Individual drivers, e.g.
SEED=42 python3 src/batch_run.py --universe large_liquid
SEED=42 python3 src/validate.py  --universe large_liquid
SEED=42 python3 experiments/run_e042.py --n-sim 50   # min-var confirmatory (PARTIAL)
```

Dependencies: `pip install -r requirements.txt` (numpy, pandas, scipy,
pyarrow, statsmodels, yfinance). `cvxpy`/`cvxopt` optional (optimizer falls
back to `scipy.optimize`). Data: cached parquet in `data/` (gitignored except
the pinned 2026-10-12 and 2026-10-11 vintages; see `data/vintages.json`).

## 5. Baseline integrity — read before running anything

`experiments/*.json` are the canonical research artifacts (the goldens). The
verification suite overwrites them while re-running drivers and restores them
afterwards, so **a verification run must never be left half-finished**:

- Backup lives in repo-local, gitignored `.verify_snapshot/` with an
  `ACTIVE.json` marker. A killed run stays recoverable.
- `scripts/check_goldens_clean.py` (in `check.sh`) fails if a tracked artifact
  differs from HEAD or a stale snapshot is pending.
- `scripts/check_golden_baseline.py` (in `check.sh`) compares every artifact
  against the SHA-256 fingerprints in `ledger/golden_baseline.json`. Re-pinning
  requires `--update` and puts the replacement in the diff — **never re-pin as
  a side effect of verification**; the committed golden is authoritative.
- Recovery from an interrupted run: `SEED=42 python3 run_all_verification.py --restore-only`
  (or `git checkout -- experiments/`).
- If `scripts/check.sh` reports a golden mismatch, fix it **before** committing.
  (History: captured verification output was accidentally committed and reverted
  several times — see `AGENTS.md`.)
- Cache coverage is enforced: `scripts/check_data_coverage.py` requires every
  `data.download()` input to be a git-tracked file pinned in
  `ledger/data_baseline.json`. The suite runs with `QUANT_RESEARCH_OFFLINE=1`;
  a missing cache entry fails hard instead of silently downloading.

## 6. Conventions that still bind any future work

- **Pre-registration**: every experiment driver has a `pre_registered` JSON
  block and a docstring stating gates/falsification/sensitivity grid *before*
  execution. Never move goalposts post-hoc.
- **Multiple testing**: sensitivity grids are "reported, not gated." A config
  clearing gates in a grid needs a dedicated pre-registered confirmatory run
  with a full placebo before promotion.
- **Negative results** are recorded honestly (REJECTED / PARTIAL) with evidence.
- **Extended verification** currently reproduces all 18 extended drivers with
  0 differences (measured 2026-11-23T05:17Z; see `AGENTS.md` reproducibility
  notes, incl. the E050 exact-KKT solver fix for E041/E042).
- **CI gate**: `.github/workflows/verification-gate.yml` cannot be created by
  automated agents (token lacks `workflows` permission; controller cleans the
  dir). The copyable template is at `.github/workflow-templates/verification-gate.yml`;
  a maintainer must create the real workflow via the GitHub UI. `make check`
  is the local equivalent.
- There is no separate linter; run `python3 -m py_compile` on changed files.

## 7. Acceptance criteria for the next session

- [ ] `AGENTS.md` and this handoff read; `git status` inspected.
- [ ] Dependencies installed if needed (`pip install -r requirements.txt`);
      `SEED=42 bash scripts/check.sh` run and its pass/fail reported verbatim.
- [ ] No `experiments/*.json` golden modified or re-pinned without a deliberate,
      ledger-recorded code change.
- [ ] Any interrupted verification run fully restored (`--restore-only`) before
      committing anything.
- [ ] New research, if directed by the user, starts with a pre-registered spec
      (gates + falsification + grid) recorded before execution.
