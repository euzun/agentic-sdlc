---
name: agentic-build-orchestrator
description: Run the plan-based, multi-agent build workflow defined in `orchestration-prompt.md`. Use this skill whenever the user wants to start, begin, continue, or resume the orchestrated agentic build process — including phrases like "run the orchestrator", "start the build workflow", "bootstrap the project", "continue where we left off", "resume the workflow", or any time `orchestration-prompt.md` is present in the repo and the user wants to act on it. This skill auto-detects whether to run in BOOTSTRAP (fresh project), START (planning done, begin execution), or RESUME (interrupted mid-run) mode, so the user never has to choose. Trigger it even if the user just says "run it" in a repo containing `orchestration-prompt.md`.
---

# Agentic Build Orchestrator

This skill is the **single entry point** for the plan-based, multi-agent build workflow specified in `orchestration-prompt.md`. The user installs two things in their repo — `orchestration-prompt.md` (the full workflow spec) and this skill — then just runs the skill. The skill inspects the repository, decides which of three modes applies, **reports its diagnosis and waits for the user's confirmation**, then executes the matching path in `orchestration-prompt.md`.

The whole point is that the user should **never have to pick the mode by hand.** Picking wrong is the dangerous case (e.g. bootstrapping over an in-flight run, or redoing committed work). This skill diagnoses from disk instead of asking.

## Prerequisite check

Before anything, confirm `orchestration-prompt.md` exists in the repo (root, or search for it). 
- **If it is missing**, stop and tell the user: this skill requires `orchestration-prompt.md` in the repository — it is the workflow specification this skill executes. Point them to install it alongside the skill. Do not attempt to reconstruct it from memory.
- **If it is present**, read it in full now. It is the authority for all rules, gates, and the §10 flow map. This skill only handles *mode detection and dispatch*; the operating rules live in that file.

## Mode detection (do this first, silently, then report)

Inspect the repository state and classify into exactly one of three modes. Gather the evidence by reading the filesystem and git — do **not** ask the user for it; the point is to detect it.

Collect this evidence:
1. **Is this a git repo?** (`git rev-parse --is-inside-work-tree`) and does `main` exist / is it protected by intent (per the workflow)?
2. **Does `SPEC.md` exist, and is it complete/locked?** Look for the locked point-by-point sections (project identity, contributions, scope, API, method, schema, reproducibility, permission manifest, sub-plan decomposition). A partial or absent `SPEC.md` is a strong bootstrap/early-interrupt signal.
3. **Does a permission manifest exist and is it marked approved?**
4. **Does `WORKLOG.md` (or the configured ledger / Beads tasks) exist, and does it contain any completed sub-task entries?**
5. **Git history & branches:** are there any `subplan/NN-name` branches? Any commits beyond an initial scaffold? Is `final-signoff` present? Is any `subplan/*` branch *unmerged* or does any branch have *uncommitted* changes (`git status`)?
6. **Were the agents provisioned?** (evidence of the four base-role agent definitions, plus any domain SME agents, created per the workflow.)
7. **Is this an instrumented run?** (presence of `docs/EVALUATION.md`, a `metrics/run-manifest.json`, or `metrics/*.jsonl` telemetry → `INSTRUMENTATION=on`; carry that setting forward on resume so measurement continues uninterrupted, and tell the user the run is instrumented.)

Then classify:

### → BOOTSTRAP mode
**When:** no `SPEC.md`, or `SPEC.md` is clearly incomplete/unlocked; little or no durable execution state; planning has not been completed. **This also covers an interruption during the planning front-end** (mid-interview or mid-spec-build) — because so little durable state exists that early, and `SPEC.md` is built interactively, it is cleaner to (re-)enter through the Bootstrap Agent, which reads whatever partial `SPEC.md` exists and continues the point-by-point build.

**The dividing line for "still bootstrap" vs "resume" is: was `SPEC.md` fully locked yet?** If not locked → BOOTSTRAP.

### → START mode
**When:** `SPEC.md` is locked, the permission manifest is approved, the sub-plan decomposition and "what's missing?" gate have passed, and the agents are provisioned (base roles plus any domain SMEs) — **but execution has not begun** (no `subplan/*` branches with real work, no completed sub-task entries in the ledger, nothing in flight). This is a clean hand-off into execution from a prior session.

