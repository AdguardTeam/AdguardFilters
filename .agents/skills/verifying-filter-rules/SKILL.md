---
name: verifying-filter-rules
description: >-
  Use when a candidate filter rule for AdguardFilters or the AdGuard DNS
  filter needs testing: does this rule work, check my fix, verify the rule
  FiltersAgent proposed, or before saying an issue is fixed, preparing its
  commit message, or committing, pushing, or commenting on the issue for a
  verified rule, even when a maintainer tells you to.
---

# Verify a Filter Rule

## Overview

A rule is verified only when the problem was observed without it and is gone
with it. A rule that parses, or a selector that matches, is not verified.

## When to use

- A candidate rule needs testing, or an issue is about to be called fixed, or
  its commit message is about to be prepared.
- Do not use it to establish that a report is real: use the
  `reproducing-filter-reports` skill. Do not use it to choose the rule: use
  the `writing-filter-rules` skill.

## Prerequisites

Check these first. If one is missing, tell the user what is needed and STOP.

- The candidate rule.
- The problem observed without the rule. If nobody has observed it, reproduce
  it first with the `reproducing-filter-reports` skill.
- For the browsers, a browser tool and a browser with AdGuard Browser
  Extension. The tool must open a page, list network requests, run
  JavaScript, and take screenshots. For the Chrome, Firefox, and Safari
  tools, read `.agents/docs/browsers.md`.

## 1. Test the rule

1. The rules in this repository are separate from AdGuard's user rules. Ask the user to
   add the rule to their user rules. If a fix adds a domain to a shared rule, test that
   shared rule with that domain alone.
2. Clear the site's cookies and storage, then reload.
3. Read the state back: screenshot, the blocked requests, and whether the
   element is still in the page and visible.
4. When the rule is a scriptlet, read the state that it sets: the cookie, the
   storage item, or the property. Compare it with the value in the rule. A
   scriptlet that does not accept an argument leaves the state unchanged.
5. Check what hiding can break: scrolling, clicking, video playback, and the
   main content. For an anti-adblock popup, the content is unlocked, scrolling
   works, and the popup does not return.
   When a rule moves or hides a fixed header, open each menu and drawer. Check
   its position and height, then close it.
6. Reload once more and open a second page of the site. A popup must not
   return.
7. Remove the user rule and confirm the problem returns. If it does not, the
   rule proved nothing.
8. If the element is hidden but the page is still broken, report "Partial". The
   page is still broken when:
   - The page does not scroll.
   - A button stays disabled.
   - The same dialog shows again after a reload.

## 2. Check the file

If you edited a filter file and the checkout has its dependencies installed:

```bash
npx aglint <file>
```

## 3. Report the result

Give exactly one result:

| Result | Meaning |
| --- | --- |
| Verified | The problem is gone with the rule and returns without it |
| Partial | Something is still visible or broken |
| Failed | No change |
| Not verified | The check could not be run |

Follow it with:

- **Rule** as tested.
- **Still visible**: every leftover, even a blank box.
- **Observed by**: `agent` or `maintainer`.
- **Not checked**: platforms and pages you did not try.

For pull request screenshots, read the `reproducing-filter-reports` skill,
section `Screenshots for a pull request`.

Never commit, push, comment, label, or close anything.

## Common mistakes

| Mistake | Fix |
| --- | --- |
| Testing with the old cookie still set | Clear site data first |
| Calling it verified while an empty box remains | That is partial |
| Testing only the first page load | Reload and open a second page |
| Moving a fixed header without opening the menus | Open each menu and check for gaps |
