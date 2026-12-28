# Allowlists and exceptions

How to fix a page broken by a rule. Find the exact rule or request causing the
breakage, then add the narrowest exception.

## Find the cause

1. Reproduce the broken page in a browser session and capture requests, DOM,
   and console messages.
2. Check whether a user rule you added causes it: remove the candidate rule and
   reload. If built-in filters cause it, test with a narrow exception or
   `$badfilter` for the exact rule.
3. Isolate the symptom: missing content, blocked script, hidden element, broken
   click, broken scroll, or console error. Capture the failing request URL or
   selector.

## Choose the narrowest exception

- **Narrow the blocking rule.** If you are writing a rule that blocks a request
  needed by the page, exclude the site with `$domain` or `~domain`, or use a
  path-specific blocking rule instead of a blanket host block.
- **Disable one exact blocking rule.** Use `$badfilter` with the exact rule text
  when a rule cannot be edited, for example `||ads.example^$badfilter`. When
  only a modifier-scoped rule should be disabled, include its modifiers, for
  example `$popup,domain=site.example,badfilter`.
- **Network exception.** Scope the allowlist to the resource and site:
  - `@@||example.com/script.js^$script,domain=site.example`
  - Prefer path and content-type modifiers over a bare host exception.
- **Cosmetic exception.** Disable only the offending selector:
  - `site.example#@#.ad-selector`
  - Do not use a broad element-hiding exception when one selector is wrong.
- **Scriptlet or JavaScript exception.** Use `#@%#//scriptlet(...)` for a
  scriptlet rule and `#@%#` for a JavaScript rule, scoped to the affected
  domain.
- **Modifier-specific exception.** Use `$elemhide`, `$jsinject`, `$content`,
  `$stealth`, `$urlblock`, `$genericblock`, `$generichide`, or `$specifichide`
  only when that specific module is the cause. Scope the modifier further when
  possible: `$stealth=<option>` for one Stealth Mode option
  (`@@||site.example^$stealth=ip`,
  `@@/range/*.$xmlhttprequest,stealth=referrer,domain=site.example`),
  `$app=<package>` for one app, `$extension` or an exact extension name for one
  extension, and `$~third-party` for first-party-only resources. Do not use
  `$document` or `@@||site.example^` unless the user explicitly wants the whole
  site allowlisted. When one page needs it, scope by path
  (`@@||site.example/path$document`).
- **Anti-adblock bait.** When generic cosmetic rules hide a bait element and
  trigger a wall, use a site-scoped `@@||site.example^$generichide` and restore
  only the needed bait selectors with `#@#` exceptions.
- **Priority conflicts.** Read the rule priorities section of the syntax
  reference before adding `$important`. Prefer fixing the rule's scope over
  escalating priority.

## Avoid

- `@@||example.org^` or `@@||example.org^$document` as a first response. It
  disables ad and tracker blocking for the whole site.
- Generic exceptions that affect every site.
- Unblocking ads or trackers that are not needed for the page.
- Leaving an exception after the broken page is fixed if it is no longer
  necessary. Report it if it is a workaround.

## Verify

- The broken content, request, or interaction works after reload.
- Ads and trackers stay blocked on the rest of the page. Do not accidentally
  enable them.
- The exception names the exact site, path, selector, or rule.
- If you tested by disabling a rule, restore user rules to their original
  state.

Example:

```adblock
! The site's video player needs this script, so allow only that script on the site.
@@||cdn.example.com/player.js^$script,domain=video.example

! The ad slot selector is wrong on one page; disable only that selector.
video.example#@#.ad-slot
```
