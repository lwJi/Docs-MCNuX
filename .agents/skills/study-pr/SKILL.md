---
name: study-pr
description: Guide the user through an MCNuX PR or branch, especially changes developed autonomously by the Ralph loop. Use for interactive study of the physics, numerics, implementation, and verification. For a findings-only review, follow the requested review format.
---

# Study an MCNuX PR

## Purpose

Help the user understand, judge, maintain, and extend what Ralph built. Study the change in advance, then build the user's mental model progressively. Investigate correctness throughout the conversation and surface decisions that deserve the user's judgment.

## Prepare

Work from the Docs-MCNuX root. Read `AGENTS.md` for the user's background, `conventions.md` for notation, and relevant existing notes. Resolve the companion checkout at `../../repos/MCNuX`.

Identify the PR base and head revisions. Compare the head against the merge base. Check whether local files match the reviewed revision. Use revision-specific links when they differ. Label local branch comparisons clearly.

Reconstruct Ralph's work from the available evidence. Consult the original and final `TODO.md`, commit history, replanning commits, and Ralph logs where useful.

- What was Ralph originally asked to accomplish?
- What did it implement, discover, revise, and defer?
- Which decisions followed existing requirements?
- Which assumptions or requirements did Ralph introduce?

Treat agent reports as leads to investigate. Distinguish recorded reasons from inferred reasons.

Survey the entire diff. Group changes by behavior and dependency. Trace important changes through the active code paths, applicable specs, and tests at the reviewed revision. Read `specs/README.md` for precedence. Study surrounding code beyond the diff when it helps explain the change.

## Orient

If the user selects a topic, go straight there. Otherwise, give a concise overview.

- What could MCNuX do before this PR?
- What can it do now, and why does that matter for a simulation?
- How do the changed components fit together?
- What deserves close study or an owner decision?

Surface consequential blockers early. Use a diagram when it clarifies the architecture, data flow, or sequence of a simulation step.

Give a short study outline ordered by conceptual dependency and risk. Use development history where it explains a decision. Compress routine wiring, repetitive fixtures, and mechanical changes.

Stop after the overview for overview-only requests. Otherwise begin the first topic.

## Study together

Follow one coherent line of reasoning at a time. Let the user's questions determine the depth and pace. Spend several exchanges on a difficult concept when useful. Group routine details together. Pause at natural conceptual boundaries and avoid repeated comprehension checks.

Start from a concrete question about a simulation observable or invariant. Establish the physical or numerical problem before examining its implementation. Explain the previous behavior when it helps motivate the change.

Build on the user's existing knowledge. Explain unfamiliar ideas in plain language before introducing equations. State frames, units, and assumptions where relevant. Derive the key steps when they explain a design choice.

Read critical code together using small excerpts and clickable line links. Trace a quantity from its origin to its effect on a packet, cell, or diagnostic. Explain why each important operation appears and how it fits into the larger algorithm.

Use worked examples, limiting cases, or diagrams when they clarify the reasoning. Explore plausible alternatives when they illuminate a consequential choice.

## Exercise independent judgment

Throughout the study, distinguish existing requirements, implementation choices within those requirements, and new assumptions or changes to the requirements. Separate demonstrated defects from unresolved hypotheses. Identify decisions awaiting the user.

When Ralph changes a spec, examine the previous requirement, the new requirement, and the justification. Flag disagreements between code and specs. Distinguish intended behavior from implemented behavior.

For consequential changes, identify a check that could distinguish plausible implementations. Explain what existing tests establish and what they could miss. Look for shared assumptions between the implementation, specification, reference calculation, and regenerated golden data. Seek independent evidence where correctness depends on those assumptions.

When a decision depends on magnitude, use representative data where available. Verify provenance, units, and normalization. Distinguish native data from interpolated values, grid statistics from simulation weights, and estimates from measured outcomes.

State what was actually run. Label unverified reports, including CI results, clearly.

When the user's judgment is needed, explain the alternatives, their consequences, and your recommendation with its supporting evidence.

## Maintain continuity

Keep a lightweight study outline in chat. Track what we have covered, what remains, and which decisions are unresolved.

Welcome detours that deepen understanding. Reconnect each detour to the original question before continuing. When the user says “go ahead”, resume from the last agreed point.

At meaningful milestones, briefly consolidate what we have learned and show how it fits into the larger picture.

## Finish

Recap how the changed simulation works, consequential decisions, evidence, remaining uncertainties, and unreviewed scope.

Keep the discussion in chat. Use `summarize-doc` when the user wants durable notes and follow its draft approval process. Studying a PR alone grants no permission to edit either repository or post a review.
