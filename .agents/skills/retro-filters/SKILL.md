---
name: retro-filters
description: >-
  Use when the user types /retro-filters, asks for a retro that updates
  AdguardFilters skills, corrects the same mistake again, names a missing skill
  step, or finds an outdated skill instruction.
---

# Update Filter Skills from a Session

## Overview

Turn what a session taught into updates to the filter skills. Put each lesson
in the file that owns its task. Do not commit.

## When to use

- The user types `/retro-filters`.
- The user asks for a retro on the current session and updates the skills.
- The user asks to add a session lesson to the maintainer or shared skills.
- The user corrects the same mistake again or names a missing skill step.
- The user finds an outdated skill instruction.
- Do not use it to fix a filter report: use `reproducing-filter-reports` and
  `writing-filter-rules`.

## Prerequisites

Check these first. If one is missing, tell the user exactly what is needed,
STOP, and wait. Do not improvise around the gap.

- An AdguardFilters checkout in the workspace.
- The session history from the current session, or the one the user names.
- Session records from this workspace only. Never read records of other
  projects.
- The `writing-skills` skill of the `skill-writer` plugin.

Read these before you edit:

- The `writing-skills` skill of the `skill-writer` plugin.
- `.agents/README.md`, section `Writing rules for the skills`.
- The target `SKILL.md` and its `references/` files.

## 1. Collect the lessons

Read the session from the first request to now. For a history over several
sessions, split it into slices and read them in parallel.

When you update an existing lesson, read history since the skill last changed:

```sh
git log -1 --format=%cI <skill-file>
```

Look for these signals:

- A user correction, or the same mistake twice.
- A check that stopped too early, or a page type that was skipped.
- A navigation gap: files or steps that took too long to find.
- An automated check that can catch the mistake, or a missing check in the
  repository scripts or CI.
- A mechanical rule that a linter, hook, or CI job can enforce.
- An example or rule that did not match the repository.
- An expensive tool call that a smaller command can replace.
- An instruction in a skill, `README.md`, or `AGENTS.md` that changes no
  behavior.
- Information the agent could not reach, such as logs or read-only access.

Use a real issue or two sessions as evidence for a general rule. Drop a
one-off preference that another session contradicts.

Drop a lesson that the target skill file already states. Quote the existing
line and stop for that item.

## 2. Choose the home

| Lesson | Where |
| --- | --- |
| General rule for FiltersAgent and maintainers | `.github/filters-agent/.agents/skills/<name>/` |
| Signed-in or maintainer-only case | `.agents/skills/<name>/SKILL.md` |
| Bot-only behavior or run instruction | `.github/filters-agent/AGENTS.md` |
| People-facing documentation | `.agents/README.md` or `.agents/docs/` |
| Mechanical check for a rule | Linter config, pre-commit hook, or CI workflow |

FiltersAgent runs signed out. Do not put signed-in cases or maintainer tools
in the shared folders under `.github/filters-agent/`.

Before you add shared text or a file, read `.github/filters-agent/README.md`.
Read sections `Edit AGENTS.md` and `Add a skill`.

Keep `AGENTS.md` short. Use a skill or a doc pointer for longer text.

Read `package.json` scripts and CI workflows before you propose a new check.
Fix an existing check before you add a written rule.

## 3. Present the candidates

List each candidate in order of severity:

- **Where**: the skill file and the reference file.
- **Change**: one line for the new rule, step, or example.
- **Evidence**: the correction, event, or check in this session.
- **Applies to**: shared, maintainer, or people documentation.

Ask which candidates to apply. Apply only the ones the user picks.

When the scope is unclear, ask one or two multiple-choice questions. Give four
to six options for each. Add one free-form question for what the options miss.

## 4. Edit the skills

Follow the `writing-skills` skill of the `skill-writer` plugin and the
repository rules in `.agents/README.md`, section `Writing rules for the
skills`:

- Keep each rule in the skill that owns its task.
- State the condition, the action, and the result.
- Add a `Common mistakes` row for each repeated mistake.
- Add an example from a real issue without private detail.
- Reference other skills by name. Do not inline their content.
- Keep sections minimal. Add a section only for a specific rule.
- Keep the text operational. Do not add metaphors.
- Respect the FiltersAgent loader limits in `.agents/README.md`.
- Use simplified technical English and short instructions.

Keep the target file's structure: Overview, When to use, Prerequisites,
steps, report, and Common mistakes. Put long tables and examples in
`references/`, and add a row to the table in `SKILL.md`.

When you update an existing skill, keep sections the user did not contradict.
Revise sections with new evidence. Add sections only for new rules.

When the lesson needs a new skill, add it to `.agents/README.md` and
`ask-filters`.

Keep the skill short. It is not a manual. Show the draft and ask for feedback
before the last check.

## 5. Check the result

Run markdownlint on each changed Markdown file:

```sh
npx markdownlint <file>...
```

If the edit also changes a filter file, run `npx aglint <file>` too.

Check the target skill against the `writing-skills` skill of the
`skill-writer` plugin and the repository rule list. Check these repository
items too:

- The `Common mistakes` table has a row for each repeated mistake.
- The text follows simplified technical English.

Read the changed files again. Check the voice, the links, and that no private
detail remains.

## 6. Report the changes

Name each changed file and the rule or step you changed. Say which candidates
you left out and why. Tell the user to run `/setup-maintainer-skills` after a
new skill. Do not commit, push, or comment.

## Common mistakes

| Mistake | Fix |
| --- | --- |
| Adding a shared rule for a signed-in case | Keep signed-in cases in the maintainer skill |
| Codifying a one-off preference | Require repeated evidence for a general rule |
| Writing a rule that a linter can enforce | Add or fix the check instead |
| Reading session records from other projects | Read only this workspace |
| Pasting another skill's text into the draft | Reference the skill by path |
| Writing a workflow summary in the description | List triggers only |
| Applying a candidate that the user did not pick | Present the list first |
| Keeping session transcripts in the skill | Write the lesson only |
| Editing a skill without reading its references | Read the target skill first |
