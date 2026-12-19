# Durable Handoff — Initial Task Message

**Created:** 2026-12-19T20:46:30Z
**Session:** previous agentic work session
**Next session:** read this file first, then act on the task below.

## Initial task for next session

No specific code change was assigned in this session. The only completed action was writing this handoff file.

Suggested starting point for the next agentic work session: run the convention-robustness check to confirm the repo is in a clean, verifiable state before doing any research work:

```bash
SEED=42 bash scripts/check.sh
# or
make check
```

If `check.sh` passes, the working tree is consistent with the committed goldens and you can proceed with experiment drivers under `experiments/`.

## Key context

- Repo: quantitative-strategy research on 2014–2026 US equities, futures, macro data.
- Research phase complete (E001–E043); surviving strategies documented in `ledger/RESEARCH_LEDGER.md`.
- Canonical artifacts: `experiments/*.json` are committed goldens. Verification suite backs them up and restores them; never commit verification output.
- Primary convention: close-to-close (v1.2.3); overnight decomposition reported alongside.
- Offline mode: run drivers with `QUANT_RESEARCH_OFFLINE=1`; inputs must be pinned in `ledger/data_baseline.json`.
- Dependencies: `pip install -r requirements.txt` (numpy, pandas, scipy, pyarrow, statsmodels, yfinance); cvxpy optional.
- No separate linter; validate changed Python files with `python3 -m py_compile <file>`.
- CI gate template: `.github/workflow-templates/verification-gate.yml` (maintainer must create via GitHub UI; agents cannot).

## Verification commands (from AGENTS.md)

- Fast check: `SEED=42 bash scripts/check.sh` / `make check`
- Quick verify (~8 min): `SEED=42 python3 run_all_verification.py` / `make verify-quick`
- Extended: `SEED=42 python3 run_all_verification.py --extended` / `make verify-extended`
- Full: `SEED=42 python3 run_all_verification.py --full` / `make verify-full`
- Restore interrupted goldens: `SEED=42 python3 run_all_verification.py --restore-only`

## Notes / blockers

None recorded. If you pick up a real task, record findings here and update this file before the session ends.
