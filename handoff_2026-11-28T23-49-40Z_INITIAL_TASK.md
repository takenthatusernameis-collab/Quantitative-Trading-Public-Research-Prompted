# INITIAL TASK — durable handoff for the next agentic work session

**Timestamp:** 2026-11-28T23:49:40Z
**Repo HEAD:** `75add3eb739c816328cb40aebecaf85a85a5e5ae` (main)
**Author:** automated agent, written at the user's explicit request ("leave a timestamped clear initial task message").

---

## 0. Read this first — do NOT repeat this handoff

This repo is dominated by handoff artifacts. Writing another handoff is not work. If you catch yourself producing yet another handoff file instead of doing real work, stop and do item 1 in §2 instead.

## 1. State verified THIS session (2026-11-28T23:49:40Z)

- `HEAD = 75add3eb739c816328cb40aebecaf85a85a5e5ae`.
- `git diff --stat HEAD -- experiments/` empty; golden baseline clean relative to HEAD.
- `.verify_snapshot/` and `.verify_reports/` absent — no live/pending verification run.
- Working tree: only `src/__pycache__/cache_keys.cpython-312.pyc` build noise modified.
- Full verification suite NOT yet run in this session.

## 2. Prioritized REAL work (do these; none require inventing new research)

1. **Verify, then stop.** Run `SEED=42 python3 run_all_verification.py --extended` and report drift per-driver (numeric vs structural, worst multiple of tol from `.verify_reports/VERIFICATION_EXTENDED_SUMMARY.json`). Do not commit verification output. Last full measurement: 2026-11-23T05:17Z, all 18 extended drivers reproduce with 0 differences at numeric_tol=1e-4.
2. **E049 ill-conditioned tangency QP (E041/E042).** Confirm E050 exact active-set enumeration still yields bit-reproducible artifacts under the current environment; do not re-pin goldens to silence a tolerance violation (there is none).
3. **Repo hygiene (PROPOSE only, no execution without user sign-off).** ~8,391 of ~8,917 tracked files are handoff artifacts; propose consolidation, do not delete without sign-off.

## 3. Standing rules (from AGENTS.md)

- Seed always `SEED=42`.
- Golden files `experiments/*.json` are canonical; verification overwrites temporarily and restores. Never leave a run half-finished; recover via `--restore-only` or `git checkout -- experiments/`.
- Never commit verification output.
- Re-pinning a golden requires a deliberate code change recorded in the ledger first.
- Dependencies: `pip install -r requirements.txt` before verification (numpy, pandas, scipy, pyarrow, statsmodels, yfinance). cvxpy/cvxopt optional.
- Offline mode: `QUANT_RESEARCH_OFFLINE=1` enforced by the suite; missing cache entries fail hard.
- Guards: `scripts/check_goldens_clean.py`, `scripts/check_golden_baseline.py`, `scripts/check_data_coverage.py` are first-class steps in `scripts/check.sh`.