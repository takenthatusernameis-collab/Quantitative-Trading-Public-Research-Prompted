# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-12-01T02:31:53Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `d1deb359` (== `origin/main`)
**Working tree:** clean for `experiments/`, `data/`, `ledger/`.

## TL;DR — the real state

- **Baseline: CLEAN.** `check_golden_baseline.py` PASS (107/107), `check_goldens_clean.py` PASS, `check_data_coverage.py` PASS (35/35).
- **No active verification run** (`.verify_snapshot/` absent).
- **Dependencies are NOT installed here** — run `python3 -m pip install -r requirements.txt` first.
- **Research phase complete (E001–E043).** No open research items. Authoritative dispositions: `ledger/RESEARCH_LEDGER.md`.
- **Tree is ~94.9% handoff artifacts** (runaway refresh loop). Do not add to it.

## Initial Task (run in order, then stop)

Do not re-pin artifacts, run `check_golden_baseline.py --update`, overwrite goldens, or write another handoff as a side effect. Do not commit unless explicitly asked.

1. Confirm no active verification run (`.verify_snapshot/` absent).
2. Provision deps — `python3 -m pip install -r requirements.txt`.
3. Re-confirm clean baseline — `SEED=42 python3 scripts/check_golden_baseline.py`, `check_goldens_clean.py`, `check_data_coverage.py`.
4. Fast sanity check — `SEED=42 bash scripts/check.sh`.
5. Run real verification — `SEED=42 python3 run_all_verification.py --extended` (~21 min). Confirm E041/E042 tangency-QP drift stays closed (0 diffs) without re-pinning.
6. If clean, research is done (E001–E043). Say so and stop.
7. Propose (do not execute) a handoff-file cleanup plan. Do not run deletion unreviewed.
8. Only if user explicitly asks for new research: open pre-registered experiment (E044+) per conventions.

## Do NOT do

- Do not manufacture another handoff refresh as a substitute for real work.
- Do not re-pin artifacts to silence drift; do not commit verification output; do not leave a run half-finished.
- Do not re-open closed items (E049/E050, E041/E042).

## Quick Start Commands

```bash
python3 -m pip install -r requirements.txt
SEED=42 python3 scripts/check_golden_baseline.py
SEED=42 python3 scripts/check_goldens_clean.py
SEED=42 python3 scripts/check_data_coverage.py
SEED=42 bash scripts/check.sh
SEED=42 python3 run_all_verification.py --extended
SEED=42 python3 run_all_verification.py --restore-only
```

*This handoff was created for the next agentic work session at 2026-12-01T02:31:53Z.*
