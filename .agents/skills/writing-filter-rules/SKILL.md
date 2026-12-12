---
name: writing-filter-rules
description: >-
  Use when writing, proposing or reviewing a filtering rule for a report in
  AdguardFilters: how maintainers fix a site, whether to hide an anti-adblock
  popup or neutralize its detector, extending a shared rule, a cookie banner
  of a consent platform, a subscription or news-source button, or an ad that
  opens in a new tab on click, or a rule that injects a scriptlet, sets a
  cookie or sets a storage item. Load it before the rule is final.
---

# Write a Filter Rule

## Overview

How this repository's maintainers write rules. These rules come on top of the
filter policy and take precedence over your own judgement of which rule is
best. Maintainers add a rule here whenever they keep fixing proposals the same
way.

## When to use

- A rule is about to be written, proposed, or reviewed for a report.
- Do not use it to find the file or line: use the `placing-filter-rules` skill
    once the rule is decided. Do not use it to test the rule: use the
    `verifying-filter-rules` skill.

## Prerequisites

Check these first. If one is missing, tell the user what is needed and STOP.

- An AdguardFilters checkout in the workspace.
- A browser tool that can open a page, list network requests, and take
    screenshots, to check the whole reported site. For the Chrome, Firefox, and
    Safari tools, read `.agents/docs/browsers.md`.

## The report is the start, not the whole fix

Fix the problem in the report first. Then check the reported site for other
problems and fix them in the same change.

A problem is an element or a request that AdGuard filters must block under the
filter policy:

- [AdGuard filter policy](https://raw.githubusercontent.com/AdguardTeam/KnowledgeBase/refs/heads/master/docs/general/ad-filtering/filter-policy.md)

The policy lists them in the sections named "The purpose of these filters", one
for each filter.

Check the whole site, including subdocuments. Open one page of each page type,
for example the home page, one article and one news item. Check the mobile
version the same way. Language versions usually share a layout: check one more
version in addition to the version in the report.

Find the extra problems yourself: capture the requests and take the
screenshots.

When the policy leaves the decision to a maintainer, do not add the rule.
Describe the problem in the answer.

Work on the reported site only. Do not add, change or remove rules for other
domains. Add the reported domain to a shared rule when the fix fits it.

A rule can stop working after a site redesign or an update. Do not remove a
rule that no longer finds anything. Report it in the answer: the file, the
rule, and the reason to remove it. The report includes shared rules and rules
for other sites. The maintainer decides the removal.

When a rule now hides content or blocks a request that the reported site needs,
remove the reported domain from it. Leave the domains of other sites in place.
When the rule lists only the reported site, remove the whole rule.

## Rules by case

Read the file that fits the case. More than one can apply.

| Case | Read |
| --- | --- |
| Anti-adblock popup or wall | [references/anti-adblock-popups.md](references/anti-adblock-popups.md) |
| The fix may fit a rule that lists many sites | [references/shared-rules.md](references/shared-rules.md) |
| Cookie banner | [references/cookie-banners.md](references/cookie-banners.md) |
| Subscription or news-source button | [references/subscription-buttons.md](references/subscription-buttons.md) |
| A click opens an ad in a new tab or window | [references/click-popups.md](references/click-popups.md) |
| The rule is a scriptlet (`#%#//scriptlet(...)`) | [references/scriptlets.md](references/scriptlets.md) |

Decide the rule first. Then use the `placing-filter-rules` skill to find the file and the line for it.
