# Initial Task for the Next Agentic Work Session

**Timestamp**: 2026-12-14T07:06:48Z (UTC; message time for this handoff request)
**Requested**: "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Working Directory**: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD at handoff**: `main` @ `f35803ec` ("chore(kilo): checkpoint agent session")
**Project**: Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. Research phase is **complete (E001–E043)**; surviving validated strategies are in `ledger/RESEARCH_LEDGER.md`.
**Supersedes**: `.handoff/handoff_2026-12-14T06:38:19Z_INITIAL_TASK.md` (kept intact). Identical copy: `ledger/HANDOFF.md`.

> **Clutter warning — read before searching for handoffs:** this repo carries thousands of stale `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` files and mirror symlinks. Ignore all of them. The authoritative handoff is this timestamped file (and its `ledger/HANDOFF.md` copy). Do **not** create more alias names or run repoint scripts.

## START HERE — paste-ready initial task

> Work in `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`.
>
> 1. Read `AGENTS.md` in full before touching anything. It is authoritative for commands, golden-file integrity, and reproducibility rules.
> 2. Establish a trustworthy baseline before doing substantive work:
>    - Confirm `git status` is clean (apart from this handoff's own alias repoint) and note the current HEAD.
>    - If `python3 -c "import pandas"` fails, create/activate a venv and run `pip install -r requirements.txt` first. Do not draw conclusions from checks run without dependencies installed.
>    - Run `SEED=42 bash scripts/check.sh` and record the result verbatim (pass, or the exact failures).
> 3. Report the baseline status to the user. If no substantive task was given with this handoff, **stop there** — the research phase is complete; do not invent or launch new experiments on your own.
> 4. If a substantive task follows, any new experiment must be pre-registered (gates, falsification expectations, sensitivity grid) before execution, per `AGENTS.md`. Goalposts are never moved post-hoc.

## Observed state at handoff (verified 2026-12-14T07:06Z, do not treat as timeless)

- Working tree was **clean** at HEAD `f35803ec` on branch `main` before this handoff file was written (`git status --short` empty).
- No substantive task was given with this handoff; the research phase is complete. The next session's first job is environment setup + a re-run of `check.sh` for a trustworthy baseline. Do not re-pin any baseline to make errors disappear.
- Dependencies still not installed in system Python (`ModuleNotFoundError: No module named 'pandas'`); environment setup is the first priority.

## Invariants — do not violate (see `AGENTS.md` for the full text)

- **Seed**: always `SEED=42` (walk-forward + placebo RNG).
- **Goldens**: `experiments/*.json` are the canonical committed artifacts (SHA-256 pinned in `ledger/golden_baseline.json`). Never commit verification output. Replacing a golden requires deliberate re-pinning recorded in the ledger first.
- **Data**: offline reproduction is enforced (`QUANT_RESEARCH_OFFLINE=1` in the suite; pinned vintages in `ledger/data_baseline.json` / `data/vintages.json`). A cache miss silently becomes a live yfinance download, which is **not** bit-reproducible.
- **Convention**: close-to-close is the v1.2.3 primary convention; overnight decomposition is reported alongside for every strategy.
- **Pre-registration**: every experiment driver carries a `pre_registered` block and a docstring with gates/falsification expectations before execution.
- **CI**: the GitHub workflow file cannot be created by automated agents; `make check` / `make verify*` are the local equivalents.
filePath: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted/.handoff/handoff_2026-12-14T07:06:48Z_INITIAL_TASK.md