---
name: scope-implementation-issues
description: Guide a conversation and any existing codebase research through interactive scoping, then break the agreed work into small, independently deliverable implementation tickets. Use when a proposed change needs scope decisions and issue boundaries before implementation planning.
---

# Scope implementation issues

Help the user turn an evolving understanding of a change into agreed scope and small implementation tickets. Start from the current conversation and any supplied research; neither a research document nor a separate design or PRD is required.

This is a scoping workflow. Investigate and discuss the change without implementing it. Drafting tickets does not authorize code changes, commits, or publication to a tracker. Begin implementation only when the user explicitly asks to switch to it.

## Recover the working context

- Extract the problem, intended outcome, current behavior, accepted decisions, constraints, and explicit non-goals from the conversation. Follow later user decisions when they supersede earlier statements or assistant proposals.
- Read supplied research and relevant linked findings. Reuse what is already established rather than restarting discovery or asking the user to repeat it.
- Distinguish confirmed repository facts, user requirements, proposed solutions, and unresolved questions. Previous generated tickets are proposals, not additional requirements.
- Use targeted read-only repository investigation to answer factual questions that affect scope or ticket boundaries. Recheck stale or contradictory research where it matters; do not repeat a broad research pass by default.

## Work through scope with the user

Open with a concise statement of the intended outcome, a proposed scope boundary, and the most consequential open question. If the conversation already settles these, summarize that understanding and move to proposed chunks.

Explore the choices that materially affect the work: who needs the behavior, the smallest useful outcome, required behavior and failure cases, compatibility or rollout constraints, what can be deferred, and how success will be observed. Follow the questions raised by this change rather than administering a fixed questionnaire.

- Ask one focused question at a time, or a small related set. Explain the tradeoff and recommend an option when the evidence supports one.
- Answer codebase questions through investigation; ask the user to decide priorities, product behavior, and consequential tradeoffs.
- Challenge unnecessary breadth and suggest concrete scope cuts. Make deferred work explicit so reducing scope does not silently lose a requirement.
- Resolve decisions that change behavior, acceptance, or issue boundaries before presenting affected tickets as ready. Leave routine implementation choices to the implementer.
- Carry decisions forward as the conversation evolves. Do not reopen resolved choices without new evidence or a user request.

Do not stop at reporting that requirements are incomplete or generating a blocked ticket. Continue the scoping conversation toward a decision. If the user pauses before a decision is made, summarize the agreed scope and the specific remaining question.

## Propose small implementation chunks

Discuss a candidate breakdown as part of scoping, so the user can adjust outcomes, priorities, or boundaries before the tickets are finalized. For each candidate, briefly state its outcome, scope boundary, dependencies, and why it is a useful unit of delivery.

- Prefer a thin end-to-end change that delivers or establishes verifiable behavior across the relevant layers. Avoid splitting one behavior into database, backend, and frontend tickets by default.
- Keep independent outcomes separate. Split a large outcome by a useful subset of behavior, a real dependency, a risk that needs resolving, or another independently verifiable boundary.
- Aim for one focused implementation pass and reviewable PR per ticket. Roughly 500–800 changed lines can be a signal to consider splitting when the evidence supports an estimate; do not invent line counts or use them as a quota.
- Prefer tickets that can be implemented, validated, and merged independently. A ticket must work on the current baseline plus its declared predecessors without requiring unfinished work from a later ticket.
- Where independence is impossible, state the prerequisite and the contract or behavior it supplies. Order dependent tickets without cycles. Shared files alone do not establish a dependency.
- If a proposed split leaves half-wired behavior, no meaningful acceptance criteria, or several tickets that must merge together, regroup it. A prerequisite infrastructure or migration ticket is reasonable when it has a concrete, verifiable outcome of its own.
- Use the fewest tickets that preserve useful boundaries. Do not force a ticket count or collapse independent work into one oversized issue.

## Draft the scoped tickets

Once consequential scope decisions are settled, produce the tickets. Reuse agreement already reached in the conversation; do not add a ceremonial approval round. If the user asks to remain in exploration, continue discussing the proposed boundaries.

Honor a requested ticket format or destination. Otherwise return Markdown drafts in the conversation, preceded by a compact list of outcomes and dependency order. Save files when requested or when repository instructions specify local ticket artifacts. Publish externally only when authorized.

Each ticket must stand on its own for an implementer who has not read the conversation. Include:

- A title describing the outcome
- The problem and relevant current behavior
- The required change and scope boundary, including binding decisions and constraints
- Observable acceptance criteria, including material failure cases where relevant
- Explicit prerequisites, or a statement that the ticket is independent
- Relevant code or research references when available, carrying execution-critical facts into the ticket rather than relying on links alone
- Explicit exclusions where needed to prevent adjacent work from expanding the ticket

Keep detail proportional to the change. Tickets define what must change and how completion is recognized; a full implementation plan, speculative file list, new design artifact, or tracker-specific metadata is not required.

Before finalizing, check that every agreed requirement belongs to a ticket or is explicitly deferred, no two tickets duplicate ownership, and each ticket can meet its acceptance criteria using only the baseline and declared prerequisites. Fix the boundaries or return to the specific unresolved decision when that check fails.
