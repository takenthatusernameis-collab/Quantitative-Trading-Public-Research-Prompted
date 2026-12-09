# Initial Task for the Next Agentic Work Session — 2026-12-09T22:48:40Z

**Created:** 2026-12-09T22:48:40Z (user message received 2026-12-09T22:44:19Z)
**Supersedes:** `.handoff/handoff_2026-12-09T22-40-15Z_INITIAL_TASK.md` and root
`handoff_2026-12-09T22-43-28Z_INITIAL_TASK.md` — all canonical pointers now target this file
(the 22:43 root file never repointed them, so `CURRENT.md` still led to 22:40).
**Repo root:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**State at handoff (re-verified live 22:45–22:48Z this session):** branch `main` @ `c80bd64d`,
== `origin/main` (0 ahead / 0 behind); research phase complete (E001–E043),
see `ledger/RESEARCH_LEDGER.md`. Note HEAD advances by the checkpoint commits that
carry these handoffs themselves — re-check with `git log --oneline -3`, don't chase the hash.

## Verified live state (not copied from older handoffs)

- `SEED=42 python3 scripts/check_golden_baseline.py` → **PASS** (107/107 pinned goldens match).
- `SEED=42 python3 scripts/check_goldens_clean.py` → **PASS** (working tree == HEAD).
- `SEED=42 python3 scripts/check_data_coverage.py` → **PASS** (35/35 pinned inputs
  present, tracked, unchanged). The `data/panel.parquet` failure reported at 22:40Z
  does **not** reproduce against the real tree via this guard.
- No `.verify_snapshot/` exists → no verification run is active or interrupted.
- `SEED=42 bash scripts/check.sh` → **exit 1 in this environment only**, because
  numpy/pandas are not installed here: 3 errors in `tests/test_data_coverage.py`
  (`ModuleNotFoundError: pandas` via `src/data.py`). All other steps passed; the
  `FAIL …` lines mid-output are expected negative test fixtures in temp dirs.
  → Provision deps first (step 2 below), then re-run; do not treat this as a code failure.
- Working tree dirty only with 12 tracked `__pycache__/*.pyc` modifications
  (scripts/, src/, tests/). Do not commit them; revert or ignore them.

## THE INITIAL TASK (do in order, then stop)

No research/code task was assigned when this handoff was requested — only this handoff.
So the next session confirms reproducibility, then takes its task from the user.
Do **not** re-pin artifacts, run any `--update` re-pin, overwrite goldens, or commit
verification output. Do not commit anything unless the user explicitly asks.

1. **Read `AGENTS.md` and this file.** AGENTS.md is the authoritative manual
   (commands, golden rules, reproducibility, data pinning).
2. **Provision the environment:** `python3 -m pip install -r requirements.txt`, then
   confirm `python3 -c "import numpy, pandas"`.
3. **Check tree sanity:** `git status --short --branch` — expect `main` vs `origin/main`;
   ignore/revert only the stray `__pycache__` changes. If `experiments/*.json` shows
   modified, do not commit: `SEED=42 python3 run_all_verification.py --restore-only`.
   Confirm `.verify_snapshot/` absent; if a live `ACTIVE.json` owner exists, recover
   with `--restore-only` — never delete a live snapshot.
4. **Fast check:** `SEED=42 bash scripts/check.sh` (or `make check`) → expect PASS now
   that deps are installed. Fix any golden mismatch before anything else.
5. **Confirm reproducibility:** `SEED=42 python3 run_all_verification.py` (quick, ~8 min)
   or `--extended` (~21 min, all 26 committed drivers) → expect **0 differences**
   (E041/E042 drift stays closed per ledger E049/E050).
6. **If clean, the research is genuinely done (E001–E043). Say so and stop.**
   Do not invent experiments to look busy.
7. **Propose (do not execute) a handoff-file cleanup:** the tree is ~97% handoff clutter
   (thousands of `handoff_*`/`HANDOFF_*` files + pointer/index clutter). Draft a
   removal/consolidation plan for approval. Do not run deletions unreviewed.
