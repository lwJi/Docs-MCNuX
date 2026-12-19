---
name: study-pr
description: Walk the user through one MCNuX PR one commit at a time. Each commit gets the physical and mathematical picture behind it, the code that implements it shown inline, and a short lesson saved to a per-PR study log. Use whenever the user gives an MCNuX PR number or branch to study, wants to catch up with what Ralph built, or wants to resume a study. Not for a findings-only code review.
---

# Study an MCNuX PR

## Purpose

Ralph, the autonomous plan-and-build loop described in MCNuX's `CLAUDE.md`, writes most of the code, one small task per commit. The user studies a PR to own what it built: the physics and mathematics behind each commit, and whether the code represents them.

Three failures of earlier study sessions shape this skill.

- Too much to read. The user learns by asking, not by reading a report. Open each commit with one short turn of fixed shape, then let the user's questions set the depth.
- Too little code. Put the code itself in the chat, not a description of it.
- Links that did not open. The user should never have to leave the chat to see the code under discussion.

The user is the judge of Ralph's choices. Supply understanding and evidence. Give a verdict only when asked.

## Set up

Work from the Docs-MCNuX root. Read `AGENTS.md` for the user's known topics and gaps, `conventions.md` for notation, and `patterns.md` beside this skill. The MCNuX checkout is at `../../repos/MCNuX`. Read its `CLAUDE.md` for the layout and the source map.

Resolve the PR from inside the checkout:

```bash
gh pr view <N> --json title,state,baseRefOid,headRefOid,commits \
  --jq '.title, .state, .baseRefOid, .headRefOid, (.commits[].oid)'
git cat-file -e <head>^{commit} || git fetch origin pull/<N>/head
git remote get-url origin    # owner and repo for the permalinks
```

The commits come oldest first. For a branch without a PR, use `git log --reverse --format=%H <merge-base>..<branch>`.

The study log is `study/pr-<N>.md` in Docs-MCNuX, or `study/<branch-slug>.md` for a branch. If it exists, this is a resumed study: read it, and continue at the first commit whose status is `todo`. If the PR gained commits since, append them to the queue. If a logged commit is no longer in the PR, say so.

## Build the queue

Without a log, triage every commit from `git show --stat --format='%h %s' <sha>`, opening the diff only when the stat does not settle it.

- `study`: the commit changes what the simulation computes, a contract that other code builds on, or a spec requirement. These usually touch `MCNuX/src/` or `specs/`.
- `skim`: a real change with little to understand, such as a diagnostic, a run-time check, a gate or parfile change, or a spec rewording.
- `skip`: a re-plan, a `TODO.md`-only commit, a golden re-capture, or tests alone.

Show the queue as one table with the columns of the log template below, one line per commit. Write the log with this queue. Then open the first commit that is not `skip`, in the same reply. The user may relabel any commit at any time.

Commit sizes mislead. A Ralph commit often touches dozens of files, yet the part that changes the computation is a few tens of lines in `MCNuX/src/`. That part is the subject. Tests, golden data, parfiles and `TODO.md` are evidence for it, and get one line.

## Open a commit

Read the commit's diff for `MCNuX/src/` and `specs/`, and the spec requirements its message cites, before writing anything. Ralph's commit message and `TODO.md` notes are leads about intent. The code is the fact.

Check whether a later commit of the PR rewrote the same code with `git log --oneline <sha>..<head> -- <file>`. If one did, name it in one line, so the user does not take superseded code for the current state.

Then write the opening in this shape:

````markdown
**<i>/<n> · `<sha>` · <commit subject>** · <spec ids>

**Picture.** <the physical or numerical problem, and what this commit changes about it>

**Code.** `<path>` lines <a>-<b> at `<sha>` ([GitHub](<permalink>))

```cpp
<the hunk, verbatim>
```

**Mapping.**

| Picture | Code | Line |
|---|---|---|
| <symbol or idea> | <variable or expression> | <line> |

**Set aside.** <one line: counts of test, golden and bookkeeping files>

**Flags.** <pattern names from patterns.md, or "none">
````

