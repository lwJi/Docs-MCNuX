# Docs-MCNuX

Companion notes for MCNuX (`../../repos/MCNuX`). The goal is recall: months later, a doc should bring back what was learned and why it mattered, without re-reading the code.

## Workflow

1. The user asks a question about MCNuX and we discuss it until the topic is understood. Read the MCNuX code and specs before making claims about behavior, and say so when the two disagree.
2. When the user is ready to summarize, follow the `summarize-doc` skill in `.agents/skills/summarize-doc/SKILL.md`. It drafts the docs in the template for review.
3. Write to this repo only after the user approves the drafts. The skill's write phase covers the docs, [[README]], [[references]] and the lists below. Load the skill again if its text has left the context.
4. After any later edit to a doc, run `python3 .agents/skills/summarize-doc/scripts/lint_docs.py` from the repo root.

The rules below define a doc and apply to every edit. The skill holds only the procedure, the template and the lint script.

## Content rules

- Record durable content only: equations, derivations, models, assumptions, approximations, units and conventions.
- Leave out function names, file paths and APIs. The only code-side references are spec ids such as `[MCNX-GEO-03]`, in the "In MCNuX" section.
- Use the notation in [[conventions]]. A doc defines only symbols that are not listed there.
- Cite papers as arXiv id plus equation number, and register each new paper in [[references]].
- Derivations give the key steps. Write out in full only the steps the user asked about in discussion.

## Assumed background

Skip background on what is known; spend the words on the gaps. Update both lists as discussions reveal more.

- Known: 3+1 general relativity, basic radiative transfer, the Poisson distribution, the standard error of a sample mean and of a sample variance.
- Gaps: Monte Carlo transport methods, weak-interaction microphysics, probability and statistics (distributions, estimator errors).
- For a gap topic, explain the main idea in plain words before any formula.

## Style

- Obsidian only: `[[wikilinks]]`, callouts, `$...$` and `$$...$$` math.
- Plain declarative sentences in the present tense. No narrative of the discussion itself.
- State units for every dimensional quantity and every numeric value.
- Number an equation only if the text refers back to it.
- Use one term for one quantity or concept. Never use a synonym for a term that is already defined.
- Keep each sentence to 25 words or fewer, with one idea per sentence.
- Use the active voice. Make the actor or the quantity the subject.
- Keep noun clusters to three words or fewer.
- Keep each paragraph to one topic and six sentences or fewer.

## Layout

- One doc per concept with one headline result. If the summary needs two short answers, write two docs.
- Docs live in area folders, created when their first doc lands. The areas are listed in [[README]].
- File names are kebab-case concept slugs, unique across the repo, with no number prefixes.
- Every new doc gets one line in [[README]]: its link and its one-sentence takeaway.
- Every doc follows the template in `.agents/skills/summarize-doc/assets/doc-template.md`, the only copy.

## Study logs

`study/` holds one log per MCNuX PR, written by the `study-pr` skill in `.agents/skills/study-pr/SKILL.md`. A study log is not a doc.

- The content, style and layout rules above do not apply to it, and the lint script skips it.
- It may name commits, files and functions.
- The skill appends an entry when the user moves to the next commit, with no draft review. The user corrects an entry afterwards.
- A lesson becomes a doc only through `summarize-doc`.
