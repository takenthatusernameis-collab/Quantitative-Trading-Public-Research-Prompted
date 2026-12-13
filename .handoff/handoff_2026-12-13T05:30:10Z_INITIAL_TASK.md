# Initial Task for the Next Agentic Work Session

**Timestamp**: 2026-12-13T05:30:10Z (UTC; message time for this handoff request)
**Requested**: "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD at handoff**: `main` @ `6bd38e4b` ("chore(kilo): checkpoint agent session")
**Project**: Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. Research phase is **complete (E001–E043)**; surviving validated strategies are in `ledger/RESEARCH_LEDGER.md`.
**Supersedes**: `.handoff/handoff_2026-12-13T05:26:00Z_INITIAL_TASK.md` (kept intact). Identical copy: `ledger/HANDOFF.md`. Root stable aliases (`.handoff.md`, `CURRENT.md`, `current.md`, `HANDOFF`, `HANDOFF.md`, `CURRENT`, `INITIAL_TASK.md` — root-level symlinks formerly pointing at the 05:26:00 file) have been repointed to this file; `AGENT_HANDOFF.md` points here too. A further duplicate, `.handoff/handoff_2026-12-13T05:29:51Z_INITIAL_TASK.md`, also exists but was never pointed to by any alias — treat it as superseded clutter, kept intact.

> **Clutter warning — read before searching for handoffs:** this repo carries thousands of stale `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` files and mirror symlinks (root, `.handoff/`, `.kilo/handoff/`, `HANDOFFS/`, `handoff/`), many still pointing at much older handoffs. Ignore all of them. The authoritative handoff is this timestamped file (and its `ledger/HANDOFF.md` copy). Do **not** create more alias names or run repoint scripts.

## START HERE — paste-ready initial task

> Work in `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`.
>
> 1. Read `AGENTS.md` in full before touching anything. It is authoritative for commands, golden-file integrity, and reproducibility rules.
> 2. Establish a trustworthy baseline before doing substantive work:
>    - Confirm `git status` is clean (apart from this handoff's own changes) and note the current HEAD.
>    - If `python3 -c "import pandas"` fails (verified failing again at 2026-12-13T05:30Z), create/activate a venv and run `pip install -r requirements.txt` first. Do not draw conclusions from checks run without dependencies installed.
>    - Run `SEED=42 bash scripts/check.sh` and record the result verbatim (pass, or the exact failures).
> 3. Report the baseline status to the user. If no substantive task was given with this handoff, **stop there** — the research phase is complete; do not invent or launch new experiments on your own.
> 4. If a substantive task follows, any new experiment must be pre-registered (gates, falsification expectations, sensitivity grid) before execution, per `AGENTS.md`. Goalposts are never moved post-hoc.

## Observed state at handoff (verified 2026-12-13T05:30Z, do not treat as timeless)

- Working tree was **clean** at HEAD `6bd38e4b` on branch `main` before this handoff file was written (`git status --short` empty).
- `python3 -c "import pandas"` still fails in this environment (`ModuleNotFoundError: No module named 'pandas'`) — dependencies are not installed in system Python. Re-confirmed this session; therefore **no trustworthy `check.sh` result exists yet in this environment**.
- `data/panel.parquet` is absent from the working tree and not git-tracked (pinned in `ledger/data_baseline.json`); a driver needing it would fall back to a live download. Carried forward from the 05:26:00 handoff's `check.sh` run, which also reported `tests.test_data_coverage` erroring (3 errors / 13 tests) for the missing dependency.
- First job of the next session is therefore environment setup (START HERE step 2), then a re-run of `check.sh` for a trustworthy baseline. Do not re-pin any baseline to make errors disappear.

## Invariants — do not violate (see `AGENTS.md` for the full text)

- **Seed**: always `SEED=42` (walk-forward + placebo RNG).
- **Goldens**: `experiments/*.json` are the canonical committed artifacts (SHA-256 pinned in `ledger/golden_baseline.json`). The verification suite overwrites them while re-running and restores them after; never commit verification output. Recover an interrupted run with `SEED=42 python3 run_all_verification.py --restore-only`. Replacing a golden requires deliberate re-pinning (`python3 scripts/check_golden_baseline.py --update`) recorded in the ledger first — never as a side effect of a verification run.
- **Data**: offline reproduction is enforced (`QUANT_RESEARCH_OFFLINE=1` in the suite; pinned vintages in `ledger/data_baseline.json` / `data/vintages.json`, coverage checked by `scripts/check_data_coverage.py`). A cache miss silently becomes a live yfinance download, which is **not** bit-reproducible. To add a data input: commit the file and re-pin with `python3 scripts/check_data_coverage.py --update`.
- **Convention**: close-to-close is the v1.2.3 primary convention; overnight decomposition is reported alongside for every strategy.
- **Pre-registration**: every experiment driver carries a `pre_registered` block and a docstring with gates/falsification expectations before execution. Sensitivity grids are "reported, not gated"; a grid config that clears gates needs a dedicated pre-registered confirmatory run before promotion.
- **CI**: the GitHub workflow file (`.github/workflows/verification-gate.yml`) **cannot** be created by automated agents (token lacks `workflows` scope; the controller restores that directory). A maintainer must create it via the GitHub UI from `.github/workflow-templates/verification-gate.yml`. `make check` / `make verify*` are the local equivalents.

## Commands

```bash
# Fast offline check (~seconds): template validation, golden guards, unit tests
SEED=42 bash scripts/check.sh          # or: make check

# Quick verification (~8 min; 8 drivers + batch_run + validate + E042 n_sim=2)
SEED=42 python3 run_all_verification.py            # or: make verify-quick

# Extended verification (~21 min; +18 committed drivers, structural match)
SEED=42 python3 run_all_verification.py --extended # or: make verify-extended

# Full verification (~15 min; E042 n_sim=50 + 96-config sensitivity grid)
SEED=42 python3 run_all_verification.py --full     # or: make verify-full

# Recover golden artifacts after an interrupted suite run
SEED=42 python3 run_all_verification.py --restore-only
```

## "Done" criteria for the next session's baseline task

1. Dependencies import cleanly (`pandas`, `numpy`, `scipy`, `pyarrow`, `statsmodels`, `yfinance`) in an isolated venv.
2. `SEED=42 bash scripts/check.sh` run to completion and its outcome reported verbatim to the user — pass, or the exact failing steps.
3. `git status` clean apart from intended changes; `experiments/` goldens byte-identical to HEAD (golden guards pass). If `.pyc` noise appears from running checks, restore it (`git checkout -- <__pycache__ dirs>`) rather than committing it.
4. Any failure beyond missing dependencies / the missing `data/panel.parquet` input is **reported, not hidden**: no re-pinning, no `--update` flags, no hand-editing goldens or baselines to force green. Stop and surface it.
5. Only then proceed to the user's substantive task, if one was provided.
