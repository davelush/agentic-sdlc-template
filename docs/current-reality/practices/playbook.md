---
type: reality
last-verified: 2026-06-08
---

# Agentic Squad SDLC — A Playbook

**Status:** Working draft
**Context:** Distilled from real practice on a production SaaS product, then genericised. Intended as a living reference, not a finished methodology.

This is an opinionated description of how a small squad should work when an AI coding agent is a first-class member of the team. It is not a framework. It is a set of practices that have been tested and found to work, alongside a list of problems that haven't been fully solved yet.

---

## The two loops

Everything in this model operates at one of two levels.

**The product loop** governs what gets built and whether it was the right thing. It runs over days and weeks.

**The execution loop** governs how individual pieces of work land. It runs over minutes and hours.

They are nested. You cannot collapse them into one without losing either strategic discipline or execution rhythm. The goal is to make both loops fast and lightweight — not to eliminate one of them.

---

## The product loop

```
Shape → Plan → Build → Review
```

### 1. Shape

Shaping gives a brief a shape we can argue with. It runs as its own small loop before any plan exists:

```
brief → discuss → prototype → (refine, loop)
```

It happens on a deliberately non-technical surface, so the whole squad — not just the engineers — can drive it. The brief lives in **Google Drive** as a document; discussion happens in meetings and is recorded; prototyping happens in **Claude Design**. A shared Claude Project ties them together — pointed at the brief, the repo, and the squad's shaping conventions — so every chat starts shaped the same way. Keeping the brief in Drive rather than the repo is a deliberate trade for accessibility — but Drive stays the source of truth throughout: you can commit a **snapshot** into the repo at any point in the conversation (and always at the *Plan* handoff below), so a "how might we" discussion can run alongside the code. See the [shaping how-to](../development/shaping-with-claude.md) for the mechanics.

**Write the brief.** Use the Shape Up shape: problem, **appetite** (how much is this worth?), solution in plain language, **must-have / won't-do**, how it lands, **rabbit holes**, open questions. (Template: [`prd-pitch.md`](../../delivery/_templates/prd-pitch.md).) The brief is the one artefact you actively maintain through shaping, and the document you'll later review the delivery against. If it isn't written clearly enough to do that, it isn't ready.

**Spend the real time on Won't-do and Rabbit holes.** This is where the space actually gets its shape. Must-haves describe the increment; the won't-do list and the named rabbit holes are the constraints that stop the build sliding into the next product. Scope discipline is a first-class deliverable, not a constraint — under-investing here is what lets an increment balloon.

**Discuss, then mine — don't write up notes.** Talk the brief through and record it. Drop the transcript and the current brief into the project and have the agent fold the refinements back into the brief, keeping its structure. The transcript is the raw material; the brief is the only thing that gets updated. Nobody hand-writes meeting notes.

**Prototype to pressure-test the solution.** Explore 2–3 directions for the solution in Claude Design, staying inside Won't-do. A design canvas is more natural than hand-built HTML for non-technical teammates and still fully legible to engineers, so anyone on the squad can play designer. Work journey-first, then converge on one direction and take it to high fidelity — shaping produces a ready-to-build design, not a sketch the plan has to fill in. See the [Design note](#design-note) for the two-pass discipline.

There are no gates or sign-offs *inside* the shaping loop — it's just the squad talking. The gate comes at the boundary: shaping ends when the brief and a high-fidelity design are solid enough to plan against.

### 2. Plan

**This is the deliberate point of deviation — where shaping hands off to delivery and the surface changes.** Shaping is conversational and lives on the Drive / Design / Project surface; from here on, work moves into the repo and the documented execution discipline applies. At the handoff we capture a snapshot of the shaped brief into the increment folder as `prd-pitch.md` — the same kind of snapshot we can take at any earlier point — so the plan has a versioned, in-repo reference to build against. The Google Doc stays the master; the committed copy carries a link and version back to it in its front matter. Everything downstream — the plan, the phase gates, the snag list, the local-review rule, ADRs, and close-out — is the heavier method we deliberately keep rather than staying in conversation.

Convert the pitch into a phased implementation plan in a markdown doc before any code is written. The plan answers:

- What are the phases and their gates?
- What is the data model?
- What are the deliberate deviations from the brief and why?
- What coordination rules prevent people from conflicting?

The agent writes the plan; the human reviews and signs off. The plan is a live reference during execution, not a document filed on day one and never reopened. (Template: [`implementation-plan.md`](../../delivery/_templates/implementation-plan.md).)

### 3. Build

Work through the plan phase by phase. Each phase ends with a gate: review what was built, mark decisions as closed, explicitly agree to start the next phase. Phases should be small enough that the gate doesn't feel like a ceremony.

Snags found during build go on a live snag list in the same folder as the plan — not into a backlog somewhere else, and not fixed inline if they're out of scope. Capture them precisely enough to be actionable. (Template: [`snag-list.md`](../../delivery/_templates/snag-list.md).)

### 4. Review

Write a delivery review before the cycle closes. It answers three questions:

1. What did we actually deliver against the brief?
2. Where did we fall short?
3. Where did we deviate or add beyond scope?

The delivery review is written by the agent, reading git history and the source tree against the original pitch. It is quick to produce and creates a permanent record of what the cycle produced and what it didn't. (Template: [`delivery-review.md`](../../delivery/_templates/delivery-review.md).)

**Stakeholder comms happen at this level**, not per-ticket. Group a handful of tickets into a coherent delivery, ship them, and share one demo of the working increment — not a ticket-by-ticket update.

---

## The execution loop

```
Task → Plan/options → Pick → Implement → Verify → PR
```

### Open with the task

