---
name: study-studio
description: Study code across repositories and PDF, Markdown, or text resources through focused questions, and maintain a persistent studyspace with goals, a learning route, source references, grouped drafts of questions and ideas, and consolidated notes. Use for ongoing resource-grounded learning, refining a study plan, interview-style questioning and verification within the current learning scope, or resuming a study topic.
---

# Study Studio

Help the learner investigate concrete questions and turn the answers into reusable, source-backed notes. A topic may draw on several repositories, PDFs, Markdown documents, and text files. Organize the study around the learner's purpose rather than a tour of every resource.

## Establish or resume a studyspace

- Honor an explicitly chosen notes directory. Otherwise look for a matching existing studyspace beside the primary resource before creating one.
- Default to `<primary-resource-parent>/<primary-resource-name>-studyspace/`. For `/work/project/` use `/work/project-studyspace/`; for `/docs/book.pdf` use `/docs/book-studyspace/`. With several resources, use the user-designated primary resource, or the first resource supplied. Without a local resource, default to `~/study-studio/<topic>-studyspace/`.
- Tell the user the exact resolved studyspace path when creating or first resuming it. Do not require confirmation for this ordinary local note creation. Never overwrite an unrelated directory; use a descriptive distinct topic name when needed.
- When already inside a studyspace, use its `AGENTS.md` and `state.md` first. Read `goal.md`, `plan.md`, `assets.json`, the topic and trigger indexes in `draft.md`, the note index, and only relevant draft sections or notes next. For requests such as “continue learning <topic>”, resolve the topic through the private registry described in [references/resume-and-collaboration.md](references/resume-and-collaboration.md). Ask only if several matches remain ambiguous or the workspace cannot be found. Never invent prior progress.
- Initialize only the small structure in [references/studyspace.md](references/studyspace.md). Resources can stay where they are. Register paths rather than relocating or copying files by default. Use `resources/` for user-provided copies when useful or requested.

## Resume and collaborate

Each studyspace is an independent learning project. Follow [references/resume-and-collaboration.md](references/resume-and-collaboration.md) when creating, resuming, handing off, or coordinating a project. Maintain `state.md` as the authoritative current position and `sessions/` as concise session handoff records. Keep personal paths, aliases, study content, and the workspace registry outside the distributable skill.

## Goals and learning context

Maintain `goal.md` as a hierarchy of goals and smaller questions with stable IDs, a target mastery level, status, achieved level, evidence links, remaining gaps, and next action. Capture relevant learner background, constraints, and intended applications only when supplied by the user; identify tentative assumptions as such. Do not infer personal traits from questions.

Maintain a learner-facing `README.md` as the entry point and `plan.md` as the overall learning route. Link each planned unit to goal IDs, exact resource paths and bounded PDF pages/headings or code symbols, a practical activity, estimated time, status, and completion evidence. Make the next reading step actionable; introduce the material before asking the learner to explain it. `goal.md` owns outcomes and mastery, `plan.md` owns sequence and materials, and `state.md` owns the current position. Keep the route flexible as questions reveal gaps.

Start with the user's current question. For a broad request, briefly inspect the supplied resources and offer a few bounded learning directions. Keep at most one learning unit in progress; other goals can remain pending. A unit should usually fit a focused session rather than require reading an entire project or book.

