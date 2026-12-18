---
name: study-pr
description: Help the user understand an MCNuX pull request or branch through a short overview and interactive reading of critical code. Use for guided PR study, including physics, numerics, implementation, and verification. For a findings-only review, follow the requested review format.
---

# Study an MCNuX PR

Aim for enough understanding to explain the change and navigate its implementation. Go deeper where the user needs to judge correctness or maintain a critical algorithm.

## Establish scope

Work from the Docs-MCNuX root. Read AGENTS.md for the user's background, conventions.md for notation, and relevant existing notes for starting points. Resolve the companion checkout at ../../repos/MCNuX.

Identify the PR base and head revisions. Compare the head against the merge base. Check whether the local files match the reviewed revision. Use revision-specific links when they differ. Label local branch comparisons and unverified CI reports clearly.

Survey the entire change. Group files by change in behavior. Trace important changes through the active code path, applicable specs, and tests at the reviewed revision. Read specs/README.md for precedence. Flag disagreements and distinguish planned behavior from implemented behavior. If the PR edits the contract, examine the old and new requirements and their justification.

## Overview

Lead with what changes for a simulation and why it matters. Surface any known blocker or consequential open decision immediately. Give a short reading order by dependency and risk. Explain which code deserves a close reading and why. Compress repetitive fixtures and routine wiring.

Stop here for overview-only requests. For guided study, begin the first critical topic. If the user selects a topic, go straight there.

## Walkthrough

Cover one concept per exchange. Choose a concrete question about an observable or invariant. Start from the user's existing knowledge. Explain unfamiliar ideas in plain language before introducing equations. State frames, units, and assumptions where relevant.

Read the smallest useful code excerpts together with clickable line links. Trace the quantity from its origin to its effect on a packet, cell, or diagnostic. Explain why each critical operation appears. Prefer a worked example or limiting case when it clarifies a choice.

Identify a test that could distinguish plausible implementations. Explain what existing checks establish and what they could miss. Check for shared assumptions between the implementation and its reference. Separate demonstrated defects, modeling choices, and hypotheses.

If a decision depends on magnitude, use representative data when available. Verify provenance, units and normalization. Distinguish native data from interpolated values, grid statistics from simulation weights, and estimates from measured outcomes. State what was actually run.

Close the topic by connecting the result to the PR decision. Keep track in chat of what remains, especially after a detour. Continue from the last agreed point when the user says “go ahead”. Pause at a natural conceptual boundary for discussion. Avoid repeated comprehension checks.

## Finish

Recap the main behavior change, evidence, unresolved decisions and unreviewed scope. Keep discussion in chat. Use summarize-doc when the user wants durable notes. Follow its draft approval process. Studying a PR alone grants no permission to edit either repository or post a review.
