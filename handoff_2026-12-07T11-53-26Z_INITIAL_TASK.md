# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-12-07T11:53:26Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `07bf5048` (checkpoint agent session); working tree clean

## Initial Task

Confirm reproducibility, not repair or invention. In order:

1. Confirm no active verification run (`.verify_snapshot/` absent; recover with `--restore-only` if live).
2. Provision deps: `python3 -m pip install -r requirements.txt`; confirm `python3 -c "import numpy, pandas"`.
3. Fast sanity: `SEED=42 bash scripts/check.sh` → expect PASS.
4. Reproducibility: `SEED=42 python3 run_all_verification.py` (quick ~8 min) or `--extended` (~21 min); expect 0 differences. Recover interrupted runs with `--restore-only`.
5. If clean, research is done (E001–E043); say so and stop. Do not invent experiments.
6. Only on explicit user request, open E044+ per conventions; never re-pin without a ledger entry.

## Constraints

- `experiments/*.json` are committed goldens; never re-pin to silence drift, never commit verification output, never leave a run half-finished.
- Always `SEED=42`. Close-to-close primary convention.
- Do not commit unless explicitly asked.
