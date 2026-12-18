# INITIAL TASK — Durable Handoff for the Next Agentic Work Session

**Timestamp (UTC):** 2026-12-18T23:13:21Z
**Requested:** 2026-12-18T23:13:21Z — "Leave a timestamped clear initial task message for the next agentic work session in a durable handoff !"
**Repository:** `Quantitative-Trading-Public-Research-Prompted`
**Working directory:** `/home/runner/work/Quantitative-Trading-Public-Research-Prompted/Quantitative-Trading-Public-Research-Prompted`
**Branch / HEAD at handoff:** `main` @ `94a894d757ccd36e7845fb18aa0a153b33786527`, in sync with `origin/main` (0 ahead / 0 behind); working tree clean apart from `src/__pycache__/cache_keys.cpython-312.pyc` (restore noise, do not commit).
**Durable artifacts:** this canonical copy at `ledger/HANDOFF.md`; identical mirror at repo root `HANDOFF.md` (symlink -> `ledger/HANDOFF.md`).
**Supersedes:** `HANDOFF_NEXT_SESSION_2026-12-17T23-04-15Z.md` (its copy at `ledger/HANDOFF.md` until this write). All earlier handoffs kept intact.

> **Loop warning:** this repo has a documented runaway handoff-refresh loop
> (ledger E652–E821) — the same request repeatedly answered with another
> handoff instead of work. Ignore all stale `handoff_*` / `HANDOFF_*` /
> `*_INITIAL_TASK*` files and mirror symlinks. The only authoritative handoffs
> are this timestamped file and its identical copy at `ledger/HANDOFF.md`.
> The next session must **NOT** manufacture another refresh as a substitute
> for work: do the task below (or the user's task), report, and stop. Do not
> append another ledger handoff entry unless the user asks for bookkeeping.

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything (authoritative for
   commands, golden integrity, reproducibility). Then read
   `ledger/HANDOFF.md` (identical to this file); ignore every other handoff.
2. Establish a trustworthy baseline:
   - Confirm `git status --short --branch` shows `main...origin/main`, clean
     apart from this handoff's own changes. Note current HEAD — it moves via
     `chore(kilo): checkpoint agent session` commits; do not trust the hash
     above blindly.
   - Restore `src/__pycache__/cache_keys.cpython-312.pyc` noise (`git checkout
     -- src/__pycache__/...`) so the tree is clean apart from intended changes.
   - Confirm `.verify_snapshot/` and `.verify_reports/` are absent. If
     `.verify_snapshot/ACTIVE.json` exists, check whether its pid is live
     before deciding anything.
   - Provision dependencies in a venv first: numpy was **not** importable in
     system Python this session (`ModuleNotFoundError: No module named
     'numpy'`, Python 3.12.3), so `pip install -r requirements.txt` is
     required before any driver/`check.sh` run.
   - Re-run the three pure-SHA-256 guards and record results verbatim:
     `python3 scripts/check_golden_baseline.py`,
     `python3 scripts/check_goldens_clean.py`,
     `python3 scripts/check_data_coverage.py`.
   - Run `SEED=42 bash scripts/check.sh` (or `make check`); record outcome.
3. **Report the baseline status to the user and stop** if no substantive task
   accompanies this handoff. Research phase is complete (E001–E043; surviving
   validated strategies in `ledger/RESEARCH_LEDGER.md`). Do not invent or
   launch new experiments; do not run the full verification suite unprompted.
4. Only on explicit user request for verification:
   `SEED=42 python3 run_all_verification.py` (~8 min), `--extended`
   (~21 min), or `--full` (E042 `n_sim=50` + 96-config grid). If interrupted,
   recover with `SEED=42 python3 run_all_verification.py --restore-only`
   (or `git checkout -- experiments/`). Never leave a run half-finished and
   never commit its output.
5. Only on explicit user request for new research: pre-register first
   (gates, falsification expectations, sensitivity grid) per `AGENTS.md`;
   goalposts are never moved post-hoc. Sensitivity grids are reported, not gated.

## Invariants — do not violate (full text in `AGENTS.md`)

- **Seed:** always `SEED=42`. **Convention:** close-to-close primary
  (v1.2.3), overnight decomposition reported alongside.
- **Goldens:** `experiments/*.json` are canonical (SHA-256 pinned in
  `ledger/golden_baseline.json`). Never commit verification output; never
  re-pin as a side effect of a run (`--update` only for a deliberate,
  ledger-recorded change).
- **Closed — do not reopen:** E049/E050 optimizer determinism (exact KKT
  active-set enumeration in `src/portfolio_opt.py`) and the E041/E042
  ill-conditioned-QP drift. Artifacts reproduce with 0 differences; there is
  no tolerance violation to silence by re-pinning.
- **Data:** offline reproduction is enforced (`QUANT_RESEARCH_OFFLINE=1` in
  the suite; `scripts/check_data_coverage.py`). An unpinned input becomes a
  live yfinance download, which is not bit-reproducible.
- **CI:** `.github/workflows/verification-gate.yml` cannot be created by
  agents (token lacks `workflows` scope); a maintainer must create it from
  `.github/workflow-templates/verification-gate.yml` via the GitHub UI.

## "Done" criteria for the next session's baseline task

1. Dependencies import cleanly in an isolated venv.
2. The three guards and `SEED=42 bash scripts/check.sh` run to completion;
   outcome reported verbatim (pass, or exact failures).
3. `git status` clean apart from intended changes; `experiments/` goldens
   byte-identical to HEAD. Restore any `__pycache__` noise instead of
   committing it.
4. Any failure beyond missing dependencies / the missing `data/panel.parquet`
   input is **reported, not hidden** — no re-pinning, no `--update`, no
   editing goldens/baselines to force green. Stop and surface it.
5. Only then proceed to the user's substantive task, if one was provided.

## Provenance of this handoff

- Written at the user's explicit request received 2026-12-18T23:13:21Z in
  this session (this file timestamped 2026-12-18T23:13:21Z); state above was
  verified live in this session before writing.
- Changes made by this session: this canonical copy at `ledger/HANDOFF.md`
  (and root `HANDOFF.md` symlink to it). No new alias names, no new mirror
  directories, no ledger entry appended, no commit made (left for the
  checkpoint process / explicit direction).
