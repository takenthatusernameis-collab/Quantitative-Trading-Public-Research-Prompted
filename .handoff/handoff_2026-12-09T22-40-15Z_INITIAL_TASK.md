# Initial Task for the Next Agentic Work Session — 2026-12-09T22:40:15Z

**Created:** 2026-12-09T22:40:15Z (user message received 2026-12-09T22:38:15Z)
**Supersedes:** `.handoff/handoff_2026-12-09T22-32-41Z_INITIAL_TASK.md` and
`.handoff/handoff_2026-12-09T22-27-25Z_INITIAL_TASK.md` (all canonical pointers now target this file)
**Repo root:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**State at handoff:** branch `main` @ `91c2af18`, tracking `origin/main`; research phase
complete (E001–E043), see `ledger/RESEARCH_LEDGER.md`. One pre-existing dirty file unrelated
to this handoff: `src/__pycache__/cache_keys.cpython-312.pyc` — do not commit it.
**Known issue at handoff time:** a trial `SEED=42 bash scripts/check.sh` during this
session FAILED at the data-coverage step on `data/panel.parquet` (gitignored via
`.gitignore: data/*.parquet`, not git-tracked, local fingerprint ≠ pinned
`320e00e7…`). This is pre-existing and unrelated to this docs-only handoff — investigate
why the panel is untracked/hash-mismatched before re-pinning anything
(`scripts/check_data_coverage.py --update` only after a ledger-recorded decision).

---

## THE INITIAL TASK (first thing the next session must do)

No research/code task was assigned in the session that created this handoff — its only
request was this handoff itself. So the next session starts with workspace verification,
then takes its task from the user or the ledger. In order:

1. **Read `AGENTS.md` and this file.** AGENTS.md is the authoritative project manual
   (commands, golden-baseline rules, reproducibility, data pinning).
2. **Check the tree is clean/sane:** `git status --short --branch`. Expect branch `main`
   tracking `origin/main`. Ignore/revert the stray `__pycache__` change noted above; if
   `experiments/*.json` shows as modified, do **not** commit it — recover per the golden
   rules below (`SEED=42 python3 run_all_verification.py --restore-only`).
3. **Run the fast integrity check:** `SEED=42 bash scripts/check.sh` (or `make check`).
   Offline, ~seconds. It includes golden-clean and golden-baseline guards plus template
   validation. If it reports a golden mismatch, fix that before anything else.
4. **Then get the real task:** from the user's first message in the new session; if none,
   work from `ledger/RESEARCH_LEDGER.md` (surviving/validated strategies and open items).
   Do not invent a new experiment: any new strategy work must be pre-registered first
   (gates, falsification expectations, sensitivity grid written before execution).

## Project in one paragraph

Independent, reproducible quantitative-strategy research on 2014–2026 US equities,
futures, and macro data. Pre-registered experiments (E001–E043), honest negative results
(REJECTED/PARTIAL recorded), multiple-testing discipline (sensitivity grids are reported,
not gated; a grid winner needs a dedicated pre-registered confirmatory run with a full
placebo before promotion). Drivers live in `experiments/run_e*.py`, outputs are the
canonical committed artifacts `experiments/*.json`, core code in `src/`.

## Commands

```bash
# Fast check (~seconds, offline): convention robustness + golden guards + template validation
SEED=42 bash scripts/check.sh            # or: make check

# Convention robustness only (reads JSONs, no writes)
SEED=42 python3 verify_convention_robustness.py   # or: make verify

# Quick verification (~8 min: 8 drivers + batch/validate + E042 n_sim=2)
SEED=42 python3 run_all_verification.py  # or: make verify-quick

# Extended (~21 min: quick + 18 more drivers, structural match vs goldens)
SEED=42 python3 run_all_verification.py --extended   # or: make verify-extended

# Full (~15 min: E042 n_sim=50 + 96-config grid)
SEED=42 python3 run_all_verification.py --full       # or: make verify-full

# Recover goldens after an interrupted verification run
SEED=42 python3 run_all_verification.py --restore-only
```

After changing Python code: `python3 -m py_compile` on changed files, then the checks above.
There is no separate linter configured.

## Hard rules (from AGENTS.md — do not relearn these the hard way)

- **Golden baseline:** `experiments/*.json` are canonical. Verification runs overwrite and
  then restore them, so **never leave a verification run half-finished** and never commit
  verification output (this mistake was made and reverted repeatedly: d6042b0, 1623923,
  701ed78). `scripts/check_goldens_clean.py` (vs HEAD) and
  `scripts/check_golden_baseline.py` (vs SHA-256 pins in `ledger/golden_baseline.json`)
  guard this. Re-pinning (`check_golden_baseline.py --update`) only for a deliberate,
  ledger-recorded code change that alters a published number — never to silence a run.
- **Always `SEED=42`.** Close-to-close is the v1.2.3 primary convention; overnight
  decomposition is always reported alongside.
- **Data is pinned and offline-verified:** cached parquet in `data/` (pinned 2026-10-12
  and 2026-10-11 vintages; E029 fundamentals in `data/fundamentals/`). Every `data.download()`
  call site must resolve to a git-tracked, hash-pinned cache file
  (`scripts/check_data_coverage.py`); the suite runs drivers with `QUANT_RESEARCH_OFFLINE=1`,
  so an unpinned input fails hard instead of silently downloading (yfinance is not
  bit-reproducible).
- **Optimizer determinism:** `src/portfolio_opt.py` validates solver answers on the problem
  constraints, never solver exit status (ledger E049/E050); exact KKT active-set enumeration
  is the primary tangency solver. Do not re-pin E041/E042 artifacts to chase drift.
- **CI gate cannot be agent-created:** `.github/workflows/` is restored/cleaned by the
  controller and the token lacks workflows permission. The copyable template is at
  `.github/workflow-templates/verification-gate.yml` — a maintainer must create the real
  workflow via the GitHub UI. `make check` is the local equivalent.

## Where things are

| What | Path |
|---|---|
| This handoff (canonical) | `.handoff/handoff_2026-12-09T22-40-15Z_INITIAL_TASK.md` |
| Canonical pointers (symlinks → this file) | `CURRENT.md`, `current.md`, `.handoff.md`, `HANDOFF.md`, `handoff__INITIAL_TASK.md`, `.handoff/CURRENT.md`, `HANDOFF` |
| Pointer files | `AGENT_HANDOFF.md`, `AGENTS_HANDOFF.md` (redirect here) |
| Project manual | `AGENTS.md` |
| Research record / next-task source | `ledger/RESEARCH_LEDGER.md` |
| Golden pins / data pins | `ledger/golden_baseline.json`, `ledger/data_baseline.json` |

Older timestamped handoffs in the repo root and `.handoff/` are historical only — always
follow `CURRENT.md` for the latest.

---

*Durable handoff for agentic session continuity. Clear first task: verify the workspace
(`SEED=42 bash scripts/check.sh`), then take the assigned task — no task was pre-assigned.*
