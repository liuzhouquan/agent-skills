# Evidence and decision baseline

Use this for learning with unresolved alternatives, inferred behavior, or a target design that must stay consistent across sessions. It is a record of epistemic status and decisions, not a promise of certainty.

## When and where

- Consider a baseline when later answers depend on earlier assumptions, sources conflict, designs have several plausible options, or the learner worries about inconsistent answers. Explain the benefit briefly; honor explicit adoption or refusal.
- Reuse a section of an existing topic note for a small scope. Use an optional `design.md` or topic baseline only when the entries need an independent home. Do not add empty baseline files to every new studyspace.
- A request to maintain a baseline authorizes ordinary local recording. It does not select among open design alternatives or authorize implementation. Suggestions still follow the draft/plan workflow.

## What to record

Distinguish the kind of entry from its status:

| Kind | Meaning | Useful status |
| --- | --- | --- |
| Source fact | What a specific source/version shows | supported, needs_review, superseded |
| Observation | What was actually run or measured, with conditions | observed, needs_review, superseded |
| Design decision | A chosen way to build or explain the target system | proposed, adopted, superseded |
| Hypothesis / open question | A plausible but unsettled explanation or choice | open, needs_check, resolved |

For consequential entries retain a stable ID, claim/question, applicability, current status, evidence locator and source revision, assumptions/limits, and the next check or decision needed. An adopted decision also needs the reason and its authorization. Keep the format proportional to the project; no scoring system or script is required.

For example, “the checked sample calls retrieval before the model” is a source fact about that sample. “we will retrieve before every user turn” is a separate design decision. Neither proves that the learner has implemented it or measured latency. A missing source is a gap; do not fabricate a citation or classify an inference as observed behavior.

## Maintain and resume

1. Link the active baseline from `state.md`, the relevant plan/note, and local `AGENTS.md`. On resume or before answering a dependent design question, read the relevant entries. Keep one current record rather than competing copies in draft, notes and state.
2. Check whether a new source, version, learner choice, or observation changes an existing entry. A contradiction is a reason to inspect scope/version and explain the conflict, not to silently replace the earlier answer. Until resolved, preserve alternatives and uncertainty.
3. When a decision or conclusion changes, record the old/new status, reason, evidence/date and affected entries, diagrams, notes or questions. Review dependent content and mark stale material `needs_review`; history should not compete with the current record.
4. Review hypotheses at a concrete event: inspecting the relevant implementation, entering its design unit, receiving a needed document, or running an experiment. Put deferred conditions in the draft trigger index when useful; do not repeat unchanged reminders every turn.

Resolving a hypothesis may produce a scoped fact, an observation or a design choice; say which. Accepting a baseline or a proposed architecture does not upgrade learner mastery. Keep personal evidence, project choices and source paths outside the distributable skill.
