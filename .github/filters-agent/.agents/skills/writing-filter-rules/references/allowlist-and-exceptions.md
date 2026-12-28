# Allowlists and exceptions

This file describes how to fix a page that a rule breaks. Find the failing rule
or request, then add the narrowest exception.

## Find the cause

1. Reproduce the broken page in a browser and capture requests, DOM, and console
   messages.
2. Check whether a user rule causes the problem. Remove the candidate rule and
   reload. If built-in filters cause it, test a narrow exception or exact-rule
   `$badfilter`.
3. Isolate the symptom and capture the failing request URL or selector. Symptoms
   include missing content, a blocked script, a hidden element, a broken click
   or scroll, or a console error.

## Choose the narrowest exception

- **Narrow the blocking rule.** Exclude the site with `$domain` or `~domain`. Use
  a path-specific rule instead of a blanket host block.
- **Disable one exact rule.** Use `$badfilter` with the exact rule text. Include
  modifiers when only a modifier-scoped rule should be disabled, for example
  `$popup,domain=site.example,badfilter`.
- **Network exception.** Scope the exception to the resource and site, for
  example `@@||example.com/script.js^$script,domain=site.example`. Prefer path
  and content-type modifiers over a bare host exception.
- **Cosmetic exception.** Disable only the offending selector, for example
  `site.example#@#.ad-selector`. Do not use a broad element-hiding exception.
- **Scriptlet or JavaScript exception.** Use `#@%#//scriptlet(...)` for a
  scriptlet rule and `#@%#` for a JavaScript rule. Scope it to the affected
  domain.
- **Modifier-specific exception.** Use `$elemhide`, `$jsinject`, `$content`,
  `$stealth`, `$urlblock`, `$genericblock`, `$generichide`, or `$specifichide`
  only when that module is the cause. Restrict it further with `$stealth=<option>`
  (`@@||site.example^$stealth=ip`,
  `@@/range/*.$xmlhttprequest,stealth=referrer,domain=site.example`),
  `$app=<package>`, `$extension` or an exact extension name, and `$~third-party`
  for first-party resources. Do not use `$document` or `@@||site.example^`
  unless the user wants to allowlist the whole site. For one page, scope by path
  (`@@||site.example/path$document`).
- **Anti-adblock bait.** If generic cosmetic rules hide a bait element and
  trigger a wall, use site-scoped `@@||site.example^$generichide`. Restore only
  the needed bait selectors with `#@#` exceptions.
- **Priority conflicts.** Read rule priorities in the syntax reference before
  you add `$important`. Prefer fixing scope over escalating priority.

## Avoid

- Do not use `@@||example.org^` or `@@||example.org^$document` as a first
  response. They disable ad and tracker blocking for the whole site.
- Avoid generic exceptions for every site. Do not unblock ads or trackers that
  the page does not need.
- Do not leave an exception after the page is fixed if it is no longer
  necessary. Report it if it is a workaround.

## Verify

- Verify that the broken content, request, or interaction works after reload.
- Verify that ads and trackers stay blocked on the rest of the page.
- Verify that the exception names the exact site, path, selector, or rule, and
  restore user rules after tests.

The following example shows two narrow exceptions:

```adblock
! The site's video player needs this script, so allow only that script on the site.
@@||cdn.example.com/player.js^$script,domain=video.example

! The ad slot selector is wrong on one page. Disable only that selector.
video.example#@#.ad-slot
```
