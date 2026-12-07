---
name: research-codebase
description: Turn a question, intent, or ticket into evidence-backed research on current codebase behavior, flows, implementation patterns, and tests. Save findings in thoughts/research.
---

# Research Codebase

Produce a self-contained, point-in-time research document for an engineer or planner who only has the artifact and the repository. The caller selects the model and reasoning effort.

## Scope

- Document current behavior. Report discrepancies between the stated behavior, implementation, callers, and tests. Include diagnosis or recommendations only if explicitly requested. Capture requested future behavior as part of the research question or source context without implementing it.
- The research artifact under `thoughts/research/` is the only repository write. Preserve source, tests, configuration, generated files, and Git state.
- If the input gives too little direction to identify a research topic, ask for the missing outcome or area to inspect.

## Gather evidence

- Read supplied tickets, specs, and named files first. When the input is an intent or proposed change, turn the desired outcome into a question about current behavior and the evidence needed for the next decision. Preserve explicit requirements and constraints as source context. Treat proposed mechanisms and file targets as leads to verify, and attribute assumptions about current behavior to their source until verified.
- For example, a ticket asking for Redis deduplication to prevent duplicate orders from webhook retries becomes “How do webhook retries reach order creation today, and what duplicate protection and tests already exist?”
- Use an existing Graphify graph when it helps orient a broad investigation. Start directly from known files or symbols for targeted questions. Check graph leads against source. Read prior research when the user supplies it or asks you to incorporate it, and recheck material claims against the current checkout.
- Use the [flow tracing and reuse guidance](references/flows-and-reuse.md) for code paths and existing patterns. Match depth to the question. For a flow, follow actual callers from entry point through relevant boundaries to the observable result. Cover material branches and failure paths, effective configuration, state changes, and side effects where they affect the answer. Inspect relevant tests and explain what their assertions establish.
- Distinguish static inspection, existing test assertions, and behavior observed during this run. Run checks only within the user's scope and the research write boundary. State explicitly when an outcome or test result remains unverified.
- When parallel work is permitted and would materially improve coverage, delegate distinct read-only questions after initial discovery. Ask each agent for source references, discrepancies, and gaps. Prohibit repository writes and implementation. Collect and reconcile the findings before writing.

## Write the handoff

Use the repository's established artifact format when one exists. Otherwise use a Markdown structure proportional to the question. A narrow investigation may only need the question and its answer. Broader work usually benefits from a short summary, findings organized by flow or concern, and open questions.

Include the following wherever they fit:

- The question, the scope, and a reference to the ticket or other input that framed it. Attribute material claims or requested future outcomes to their source.
- The answer and the evidence needed to verify it. Cite repository-relative files and practical line numbers near each material claim, including in the summary. Give enough context to follow the path or evaluate a reuse candidate without reconstructing the search.
- Material gaps and why they matter to the answer or handoff. Describe what the available evidence establishes and what remains uncertain. Mention test coverage or execution limits where they affect confidence.
- The evidence snapshot. Record the date with timezone and, where available, the repository and checked-out revision. Note relevant uncommitted changes. Use repository metadata tooling such as `mono metadata` when available and appropriate, or use local Git and the clock. State any unavailable snapshot details that affect traceability.

Before saving, check that the evidence answers the actual question and covers or explicitly marks any material boundary, failure path, or uncertainty. Omit sections that would only repeat the findings.

Save as `thoughts/research/YYYY-MM-DD-topic.md`, or include the actual ticket ID as `YYYY-MM-DD-TICKET-ID-topic.md`. Use a short kebab-case topic. For a follow-up on the same question, update the same artifact, keeping later findings attributable to their date and checkout when the evidence changes.

Report the answer, the saved path, and any material unresolved questions to the user.
