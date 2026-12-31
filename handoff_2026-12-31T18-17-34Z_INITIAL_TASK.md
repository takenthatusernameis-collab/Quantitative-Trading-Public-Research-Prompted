# Agentic Work Session Handoff

**Created:** 2026-12-31T18-17-34Z
**Branch:** `main`
**HEAD:** `39737bd3` (`chore(kilo): checkpoint agent session`)
**Working tree:** clean before this handoff; this new timestamped handoff
(plus its `ledger/HANDOFF.md` mirror and repointed generic alias symlinks) is
the only expected change (uncommitted; the checkpoint controller commits it at
its next checkpoint). No tracked research artifacts changed.
**No live verification** (`.verify_snapshot/`, `.verify_reports/` absent).

This handoff supersedes `handoff_2026-12-31T18-16-01Z_INITIAL_TASK.md`, which
is now committed in `39737bd3`. All older handoff files are retained history;
do not re-count, clean up, or "fix" them.

## Project state

Independent reproducible quantitative-strategy research (2014–2026 US equities,
futures, macro). **Research phase complete (E001–E043).** Surviving validated
strategies are documented in `ledger/RESEARCH_LEDGER.md`. Canonical research
artifacts live under `experiments/*.json`.

Baseline re-verified immediately before this handoff (2026-12-31T18-16-56Z),
with system Python:

- `check_golden_baseline.py`: ALL 107 PINNED GOLDEN ARTIFACTS MATCH THE BASELINE FINGERPRINT
- `check_goldens_clean.py`: ALL COMMITTED GOLDEN ARTIFACTS MATCH HEAD
- `check_data_coverage.py`: ALL 35 PINNED DATA INPUTS ARE PRESENT, TRACKED AND UNCHANGED

**Dependency note:** system Python 3.12.3 has **no numpy/pandas/scipy**.
Provision an isolated venv (`python3 -m venv .venv && . .venv/bin/activate && pip install -r requirements.txt`) before any driver, `check.sh`, or verification run.

## STOP CONDITION — read before doing anything

If the only task supplied to the next session is this handoff (no substantive work
request and no explicit request to write another handoff):

1. Confirm `git status --short --branch` and the three guards above still pass.
2. Run `SEED=42 bash scripts/check.sh` with dependencies provisioned (the fast
   convention-robustness + template validation gate), or `make check`.
3. Report that the handoff was written and **stop**.

Do not create another handoff, append a ledger research entry, run the full
verification suite, or invent work. If the user supplies a different substantive
task, do that instead after the baseline check; if the user explicitly requests a
new handoff, write one at the end and only then.

## START HERE — clear initial task for the next session

1. Read `AGENTS.md` in full before touching anything. Then read this file
   (canonical) or `ledger/HANDOFF.md` (mirror). Ignore every other
   `handoff_*` / `HANDOFF_*` / `*_INITIAL_TASK*` file and every stale alias; the
   newest timestamped lowercase file at repo root is authoritative.
2. Determine whether a substantive task was supplied with this handoff.
   - If the only task is this handoff: re-confirm the clean tree and the three
     guards, run the fast check, report completion and stop.
   - If a different substantive task was supplied: proceed with that task after
     the baseline check below.
3. Baseline check before any dependent work:
   - Confirm `git status --short --branch` and current HEAD; check
     `.verify_snapshot/ACTIVE.json` — if present, verify whether its pid is live
     before starting anything that writes `experiments/`.
   - Re-run the three pure-SHA-256 guards and record results verbatim (no numpy
     needed):
     ```
     PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_golden_baseline.py
     PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_goldens_clean.py
     PYTHONDONTWRITEBYTECODE=1 python3 scripts/check_data_coverage.py
     ```
4. Only on explicit user request for verification: `SEED=42 python3
   run_all_verification.py` (~8 min quick), `--extended` (~21 min, 26 drivers),
   or `--full` (~15 min, E042 n_sim=50 + 96-config grid). Recover with
   `SEED=42 python3 run_all_verification.py --restore-only` if interrupted.
   Never leave a run half-finished; never commit its output.
5. Only on explicit user request for new research: pre-register first per
   `AGENTS.md`; sensitivity grids are "reported, not gated"; a config clearing
   grid gates needs a dedicated pre-registered confirmatory run with a full
   placebo before promotion.

## Baseline integrity (read AGENTS.md fully before touching experiments/)

