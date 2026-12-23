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

Fix the problem in the report first. Then check the reported site for other
problems and fix them in the same change.

A problem is an element or a request that AdGuard filters must block under the
filter policy:

- [AdGuard filter policy](https://raw.githubusercontent.com/AdguardTeam/KnowledgeBase/refs/heads/master/docs/general/ad-filtering/filter-policy.md)

The policy lists them in the sections named "The purpose of these filters", one
for each filter.

## When to use

- The reported problem is fixed, and the site needs a check for other problems.
- The user asks to check other items against the filter policy.
- Do not use it to choose a rule: use the `writing-filter-rules` skill.

## Check the whole site

Check the whole site, including subdocuments. Open one page of each page type,
for example the home page, one article and one news item. Check the mobile
version the same way. Language versions usually share a layout: check one more
version in addition to the version in the report.

Find the extra problems yourself: capture the requests and take the
screenshots.

Work on the reported site only. Do not add, change or remove rules for other
domains. Add the reported domain to a shared rule when the fix fits it.

When the policy leaves the decision to a maintainer, do not add the rule.
Describe the problem in the answer.

## Workflows by filter policy

Read the file that fits the policy. More than one can apply.

| Filter policy | Filters | Read |
| --- | --- | --- |
| Ad blocking | Base, Mobile Ads, regional filters | [references/ad-blocking.md](references/ad-blocking.md) |
| Tracking protection | Tracking Protection, URL Tracking, Mail Tracking | [references/tracking-protection.md](references/tracking-protection.md) |
| Annoyance | Cookie Notices, Popups, Mobile App Banners, Widgets, Other Annoyances | [references/annoyance.md](references/annoyance.md) |
| Social media | Social Media | [references/social-media.md](references/social-media.md) |

## Report each finding

Record each finding with these items:

- The page URL and the viewport.
- The element selector or the request URL.
- The matching section of the filter policy.
- The evidence: a screenshot or the captured request.
- A note when the policy leaves the decision to a maintainer.

Then use the `writing-filter-rules` skill for each finding.

## Report coverage

End every answer with a short **Coverage** section. A report without it is
incomplete. Include:

- Desktop and mobile page URLs opened.
- Routes attempted but unavailable, login-gated, or redirected.
- Network checks performed, or not performed.
- Trackers checked: first-party endpoints and third-party hosts. State the
  result even when none are found.
- Chat and AI-chat widgets checked, including header buttons and floating
  launchers. State the result even when none are found.

## Common mistakes

| Mistake | Fix |
| --- | --- |
| Stopping after fixing the reported problem | The report is the start, not the whole fix: check the whole site |
| Reporting no other findings after inspecting only one page type | Check every page type and viewport in Coverage |
| Reporting no trackers after checking third-party hosts only | Check first-party API paths and app JS for endpoints |
| Missing a chat or AI-chat widget | Inspect header buttons, floating launchers, and lazy chat panels |
