---
name: refine-intent
description: Turn a few words, a rough request, or an incomplete ticket into an implementation brief an agent can execute. Ground the intent in the existing code through delegated research as needed, resolve consequential choices with the user, and split into implementation issues when useful.
---

# Refine intent

Turn the user's words into a standalone, repository-grounded implementation brief. The coordinator owns the conversation, research briefs, scope decisions, and final handoff. A fragment is a valid starting point. Stop at the executable intent or requested issues. Start implementation or publish to a tracker only when the user explicitly requests that action.

## Ground the request

- Recover the outcome and any constraints from the user's words, prior decisions, supplied artifacts, and the active workspace. Carry forward the latest decision when it supersedes an earlier one. Treat previous drafts and proposed mechanisms as leads until the user or repository evidence establishes them.
- When repository facts could change the interpretation, behavior, integration point, issue boundary, or validation, delegate a targeted research pass to **GPT-6 Luna High** (`gpt-6-luna`, reasoning effort `high`) using the active runtime's delegation and wait rules. Reuse supplied findings and delegate only material gaps or stale claims. Skip delegation when current evidence already answers the questions that matter.
- Start research before asking the user for facts the repository can answer. If the fragment suggests several plausible paths, have Luna identify the candidates and the evidence for each. Ask a focused question first only when the available context gives the researcher no useful starting point.
- Give Luna the exact fragment or relevant source text, workspace and repository, settled constraints, supplied evidence, and the specific questions to answer. Point it to the evidence-gathering guidance in [research-codebase](../research-codebase/SKILL.md). Ask for a read-only handoff with file and symbol references, the actual entry points and callers, how the behavior reaches its observable result, relevant tests or verification routes, and any gaps that require a decision. Keep findings in the handoff unless a research artifact is requested or required by the repository. Have the researcher follow the full research skill when a saved artifact is required.
- For an existing mechanism, confirm what the target caller can actually access and what the proposed change must supply. For an ambiguous fragment, bring the user the evidence-backed interpretations and their consequences. If the requested research profile is unavailable, report that and continue from established evidence with any material gaps explicit.

## Resolve the intent

Keep a compact working record of the original ask, current behavior, required outcomes, accepted decisions and constraints, exclusions or deferrals, and open questions. Capture consequential details individually, including exact values, entry points, ownership, compatibility, and failure behavior where agreed. Update the record as the user clarifies the request.

Present the likely outcome and scope with enough repository context for the user to evaluate it. Ask one focused question or a small related set when the answer would change observable behavior, a contract, ownership, compatibility, or delivery order. Offer a recommendation when the evidence supports one. Leave routine choices to the implementing agent when they preserve the agreed contract. If the evidence and conversation already settle the intent, move directly to the handoff.

## Write the agent handoff

Deliver one standalone implementation brief by default. If the user requests implementation issues or the work has distinct, useful delivery boundaries, give a compact statement of the refined intent and the issues in dependency order. Honor the requested format and destination. Otherwise draft in the conversation.

Write each brief or issue for an agent with the repository, the handoff, and its declared prerequisites:

- Give the outcome a descriptive title. State why it matters and the relevant current behavior. Include the entry point, caller, or integration surface where the change takes effect. Cite useful code or research references and state the facts an agent needs directly in the body.
- Specify the required behavior and binding decisions. Preserve exact agreed values, names, paths, contracts, and scope constraints where they affect execution. Include material exclusions or deferred behavior. Repeat shared constraints in each affected issue so it can be handed off independently.
- Give observable acceptance criteria for the agreed behavior and material failure or compatibility cases. Include a concrete verification scenario with the starting state, action through the relevant entry point, and expected result. Identify the test boundary or manual route and use exact commands when established.
- If work depends on a predecessor, name the capability it supplies and how this issue uses it. State when an issue is independent.

Use the fewest issues that preserve useful outcomes. Each should have a result an agent can implement, verify, and merge on the current baseline plus its declared predecessors. For a prerequisite, specify what becomes callable or observable and how to exercise it before its later consumer exists. Regroup work whose acceptance can only be demonstrated after a successor lands. Discuss a proposed split with the user when it changes the agreed delivery outcome. Leave detailed sequencing and routine implementation choices to planning or execution.

## Check completeness before handing off

- Re-read the original request, relevant source artifacts, and subsequent user decisions. For every requirement and binding detail, locate where the brief or owning issue states it and how its result is checked, or where the user agreed to defer it. Restore any detail that survives only in the conversation, a reference, or the overview. Make sure later corrections appear in every affected issue.
- Read each handoff from the implementing agent's perspective. Identify what each criterion depends on and walk through its validation on the baseline plus declared prerequisites. Check that each outcome has a clear owner, dependencies have no cycles, and the agent can start without another product or contract decision.
- Repair omissions using settled evidence and decisions. If a material fact is missing, send a focused research follow-up. If the choice belongs to the user, continue the conversation with the specific question and a recommendation. Mark affected drafts as provisional when the user requests them early, naming the exact unresolved decision.
