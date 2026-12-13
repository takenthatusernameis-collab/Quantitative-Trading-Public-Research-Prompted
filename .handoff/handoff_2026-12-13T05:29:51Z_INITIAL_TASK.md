# Initial Task for the Next Agentic Work Session

**Timestamp**: 2026-12-13T05:29:51Z (UTC; message time for this handoff request)
**Requested**: "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD at handoff**: `main` @ `5d4e912f` ("chore(kilo): checkpoint agent session")
**Project**: Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. Research phase is **complete (E001–E043)**; surviving validated strategies are in `ledger/RESEARCH_LEDGER.md`.

## START HERE — paste-ready initial task

> Work in `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`.
>
> 1. Read `AGENTS.md` in full before touching anything. It is authoritative for commands, golden-file integrity, and reproducibility rules.
> 2. Establish a trustworthy baseline before doing substantive work:
>    - Confirm `git status` is clean and note the current HEAD.
>    - If `python3 -c "import pandas"` fails (verified failing again at 2026-12-13T05:29Z), create/activate a venv and run `pip install -r requirements.txt` first. Do not draw conclusions from checks run without dependencies installed.
>    - Run `SEED=42 bash scripts/check.sh` and record the result verbatim (pass, or the exact failures).
> 3. Report the baseline status to the user. If no substantive task was given with this handoff, **stop there** — the research phase is complete; do not invent or launch new experiments on your own.
> 4. If a substantive task follows, any new experiment must be pre-registered (gates, falsification expectations, sensitivity grid) before execution, per `AGENTS.md`. Goalposts are never moved post-hoc.

## Observed state at handoff (verified 2026-12-13T05:29Z, do not treat as timeless)

- Working tree was **clean** at HEAD `5d4e912f` on branch `main` before this handoff file was written (`git status --short` empty).
- `python3 -c "import pandas"` still fails in this environment (`ModuleNotFoundError: No module named 'pandas'`) — dependencies are not installed in system Python. Therefore **no trustworthy `check.sh` result exists yet in this environment**.
- `data/panel.parquet` is absent from the working tree and not git-tracked (pinned in `ledger/data_baseline.json`); a driver needing it would fall back to a live download.
- First job of the next session is therefore environment setup (START HERE step 2), then a re-run of `check.sh` for a trustworthy baseline. Do not re-pin any baseline to make errors disappear.

## Invariants — do not violate (see `AGENTS.md` for the full text)

- **Seed**: always `SEED=42` (walk-forward + placebo RNG).
- **Goldens**: `experiments/*.json` are the canonical committed artifacts (SHA-256 pinned in `ledger/golden_baseline.json`). The verification suite overwrites them while re-running and restores them after; never commit verification output. Recover an interrupted run with `SEED=42 python3 run_all_verification.py --restore-only`. Replacing a golden requires deliberate re-pinning (`python3 scripts/check_golden_baseline.py --update`) recorded in the ledger first — never as a side effect of a verification run.
- **Data**: offline reproduction is enforced (`QUANT_RESEARCH_OFFLINE=1` in the suite; pinned vintages in `ledger/data_baseline.json` / `data/vintages.json`, coverage checked by `scripts/check_data_coverage.py`). A cache miss silently becomes a live yfinance download, which is **not** bit-reproducible. To add a data input: commit the file and re-pin with `python3 scripts/check_data_coverage.py --update`.
- **Convention**: close-to-close is the v1.2.3 primary convention; overnight decomposition is reported alongside for every strategy.
- **Pre-registration**: every experiment driver carries a `pre_registered` block and a docstring with gates/falsification expectations before execution. Sensitivity grids are "reported, not gated"; a grid config that clears gates needs a dedicated pre-registered confirmatory run before promotion.
- **CI**: the GitHub workflow file (`.github/workflows/verification-gate.yml`) **cannot** be created by automated agents (token lacks `workflows` scope; the controller restores that directory). A maintainer must create it via the GitHub UI from `.github/workflow-templates/verification-gate.yml`. `make check` / `make verify*` are the local equivalents.
" filePath="/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted/.handoff/handoff_2026-12-13T05:29:51Z_INITIAL_TASK.md