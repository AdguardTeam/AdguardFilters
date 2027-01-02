---
name: placing-filter-rules
description: >-
  Use when about to add or change a rule in AdguardFilters and the file, the
  section, or the line is not yet decided: where does this rule go, is there a
  shared rule to extend, does this site or consent platform already have
  rules, which file fixes a DNS block. Load it even when the rule text is
  already written.
---

<!-- markdownlint-disable MD013 -->

# Place a Filter Rule

## Overview

Search before writing. The placement policy is already written upstream:
search the repository for the place it describes.

## When to use

- A rule is about to be added or changed and its file, section, or line is not
  decided, even if the rule text is written.
- Do not use it to decide what the rule should be: use the `writing-filter-rules`
  skill.
- Do not use it to test a rule: follow the run's verification guidance.
- Do not use it to check the site for other problems: use the
  `checking-filter-policy` skill.

## 1. Read the policy

Read these every time. They win over this skill's search order.

- `CONTRIBUTING.md`, sections `Rule placement` and `Repository structure`:
  <https://raw.githubusercontent.com/AdguardTeam/AdguardFilters/master/CONTRIBUTING.md>
- The reference file that fits the case. More than one can apply.

| Case | Read |
| --- | --- |
| The fix may fit a rule that lists many sites | [references/shared-rules.md](references/shared-rules.md) |
| Annoyance popup, modal, or overlay, including self-promotion | [references/annoyance-popups.md](references/annoyance-popups.md) |
| Cookie banner | [references/cookie-banners.md](references/cookie-banners.md) |
| Subscription or news-source button | [references/subscription-buttons.md](references/subscription-buttons.md) |
| The fix is DNS-level | [references/dns-placement.md](references/dns-placement.md) |

For rule syntax or the filter policy, use these documents:

- Filter rule syntax: <https://raw.githubusercontent.com/AdguardTeam/KnowledgeBase/refs/heads/master/docs/general/ad-filtering/create-own-filters.md>
- Filter policy: <https://raw.githubusercontent.com/AdguardTeam/KnowledgeBase/refs/heads/master/docs/general/ad-filtering/filter-policy.md>

## 2. Search

Use the repository search tool to find:

- Rules of the reported site: the hostname.
- Rules for a script host: the URL pattern as the rules write it, such as
  `||cdn.vendor.com^`.
- Rules for a selector: the selector exactly as the rule writes it, such as
  `##.banner-class`.

Search in this order, and stop at the first hit that the policy says to use:

1. The site's own rules.
2. A shared rule for the same script host.
3. A shared rule for the same selector or scriptlet.
4. A `! START:` group or a comment naming the vendor.
5. Rules of the same kind, to find the file for a new rule.

Check `! START:` groups and vendor comments by reading the relevant section and
the lines around existing rules.

For selectors, also try the variants: `##`, `#?#`, `#$#`, `#%#`, with and
without the leading tag or `body`.

After a hit, read about 20 lines around it. The comments there say which rule
fits which case, and whether the group belongs to one project only.

For a new rule, read the inner blocks of the section. Indented `!   SECTION:`
headings and platform sections, such as `Mobile sites only`, divide a section
into blocks. Put the rule in the block whose rules match its platform and shape.
Place the rule at the top of that block, after its `!` separator. Keep a comment
block next to the rules below it. Do not insert a rule between a comment block
and its rules.

Example: the mobile-layout app banner belongs in `Mobile apps - Mobile sites
only`, not in `Mobile apps - Regular rules`. A shared chat-widget host rule
belongs in `Widgets - Chats (generic)` with the other `||host^$third-party`
vendor rules.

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
| Concluding no shared rule exists after one host search | Search the selector, the vendor name, and the file's sections |
| Searching with a selector written differently from the rule | Try shorter fragments, such as the class name alone |
| Reading only the matching line | Read the lines around it |
| Placing a rule under the outer section header | Put the rule in the inner block for its platform and shape |
| Putting a new rule under a comment for other rules | Keep that comment with its rules. Start a new block |
| Putting an app-install popup in the Popups filter | Use the Mobile App Banners filter. A specific category has priority |
