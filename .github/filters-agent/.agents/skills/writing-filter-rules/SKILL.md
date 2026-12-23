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

How this repository's maintainers write rules. These rules come on top of the
filter policy and take precedence over your own judgement of which rule is
best. Maintainers add a rule here whenever they keep fixing proposals the same
way.

## When to use

- A rule is about to be written, proposed, or reviewed for a report.
- Do not use it to check the site for other problems: use the
  `checking-filter-policy` skill.

## Cosmetic rules: hide the wrapper

Check whether the reported element has a wrapper element before writing a
cosmetic rule. Hiding only the inner element can leave an empty box.

Hide the smallest wrapper that holds only the reported element. Use `:has()`
to match that wrapper by its content. Do not hide a wrapper that holds other
content.

## Rules that break the site or stop working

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
| Annoyance popup, modal, or overlay, including self-promotion | [references/annoyance-popups.md](references/annoyance-popups.md) |
| Anti-adblock popup or wall | [references/anti-adblock-popups.md](references/anti-adblock-popups.md) |
| The fix may fit a rule that lists many sites | [references/shared-rules.md](references/shared-rules.md) |
| Cookie banner | [references/cookie-banners.md](references/cookie-banners.md) |
| Subscription or news-source button | [references/subscription-buttons.md](references/subscription-buttons.md) |
| A click opens an ad in a new tab or window | [references/click-popups.md](references/click-popups.md) |
| The rule is a scriptlet (`#%#//scriptlet(...)`) | [references/scriptlets.md](references/scriptlets.md) |

Decide the rule first. Then find the file and the line for it.

## Common mistakes

| Mistake | Fix |
| --- | --- |
| Hiding only the inner element | Check the wrapper element and hide the wrapper that removes the leftover |
| Using a normal scriptlet that rejects an argument | Use the matching `trusted-` scriptlet |
