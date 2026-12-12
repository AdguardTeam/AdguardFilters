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
- For the extension, a browser tool and a browser with AdGuard Browser
    Extension. The tool must open a page, list network requests, run
    JavaScript, and take screenshots. For the Chrome, Firefox, and Safari
    tools, read `.agents/docs/browsers.md`.

## 1. Pick the route

| Where the problem was reproduced | Route |
| --- | --- |
| Browser extension | [Extension](#extension-route) |
| AdGuard for iOS, in Safari, with the iPhone connected to a Mac | Maintainer adds the rule, you inspect the page |
| AdGuard for Mac, Windows, or any other iOS case | Guided: read `.agents/docs/native-apps.md` |
| AdGuard DNS | Read [references/dns-verify.md](references/dns-verify.md) |

For the iOS route in Safari, the maintainer adds the rule as in `.agents/docs/native-apps.md`. Then inspect the page
yourself as in `.agents/docs/ios-safari.md`.

## Extension route

1. Add the rule to the extension's user rules. If the browser tool cannot
    open extension pages, ask the user to add it. When the fix adds a domain
    to a shared rule, test the shared rule with only that domain.
2. Clear the site's cookies and storage, then reload.
3. Read the state back: screenshot, the blocked requests, and whether the
    element is still in the page and visible.
4. When the rule is a scriptlet, read the state that it sets: the cookie, the
    storage item, or the property. Compare it with the value in the rule. A
    scriptlet that does not accept an argument leaves the state unchanged.
5. Check what hiding can break: scrolling, clicking, video playback, and the
    main content.
6. Reload once more and open a second page of the site. A popup must not
    return.
7. Remove the user rule and confirm the problem returns. If it does not, the
    rule proved nothing.
8. If the element is hidden but the page is still broken, search the case archive
    with the `archiving-filter-cases` skill. Use the symptom as the search
    words, for example "page does not scroll". The page is still broken when:
    - The page does not scroll.
    - A button stays disabled.
    - The same dialog shows again after a reload.

    Test the fix of a matching record on the live page, then repeat steps 2-7.
    If nothing matches, or the archive is not reachable, report "Partial".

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

## 4. Draft, do not send

For a verified or partial result, read
[references/conventions.md](references/conventions.md), then draft the commit
message and the reply to the reporter. Print each in its own fenced block for
the user to copy.

Never commit, push, comment, label, or close anything.

Then, if the case was not routine, use the `archiving-filter-cases` skill to
suggest a record of it.

## Common mistakes

| Mistake | Fix |
| --- | --- |
| Testing with the old cookie still set | Clear site data first |
| Calling it verified while an empty box remains | That is partial |
| Testing only the first page load | Reload and open a second page |
| Claiming a platform works because the extension does | List it under "Not checked" |
