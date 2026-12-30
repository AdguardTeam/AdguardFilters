---
name: placing-filter-rules
description: >-
  Use when about to add or change a rule in AdguardFilters and the file, the
  section, or the line is not yet decided: where does this rule go, is there a
  shared rule to extend, does this site or consent platform already have
  rules, which file fixes a DNS block. Load it even when the rule text is
  already written.
---

# Place a Filter Rule

## Overview

Maintainer entry point for the shared `placing-filter-rules` skill. The shared
file holds the workflow and the reference files.

## When to use

- A rule is about to be added or changed and its file, section, or line is not
  decided, even if the rule text is written.
- Do not use it to decide what the rule should be: use the `writing-filter-rules`
  skill. Do not use it to test a rule: use the `verifying-filter-rules` skill.

## Prerequisites

An AdguardFilters checkout in the workspace. If there is none, ask the user
for its path and STOP until you have it. Run `git status` there and tell the
user if the checkout is behind `master`.

## Shared skill

Read and follow [the shared `placing-filter-rules` skill].

[the shared `placing-filter-rules` skill]: ../../../.github/filters-agent/.agents/skills/placing-filter-rules/SKILL.md

## Local search

In a local checkout, use `grep` or `rg` from the repository root. Examples:

```bash
# Rules of the reported site
grep -rnF 'example.com' --include='*.txt' .

# Rules for a script host
grep -rnF '||cdn.vendor.com^' --include='*.txt' .

# Rules for a selector
grep -rnF '##.banner-class' --include='*.txt' .

# Outline of a file: its sections and groups, with indented headings
grep -nE '^!\s*(!?SECTION|START|END)' <file>

# Comments naming a vendor
grep -rniE '^!.*vendor' --include='*.txt' .
```

For rule syntax or the filter policy, find the document in
`.agents/docs/kb-llm.txt`. Read the local `CONTRIBUTING.md` and the reference
files in the shared skill folder.

## Common mistakes

The Common mistakes are written in the [Shared skill](#shared-skill).
