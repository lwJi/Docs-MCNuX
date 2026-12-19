# Patterns in Ralph's work

Recurring features of how Ralph plans, builds and verifies. Each one is an observation, not a fault. It can be harmless or harmful, and the question under it separates the two. The user gives the verdict in each case.

Change this file only when the user asks. Add a pattern when the user names one. Record a case as one line under its pattern: the PR and commit, what was seen, and the user's verdict.

## Spec and code change together

A commit amends a requirement and the code that the requirement governs.

- Question: does the new requirement have support that does not come from the code, such as a paper equation, another code or an analytic estimate?
- Look at: commits that touch both `specs/` and `MCNuX/src/`.
- Cases:

## Choice pinned by default

An owner decision in `TODO.md` got no answer, so Ralph implemented the recommended default and wrote it into a spec.

- Question: does the choice change a physical result, and what would reversing it later cost?
- Look at: the `Decisions` section, and notes that mention a default.
- Cases:

## Check shares its source with the code

A reference value, a parity check or a golden file comes from the same formula, table or run as the code it checks.

- Question: would the check fail if the shared source were wrong?
- Look at: where each expected value comes from.
- Cases:

## Golden data moved

Golden files that existed before the PR change in it.

- Question: does a named behavior change explain each move, and does the size of the move match that change?
- Look at: the diff under `MCNuX/test/<name>/`, and the notes of the item that moved it.
- Cases:

## Criterion weaker than the claim

A test passes on a looser condition than the requirement it is cited for.

- Question: which wrong implementations would still pass?
- Look at: an item's `tests:` line against what its gate or test asserts.
- Cases:

## Few events behind a claim

A run supports a claim with a handful of events or packets.

- Question: could the run have failed if the claim were false?
- Look at: the event and packet counts in the notes and logs.
- Cases:

## Gap repeated across items

The same "Not tested" entry appears under many items, such as GPU runs, several ranks or refinement.

- Question: does planned work close the gap, or does new code keep building on it?
- Look at: the "Not tested" lists, and the standing facts at the top of `TODO.md`.
- Cases:

## Claim from reading or estimate

A defect, a bound or a magnitude rests on reading the code or on an estimate, not on a run.

- Question: did a later run reproduce or measure it?
- Look at: notes that say "by reading", "estimated" or "not measured".
- Cases:

## Deferred item under a core change

A `Discovered` item leaves a case unguarded that a core change depends on.

- Question: can a production run reach the unguarded case?
- Look at: the `Discovered` section against the core topics.
- Cases:
