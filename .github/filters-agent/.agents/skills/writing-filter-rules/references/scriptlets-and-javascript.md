<!-- markdownlint-disable MD013 -->
# Scriptlets and JavaScript rules

How to choose, write, and debug scriptlet rules and JavaScript rules. Use
network blocking and plain element hiding first. Use scriptlets when page
JavaScript behavior must change, and JavaScript rules only as a last resort.

## Rule types

- **Scriptlet rule:** `[domains]#%#//scriptlet('name', 'arg')`. Arguments are
  strings. Scope the rule to the affected domain. Use `#@%#//scriptlet(...)` for
  a scriptlet exception. Scriptlets do not work in iOS Safari unless advanced
  protection is enabled.
- **Trusted scriptlet:** a scriptlet whose name starts with `trusted-`. Same
  syntax and restrictions; only AdGuard supports it. User rules are trusted
  filters, so trusted scriptlets work in user rules. Still check target product
  compatibility.
- **JavaScript rule:** `[domains]#%#<code>`. Use only when no scriptlet fits or
  you are debugging. Draft it short, readable, and domain-scoped. Committed
  rules may be compact or minified for size. Use `#@%#` for a JavaScript
  exception.

Read the scriptlets, trusted scriptlets, and compatibility table references
linked from `SKILL.md` for exact arguments and examples. Do not guess argument
order.

## Choose a scriptlet by symptom

Use the reference's table of contents to open the exact scriptlet. Common
starting points:

| Symptom                                                                                            | Scriptlets to inspect                                                                                              |
| -------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| A property is read or must be blocked                                                              | `abort-on-property-read`, `abort-on-property-write`, `abort-current-inline-script`                                 |
| A constant or global flag must be forced                                                           | `set-constant`                                                                                                     |
| An event listener, timeout, or interval triggers the behavior                                      | `prevent-addEventListener`, `prevent-setTimeout`, `prevent-setInterval`, `adjust-setTimeout`, `adjust-setInterval` |
| `window.open` opens an unwanted tab                                                                | `prevent-window-open` (only after trying to block the source)                                                      |
| Fetch or XHR response contains ads or blocks content                                               | `prevent-fetch`, `prevent-xhr`, `json-prune`, `json-prune-fetch-response`, `json-prune-xhr-response`               |
| An HTML node, attribute, or text must be removed or replaced                                       | `remove-node-text`, `remove-attr`, `remove-class`, `set-attr`                                                      |
| A cookie or storage item must be changed                                                           | `set-cookie`, `remove-cookie`, `set-local-storage-item`, `set-session-storage-item`, `trusted-set-cookie`          |
| A control must be clicked                                                                          | `trusted-click-element`                                                                                            |
| A script must run where raw JavaScript rules are not applied (for example Chromium MV3 or Firefox) | `trusted-create-element` (used with an inline script)                                                              |
| An analytics or ads SDK needs neutralization                                                       | `google-analytics`, `google-analytics-ga`, `googletagservices-gpt`, `prebid`, `fingerprintjs2`, `fingerprintjs3`   |

## Writing scriptlet rules

- Scope the rule to the site where the behavior occurs:
  `site.example#%#//scriptlet(...)`. Avoid unscoped scriptlet rules that run
  everywhere.
- Use one scriptlet rule per distinct behavior and only the arguments required
  for that page.
- Check the arguments before the rule is final. Compare each argument with the
  accepted values in the scriptlet reference. A rule can pass a linter and do
  nothing when the scriptlet rejects an argument. If a normal scriptlet rejects
  an argument, check its `trusted-` counterpart and use it when it accepts the
  argument. When a matching rule exists, copy the full scriptlet name. Do not
  invent an argument value.
- Prefer standard scriptlets over `trusted-*` when both solve the problem.
  Trusted scriptlets are AdGuard-only and may not work in other blockers.
- Use the scriptlet that matches persisted site state for consent and
  dismissals: set the exact cookie or storage key (`set-cookie`,
  `trusted-set-cookie`, `set-local-storage-item`,
  `trusted-set-local-storage-item`) or click the decline or necessary control
  (`trusted-click-element`). Use `$remove$` with `set-local-storage-item` to
  clear a stored identifier. Check the scriptlets reference for timestamp and
  JSON-value keywords. Consent cookies often need an encoded JSON value or a
  current timestamp.
- `trusted-click-element` can wait for an element and accept an optional
  condition (for example `!cookie:consent`) or delay. Use it when the control
  renders late or must be clicked only while the cookie is absent.
- Search for existing generic patterns for the same vendor before writing a
  custom selector or scriptlet.
- Keep match arguments narrow. Avoid universal regexes like `/.*/` that match
  unrelated framework code.
- Do not create JavaScript rules when a matching scriptlet exists. For a
  JavaScript rule, scope it, keep the authored source readable and unminified,
  and add a comment describing why it is needed.
- If a raw JavaScript rule does not work in the target product, check for a
  compatible scriptlet equivalent and verify it in the target product.

## Debugging and verification

- Add the rule to user rules, reload the page, and verify the symptom is gone.
- Read the browser console messages to catch errors from the scriptlet or site.
- Use the matching `debug-*` scriptlet (`debug-on-property-read`,
  `debug-on-property-write`, `debug-current-inline-script`) or `log`
  temporarily when arguments are unclear. Remove debug rules afterward.
- Check the compatibility table for the target product. Rules that use
  unsupported scriptlets or trusted scriptlets silently fail there.
- Verify the page remains usable: scrolling, video, login, forms, and
  navigation. For consent and dismissal scriptlets, reload the page and confirm
  the banner does not return and the stored state persists.
- Remove all temporary scriptlet and JavaScript rules after testing.
