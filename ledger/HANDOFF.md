# Initial Task for the Next Agentic Work Session

**Timestamp**: 2026-12-14T07:08:23Z (UTC)
**Requested**: 2026-12-14T07:07:47Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Working directory**: `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Branch / HEAD at handoff**: `main` @ `1affb5211219656b621909435fad519123b47af3` == `origin/main`
**Project**: Independent reproducible quantitative-strategy research on 2014–2026 US equities, futures, and macro data. Research phase is **complete (E001–E043)**; surviving validated strategies are in `ledger/RESEARCH_LEDGER.md`.
**Supersedes**: `handoff_2026-12-14T07:07:07Z_INITIAL_TASK.md` (kept intact in `.handoff/`). Identical canonical copy: `ledger/HANDOFF.md`.

> **Clutter warning — read first:** this repo carries thousands of stale `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` files and mirror symlinks (many dangling). Ignore all of them. The authoritative handoff is this timestamped file and its identical copy at `ledger/HANDOFF.md`. Do **not** create new alias names, mirror dirs, or repoint scripts, and do not manufacture another handoff-refresh entry as a substitute for work.

## START HERE — paste-ready initial task

> Work in `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`.
>
> 1. Read `AGENTS.md` in full before touching anything. It is authoritative for commands, golden-file integrity, and reproducibility rules.
> 2. Confirm `git status` is clean apart from this handoff's own changes, and note the current HEAD.
> 3. If `python3 -c "import numpy"` fails, create/activate a venv and run `pip install -r requirements.txt` first. Do not draw conclusions from dep-less checks (`scripts/check.sh` needs numpy/pandas).
> 4. Run the pure guards, then `SEED=42 bash scripts/check.sh`; record results verbatim.
> 5. Report the baseline status to the user. If no substantive task accompanies this handoff, **stop there** — research is complete; do not invent or launch new experiments.
> 6. If a substantive task follows, any new experiment must be pre-registered (gates, falsification expectations, sensitivity grid) before execution, per `AGENTS.md`. Goalposts are never moved post-hoc.

## Observed state at handoff (verified 2026-12-14T07:08Z — re-verify, do not treat as timeless)

- Working tree clean at HEAD `1affb521` (= `origin/main`) before this handoff was written; `.verify_snapshot/` and `.verify_reports/` absent.
- **Baseline CLEAN, re-confirmed first-hand this session** (`PYTHONDONTWRITEBYTECODE=1`, no numpy needed): `check_golden_baseline.py` → ALL 107 PINNED GOLDEN ARTIFACTS MATCH; `check_goldens_clean.py` → ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD; `check_data_coverage.py` → ALL 35 PINNED DATA INPUTS PRESENT, TRACKED AND UNCHANGED; `git diff HEAD -- experiments/ data/` empty.
- Dependencies NOT importable in system Python this session (`numpy` → `ModuleNotFoundError`); provisioning is the next session's first step before `check.sh`.
- No substantive task was given with this handoff, and no new research was performed here.

## Invariants — do not violate (full text in `AGENTS.md`)

- **Seed**: always `SEED=42`.
- **Goldens**: `experiments/*.json` are canonical, SHA-256-pinned in `ledger/golden_baseline.json`. Never commit verification output; never re-pin to silence a mismatch — restore with `SEED=42 python3 run_all_verification.py --restore-only` / `git checkout -- experiments/` instead.
- **Data**: offline reproduction enforced (`QUANT_RESEARCH_OFFLINE=1`; pinned vintages). A cache miss becomes a non-bit-reproducible live yfinance download.
- **Convention**: close-to-close primary (v1.2.3); overnight decomposition reported alongside.
- **CI**: workflow file cannot be created by automated agents; `make check` / `make verify*` are the local equivalents.