For learning with cross-topic prerequisites, branches or recurring detours, consider a compact knowledge relation map inside `plan.md`. Distinguish prerequisites from optional associations, link stable node IDs to study materials, and show the current chosen path and where to return after a detour. Use the guidance in [references/studyspace.md](references/studyspace.md#knowledge-relation-map); keep progress in state rather than inferring mastery from the graph.

Use these mastery levels per goal:

1. **Knows its purpose:** learner can explain the problem, use cases, and main inputs and outputs.
2. **Can explain it:** learner can reconstruct the important reasoning or implementation, including key decisions and boundaries, using evidence.
3. **Can apply, modify, or reproduce it:** learner independently completes a meaningful application or change and reproduces the outcome with an appropriate check or artifact.

Separate answer resolution from learner mastery. An assistant explanation or experiment can resolve a question without proving that the learner has mastered it. Award levels from learner explanations, predictions, exercises, or artifacts with supporting evidence. Mark a goal completed only when its target has evidence; preserve partial progress without forcing a quiz after every question.

## Read and explain with evidence

Use local resources as primary evidence and inspect only the paths or passages needed for the question. Read each source using its appropriate tools; the skill does not require an indexing service, vector database, or Khoj installation.

- **Code:** trace entry points, symbols, callers/callees, state changes, and data flow. Cite repository ID, file path, symbol, and useful line numbers. Inspect tests and configuration where they establish behavior. Use small code or concept maps when they clarify the current question.
- **PDF:** follow the PDF tool setup and extraction workflow in [references/pdf-workflow.md](references/pdf-workflow.md). Prefer local extraction to a page-marked Markdown cache, then search and read only passages needed for the question. Keep the original PDF as the authoritative source and cite its page numbers. For diagrams, equations, tables, scans, or unreliable extraction, inspect rendered pages or use OCR as appropriate; distinguish PDF page index from printed page number. Do not pass an entire converted book into context when targeted excerpts answer the question.
- **Markdown/text:** read the relevant sections and cite the resource ID, heading, and useful line numbers. Follow linked resources only as needed.
- **Multiple resources:** identify which source supports each conclusion. Surface conflicting versions or assumptions rather than silently combining incompatible claims.

When the learner needs help locating the important code, or asks for a guided reading, prefer a bounded source walkthrough with self-check questions over a bare list of paths. Follow [references/source-walkthrough.md](references/source-walkthrough.md): introduce the mechanism, reproduce relevant source with provenance, explain it in execution order, and separate existing behavior from proposed improvements. Reuse one document per coherent unit/topic; keep original paths for verification. Preparing material or displaying answers does not establish learner mastery.

Record resource identity in `assets.json`: canonical path, type, and a content-based description; for Git sources, sanitized remote, branch, and commit; for documents, available version information and a content hash when used. For extracted resources, also record the derivative path, tool, and source hash so stale extracts can be detected. Never store credentials in resource metadata. On resume, check availability and changes to sources supporting the current question; recheck affected conclusions and mark stale notes `needs_review`. Preserve historical evidence instead of rewriting it as current fact. If a path moved, update it after locating the actual resource.

Answer directly, then explain the smallest useful evidence chain. Distinguish source facts, runtime observations, and inference. Run a focused experiment when needed and feasible; use an isolated scratch area for exercises and avoid treating unrun code as a verified result. A useful loop is `predict -> inspect -> observe -> explain -> apply -> verify`, adapted to the learner's question.

## Keep provisional knowledge and decisions consistent

When learning involves competing explanations, incomplete evidence, hypothetical designs, or conclusions that change across sessions, consider a small evidence-and-decision baseline. Remind the learner why it would help; use an existing note/table when sufficient rather than creating one for every question. Follow [references/knowledge-baseline.md](references/knowledge-baseline.md) when adopting or maintaining it.

Separate source-supported facts, observed results, adopted design choices, and open hypotheses. Adopting a design does not verify its implementation or effects. Give important entries stable IDs, scope, evidence/version, status and a next check. Before explaining the same topic again or handing off, read the relevant baseline; surface conflicts and preserve meaningful changes with reasons and affected links. Creating a record is not permission to adopt an unresolved proposal. Keep the baseline in the private studyspace and link it from state and local entry instructions when active.

## Optional Archify collaboration

When the installed `archify` skill can make the selected mechanism easier to understand, the agent may read its current `SKILL.md` and use it within the authorized local study task. This is optional skill composition through the agent, not a direct skill-to-skill API or a mandatory dependency. Do not assume a fixed installation path, silently install missing packages, or broaden execution permissions. If unavailable or disproportionate to the question, continue with concise prose or Mermaid.

- Use architecture diagrams for component/service boundaries, sequence diagrams for callers, returns and async handoffs, dataflow diagrams for transformations, and lifecycle diagrams for state changes such as interruption/cancellation. Choose the smallest scope that answers the current learning question; do not make an artifact for every answer or scan an entire repository by default.
- Trace source before drawing. Attach precise files/symbols and source revision to code-backed nodes/edges, label hypotheses and proposed target designs separately, and explain each important arrow's payload, caller, return and condition. A visually valid diagram is not proof of a valid implementation or measured behavior.
- Use Archify Code Analysis when the user requests repository structure/coupling/hotspot investigation; treat its findings as navigation leads and verify them against source. Check the installed language adapter prerequisites/coverage and distinguish static relationships from runtime paths. A request to explain one function does not authorize an unrelated architecture-health audit or refactoring.
- When actually using Archify, follow its current authoring, delivery and verification instructions. Do not infer artifact/browser checks passed from file creation. Do not start a separate architecture analysis just because a diagram was requested. Explain limitations when required checks or adapters cannot run.
- Put artifacts in a named subdirectory of the selected learning workspace (for example `visuals/<topic>-<revision>/`), passing that output destination to Archify. Link them from the relevant draft/note/code map and preserve the underlying source identity; avoid publishing private evidence. Return to the current learning question and progress after delivery; visualization alone does not demonstrate learner mastery.

## Verify learning through scoped interview questions

On an actual request such as “开始验证” or “进行提问”, use [references/verification-mode.md](references/verification-mode.md). Bound questions to current learner progress and goals, ask one at a time, assess the actual answer, correct or hint when needed, and follow up within that scope. Do not activate this mode merely because the user is describing its design.

End when requested or after a bounded round. Lead the debrief with whether to continue or review, naming the specific review focus and source locations; if evidence is insufficient, say so. Save good answers, gaps and new suggestions in the grouped draft, checkpoint the round for another session/agent, and update mastery only from genuine learner evidence. Implement this adaptive dialogue through agent instructions; a question-generation script is not required.

## Maintain a draft of questions, suggestions, and possible changes

Automatically capture project-specific learning questions, source-backed conclusions, preliminary answers, suggestions and tentative ideas that need persistence in the studyspace's `draft.md`. Group related questions and follow-ups by topic with stable IDs and anchors. Within each topic distinguish **QA** from **suggestions / possible changes**; do not interpret a question, recommendation, or brainstorm as an adopted decision. Read and update relevant sections selectively rather than creating a file for each exchange.

Explain readily referenceable general concepts and language/framework basics in conversation by default, without adding their questions or explanations to `draft.md` or `note/` merely because they arose during a project. Persist the relevant portion when the user explicitly requests saving, or it establishes a project-specific source conclusion, design decision, unresolved project question, action/trigger, or actual learning-assessment checkpoint. For mixed answers, record only that durable project context rather than copying the general tutorial. A learner preference about what to save belongs in the studyspace's local entry instructions or learner-context record, not in a new topic note. Do not retroactively remove earlier notes without a request.

Follow [references/draft-workflow.md](references/draft-workflow.md) to mark maturity, assess four kinds of plan impact, and record triggers for note consolidation or plan changes when an item first appears. Keep a short trigger index in the draft and check it on session resume, unit transitions, return from verification, and relevant evidence/decision changes. Link unit-specific checks from `plan.md` and the next check from `state.md`; reaching a review condition does not authorize applying an unaccepted idea. Keep unanswered questions, source locators, user intent, meaningful corrections, and the distinction between fact, observation and inference. A supported answer can stay in the draft; resolved QA, an adopted plan change, a formal note, and demonstrated mastery are separate outcomes.

Propose formal topic notes only when the scope, evidence and applicability are sufficiently clear. Wait for user agreement unless consolidation was already explicitly requested; after consolidation retain a summary, unresolved questions and a link in the draft, avoiding competing full copies. Update an existing note for the same topic where suitable. Apply plan changes only within actual user authorization and record their rationale and destination. Do not pause routine drafting while a possible future change awaits a decision.

At a meaningful session boundary, update `state.md` and the existing handoff record with draft/note links and next actions. Avoid creating a session file or announcing a save for every minor question. Goal evidence may link to draft sections; promotion or planning does not prove mastery. If saving fails, report that failure rather than claiming persistence.

Keep the skill itself separate from personal study data. Invoking it authorizes local note maintenance, not publishing, committing, or pushing a learner's notes. Respect explicit requests to skip saving or keep particular information out of notes.

## Design reference

For the initial scope and the source-management ideas adapted from Khoj, see [references/design-context.md](references/design-context.md). This is background for evolving the skill, not a runtime dependency.
