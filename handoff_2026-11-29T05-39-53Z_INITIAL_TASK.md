# Agentic Work Session Handoff

## Metadata
- Created: 2026-11-29T13:05:14Z
- Working directory: /home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted
- Repo: Quantitative-Trading-Public-Research-Prompted
- Branch: (check `git status` / `git branch --show-current`)

## Status at handoff
- No prior session context available — this is the initial task message.
- `AGENTS.md` documents the verification suite conventions and commands.
- Research phase complete (E001–E043); surviving strategies documented in `ledger/RESEARCH_LEDGER.md`.
- `experiments/*.json` are canonical committed golden artifacts — a verification run must never be left half-finished; restore with `SEED=42 python3 run_all_verification.py --restore-only` if interrupted.
- `data/` parquet cache is gitignored except pinned vintages; `QUANT_RESEARCH_OFFLINE=1` is used during verification.

## Initial task for next session
Run the fast convention-robustness check + template validation and confirm the tree is clean:

```
SEED=42 bash scripts/check.sh
```

If it passes, proceed to quick verification:

```
SEED=42 python3 run_all_verification.py --skip-slow
```

### Constraints / notes
- Always run verification with `SEED=42`.
- Never commit driver output under `experiments/`; restore goldens before committing after any verification run.
- `make check` / `make verify` / `make verify-full` are local equivalents.
- Compile changed Python files with `python3 -m py_compile` before committing.
- The CI workflow `.github/workflows/verification-gate.yml` cannot be created by automated agents; a maintainer must create it via the GitHub UI (template at `.github/workflow-templates/verification-gate.yml`).
