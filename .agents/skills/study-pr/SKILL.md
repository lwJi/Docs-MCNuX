---
name: study-pr
description: Guide the user through one MCNuX PR or branch so they catch up with the code and own its core changes, especially work done autonomously by the Ralph loop. Use for interactive study of the physics, numerics, implementation and evidence. Not for a findings-only code review.
---

# Study an MCNuX PR

## Purpose

Help the user catch up with MCNuX and own the core of what one PR built. Ralph, the autonomous plan-and-build loop described in MCNuX's `CLAUDE.md`, writes most of the code, and development does not wait for this study. The aim is ownership, not a merge decision.

The user owns a change when they can:

- explain what it computes and why, from the physics down to the code path,
- predict how it behaves beyond the tested cases,
- say what evidence supports it and where it is unverified,
- direct a change to it.

The user is the judge. Supply the understanding and the evidence, and point out patterns in how Ralph worked. Leave the verdict on Ralph's choices to the user unless they ask for your view.

## Prepare

Work from the Docs-MCNuX root. Read `AGENTS.md` for the user's background, `conventions.md` for notation, and the existing notes on this PR's subject. The user studies the PRs one by one, so build on what those notes already cover. Read `patterns.md` beside this skill.

Resolve the companion checkout at `../../repos/MCNuX`. Read its `CLAUDE.md` for the layout, the source map and the test tiers, and `specs/README.md` for precedence.

Identify the PR base and head revisions, and compare the head against the merge base. Check whether the local files match the head. Use revision-specific links when they differ. If the PR is already merged, check whether later history changed its core pieces. Say so, so the user does not study code that is gone.

Map the PR before tracing anything. The map connects each change to its commits, its spec ids and Ralph's own record of it. Ralph's records answer most questions about intent:

- `TODO.md` at the base and at the head. An item's `tests:` line is what Ralph was asked to show. Its `notes:` hold the dated replans, what was done and what was not tested.
- The `Decisions` and `Discovered` sections of `TODO.md`: choices that fell to a default, and work Ralph deferred.
- The commit messages, which carry spec ids, and the PR description.
- `.ralph/logs` and `.research`. Both are untracked, so they may be absent or belong to another run.

Treat every report as a lead until the code or a run confirms it. Distinguish recorded reasons from inferred reasons.

Select the core. A change is core when it alters what the simulation computes, a contract that other code builds on, or a spec requirement. Tests, fixtures, parfiles, gates, diagnostic writers and golden data are evidence for the core changes. Trace a core change through its active code path, specs and tests when the study reaches it, not before.

## Orient

If the user selects a topic, go straight there. Otherwise, give a concise overview.

- What could MCNuX do before this PR?
- What can it do now, and why does that matter for a simulation?
- How do the changed components fit together?
- Which changes are core, and what makes each one core?
- What is set aside, in one line?

Use a diagram when it clarifies the architecture, the data flow or the sequence of a simulation step. Propose a study order by conceptual dependency. The user may add or drop topics.

Stop after the overview for overview-only requests. Otherwise begin the first topic.

## Study together

Follow one coherent line of reasoning at a time. Let the user's questions set the depth and pace. Spend several exchanges on a difficult concept when useful. Pause at natural conceptual boundaries and avoid repeated comprehension checks.

Start from a concrete question about a simulation observable or invariant. Establish the physical or numerical problem before examining its implementation. Explain the previous behavior when it motivates the change.

Build on the user's existing knowledge. Explain unfamiliar ideas in plain language before introducing equations. State frames, units and assumptions where relevant. Derive the key steps when they explain a design choice.

Read critical code together using small excerpts and clickable line links. Trace a quantity from its origin to its effect on a packet, cell or diagnostic. Explain why each important operation appears. Use a worked example, a limiting case or a plausible alternative when it clarifies a choice.

Before leaving a topic, compare it against the four ownership points. Cover what is missing, or say that it stays open.

## Show the evidence

For each core topic, lay out what supports it.

Sort the checks by how independent they are of the code under test. A golden file captured from the implementation's own output only detects later change. A parity check against the same formula or data cannot see an error in that shared source. Conservation closures, statistical acceptance tests, analytic limits, comparisons across grid layouts and estimates from an outside source are independent to varying degrees. For each check, say which wrong implementations would still pass.

When a spec changed, show the previous requirement, the new requirement and the stated justification. Flag disagreements between code and spec.

State who ran what. Separate Ralph's reports, CI results and what this session ran. MCNuX builds and tests run only inside its sandbox. This session can usually read, calculate, run a small standalone calculation outside both repos, and read CI results. Name the sandbox run that would settle a question when one exists.

When a conclusion depends on magnitude, use representative data where available. Verify provenance, units and normalization. Distinguish native data from interpolated values, grid statistics from simulation weights, and estimates from measured outcomes.

A demonstrated defect is a fact, so state it plainly with its evidence. Keep it apart from an unresolved hypothesis.

## Point out patterns

`patterns.md` lists recurring features of Ralph's work that the user wants to notice. When the PR shows one, or shows something new that looks recurring, present three things:

- the observation,
- the evidence, with links,
- the question that separates a harmless case from a harmful one, and what is known about its answer here.

Then leave the verdict to the user. Raise a pattern with the topic it affects. Mention patterns that touch no core topic briefly in the overview.

If the user decides to intervene, help find the lever: a spec requirement, the code, or a linter or gate check that would catch the pattern next time.

Change `patterns.md` only when the user asks, to add a pattern or to record a case with their verdict.

## Maintain continuity

Keep a lightweight study outline in chat. Track the topics covered, the topics remaining, and the patterns raised with the user's verdicts.

Welcome detours that deepen understanding. Reconnect each detour to the original question before continuing. When the user says “go ahead”, resume from the last agreed point.

At meaningful milestones, briefly consolidate what we have learned and show how it fits into the larger picture.

## Finish

Recap each core topic against the ownership points: how the changed simulation works, what supports it, and what stays unverified. List the patterns raised with the user's verdicts, the scope set aside, and any piece that later history has changed.

Keep the discussion in chat. Use `summarize-doc` when the user wants durable notes and follow its draft approval process. Offer to record the user's verdicts in `patterns.md`. Studying a PR alone grants no permission to edit either repository or post a review.
