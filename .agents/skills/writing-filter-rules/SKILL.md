---
name: writing-filter-rules
description: >-
  Use when writing, proposing or reviewing a filtering rule for a report in
  AdguardFilters: how maintainers fix a site, whether to hide an anti-adblock
  popup or neutralize its detector, extending a shared rule, a cookie banner
  of a consent platform, a subscription or news-source button, an ad that
  opens in a new tab on click, a rule that injects a scriptlet, sets a
  cookie or sets a storage item, or a rule that breaks the site or no longer
  matches. Load it before the rule is final.
---

# Write a Filter Rule

## Overview

Maintainer entry point for the shared `writing-filter-rules` skill. The shared
file holds the rules and the reference files.

## When to use

- A rule is about to be written, proposed, or reviewed for a report.
- Do not use it to check the site for other problems: use the
  `checking-filter-policy` skill.

## Prerequisites

Check this first. If it is missing, tell the user exactly what is needed,
STOP, and wait. Do not improvise around the gap.

- Access to the AdguardFilters filter files, in a local checkout or through a
  search tool for the repository.

## Shared skill

Read and follow [the shared `writing-filter-rules` skill].

[the shared `writing-filter-rules` skill]: ../../../.github/filters-agent/.agents/skills/writing-filter-rules/SKILL.md

## Common mistakes

The Common mistakes are written in the [Shared skill](#shared-skill).
