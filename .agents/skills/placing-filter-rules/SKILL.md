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

Search before writing. The placement policy is already written upstream: search
a local checkout for the place it describes.

## When to use

- A rule is about to be added or changed and its file, section, or line is not
    decided, even if the rule text is written.
- Do not use it to decide what the rule should be: use the `writing-filter-rules`
    skill. Do not use it to test a rule: use the `verifying-filter-rules` skill.

## Prerequisites

An AdguardFilters checkout in the workspace. If there is none, ask the user
for its path and STOP until you have it. Run `git status` there and tell the
user if the checkout is behind `master`.

## 1. Read the policy

Read these in the checkout, every time. They win over this skill's search
order.

- The `writing-filter-rules` skill, for the case at hand
- `CONTRIBUTING.md`, sections `Rule placement` and `Repository structure`

For rule syntax or the filter policy, find the document in
`.agents/docs/kb-llm.txt`.

Without these files in the checkout, read them from
`https://raw.githubusercontent.com/AdguardTeam/AdguardFilters/master/<path>`.

Read the placement reference that fits the case. More than one can apply.

| Case | Read |
| --- | --- |
| The fix may fit a shared rule | [references/shared-rules.md](references/shared-rules.md) |
| Cookie banner | [references/cookie-banners.md](references/cookie-banners.md) |
| Subscription or news-source button | [references/subscription-buttons.md](references/subscription-buttons.md) |
| The fix is DNS-level | [references/dns-placement.md](references/dns-placement.md) |

## 2. Search

From the repository root:

```bash
# Rules of the reported site
grep -rnF 'example.com' --include='*.txt' .

# Rules for a script host
grep -rnF '||cdn.vendor.com^' --include='*.txt' .

# Rules for a selector
grep -rnF '##.banner-class' --include='*.txt' .

# Outline of a file: its sections and groups
grep -nE '^! (!?SECTION|START|END)' <file>

# Comments naming a vendor
grep -rniE '^!.*vendor' --include='*.txt' .
```

Search in this order, and stop at the first hit that the policy says to use:

1. The site's own rules.
2. A shared rule for the same script host.
3. A shared rule for the same selector or scriptlet.
4. A comment or `! START:` group naming the vendor.
5. Rules of the same kind, to find the file for a new rule.

For selectors, also try the variants: `##`, `#?#`, `#$#`, `#%#`, with and
without the leading tag or `body`.

After a hit, read about 20 lines around it. The comments there say which rule
fits which case, and whether the group belongs to one project only.

## 3. Report the place

- **File** and **line**.
- **Change**: a new rule, or the domain added to an existing rule. Show the
    line before and after.
- **Why there**: the matching line of the policy, or the neighbor rules.
- **Searched**: what you searched for and found nothing, when proposing a new
    rule.

Edit the file only if the user asks. Never commit.

## Common mistakes

| Mistake | Fix |
| --- | --- |
| Concluding no shared rule exists after one host search | Search the selector, the vendor name, and the file outline |
| Searching with a selector written differently from the rule | Try shorter fragments, such as the class name alone |
| Reading only the matching line | Read the lines around it |