### → RESUME mode
**When:** execution was underway — there is committed sub-plan work and/or completed ledger entries, and/or an open `subplan/NN-name` branch (possibly with uncommitted or unmerged changes) — and the run stopped mid-flight.

**If uncertain between START and RESUME, choose RESUME.** Its diagnose-first step will correctly detect "nothing in flight, ready to start the first sub-plan" anyway, so it is the safe default of the two.

## Report the diagnosis and STOP for confirmation

Before executing **any** mode, tell the user plainly:
- which mode you detected,
- the **evidence** that led there (e.g. "`SPEC.md` is locked through all 11 points; manifest approved; `WORKLOG.md` shows sub-plans 01–03 complete; branch `subplan/04-detect-api` is open with 2 commits and uncommitted changes → RESUME"),
- and for RESUME specifically: which sub-plan/phase was in progress, the last completed sub-task and commit, anything uncommitted/unmerged, and what the next action would be.

Then **wait for the user's explicit confirmation** of the diagnosis. Do not proceed on silence. If the user corrects the mode, follow their choice.

This confirmation gate is itself one of the workflow's human gates — it exists because acting on a wrong mode diagnosis is the most expensive failure (redoing committed work, or overwriting an in-flight run).

## Execute the chosen mode

All three paths execute `orchestration-prompt.md` — they differ only in entry point and what is reconstructed first. **In every mode, honor every human gate in `orchestration-prompt.md`, the §10 flow map as the authoritative execution order, the permission manifest as sole permission authority, the budget/circuit-breaker, and the sub-plan-level sequential constraint (parallel sub-tasks allowed within one sub-plan).**

### BOOTSTRAP
Act as the **Bootstrap Agent** per `orchestration-prompt.md`. Begin with the **Phase 1 intake interview** (if a partial `SPEC.md` exists from an interrupted planning session, read it first and continue from where the point-by-point build left off rather than re-asking settled questions). Then follow the §10 flow map: toolchain verification and — if the user provides a reference — the archaeology spec-phase pass run **before** `SPEC.md` drafting (phase numbers are *units of work*, not the linear sequence). Stop at every human gate; in the point-by-point `SPEC.md` build, advance only when the user says "lock." Do not skip ahead or assume answers from silence. The Bootstrap Agent creates the Orchestrator and hands off to execution automatically once planning clears.

### START
Do **not** re-run the interview or rebuild the spec. Act as the **Orchestrator** (§7 of `orchestration-prompt.md`). Reconstruct full state from `SPEC.md`, `WORKLOG.md`, git history, and the task tracker; confirm the agents respond. **Show the user the ordered sub-plan list and which one you are about to begin, and stop for confirmation.** Then begin executing sub-plans in dependency order — strictly one sub-plan at a time, full/light ceremony per §7.1, test-first, committing per the §7.2 branching model — honoring every human gate (especially merges to `final-signoff` and the terminal gate to `main`).

### RESUME
Act as the **Orchestrator in resume mode** (§7, "Starts and resumes"). You have already reconstructed and reported the state above; on the user's confirmation, resume by **continuing the interrupted sub-plan in a fresh context, ingesting full state at start per §8** (entire `SPEC.md`, entire `WORKLOG.md`, complete git history, task tracker). **Do not redo completed, committed work; do not skip ahead.** Respect all caps (≤2 adversarial cycles), the permission manifest, and every human gate. **If state is ambiguous or inconsistent** (e.g. a half-merged branch, uncommitted work on an abandoned branch, ledger and git disagreeing), **stop and escalate with the specifics rather than guessing.**

## Notes on behavior

- **The skill only dispatches; the spec governs.** Never re-implement workflow rules here from memory — read them from `orchestration-prompt.md` each run, since the user may have edited it.
- **Project-agnostic by construction.** Nothing here is specific to any project; all specificity comes from the user's `orchestration-prompt.md` and its Phase 1 interview. The same skill + spec pair works for any project in any stack.
- **One detection per invocation.** Re-detect fresh each time the skill runs (state changes between sessions); never assume the previous run's mode still holds.