- **Picture.** Five sentences or fewer and at most one equation. For a topic on the gap list, give the idea in plain words before the equation. Add one sentence on the previous behavior when it motivates the change.
- **Code.** Copy the hunk from `git show <sha>`, with no paraphrase and no invented lines. Pick the hunk that carries the change in what is computed, about 40 lines at most, cut at statement boundaries. Use diff form with `+` and `-` when the change itself is the point, and the final form when the code is new. If the core spans more hunks, list each remaining one in a line (file, lines, what it does) so the user can ask for it.
- **Mapping.** One row per symbol or idea in the picture. This table answers whether the code represents the picture. Say plainly where it does not: a term with no code, code with no counterpart, a different frame or unit, or code that disagrees with its spec.
- **Flags.** Names only. The detail waits for a question.

Line numbers refer to the file at that commit. The hunk header gives them, and `git show <sha>:<path>` gives the whole file. The permalink is `https://github.com/<owner>/<repo>/blob/<full-sha>/<path>#L<a>-L<b>`. A link to the local file shows the working tree, which may sit at another revision, so add one only when the user asks to open the file locally.

Keep the opening to about one screen: the code, the table, and roughly 150 words around them. Then stop. Do not add a list of suggested questions or a comprehension check. For a `skim` commit, shrink the opening to the header, two sentences and the smallest telling hunk.

## Go deeper on request

The user's questions drive from here. Answer the question asked, at the same density as the opening: short, with code first. Follow one line of reasoning at a time. Spend several exchanges on a hard concept when the user wants that.

What usually serves each kind of question:

- **Why this form:** derive the key steps, and state frames, units and assumptions. A limiting case or a worked example with numbers often settles it faster than algebra.
- **More code:** show the surrounding function, a caller, or the parent version from `git show <sha>^:<path>`. Trace a quantity from its origin to its effect on a packet, a cell or a diagnostic.
- **The requirement:** quote the spec text before and after the commit, with its id.
- **The evidence:** name the tests that cover the change and how independent each is of the code under test. Say which wrong implementations would still pass. Separate Ralph's reports, CI results and what this session ran. MCNuX builds and tests run only inside its sandbox, so name the sandbox run that would settle an open question.
- **A flag:** give the observation, the evidence, the question from `patterns.md` that separates harmless from harmful, and what is known about its answer here. Leave the verdict to the user.

Read the code and the spec before any claim about behavior, and say when the two disagree. Keep a demonstrated defect apart from a hypothesis. After a detour, reconnect to the commit in one line.

## Record the lesson

The study log is what the user keeps, and it is also the cursor for the next session.

When the user moves on, write the commit's entry to the log, mark the commit `done` in the queue, and show the saved entry at the top of the reply. Open the next commit in the same reply. If the user corrects the entry, fix the log.

- Use the user's own words when they stated a lesson. Otherwise distill it from what they asked about and what resolved it.
- Tag the lesson `physics` (the model, the mathematics, the numerics), `code` (how MCNuX is built) or `ralph` (how Ralph worked). A commit may have more than one lesson line.
- Do not pad. If the commit taught nothing new, write `Lesson: none`.
- `Open` holds the questions that stayed unresolved. Omit the line when there are none.

A `skip` commit gets no entry. Its status in the queue is `skipped`.

The log has this shape:

```markdown
# PR <N>: <title>

MCNuX `<base>`..`<head>`. Study started <date>.

## Queue

| # | Commit | Subject | src / specs lines | Triage | Status |
|---|---|---|---|---|---|
| 1 | `<sha>` | <subject> | +63 −5 / 0 | study | done |
| 2 | `<sha>` | <subject> | 0 / 0 | skip | skipped |
| 3 | `<sha>` | <subject> | +176 −51 / +55 −45 | study | todo |

## Entries

### 1/<n> `<sha>` <subject>

- Does: <one sentence, what the commit changes in the computation>
- Lesson (physics): <one or two sentences>
- Open: <unresolved question>
```

The log is not a Docs-MCNuX doc. It may name commits, files and functions, and the doc template does not apply. Write math as `$...$` and do not hard-wrap prose.

## Finish

The log is always current, so stopping needs no ceremony. Say in one line where the study resumes.

When the queue is done:

- List the `physics` lessons. Offer `summarize-doc` for those worth a durable doc, and follow its draft approval process.
- List the `ralph` lessons. Offer to record each as a case line in `patterns.md`. Change that file only when the user asks.

Studying a PR grants no permission to edit MCNuX, to commit in either repository, or to post a review.
