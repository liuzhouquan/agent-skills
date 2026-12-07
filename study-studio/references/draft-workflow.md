# Questions, ideas, and possible learning changes

`draft.md` is a working notebook, not an implementation queue. Capture ideas without requiring the learner to decide immediately. Group by stable topic IDs; within a topic use QA and suggestions/change sections. Keep the user's original intention separate from the assistant's evaluation. Routine logistics do not need entries.

## Decide whether to record

General, readily referenceable knowledge refreshers stay in the conversation by default, even when related to the current project. For example, explaining what a generator or authentication is does not by itself warrant a draft entry or note. Do not create a placeholder entry or recurring review trigger just to record that the explanation happened.

Record an explicit save request or the durable project-specific result: a source trace/correction, adopted or unresolved design choice, follow-up action/condition, or actual scoped assessment evidence. In a mixed exchange, retain that result and its source locator, not the full generic lesson. An assessment may retain a specific learner gap without archiving the surrounding reference tutorial. Apply this capture filter before choosing a draft topic or formal-note destination; preserve the existing authorization rules for consolidation and plan changes.

## Mark items at capture time

Use topic-level defaults for simple QA; add item-level fields when an idea could change the study. Unknown fields stay `undecided`; do not invent urgency or require a lengthy form for every question.

- **Kind:** QA, suggestion, or proposed change (a topic may contain all three).
- **Maturity:** `exploring`, `ready_to_propose`, or `consolidated`. Mark unanswered or unverified parts separately.
- **Disposition:** `unconfirmed`, `proposed`, `accepted`, `deferred`, `rejected`, or `applied`. A user's question is not acceptance of the assistant's recommendation.
- **Plan impact:** one of the four routes below, `none`, or `undecided`; give a brief reason and affected goal/unit.
- **Triggers:** separately state when to propose a formal note, when to revisit a plan change, and what must be settled before applying it. Include concrete destination files/sections and dependencies when known. An immature idea may simply wait for more examples or a learner decision.

## Trigger index and stage checks

Conditional items must be discoverable without reading the entire draft. Keep a compact **Trigger index** immediately after the topic index in `draft.md`. Each row has a stable trigger ID, a link to its source topic/item, an observable condition (unit/event/prerequisite, including AND/OR where needed), the action due, handling status, and a revisit condition if deferred. The topic remains the detailed rationale; the index is authoritative for trigger handling. Do not duplicate independent status copies in other files.

Example: `TR1 | T1/I1 | entering or resuming the named unit | discuss adopting a proposed design baseline | pending | —`. Distinguish **review due** from **apply authorized**: reaching the unit prompts discussion, not silent acceptance or execution of a tentative proposal.

Perform a trigger check:

1. When creating/resuming a study session, after locating the current unit and progress.
2. Before entering, switching, completing or skipping a learning unit; also when returning from verification.
3. When a relevant dependency, learner decision or evidence condition changes.

Read the short index on each check and load only matching topic sections. Check pending items whose conditions have been met, including overdue items from passed/skipped units. Use goal/state evidence for conditions such as mastery; unknown prerequisites are not satisfied. If the current unit is unresolved, clarify it or keep the trigger unevaluated.

Give each matching item an explicit outcome: handled/applied, discussed and awaiting a decision, deferred with a new observable revisit condition, rejected, or still blocked by a named prerequisite. Record the outcome and date in the index/topic; never mark it applied just because it was noticed. Do not repeatedly prompt for an unchanged pending decision every turn. On future resume or stage transition retain it visibly as awaiting decision and revisit only when its follow-up condition is due. Explicit learner requests may revisit it earlier.

Link future unit-specific checks from that unit's `plan.md` entry and add a **Next trigger check** link in `state.md` to the index and nearest relevant unit/event. Put the check instruction in local `AGENTS.md` so another agent has the same entry procedure. These are pointers, not duplicate trigger ledgers. Update pointers when reordering/renaming units and check whether a changed route makes items overdue. Preserve the index when archiving draft topics.

At a checkpoint record the actual last check (unit/event, date, matching IDs and disposition) in state. This is an agent-executed workflow, not a background scheduler or guaranteed runtime interception; do not claim a check ran until the agent has actually read and evaluated the index. No script is required for a small index. If hard enforcement is requested later, use host hooks or a deterministic checker rather than promising that instructions alone can guarantee execution.

## Four routes for changes

| Route | When it fits | Handling |
| --- | --- | --- |
| `replan_now` | New evidence invalidates goals, prerequisites, or the current route | Surface promptly; identify affected goal/plan/README/state and propose a coordinated revision. Immediate evaluation does not mean automatic adoption. |
| `insert_step` | A bounded addition naturally fits an existing unit | Name the unit, precise reading/activity and completion evidence. Incorporate when authorized and ready, normally before that unit. |
| `after_plan` | Useful extension that is not needed for present goals | Keep a deferred item with a review trigger at track review or after the core route; do not silently extend current scope. |
| `new_unit` | Important subject requires its own objective, prerequisites and substantial study | Propose a separate unit and its insertion point, duration and completion evidence; check dependencies before changing the route. |

Importance and urgency differ. A useful topic can be deferred; an interesting tool name does not justify redesigning the plan. Distinguish a short comparison activity from full implementation: they may belong to different routes.

## Consolidation and application are independent

A mature explanation may warrant a formal note without changing the plan. A narrow, well-supported learning step can be proposed for the plan before there is enough material for a full topic note. Evaluate both explicitly; avoid treating either as implementation or learner mastery.

When asked to evaluate only, record a recommendation as `proposed`, leaving the authoritative plan unchanged. When the user explicitly requests the actual change, apply it within that scope without asking again. For tentative ideas, unresolved architecture choices, or major revisions beyond the request, first show the concrete proposed change and obtain the missing decision. Avoid repeatedly asking about the same pending item.

After an authorized change, record what changed, why, and links to the destination in the draft; mark `applied` and update dependent plan/README/state or goals as necessary. Preserve useful questions and rejected/deferred alternatives without keeping duplicate full syntheses. Formal note creation follows the same explicit request or agreement rule.

## Compact topic template

```markdown
<a id="t1"></a>
## T1 — <Topic>
- Goals / units / resources:
- Maturity: exploring
- Updated:

### QA
- Q1: <Question, including intent>
- Current answer and source locators:
- Follow-ups / uncertainty:

### Suggestions and possible changes
#### I1 — <Idea>
- User intent / assistant assessment:
- Disposition: unconfirmed
- Plan impact: undecided — <reason; candidate destination>
- Revisit trigger:
- Apply prerequisites / authorization:
- Proposed reading/activity and completion evidence:

### Formal note trigger
<What scope/evidence would make a reusable topic note worthwhile; pending agreement or link to agreed note.>
```

Read the topic index, trigger index and relevant sections on resume. Consolidate related entries in place. If the file becomes unwieldy, propose an indexed archive of settled topics; do not revert to one file per question. Shared draft writes require the same coordination as state and plan updates.
