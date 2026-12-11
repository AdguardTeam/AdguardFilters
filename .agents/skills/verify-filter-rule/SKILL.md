---
name: verify-filter-rule
description: >-
  Use when a candidate filter rule for AdguardFilters or the AdGuard DNS
  filter needs testing: does this rule work, check my fix, verify the rule
  FiltersAgent proposed, or before saying an issue is fixed or preparing its
  commit message.
---

# Verify a Filter Rule

A rule is verified only when the problem was observed without it and is gone
with it. A rule that parses, or a selector that matches, is not verified.

## Prerequisites

Check these first. If one is missing, tell the user what is needed and STOP.

- The candidate rule.
- The problem observed without the rule. If nobody has observed it, reproduce
    it first with the `reproduce-filter-report` skill.
- For the extension: a browser tool that can open a page, list network
    requests, run JavaScript, and take screenshots, and a browser with AdGuard
    Browser Extension. For the Chrome, Firefox, and Safari tools, read
    `.agents/docs/browsers.md`.

## 1. Pick the route

| Where the problem was reproduced | Route |
| --- | --- |
| Browser extension | [Extension](#extension-route) |
| AdGuard for iOS, in Safari, with the iPhone connected to a Mac | The maintainer adds the rule (`.agents/docs/native-apps.md`), then inspect the page yourself (`.agents/docs/ios-safari.md`) |
| AdGuard for Mac, Windows, or any other iOS case | Guided: read `.agents/docs/native-apps.md` |
| AdGuard DNS | Read [references/dns-verify.md](references/dns-verify.md) |

## Extension route

1. Add the rule to the extension's user rules. If the browser tool cannot
    open extension pages, ask the user to add it. When the fix adds a domain
    to a shared rule, test the shared rule with only that domain.
2. Clear the site's cookies and storage, then reload.
3. Read the state back: screenshot, the blocked requests, and whether the
    element is still in the page and visible.
4. Check what hiding can break: scrolling, clicking, video playback, and the
    main content.
5. Reload once more and open a second page of the site. A popup must not come
    back.
6. Remove the user rule and confirm the problem returns. If it does not, the
    rule proved nothing.

If the element is hidden but the page still does not scroll, buttons stay
disabled, or the dialog returns, use the `archive-filter-case` skill to look
for a similar earlier case before changing the rule.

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

Then, if the case was not routine, use the `archive-filter-case` skill to
suggest a record of it.

## Common mistakes

| Mistake | Fix |
| --- | --- |
| Testing with the old cookie still set | Clear site data first |
| Calling it verified while an empty box remains | That is partial |
| Testing only the first page load | Reload and open a second page |
| Claiming a platform works because the extension does | List it under "Not checked" |
