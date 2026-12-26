---
name: ask-filters
description: >-
  Use when the user types /ask-filters or asks which filter skill or flow fits
  a filter report, rule fix, policy check, verification, rule cleanup, or skill
  update.
disable-model-invocation: true
argument-hint: "[request or issue]"
---

# Ask Filters

## Overview

Answer which filter skill or flow fits the request, or show the skill chain
for the flow. Load each skill when its step starts. Stop before any commit,
push, comment, or label.

## When to use

- The user types `/ask-filters`, or asks which filter skill or flow fits.

## Prerequisites

Check for the skill files in `.agents/skills/`. If a skill or a tool is
missing, tell the user to run `/setup-maintainer-skills` and STOP.

## Help

When the user asks which skill or flow fits, answer the question and stop. Do
not start the work until the user asks for it. Read a skill's `SKILL.md`
before you state what it does. If the request is unclear, ask one
multiple-choice question.

## Main flow: fix a filter report

1. `reproducing-filter-reports`: reproduce the reported problem.
2. `writing-filter-rules`: choose and write the rule for the reported problem.
3. `placing-filter-rules`: find the file, the section, the line, or the shared
   rule.
4. `verifying-filter-rules`: test the rule and report the result.
5. `checking-filter-policy`: check the reported site for other problems.
6. For each extra problem, repeat `writing-filter-rules`,
   `placing-filter-rules`, and `verifying-filter-rules`.
7. When the session taught a new rule or a missing step, use
   `retro-filters`.

## Flow: clean up old rules

1. `pruning-filter-rules`: check the old rules and decide what to change.
2. For each rewrite, load `writing-filter-rules` and then
   `verifying-filter-rules`.
3. Return to `pruning-filter-rules` for the review.

## Single requests

Send a request for one task to one skill.

| Request | Skill |
| --- | --- |
| Reproduce a report only | `reproducing-filter-reports` |
| Check other items only | `checking-filter-policy` |
| Decide and write a rule only | `writing-filter-rules` |
| Find the place for a rule only | `placing-filter-rules` |
| Test a rule only | `verifying-filter-rules` |
| Clean up old rules only | `pruning-filter-rules` |
| Update the skills from a session | `retro-filters` |

## Common mistakes

