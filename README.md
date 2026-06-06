# My Agentic SDLC: Running AI Agents Like an Engineering Org

*An agentic workflow that runs like a real SDLC: a locked spec, scope triage, smoke-tested agents, gated permissions, and an auditable, traceable trail.*

This is the **full-length deep dive** (~20 min read). A shorter overview lives on my blog: [euzun.github.io](https://euzun.github.io/blog/agentic-sdlc/).

> [!NOTE]
> **Artifacts in this repository:**
> - [`orchestration-prompt.md`](orchestration-prompt.md) — the project-agnostic bootstrap prompt / workflow spec. Drop it into a fresh repo; it interviews you and stands up the whole pipeline.
> - [`.claude/skills/agentic-build-orchestrator/SKILL.md`](.claude/skills/agentic-build-orchestrator/SKILL.md) — the self-detecting skill. Install it alongside the prompt and just say "run the orchestrator."
>
> The generated orchestrator and sub-plans from my own run will join them after the run completes. Watch the repo if you want the ping.

---

> I wanted to modernize an old research codebase by handing the work to a team of AI agents. The lesson wasn’t about the agents. It was that everything good about a software organization (roadmapping, design review, cross-functional teams, QA, audit trails, blameless post-mortems) can be rebuilt as structure, so the things humans tend to overlook or rush past get caught instead. The agents are just the staff. The plan is what does the work.

## TL;DR

An autonomous agent loop with broad permissions fails predictably: it makes a confident, scope-defining decision wrong, then compounds it for hours. The fix isn’t more agents, smarter agents, bigger models, or higher “effort” settings — those are commodity mechanics you tune any day. The fix is **structure you’d recognize from a well-run engineering org**:

- a single source of truth, built one locked decision at a time;
- a viability pass that triages *scope* (never quality) before you build;
- agents provisioned from the project’s own stack and *smoke-tested in-harness* before they’re trusted;
- adversarial maker/critic teams with hard caps;
- a permission manifest where “not listed” means “stop and ask”;
- disciplined git so every step is reversible;
- a context model that never lets an agent hit its limit and silently compress away what mattered.

Everything is logged and auditable; when something breaks, you trace it to a root cause and fix it instead of arguing over it. The deliverable became a reusable bootstrap prompt plus a self-detecting skill: point it at a fresh repo and run.

## Introduction

I’ve spent enough time in professional software engineering to have seen development lifecycles at very different levels of maturity. The contrast between them taught me more than any single one could. You learn what a good SDLC actually buys you, which rituals are load-bearing and which are theater, and where things quietly go wrong when nobody’s watching. I wanted to put those lessons to use and try a small experiment: take something with the production quality of a *research codebase* (and if you’ve seen academic code, you know exactly what I mean) and run it through a genuinely good lifecycle to come out the other side as a real product.

The candidate was easy to pick: a piece of my own older research code. I’m treating it as the *substrate* for the experiment, not its subject, so I’ll put it in a box and keep it at arm’s length.

> [!NOTE]
> **The substrate (context only).** The input is my work on **orphaned JPEG fragment carving**, recovering fragmented image data when the file header is missing. I picked it for two reasons. First, its core was written around **2015** and last advanced in **2019** (the JpgScraper work, published in the 2020 TIFS issue), so putting it through a modern lifecycle doubles as a quiet *test-of-time*: does the original approach still hold up a decade on? Second, I need that carving core for a couple of current research ideas, so reviving it cleanly is useful to me regardless of the pipeline experiment. The underlying methods were published in IEEE TIFS, but the code itself is the typical research artifact: it is open-sourced on my GitHub, yet hard to install, hard to reproduce, and slow, the usual gap between a good idea and a usable tool.
>
> *E. Uzun and H. T. Sencar, “Carving Orphaned JPEG File Fragments,” IEEE TIFS 10(8):1549–1563, 2015. · E. Uzun and H. T. Sencar, “JpgScraper: An Advanced Carver for JPEG Files,” IEEE TIFS 15:1846–1857, 2020.*

Because the project isn’t the point. Modernizing that code is just the job to be done, and the substrate could have been almost anything. What I actually wanted to build was the **way** the job gets done: an **agentic workflow** that delegates the heavy lifting to a multi-agent system running in Claude Code, good enough to *reuse* on the next project, and the one after that. The pipeline is the point.

## Where this came from

I didn’t design this in the abstract. It accreted from real, day-to-day AI-assisted development, one lesson at a time, and the pipeline is mostly those lessons forced into a single disciplined shape. The ones that stuck:

- **Resourcing a task matters as much as building it.** Working out up front what a piece of work actually needs — which resources, which permissions to acquire — is half the job; skip it and an agent stalls or quietly does the wrong thing.
- **Spawning a sub-agent is not free, and not always worth it.** Each one costs context to brief in, runs for an unpredictable stretch, and often buys nothing a focused turn in the main agent wouldn’t. I learned to spawn only when the task genuinely warrants it, not reflexively.
- **Agents fail silently — especially the ones you build from your own context.** I watched a specialized sub-agent quietly return nothing while the main agent kept blindly re-spawning it. A one-time smoke test at creation would have caught it instantly.
- **Running the biggest model on everything is a tax.** It burns budget, eats memory, and runs slower, with no quality gain on the mundane majority of calls.
- **The adversarial loop works.** Plan → audit → implement → review, with a different agent on each side, raised quality almost every time I used it.
- **Test-first plus a concrete definition of done** made agent output markedly better and far easier to trust.

I’d prototyped pieces of this and combined a few, but never turned it into a real workflow. I also tried some open-source agent frameworks and kept bouncing off the same wall: they’re mostly large libraries of individual agent *definitions* rather than a *plan* you can bootstrap and run, so getting started was slow and the intelligence lived in the agents instead of the process. So I decided to build the plan-based version properly — and, just as important, to evaluate it: does it actually work, which parts don’t, and where is the cost really going?

One thing I only noticed in hindsight: the parts I lean on hardest are the reflexes of a security engineer. Least privilege (a permission manifest that defaults to *stop*), separation of duties (the maker is never the only judge; specialists sign off independently), adversarial validation, auditability, and fail-closed defaults are how you reason about a system you don’t fully trust — and an autonomous agent is exactly that. That lens, more than any AI-specific trick, is what shaped the design.

So here’s the framing that ended up organizing everything. What I was really designing was a miniature SDLC: take a project from zero to one the way a functioning engineering organization does. Roadmap and triage what’s worth doing, write a spec and get it signed off, staff cross-functional teams, build with QA in the loop, keep an audit trail, and when something breaks, trace it to root cause instead of arguing about who broke it. The difference is that with agents you can *provision* all of that, every handoff and check and record, far more completely than any human org manages in practice. The agents are the staff. The structure is the point.

What follows is the design reasoning, not a product tour, because the reasoning is the transferable part. If you’re standing where I was, with a task you want to hand to agents and a healthy distrust of letting them run unsupervised, this is the map I wish I’d had.

## Why “just let it run” doesn’t work

The seductive pitch for agentic coding is autonomy: describe the goal, grant permissions, walk away. To anyone who has built and operated real systems, that pitch triggers the same alarm as any other system that couples *broad authority* with *no checkpoints* and *a feedback loop*. Those three properties together are how you get a runaway, in distributed systems, in finance, and now in agent orchestration.

An agent with permission to run arbitrary commands, in a loop, that summarizes its own progress and continues, will eventually make a decision that’s confidently wrong, a misread of what the old code does, a wrong assumption about scope, a test it “fixed” by weakening the assertion, and then it builds on that decision for an hour before you notice. The cost asymmetry is brutal: a wrong *architectural* call discovered after implementation costs orders of magnitude more than the same call caught at design time.

So the entire design philosophy reduces to one sentence:

> **Front-load every decision to the cheapest possible moment to be wrong, and make “wrong” cheap to reverse.**

Everything in the workflow, the gates, the locking, the branching, the budget caps, is a mechanism that serves that sentence. And notice what’s *not* on the list of fixes: a better model, more agents, a higher effort setting. Those are real knobs, but they’re the commodity part, the stuff we all tune every day. The leverage is in the plan and the process around it. A locked plan, a structured audit, early kill-and-triage points, and verified staffing will carry a mediocre model further than a frontier model will carry a vague goal. So let me show you the shape first, then walk the pieces, and I’ll point out the org-chart analog as we go, because that’s the intuition that makes the design feel inevitable rather than arbitrary.

![Two-phase architecture: a planning front-end of human gates feeding an execution engine of sequential sub-plans.](figures/fig1-architecture.svg)

***Figure 1.*** *The whole system is two phases. The **planning front-end** is cheap, conversational, and dense with human gates (⚖ decision, 🔒 lock, ✋ hard-stop). It produces a single source of truth. Only then does it hand off to the **execution engine**, which runs sub-plans strictly one at a time and merges each into an integration branch before a final human gate promotes the work to `main`.*

## The single source of truth, built one lock at a time

The first artifact the workflow produces is not code. It’s `SPEC.md`, the canonical description of what we’re building, why, and within what boundaries. Every plan, every sub-agent, every test derives from it. If the agents and the spec ever disagree, the spec wins.

But the part that makes this work is *how* the spec gets built. Not “draft a document, approve it.” That invites the skim-and-rubber-stamp failure, where you nod at a wall of text and discover the buried wrong assumption three sub-plans later. Instead, the spec is built **point by point**: the agent proposes one section, we discuss and amend, I explicitly say *lock*, and only then does the next point open. Silence is never agreement.

Two properties make the locking real. A locked point is **append-only**, reopening it is itself a gated action, and the agent must announce which downstream points depend on it (“reopening point 4, which 7 and 9 build on, confirm?”). And the points *are* the spec’s structure, walked in dependency order, so the discipline produces a clean document as a byproduct. It’s a design review where you sign off one section at a time and the document can’t change behind your back, the thing every engineer wishes design review actually was.

![Point-by-point spec locking: each point is proposed, discussed, locked, and becomes append-only before the next opens.](figures/fig2-spec-locking.svg)

***Figure 2.*** *Locked points sit behind the active one and can’t silently change. Future points stay closed until the current one locks. The effect is that every decision is made **explicitly**, in dependency order, and the wrong assumption surfaces while it’s still a sentence, not after it’s load-bearing in code.*

## The triage gate: scope before you build

This is the checkpoint I’d argue hardest for, so let me lead with what it does. During spec agreement, before the contribution and scope points lock, a **viability agent** runs. It spawns sub-analyses: a literature and novelty check (does an open, reproducible version of this already exist? has the landscape shifted since the prior work?), an impact and positioning pass, and a cost estimate (projected agent runtime, rough token budget, human time, data-collection effort). The point is concrete: if the thing you believe is novel was quietly released by someone else last year, a whole contribution shrinks or disappears, and you want to learn that *before* you spend an agent-hour building it, not after.

And I argue for it from scars, not theory. As a researcher, especially in the early years, this is the gate that bit hardest precisely because I under-weighted it: the literature search to see if the idea was already done, the honest read on impact from mentors and prior work, the estimate of how long it would actually take, and the question lurking under all of it — was this going to extend my time to graduation. The best research isn’t the cleverest execution; it’s choosing the right problem to invest in, and the cost of choosing wrong is measured in months you don’t get back. In SDLC terms it’s the direct analog of portfolio triage on a roadmap: decide what’s worth doing before you staff it. Everything else in this system is machinery for *executing well*; none of it asks whether the plan is worth executing at all, or at what size.

Its output is not a binary go/no-go. It’s a **tiered advisory** that maps realistic *scopes* to their cost, broadest (all contributions, exhaustive comparison), moderate (core contributions, focused evaluation), minimal (smallest useful contribution plus a released artifact), and a floor tier that says “not worth doing at any size, here’s why.” The human picks a tier, kills, or pivots.

> [!IMPORTANT]
> **The subtle part, and where I changed the design.** The tier sets **scope, never quality.** My first instinct was to let a lower tier mean “build it lighter.” That’s a trap: it bakes mediocrity into the design layer and turns one bad triage call into silently worse engineering everywhere downstream. The fix isn’t “always pick the top tier regardless” either, that just hard-codes the same coupling backwards. The right move is to *decouple*: whatever is in scope is built to top-tier quality, full locked plan, full audit, test-first, full review, *independent of the tier*. A smaller tier means *less surface area*, not lower-grade surface. So a wrong tier call costs you scope, which is recoverable, you re-scope and continue, and never costs craftsmanship, which isn’t.

That single decoupling is, I think, the most important correction in the whole design. It’s the same discipline a good engineering lead enforces when they cut scope under a deadline but refuse to cut the code review.

![Tiered viability advisory mapping outcomes to effort, with a floor tier of 'not worth it'. The human decides.](figures/fig3-viability-tiers.svg)

***Figure 3.*** *The viability agent maps realistic **scopes** to their cost, including a floor tier that says “don’t.” It **advises**; the human **decides** — an automated novelty skim is fallible, so it never aborts on its own.*

## Smoke-test the team before you trust it

Before any work happens, the workflow **provisions its agents from the project’s own context.** A Python project gets a Python architect, auditor, implementer, and reviewer; a Rust project gets Rust ones, derived from the stack the spec declares, not hardcoded. Concretely, the four roles come out of one parameterized template with the stack as its variable, so each is instantiated fluent in that stack’s idioms, tooling, and test conventions, rather than a general-purpose agent merely told to act like an expert. And it isn’t only about language. If the spec describes a cryptography component, the workflow pulls in a cryptography subject-matter expert: either a dedicated reviewer for that block, or a crypto mindset layered onto the existing agents, evaluating that part independently from the rest. That mirrors how a real organization works. You don’t let the feature team self-certify the crypto; you bring in a specialist who reviews it on their own terms and signs off separately. The same goes for any specialized surface the project happens to have, whether that’s a security boundary, a data-privacy concern, or a performance-critical kernel. That much is sensible role design, and plenty of setups do some version of it. One deliberate choice: this provisioning is the orchestrator’s job, not the planner’s. A planner is a *maker*, and letting it choose and wire up its own auditor and reviewer is the same conflict of interest as a team that signs off on its own code review — so staffing, and the smoke test below, sit outside it.

Here’s the part I think is the real differentiator, and it’s the thing human orgs almost never do honestly: **the agents are tested to actually work in-harness before any real sub-plan depends on them.** Each freshly provisioned agent gets a trivial canned task, and the orchestrator verifies it responds in the expected shape. If an agent can’t be invoked, or returns garbage, that’s a hard stop *at staffing time*, not a surprise discovered three sub-plans deep when an implementer silently never ran and a downstream step builds on nothing.

Think about the human analog. We onboard people and *assume* the team functions; we rarely run an explicit acceptance test that the new cross-functional unit can take a ticket, produce the expected artifact, and hand it off cleanly, before we bet a milestone on it. With agents you can, cheaply, every single time. Provisioning-with-a-smoke-test turns “we hope the team works” into “we verified the team works,” and it converts a whole class of silent, deep failures into one loud, early, obvious one. That inversion, fail loud and early at the staffing boundary instead of silent and late in the work, is most of what makes the rest of the system trustworthy.

## Cross-functional teams with QA built in: the sub-plan cycle

Once the spec is locked and the work is decomposed, each sub-plan executes through a cycle built around a simple idea: **the agent that produces work should not be the only agent that judges it.** It’s separation of duties, the oldest control there is. Single-agent self-review is where quality quietly erodes. So the cycle pairs adversaries.

A **planner** writes a comprehensive implementation plan, sub-tasks only, no code. An **auditor** attacks that plan. They converge (capped at two rounds, uncapped adversarial loops are the single most common way these systems burn tokens forever). Then an **implementer** builds exactly the agreed plan, free to choose *how* but not to reinvent *what*. A **reviewer** attacks the implementation. They converge, also capped.

Two refinements earn their keep. First, the work is **test-first**, and the reviewer is explicitly mandated to hunt for *test theater*: tests that assert nothing, or assertions weakened to pass. I’m emphatic about this because of something I watched happen on a human team, in production code, long before any of this was about agents. A tool scaffolded the unit tests automatically, and the scaffold trivially cleared the line and branch coverage thresholds, so everything looked covered and green. Under the usual fast-paced deadline pressure, the developer never went back to fill in the real assertions. The human reviewer didn’t flag it. It merged. I only found out later, by accident: I was about to write tests for that area and went looking at how colleagues had done it, hoping to follow the local convention. What I found was assertions that amounted to `assert 1 == 1`, dutifully executing the code paths so coverage counted them while verifying nothing at all. The lesson stuck. Coverage is a measure of what ran, not of what was checked, and neither a green dashboard nor a busy human reviewer reliably catches the difference. So in this workflow it’s not left to chance: the reviewer’s explicit job includes catching vacuous or softened assertions, and red-then-green has to be visible in git history. Second, on **non-convergence**, the cycle doesn’t silently pick a winner or loop. It stops and escalates with *both* positions written out for me to adjudicate.

![The per-sub-plan adversarial cycle: plan, audit, agree (capped), implement, review, agree (capped), then merge.](figures/fig4-adversarial-cycle.svg)

***Figure 4.*** *Each sub-plan runs adversarially: producer and critic are different agents, and both agreement steps are capped at two rounds. Test-first with anti-test-theater review closes the loophole where agents “pass” by weakening assertions. Non-convergence escalates rather than loops. Heavy “method-bearing” sub-plans run this full ceremony; mechanical plumbing runs a lighter **plan → implement → review** to save tokens.*

## Permissions and git: making “wrong” cheap to reverse

Broad permissions are fine *if* the boundaries are decided in advance rather than adjudicated mid-run. So an early **permission discovery** step produces a manifest: every class of action, file edits, test runs, installs, commits, merges, classified as *autonomous*, *log-and-continue*, or *hard-stop*. I approve it once; thereafter the agents check the manifest instead of pinging me. The load-bearing rule: **an action not in the manifest defaults to stop-and-ask.** “Not listed” is never “allowed.” That single default is what keeps an all-permissions grant from becoming a blank check. It’s least privilege, applied to an agent instead of a user.

Git discipline is the other half, the part that makes mistakes *recoverable*. `main` is protected and never receives direct commits. A long-lived `final-signoff` branch integrates the work. Each sub-plan gets its own `subplan/NN-name` branch with logical per-task commits, and merges into `final-signoff` with `--no-ff` so the boundary survives in history. The promotion to `main` is the terminal human gate. The old reference codebase is mounted **read-only, outside the working tree**, one over-eager “let me clean this up” can’t touch it. And the manifest maps directly onto this: creating a branch and committing is autonomous; merging to `final-signoff` is gated for heavy sub-plans; merging to `main` always stops. Together with the append-only worklog, this is the audit trail, the thing that lets you run a real post-mortem on a machine. When a step produces something wrong, you don’t interrogate the agents; you trace the history back to the commit and the decision that caused it, and you fix that. There’s nothing to argue about, because the record is complete by construction.

![Git branching model: protected main, a final-signoff integration branch, and per-sub-plan branches merging with no-ff. Permission tiers annotate each operation.](figures/fig5-branching.svg)

***Figure 5.*** *The branching model gives you a legible history and a safety net: every sub-plan is an isolated branch of logical commits, integrated via no-fast-forward merges so boundaries stay visible, with human gates escalating exactly where reversibility matters most. One alignment I like, a sub-task equals one tracked task equals one logical commit equals one worklog row, so every tracking system tells the same story.*

## The failure mode nobody mentions: context

This was the piece I almost forgot, and it’s the one that silently kills long agentic runs. When an agent’s context window fills, it auto-compacts, it compresses history using a heuristic about what matters. That compression is *lossy in the worst possible way*: it can drop the one load-bearing decision you needed three sub-plans later, and the agent has no idea it’s now operating on a damaged memory.

The principle that replaces it: **never reach the limit.** A deliberately constructed fresh context beats an auto-compressed full one every time. So each sub-plan starts *clean*, but “clean” is not “blind.” Before it begins, the orchestrator hands it a curated brief (the relevant locked spec points, the tail of the worklog, the upstream sub-plan’s handoff summary), and, a point I insisted on, the sub-plan’s *first mandatory action* is to ingest the full picture: the entire append-only worklog, the full spec, the complete git history. Because those artifacts are deliberately structured and compact, reading all of them is cheap. The result is fresh context plus complete grounding, with no path to the compaction cliff.

This design introduces exactly one new risk, a *clean omission*, where the curated brief leaves something out, and the mandatory full-state read plus the auditor’s “is this plan grounded in what you were given?” mandate are the guardrails against it.

![Context management: fresh context per sub-plan plus mandatory ingestion of the full append-only state, avoiding the auto-compaction cliff.](figures/fig6-context-model.svg)

***Figure 6.*** *Instead of one ever-growing context that eventually self-compresses, each sub-plan runs in a fresh context and reconstructs full awareness from durable, append-only artifacts at startup. The append-only worklog is the spine; handoff summaries are audited before the next sub-plan trusts them, so a dishonest “fully complete” can’t poison everything downstream.*

## Don’t put your principal engineer on the photocopying

One more piece of the staffing analogy is worth making explicit, because it’s where a lot of the cost lives. Not every task in a sub-plan deserves your most capable, most expensive model. A great deal of what happens during execution is mundane: reading a PDF, running a quick web search, a mechanical file transform, scaffolding a boilerplate test. Spending frontier-model rates and maximum reasoning effort on those is exactly like assigning your principal engineer to photocopying.

So the model and effort are tiered per task, and the decision is recursive. When an agent spawns a helper for a cheap, well-scoped operation, it provisions that helper with a deliberately smaller, faster model at lower effort. The heavyweight configuration is held back for the work where judgment actually matters: the core logic, the design decisions, the adversarial review. A heavy sub-plan can still spawn cheap helpers for its grunt work, and a light sub-plan can escalate a single genuinely hard step. The tier is chosen for the task in front of you, not fixed for the whole job. Since most of a run’s calls are the mundane kind, right-sizing them is one of the biggest levers for staying inside budget, and it’s the same instinct any good engineering lead has about who should be doing what. One caveat ties back to test theater: a cheap model can *scaffold* a test, but confirming its assertions actually assert something stays with the review tier — cheap to generate is not the same as cheap to trust.

## From conversation to a thing you can run twice

A design is only worth the trouble if it’s reusable. The whole thing crystallized into two artifacts. The first is a project-agnostic **bootstrap prompt**, it doesn’t hardcode my project; it *interviews* you. Name, stack, reference material, ambition. From your answers it drafts the spec, runs the triage pass, staffs and smoke-tests the stack-appropriate agents, and stands up the orchestrator. An interview can’t be half-edited and left stale the way a config block can, it forces the context to be supplied fresh each time, which is the same reason you re-run discovery for every new project instead of reusing the last one’s assumptions.

The second is a **self-detecting skill**. Three situations, starting fresh, resuming after planning, resuming mid-execution, used to be three prompts you could pick wrong. The skill inspects the repo (is there a locked spec? open sub-plan branches? uncommitted work?), classifies the situation, *reports its diagnosis with evidence and waits for confirmation*, then dispatches to the right entry point. Picking the wrong mode is the expensive failure; detection removes the choice. Drop the skill and the spec into any repo, type “run it,” and the system figures out where it is.

```text
# What a user does, start to finish:
.claude/skills/agentic-build-orchestrator/   # the skill
orchestration-prompt.md                       # the workflow spec

# then, in the repo:
> run the orchestrator

# → skill detects BOOTSTRAP / START / RESUME,
#   shows its reasoning, waits for your "go",
#   and runs the gated workflow from there.
```

![End-to-end flow of the agentic build pipeline, from intake interview through planning gates to sequential sub-plan execution and the terminal human gate to main.](figures/fig7-end-to-end-flow.svg)

***Figure 7.*** *The whole pipeline end to end. The warm band is the planning front-end, cheap and full of human gates (⚖ decision, 🔒 lock, ✋ hard-stop), producing a fully locked spec. The teal band is the execution engine: agents provisioned and smoke-tested, then sub-plans run strictly one at a time, each in fresh context, through the full or light cycle, merged one by one into `final-signoff`, and promoted to a protected `main` only at the terminal gate. The invariants along the bottom hold the entire way through.*

## What I’d tell you to keep

If you take nothing else from this, take the principles, they’re tool-agnostic and they’ll outlive whatever framework you’re using.

- **One source of truth, locked incrementally.** A spec built one confirmed decision at a time, append-only, is worth more than any amount of agent cleverness operating on vague goals.
- **Triage scope before building.** A tiered viability pass is the highest-leverage few thousand tokens you’ll spend. Make it advisory; you decide. And let it set *scope*, never quality, cut how much you build, never how well.
- **Separate the maker from the judge.** Adversarial planner/auditor and implementer/reviewer teams, with hard caps and explicit escalation, catch what self-review misses.
- **Verify the team before you trust it.** Provision agents from the project’s context, then smoke-test that each actually works in-harness before any real work depends on it. Fail loud at staffing time, not silent and deep in the build.
- **Test-first, and hunt test theater.** “All tests pass” means nothing if the agent wrote the tests to pass trivially. Require red-then-green in history; make a reviewer look for weakened assertions.
- **“Not listed” means “stop.”** A permission manifest with a stop-by-default rule lets you grant broad authority safely.
- **Make “wrong” cheap to reverse.** Protected `main`, isolated sub-plan branches, no-ff merges, read-only references. Reversibility beats correctness you can’t verify.
- **Never hit the context limit.** Fresh context per unit of work plus mandatory ingestion of compact, durable state beats letting the window fill and auto-compress.
- **Right-size the model for the task.** Tier model and effort per spawned task, recursively. Cheap, fast models for mundane work (reading, search, scaffolding); the expensive configuration only where judgment matters. It’s most of your cost control.
- **Build it to run twice.** Interview, don’t hardcode. Detect state, don’t make the human classify it.

I’m not claiming this replaces an engineering organization, people bring judgment, taste, and accountability that no manifest captures. What I am claiming is narrower and, I think, more useful: the *scaffolding* of a good org, the roadmap triage, the signed-off spec, the staffed-and-verified teams, the QA in the loop, the audit trail, the traceable post-mortem, can be made structural rather than aspirational. With agents you can provision every one of those things completely, every time, in a way that’s genuinely hard to sustain with humans and calendars and good intentions. The agents are commodity; the models will keep getting better on their own. The plan, the audit, the kill-and-triage gates, and the verified staffing are what you actually build. That’s the part worth keeping.

## What this doesn’t solve

I should be honest about the edges. None of this makes the agents themselves reliable: they still hallucinate, and a confident wrong answer inside a locked plan is still wrong — the structure just gives you more places to catch it. The novelty and impact checks are genuinely hard and partly subjective, so the viability agent can miss prior work or misjudge significance; that’s exactly why it only ever advises. A bad spec produces a faithfully-built bad product — the pipeline guarantees fidelity to the spec, not that the spec is right. And the whole apparatus is overhead: for a small script or a throwaway, the gates cost more than they save, and even on real work the process adds friction you have to be willing to pay for. The honest claim is narrow: this turns a class of expensive, late, silent failures into cheap, early, loud ones. It doesn’t make the work foolproof, and it doesn’t replace human judgment.

## What’s next

This document introduced the pipeline. Next, I’ll put it to work and report back. I’ll run the prompt through to completion, lock the pipeline, and then introduce the evaluation: what the viability agent estimated up front, the metrics and instrumentation we use, and the results, the actual numbers next to those estimates, drawn from the telemetry, the commit history, and the worklog the run produces. The evaluation will lean on metrics from recent agentic-systems evaluations wherever they apply, rather than ones I invent for the occasion, and I’ll be explicit about where the comparison breaks down: it’s a single run on one bespoke project, not a benchmark. Recording the expectations before the run is part of that discipline, so that measuring plan against reality is a fair test rather than a story told afterward.

I’ll also share all the artifacts here: the bootstrap prompt, the self-detecting skill file, and the generated orchestrator and sub-plans specific to my own project, so the whole thing is there to inspect and reuse for future reference.

---

## License

Everything in this repository is free to reuse with attribution, under two licenses by content type:

- **Text, figures, and documentation** (this README, the SVG figures) — [CC BY 4.0](LICENSE)
- **Functional artifacts** (`orchestration-prompt.md`, the skill under `.claude/`, and any future generated orchestrator/sub-plan files or code) — [MIT](LICENSE-MIT)

Use either freely, including commercially; just keep the credit.

---

*Everything here is my own. None of my current or prior employers is responsible for, or has any ownership of, this content. I used an AI collaborator for editorial help: grammar, section placement, and turning my hand-drawn or textually described diagrams into SVG figures.*