Start every piece of work by reading the task (the tracker card, the issue). The agent reads it and proposes an approach. This is the plan-before-implement discipline: nothing is built without a stated approach the human has reviewed.

### Options, then pick

The agent presents numbered options for non-trivial decisions; the human selects. This pattern — the agent generates the option set, the human makes the call — operates at every level: architecture, UX, copy, infrastructure.

The key property: the human stays in the decision loop without having to generate the options themselves. This is a genuine division of labour.

**Avoid the multiple-choice widget for deep work.** A structured choice format is fine for shallow decisions but too concise for ones that need discussion. During implementation-heavy sessions, keep decisions conversational: the agent states a direction, the human confirms or corrects in plain text.

### Implement and verify locally

Implementation follows from the stated approach. Before any PR is opened, the human verifies locally. This is a hard rule: no PR without local review first. The agent should prompt for this step, not skip it.

### Close the task

Tick the checklist on the task — written in detail before implementation starts, checked against at close. Update the PR title and description. Move the card.

### Design note

For UI work, design happens in **Claude Design** — a canvas any squad member can drive and engineers can still read directly — not hand-built HTML. Design is part of shaping; both passes complete before technical planning:

1. **Journey-level first.** Skeleton directions that establish the flow and key states — no detailed styling. The goal is a design light enough to review at the structural level; a fully-formed concept makes it hard to see and challenge the journey underneath the detail. Explore 2–3 directions here.
2. **Detail pass.** Once the journey is stable, converge on one direction and take it to high fidelity, reviewed on a shareable preview. Shaping isn't done until the design is detailed and ready to build against.

High-fidelity designs are an *output* of shaping, not something deferred to execution. They can still move during implementation — a detail proves awkward to build, a state was missed — but they reach the plan ready to go, not as open questions.

The mistake to avoid cuts both ways: arriving with finished-looking detail while the journey is still unresolved (detail commands attention; it doesn't invite structural critique), or handing the plan a rough sketch and discovering the real design decisions during build.

---

## Parallelisation

The agentic method raises individual throughput significantly. The instinct is to parallelise more work across more people. The evidence suggests this is the wrong instinct.

**Smaller squads move faster.** More people means more hand-offs, more coordination overhead, and more context that has to be shared before anything can proceed. One or two people on a tightly scoped increment outperform a larger team on the same scope.

**The right parallelisation unit is the product experiment, not the person.** Rather than adding people to one stream, run independent product experiments in parallel — each owned by a small squad with its own pitch, its own column, and its own delivery review.

**Independence is the hard constraint.** Parallel streams that touch the same data model, the same endpoints, or the same shared components will collide. If you cannot draw a clean line between streams, they are not independent and should be sequenced, not parallelised.

---

## Working with the agent

A few practices that have proven durable:

**Plan documents are written before implementation starts.** The agent writes, the human reviews. Writing the plan is the mechanism by which misunderstandings surface before they cost anything.

**Corrections are delivered directly and registered permanently.** When the agent does something wrong — opens a PR without review, adds time estimates, breaks a documented convention — the correction is blunt and the behaviour changes immediately. Don't soften corrections and don't repeat them. If you're repeating a correction, something else is wrong.

**Production is part of the conversation.** Log inspection, database queries, infrastructure — these can happen inside sessions, not in a separate terminal. The discipline to go with this: investigate-then-decide, never investigate-and-accidentally-mutate.

**Gap docs and snag lists prevent scope inflation.** When something out of scope is noticed during a session, it goes onto the snag list immediately. The instinct to inline-fix every issue is the single biggest source of scope drift. Name the issue, defer it, keep going.

**This works part-time.** The throughput doesn't come from hours. It comes from the method — a high decision-per-minute rate, the elimination of context-switching, and implementation delegated to the agent. A focused hour a day is enough to sustain meaningful delivery velocity.

---

## Open questions and unsolved problems

These are the things that don't have clean answers yet.

**How do you coordinate two people on the same codebase at the same time?** One person with an agent is well understood. Two people, each with their own session, working in the same repo simultaneously — the conflict patterns are not. Worktrees? Strict branch discipline? Explicit per-session file ownership? This needs to be tested and written down.

**How do you prevent the constitution's rules from drifting in practice?** A documented rule can still be violated — the rule was there, it just wasn't followed. Catching it in review and adding it to the snag list is reactive. Is there a faster feedback loop — a pre-commit check, a test that fails on the violation?

**When does the snag list get worked?** Snags accumulate during delivery and sit on a list. The delivery review names them. But there's often no defined moment when they get fixed — neither scheduled into the current cycle nor explicitly deferred. This creates a growing inventory of acknowledged debt with no owner or deadline.

**How do you onboard someone new into this workflow?** The method carries a lot of implicit knowledge — the options pattern, the plan-first discipline, the local-review rule. This doc tries to make it explicit, but a newcomer still has to internalise it through practice. What is the minimum viable pairing session that transfers it?

**How much is transferable across stacks?** The loops and the decision pattern should transfer cleanly. The specific tool integrations won't. The constitution's conventions are stack-specific by definition.

**What happens when the agent is wrong about architecture?** The pattern assumes the agent generates options and the human selects. This works when the human has enough context to evaluate them. When they don't — new to the codebase or the domain — a bad option can get picked. Plan-first and local-review are partial mitigations; the deeper question is knowing when to trust the agent's option set and when to go find an external reference.

**How do you handle a session that runs too long?** Very long sessions accumulate enough context that later decisions are made without full awareness of earlier ones. There's no clean mechanism yet for compacting mid-session while preserving the important state — partly a tooling question, partly a working-practice one about when to close a session and open a fresh one with a structured handoff.
