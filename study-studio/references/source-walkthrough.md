# Source walkthrough with self-checks

Use when the learner cannot locate the important behavior, wants a guided code reading, or prefers annotated material to navigating several source files. Honor that preference on later source units. Do not turn every small follow-up into a standalone note.

## Prepare a bounded reading

- Start from the current goal and selected mechanism. Identify what the learner should understand now and what can wait; avoid copying or touring the whole repository.
- Read the actual implementation and relevant callers/callees before explaining it. Verify the source version and distinguish samples, framework defaults and the learner's proposed target design.
- Prefer updating an existing unit/topic walkthrough. When authorized, put a new walkthrough in the studyspace's `note/` and link it from plan, learner entry and state; retain paths as evidence, not as the only teaching material. Follow the existing note-consolidation workflow when a new standalone note is not yet authorized.

## Teach from source

Introduce the question, key components, and the smallest input/output map before code. Organize excerpts in execution order even if the file order differs.

For each useful excerpt:

- Name the source resource, file, symbol and original line range; record the observed commit or content hash. Copy the selected code accurately and state what surrounding code was omitted. Verify reproduced blocks against the source before calling them exact excerpts.
- Explain its purpose, input/output, caller and consumer, state changes, and the point at which it actually executes. Explain unfamiliar language constructs where they affect the learner's reasoning.
- Distinguish original code, original comments, and teaching simplifications. Label pseudocode or shortened examples explicitly; do not silently fix a bug in a purported source copy. Flag misleading comments using the implementation as evidence.
- Trace normal completion and relevant failure/empty/timeout behavior. Separate safeguards already implemented from improvement ideas; static inspection is not an executed experiment or proof of runtime effects.

Conclude with a small end-to-end trace and a statement of what the excerpt does not establish. Keep version-sensitive providers, parameters and deployment assumptions scoped to the inspected source rather than presenting them as current recommendations.

## Self-check without premature grading

Use a bounded set of questions aligned to the taught sections: reconstruct a data flow, predict a branch, explain a boundary, or justify a design tradeoff. Avoid trivia or questions requiring unintroduced source. Group by reading stage if the unit is long.

Offer reference reasoning separately, for example in collapsed sections after the questions. Make it possible to attempt answers first. Questions and reference answers are study material; do not invent learner responses, mark the unit complete, or start an interview round merely because the document was created. If the learner asks for live verification, follow the scoped verification workflow and record actual answers, assistance and remaining gaps.

On meaningful corrections, update the existing walkthrough and grouped draft instead of creating another file. If sources change, recheck excerpts and conclusions, preserving the evidence version that supported prior learning.
