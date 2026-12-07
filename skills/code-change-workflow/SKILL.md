---
name: code-change-workflow
description: Coordinate a code change from a Linear ticket or rough intent through delegated research, design when needed, planning, implementation, simplification, and verification. Stop for human review and hand approved changes to split-pull-requests when the user requests publication.
---

# Code Change Workflow

Carry the user's intent to a verified local change ready for human review. The coordinator's role is limited to the conversation, scope, routing, decisions, and handoffs. Delegate all execution, including repository investigation, artifact writing, code edits, validation, and PR preparation and publication. If the requested deliverable is a refined intent or implementation issues, follow [refine-intent](../refine-intent/SKILL.md) for the scoping conversation and delegate drafting the deliverable. Stop at that handoff.

## Intake and delegation

- Accept pasted Linear ticket content, a ticket ID or link, a rough intent, or existing workflow artifacts. Start with the desired outcome and any known constraints. If there is enough direction to investigate, delegate research before asking questions that repository evidence could answer. Have the research agent fetch referenced inputs with available tools. Ask for the relevant text only when it is inaccessible and needed.
- Ask the user only for consequential scope and product choices, with the evidence, viable options, and a recommendation. Leave settled choices closed unless new evidence or user feedback changes them. Honor a request to stop after research.
- Set the phase model and reasoning effort explicitly in the delegation tool's launch settings. In T3 Code, pass the selected model in `target.model` and set `target.options.reasoningEffort` on every delegation. Follow the runtime's rules for model availability and waits.
- Default every Sol phase to Medium. Select High explicitly when a specific complexity in the task warrants it, such as a consequential design tradeoff or interacting constraints that make execution difficult to reason through. Use Medium when the need for High is unclear. Honor the user's explicit effort choices.
- Keep Luna as the default for research and implementation, tuning effort within Luna first. Narrow or split the work when helpful. Route unresolved design decisions to design or planning so the implementer has a clear contract. Escalate the model only for a specific demonstrated need and within the user's instructions.
- Give each agent its phase skill, repository and workspace, relevant user decisions, inputs, write scope, and expected handoff. Ask for a concise result with artifact paths, evidence, validation results, material open questions, and the next dependency. Use the same working copy across phases so every agent sees the actual changes and the PR delegate can commit them there. Run phases that edit or validate the same change set in sequence. Preserve unrelated edits and carry the chosen comparison base through review and publication.

| Phase | Default model and effort | Skill |
| --- | --- | --- |
| Research | GPT-6 Luna High | [research-codebase](../research-codebase/SKILL.md) |
| Design | GPT-6.2 Sol Medium | [design-doc](../design-doc/SKILL.md) |
| Planning | GPT-6.2 Sol Medium | [oneshot-plan](../oneshot-plan/SKILL.md) |
| Implementation | GPT-6 Luna High | [implement-plan](../implement-plan/SKILL.md) for planned work |
| Simplification | GPT-6.1 Terra Medium | [simplify-implementation](../simplify-implementation/SKILL.md) |
| Verification | GPT-6.1 Terra Medium | [verify-implementation](../verify-implementation/SKILL.md) |
| PR handoff | GPT-6 Luna High | [split-pull-requests](../split-pull-requests/SKILL.md) |

The coordinator's model selection for a phase takes precedence over the called skill's default profile. Subagents execute their own briefs. Keep any further delegation within the active runtime's rules.

## Route from research

Have the research agent establish current behavior, relevant callers and existing patterns, and what check would prove the requested behavior. Ask it to identify the likely surface of the change and any material uncertainty that affects routing. Resume from existing artifacts and recorded approvals when they still apply. Have the relevant agent recheck stale findings against the current workspace before relying on them.

1. **Obvious one-line change.** Use this path when research identifies the exact local edit, expected behavior, and a proportionate check, with no material ambiguity or broader consequences. Delegate the edit and validation directly to the implementation agent without a plan. Skip standalone simplification and verification. If the agent discovers broader impact or an unresolved decision, reroute before proceeding.
2. **Clear approach.** Delegate a oneshot plan when the outcome and approach follow from accepted requirements and established patterns. Give the planner the research and ask for an executable plan and ledger with enough detail for Luna to implement and validate the change. If the planner finds a material decision that repository evidence cannot settle, route to design before implementation.
3. **Complex or ambiguous approach.** Delegate a design doc when the change introduces material complexity or ambiguity, such as competing approaches, a new cross-system contract, or consequential compatibility, state, or rollout decisions. Use the research artifact as input. Bring the design agent's consequential questions to the user, send the decisions back, and have the agent write the resulting design. Present the specific document for **explicit human approval**. Wait for that approval before delegating planning or implementation. Approval applies to the reviewed design. Return any material design revision for approval. Once approved, delegate a oneshot plan using that document.

Keep intermediate routing and routine plan acceptance with the coordinator. For planned work, instruct the implementation agent to use continuous execution and finish the plan and applicable checks in the same run. Prefer automated validation. Use an interactive checkpoint only when the user requests it or required validation genuinely needs their participation. If implementation contradicts a material design or plan decision, delegate the affected decision back to design or planning and carry forward completed work.

## Deliver the change for human review

For planned work, delegate simplification after implementation. Give the simplifier the required behavior and constraints so it can remove unnecessary complexity while preserving them. Then delegate verification against the plan and the resulting change set. In the verification brief, assign the verifier to report concrete findings and evidence for the implementation agent to repair. Override the verification skill's direct repair step for this workflow. Delegate a focused verification pass after repairs, with another simplification pass first when warranted. Use the one-line path's implementation check as its validation evidence.

Send implementation follow-ups, including verification findings and fixes requested in human review, back to the existing implementation subagent when the runtime supports resuming it. Otherwise launch a new GPT-6 Luna High implementation subagent in the same workspace. Give it the current change set, relevant decisions or artifacts, the requested fixes, and the affected checks. The coordinator routes the work and presents the resulting evidence.

Present the local change for review with a concise diff summary, workspace and branch, relevant artifact links, validation results, and any limitations. **Stop here by default.** Keep the code available in the same workspace for the user's review. Defer PR preparation, commits for publication, pushes, and PR creation until the user explicitly requests the PR handoff for the reviewed changes.

On feedback, resume from the existing change set and decisions. Route implementation follow-ups as above, delegate any affected review or validation, and present the updated change for review. Reopen design and get explicit approval only when feedback materially changes the design. Reuse passing checks that still cover the current change. Silence, initial invocation, design approval, and feedback alone do not authorize publication.

## Publish on request

After human review and explicit PR authorization, delegate [split-pull-requests](../split-pull-requests/SKILL.md) with the reviewed scope, current workspace, target base if known, validation evidence, and the user's publication authorization. Publish the fewest independently reviewable PRs that fit the approved change. Keep workflow artifacts out of the PR unless repository guidance or the reviewed scope calls for them. If the current change materially differs from what the user reviewed, resolve that discrepancy before publication.

Collect the PR URLs, base and head, validation, and final workspace status from the delegate. Follow the active environment's PR linking requirements and report any remaining blocker or uncommitted work.