8. **Only if the user explicitly asks for new research:** open a new pre-registered
   experiment (E044+) — gates, falsification expectations, sensitivity grid written
   before execution; never re-pin a published number without a ledger entry first.

## Project in one paragraph

Independent, reproducible quantitative-strategy research on 2014–2026 US equities,
futures, and macro data. Pre-registered experiments (E001–E043), honest negative
results (REJECTED/PARTIAL recorded), multiple-testing discipline (sensitivity grids
reported, not gated; a grid winner needs a dedicated pre-registered confirmatory run
with a full placebo before promotion). Drivers: `experiments/run_e*.py`; canonical
committed artifacts: `experiments/*.json`; core code: `src/`.

## Commands

```bash
python3 -m pip install -r requirements.txt                  # deps missing in handoff env
SEED=42 bash scripts/check.sh                               # fast offline check (~seconds)
SEED=42 python3 scripts/check_golden_baseline.py            # 107 goldens vs SHA-256 pins
SEED=42 python3 scripts/check_goldens_clean.py              # working tree vs HEAD
SEED=42 python3 scripts/check_data_coverage.py              # 35 pinned data inputs
SEED=42 python3 run_all_verification.py                     # quick repro (~8 min)
SEED=42 python3 run_all_verification.py --extended          # all 26 drivers (~21 min)
SEED=42 python3 run_all_verification.py --full              # E042 n_sim=50 + 96-config grid
SEED=42 python3 run_all_verification.py --restore-only      # recover goldens if interrupted
```

After changing Python code: `python3 -m py_compile` on changed files, then the checks
above. No separate linter is configured.

## Hard rules (from AGENTS.md)

- **Goldens are canonical:** `experiments/*.json` committed artifacts are the
  authoritative record, not the latest re-run. Never leave a verification run
  half-finished, never commit verification output (repeat mistakes reverted:
  d6042b0, 1623923, 701ed78). Re-pin (`--update`) only for a deliberate,
  ledger-recorded code change that alters a published number, so the replacement
  is visible in the diff — never to silence drift.
- **Always `SEED=42`.** Close-to-close is the v1.2.3 primary convention; overnight
  decomposition reported alongside.
- **Data pinned & offline-verified:** every `data.download()` call site must resolve
  to a git-tracked, hash-pinned cache file (`ledger/data_baseline.json`); the suite
  runs with `QUANT_RESEARCH_OFFLINE=1` (yfinance is not bit-reproducible).
- **Optimizer determinism (E049/E050, closed — do not re-open):** `src/portfolio_opt.py`
  validates on problem constraints, never solver exit status; exact KKT active-set
  enumeration is the primary tangency solver. E041/E042 reproduce with 0 differences.
- **CI gate cannot be agent-created:** `.github/workflows/` is controller-restored and
  the token lacks `workflows` permission; template at
  `.github/workflow-templates/verification-gate.yml`, maintainer must create it via UI.

## Where things are

| What | Path |
|---|---|
| This handoff (canonical) | `.handoff/handoff_2026-12-09T22-48-40Z_INITIAL_TASK.md` |
| Canonical pointers (symlinks → this file) | `CURRENT.md`, `current.md`, `.handoff.md`, `HANDOFF.md`, `HANDOFF`, `handoff__INITIAL_TASK.md`, `.handoff/CURRENT.md` |
| Pointer files | `AGENT_HANDOFF.md`, `AGENTS_HANDOFF.md` (redirect here) |
| Project manual | `AGENTS.md` |
| Research record | `ledger/RESEARCH_LEDGER.md` |
| Golden / data pins | `ledger/golden_baseline.json` (107), `ledger/data_baseline.json` (35) |

Older timestamped handoffs are historical only — always follow `CURRENT.md` for the latest.

---

*Durable handoff for agentic session continuity. Clear first task: install deps,
`SEED=42 bash scripts/check.sh`, confirm reproducibility — then stop unless the user
assigns new research. No task beyond this handoff was pre-assigned.*
