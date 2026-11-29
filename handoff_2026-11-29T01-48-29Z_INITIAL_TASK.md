# Agentic Work Session — Initial Task (durable handoff)

**Timestamp (UTC):** 2026-11-29T01:48:29Z
**Project:** Quantitative-Trading-Public-Research-Prompted
**Working Directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
**Branch / HEAD:** `main` — `bf0ac2f82818eecf0f68755731254e76686addd2`

## Initial Task

Leave a timestamped clear initial task message for the next agentic work session in a durable handoff.

## Verified state (2026-11-29T01:48:29Z)

- **HEAD** `bf0ac2f82818eecf0f68755731254e76686addd2` == `origin/main`; branch `main`.
- Working tree clean of tracked source except ignored `src/__pycache__/cache_keys.cpython-312.pyc`.

## Initial Task (do these in order, then stop)

1. Confirm baseline state with `SEED=42 python3 scripts/check_golden_baseline.py`.
2. If failures present, recover from `c5038332` per prior handoff; do not re-pin.
3. Provision deps if missing: `python3 -m pip install -r requirements.txt`.
4. Run fast sanity: `SEED=42 bash scripts/check.sh`.

## Key Constraints (from AGENTS.md)

- `experiments/*.json` are committed goldens; never re-pin to silence drift; never commit verification output.
- Always `SEED=42`. Close-to-close is the v1.2.3 primary convention.

*This handoff was created for the next agentic work session.*