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
- Do not use it to check the site for other problems: use the
    `checking-filter-policy` skill.

## Rules by case

Read the file that fits the case. More than one can apply.

| Case | Read |
| --- | --- |
| Anti-adblock popup or wall | [references/anti-adblock-popups.md](references/anti-adblock-popups.md) |
| Cookie banner | [references/cookie-banners.md](references/cookie-banners.md) |
| Subscription or news-source button | [references/subscription-buttons.md](references/subscription-buttons.md) |
| A click opens an ad in a new tab or window | [references/click-popups.md](references/click-popups.md) |
| The rule is a scriptlet (`#%#//scriptlet(...)`) | [references/scriptlets.md](references/scriptlets.md) |

Decide the rule first. Then find the file and the line for it.