- `experiments/*.json` are canonical artifacts; verification overwrites them then
  restores them. Never commit verification output; never leave a run half-finished.
- `scripts/check_goldens_clean.py` fails if a tracked artifact under `experiments/`
  differs from HEAD or a stale snapshot is pending.
- `scripts/check_golden_baseline.py` compares artifacts to the SHA-256 fingerprint
  in `ledger/golden_baseline.json`. Re-pinning requires
  `python3 scripts/check_golden_baseline.py --update` and a ledger entry.
- Offline mode: run drivers with `QUANT_RESEARCH_OFFLINE=1`; unpinned inputs fail
  hard. Add data inputs by committing the file and re-pinning with
  `python3 scripts/check_data_coverage.py --update`.

## Key commands (use `SEED=42`)

- Fast check: `SEED=42 bash scripts/check.sh` (or `make check`)
- Quick verify: `SEED=42 python3 run_all_verification.py` (~8 min)
- Extended verify: `SEED=42 python3 run_all_verification.py --extended` (~21 min)
- Full verify: `SEED=42 python3 run_all_verification.py --full` (~15 min)
- Restore goldens after interrupted run: `SEED=42 python3 run_all_verification.py --restore-only`

## Key invariants

1. Never leave verification half-finished — recover via
   `run_all_verification.py --restore-only` or `git checkout -- experiments/`.
2. Seed: always `SEED=42`.
3. Data: cached parquet in `data/`; coverage enforced by
   `scripts/check_data_coverage.py`.
4. Convention: close-to-close is v1.2.3 primary; overnight decomposition reported
   alongside.
5. Golden baseline integrity: never re-pin as a side effect of verification; the
   committed golden is authoritative.
6. Closed — do not reopen: E049/E050 optimizer determinism and the
   E041/E042 ill-conditioned-QP drift (0 differences after the E050 exact
   active-set solver, commit `72dc947`).
7. CI: `.github/workflows/verification-gate.yml` cannot be created by agents; a
   maintainer must create the real workflow from
   `.github/workflow-templates/verification-gate.yml` via the GitHub UI.
8. Security: never commit secrets/keys.
9. Durability: timestamped file at repo root + `ledger/HANDOFF.md` mirror +
   repointed generic alias symlinks; no substantive change = no new handoff
   (but an explicit handoff request does warrant one).
10. Do not re-count, clean up, or "fix" the long history of handoff files and
    ledger entries; they are retained history. A new handoff is warranted only
    for a substantive handoff or explicit request.

## Post-handoff working-tree state

This handoff is intentionally left uncommitted (no commit was requested). The
tree will show this new timestamped handoff (plus the `ledger/HANDOFF.md` mirror
and repointed generic alias symlinks) as the only non-research changes;
`experiments/`, `src/`, `scripts/`, and all tracked research artifacts are
unchanged; the three SHA guards pass. Do not revert the aliases to force a clean
tree; commit only if the user explicitly asks. The session checkpoint controller
commits the handoff automatically at its next checkpoint.

## Files to Know

- `AGENTS.md`
- `handoff_2026-12-31T18-17-34Z_INITIAL_TASK.md` (this file, authoritative)
- `ledger/HANDOFF.md` (mirror, identical)
- `scripts/repoint_handoff.py <new-handoff>` (repoint generic aliases; run from
  repo root; do not pass `--help` — it is treated as a filename)
- `scripts/repair_broken_handoff.py <new-handoff>` (repair any stale broken
  aliases; run from repo root)
- `handoff_CURRENT.md`, `handoff_LATEST.md`, `handoff_NEXT_SESSION.md` (generic
  aliases; repointed to this file)
- `ledger/RESEARCH_LEDGER.md`
- `ledger/golden_baseline.json`
- `ledger/data_baseline.json`
- `scripts/check.sh`
- `run_all_verification.py`
- `scripts/check_golden_baseline.py`, `scripts/check_goldens_clean.py`,
  `scripts/check_data_coverage.py`

## Handoff instruction

Next agentic session: open `AGENTS.md`, then this file (or `ledger/HANDOFF.md`,
identical). If the only task supplied is this handoff, re-confirm the clean tree
and the three guards, run the fast check, report completion and stop; otherwise
act on the user's substantive request, or write a new handoff if explicitly
requested. Update `ledger/HANDOFF.md` with any new open items before ending the
session. Do not manufacture another handoff as a substitute for work.

---

End of handoff. Next session: state your intended task, then begin.