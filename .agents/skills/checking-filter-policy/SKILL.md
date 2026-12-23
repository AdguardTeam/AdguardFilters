---
name: checking-filter-policy
description: >-
  Use when asked to check other items on a reported site against the AdGuard
  filter policy, or after fixing the reported problem: find extra ads,
  trackers, social widgets, popups, cookie notices, and other elements that
  AdGuard filters must block. Load it to check the whole site, not only the
  reported item.
---

# Check a Site Against the Filter Policy

## Overview

Maintainer entry point for the shared `checking-filter-policy` skill. The
shared file holds the workflow and the reference files.

## When to use

- The reported problem is fixed, and the site needs a check for other problems.
- The user asks to check other items against the filter policy.
- Do not use it to choose a rule: use the `writing-filter-rules` skill.

## Prerequisites

Check these first. If one is missing, tell the user exactly what is needed,
STOP, and wait. Do not improvise around the gap.

- A browser tool that can open a page, list network requests, run JavaScript,
  and take screenshots.
- A blocker that filters the browser: AdGuard Browser Extension or an AdGuard
  app. Use the filters from the report.

## Shared skill

Read and follow [the shared `checking-filter-policy` skill].

[the shared `checking-filter-policy` skill]: ../../../.github/filters-agent/.agents/skills/checking-filter-policy/SKILL.md

## Signed-in checks

FiltersAgent runs signed out, so signed-in cases are maintainer-only.

- Check endpoints that fire only after sign-in. Search the app's JavaScript
  for first-party API paths, then verify them while signed in.
- Example: `||api.alphasquare.co.kr/alphaquest/v1/alphaquests/visits` records
  attendance for signed-in users (`recordVisit()` on focus/visibility).

## Common mistakes

The Common mistakes are written in the [Shared skill](#shared-skill).
