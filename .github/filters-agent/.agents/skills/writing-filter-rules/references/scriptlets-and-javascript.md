<!-- markdownlint-disable MD013 -->
# Scriptlets and JavaScript rules

This file describes how to choose, write, and debug scriptlet rules and
JavaScript rules. Use network blocking and plain element hiding first. Use
scriptlets for page JavaScript changes, and JavaScript rules only as a last
resort.

## Rule types

- **Scriptlet rule:** `[domains]#%#//scriptlet('name', 'arg')`. Arguments are
  strings. Scope the rule to the affected domain. Use `#@%#//scriptlet(...)` for
  an exception. Scriptlets do not work in iOS Safari without advanced
  protection.
- **Trusted scriptlet:** a `trusted-*` scriptlet with the same syntax and
  restrictions. Only AdGuard supports it. User rules are trusted filters, so
  trusted scriptlets work there. Check target product compatibility.
- **JavaScript rule:** `[domains]#%#<code>`. Use it only when no scriptlet fits
  or while you debug. Draft it short, readable, and domain-scoped. Committed
  rules may be compact or minified. Use `#@%#` as an exception.

Read the scriptlets, trusted scriptlets, and compatibility references linked
from `SKILL.md` for exact arguments and examples. Do not guess argument order.

## Choose a scriptlet by symptom

Use the reference's table of contents to open the exact scriptlet. Start with
these common choices:

| Symptom | Scriptlets to inspect |
| --- | --- |
| Property read or must be blocked | `abort-on-property-read`, `abort-on-property-write`, `abort-current-inline-script` |
| Constant or global flag must be forced | `set-constant` |
| Listener, timeout, or interval triggers behavior | `prevent-addEventListener`, `prevent-setTimeout`, `prevent-setInterval`, `adjust-setTimeout`, `adjust-setInterval` |
| `window.open` opens an unwanted tab | `prevent-window-open` (only after trying to block the source) |
| Fetch or XHR response contains ads or blocks content | `prevent-fetch`, `prevent-xhr`, `json-prune`, `json-prune-fetch-response`, `json-prune-xhr-response` |
| HTML node, attribute, or text must be removed or replaced | `remove-node-text`, `remove-attr`, `remove-class`, `set-attr` |
| Cookie or storage item must change | `set-cookie`, `remove-cookie`, `set-local-storage-item`, `set-session-storage-item`, `trusted-set-cookie` |
| Control must be clicked | `trusted-click-element` |
| Script must run where raw JavaScript rules do not apply (Chromium MV3, Firefox) | `trusted-create-element` (with an inline script) |
| Analytics or ads SDK needs neutralization | `google-analytics`, `google-analytics-ga`, `googletagservices-gpt`, `prebid`, `fingerprintjs2`, `fingerprintjs3` |

## Writing scriptlet rules

- Scope the rule to the site where the behavior occurs, for example
  `site.example#%#//scriptlet(...)`.
- Use one scriptlet rule per distinct behavior with only required arguments.
- Check arguments against accepted values in the scriptlet reference. A rule
  can pass a linter and do nothing when the scriptlet rejects an argument. If
  a normal scriptlet rejects an argument, check its `trusted-` counterpart.
  Copy the full scriptlet name from a matching rule, and do not invent values.
- Prefer standard scriptlets over `trusted-*` when both work. Trusted scriptlets
  are AdGuard-only and may fail in other blockers.
- For consent and dismissal, set the exact cookie or storage key or click the
  necessary control. See [annoyances.md](annoyances.md) for details.
  `trusted-click-element` can wait until an element appears and accept a
  condition (`!cookie:consent`) or delay. Use `$remove$` with
  `set-local-storage-item` to clear a stored identifier.
- Search existing generic vendor patterns before you write a custom selector or
  scriptlet. Keep match arguments narrow. Avoid universal regexes like `/.*/`
  that match unrelated framework code.
- Do not create a JavaScript rule when a scriptlet matches. Scope JavaScript
  rules, keep authored source readable, and comment why the rule is needed. If
  raw JavaScript fails in the target product, try a compatible scriptlet and
  verify it.

## Debugging and verification

- Add the rule to user rules, reload the page, and verify that the symptom is
  gone.
- Read browser console messages for scriptlet or site errors.
- Use `debug-on-property-read`, `debug-on-property-write`,
  `debug-current-inline-script`, or `log` temporarily when arguments are
  unclear. Remove debug rules afterward.
- Check the compatibility table because unsupported scriptlets and trusted
  scriptlets fail silently in some products.
- Verify that scrolling, video, login, forms, and navigation work. For consent
  scriptlets, reload and confirm that the banner does not return and state
  persists.
- Remove all temporary scriptlet and JavaScript rules after testing.
