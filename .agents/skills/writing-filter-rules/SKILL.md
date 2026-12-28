---
name: writing-filter-rules
description: >-
  Use when writing, fixing, testing, or categorizing a filtering rule for a
  report in AdguardFilters: network blocking, element hiding, CSS, extended
  CSS, HTML filtering, scriptlets, JavaScript rules, anti-adblock popups,
  cookie banners, subscription buttons, click popups, rules that set a cookie
  or storage item, or rules that break the site or stop working. Load it
  before the rule is final.
---

# Write a Filter Rule

## Overview

Maintainer entry point for the shared `writing-filter-rules` skill. The shared
file holds the rule-quality guidance and the reference files.

## When to use

- A rule is about to be written, proposed, or reviewed for a report.
- Do not use it to check the site for other problems: use the
  `checking-filter-policy` skill.
- Do not use it to choose the file or the line: use the `placing-filter-rules`
  skill.

## Prerequisites

Check this first. If it is missing, tell the user exactly what is needed,
STOP, and wait. Do not improvise around the gap.

- Access to the AdguardFilters filter files, in a local checkout or through a
  search tool for the repository.

## Shared skill

Read and follow [the shared `writing-filter-rules` skill].

[the shared `writing-filter-rules` skill]: ../../../.github/filters-agent/.agents/skills/writing-filter-rules/SKILL.md

## Rules that break the site or stop working

A rule can stop working after a site redesign or an update. Do not remove a
rule that no longer finds anything. Report it in the answer: the file, the
rule, and the reason to remove it. The report includes shared rules and rules
for other sites. The maintainer decides the removal.

When a rule now hides content or blocks a request that the reported site needs,
remove the reported domain from it. Leave the domains of other sites in place.
When the rule lists only the reported site, remove the whole rule.

## Common mistakes

The Common mistakes are written in the [Shared skill](#shared-skill).
