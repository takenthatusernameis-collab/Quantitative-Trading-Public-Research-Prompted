# Durable Handoff — Initial Task Message

**Created:** 2026-12-17T07:21:10Z
**Working directory:** /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted

## Context

This is a quantitative-strategy research repository on 2014–2026 US equities, futures, and macro data (research phase complete: E001–E043). Surviving validated strategies are documented in `ledger/RESEARCH_LEDGER.md`. Experiment drivers live in `experiments/*.json` (committed golden artifacts).

## Status

- `src/portfolio_opt.py`: tangency QP validated on problem constraints, not solver exit status (E050 exact active-set enumeration fix landed). Bit-reproducible E041/E042 grid artifacts confirmed (0 differences measured 2026-11-23T05:17Z).
- `verify-quick` covers 8 drivers (E012, E023, E024 --merge, E027, E035, E037, E039, E042-lead).
- `verify-extended` covers remaining 18 committed drivers.

## Critical warnings (read before running anything)

1. **`experiments/*.json` are canonical research artifacts.** The verification suite backs them up to `.verify_snapshot/` and restores them afterwards — never leave a verification run half-finished.
2. `scripts/check_goldens_clean.py` fails if a tracked artifact under `experiments/` differs from HEAD or if a stale snapshot is pending. Recovery: `SEED=42 python3 run_all_verification.py --restore-only` or `git checkout -- experiments/`.
3. Never commit verification output into `experiments/` — a checkpoint commit that captures verification output silently replaces the canonical baseline.
4. `QUANT_RESEARCH_OFFLINE=1` is used during verification; all inputs must be pinned in `data/` and matched to `ledger/data_baseline.json`.

## No pending task assigned

No specific work was requested for the next session. When the next agentic session starts:

- Review `ledger/RESEARCH_LEDGER.md` for standing dispositions and any open items.
- If running verification, use `make check` / `make verify-quick` / `make verify-extended` / `make verify-full` with `SEED=42`.
- Restore goldens before committing (`run_all_verification.py --restore-only`).
- Do not re-pin goldens to "silence" tolerance violations; re-pinning requires ledger documentation first (E050 precedent).
