# Rule quality requirements

This file gives AdGuard rule priorities, shapes, avoid items, and checks. For
syntax, use the references linked from `SKILL.md`.

## Rule type priority and compatibility

Use the highest-priority rule type that fixes the observed problem without
breaking the page:

1. **Network blocking.** Block the request that loads the ad, tracker, or
   script. Use `||ads.example^` when the whole domain is clearly ad-serving or
   tracking because DNS filters can reuse it. Otherwise scope the rule by
   path, content type, or site.
2. **Plain element hiding (`##`).** Hide the element with a plain CSS selector
   when a request cannot be blocked safely. Plain rules have wider product and
   version support. Standard `:has()` works in `##` rules.
3. **Cosmetic CSS (`#$#`).** Use CSS for style or layout changes, such as a
   scroll lock, overlay, or layout fix. CSS hiding (`display: none !important`)
   is acceptable when plain hiding fails because of site CSS or specificity. It
   is also acceptable with a layout or scroll fix.
4. **Extended CSS (`#?#`).** Use it only when plain CSS cannot express the
   selector, for example `:contains()` or `:upward()`. Compatibility is lower
   and cost is higher.
5. **Scriptlets.** Use scriptlets when page JavaScript behavior must change or
   be neutralized. They do not work in iOS Safari without advanced protection.
6. **HTML filtering (`$$`).** Use it only when response HTML must change before
   parsing. It is unsupported in Chromium browser extensions, Safari, and iOS.
7. **JavaScript rules and trusted scriptlets.** Use them only as a last resort.
   Trusted scriptlets are AdGuard-only. Use JavaScript only when no scriptlet
   fits.

Check the compatibility table for the target product before you use an advanced
rule type.

## Cross-cutting requirements

- Write one rule per line. Keep rule text exact and unquoted unless syntax
  requires quotes.
- Prefer stable identifiers: semantic classes, IDs, `data-*`, roles, and URLs.
  Accept a verified domain-scoped generated prefix, hashed class, or
  state-dependent style attribute when it targets the smallest element. Never
  use broad substring selectors such as `[class*="ad"]`.
- Avoid regex because it is slower. Use it only when wildcard or domain/path
  patterns cannot match, and keep it narrow.
- Reuse an existing matching pattern. Include related domains, brand locales,
  and same-template sites in one rule.

## Network blocking rules

Use `||ads.example^` for a clearly ad-serving or tracking domain that is safe
to block. Use
`||example.com/ads/banner.js^$script,domain=example.org` for a specific request
on a shared host. Add only needed modifiers.

Avoid blocking a shared CDN or mixed-use host when a path identifies the ad.
Avoid unscoped fragments (`/ads/`, `/banner.jpg`) and regex when a wildcard
works. Avoid `$important`, `$all`, `$document`, and `$redirect` when a normal
rule works. Do not block login, payment, video, forms, or error reporting.

Verify that the ad or tracker request is gone and that the page, media, login,
and required APIs work.

## Element hiding rules

Use `example.org##.ad-slot`, a domain-scoped standard CSS selector that can
include `:has()`.

Identify the wrapper first. Hiding only an inner element can leave an empty box.
Hide the smallest wrapper that holds only the target, using `:has()` to match by
content. Never hide a wrapper that holds other content.

Avoid broad attribute selectors such as `[class*="ad"]`, which match `header` or
`language`. Avoid containers with real content and unstable class names or
per-load tokens. Avoid global generic rules unless the selector is reused on
many sites.

Verify that only the target hides, layout works, and no blank space or offset
remains.

## Cosmetic CSS rules (`#$#`)

Use `example.org#$#html { overflow: auto !important; }` for scroll locks,
overlays, or layout fixes. Prefer plain hiding when hiding is enough.

Avoid broad layout rewrites and hiding large containers when element hiding
suffices. Use only the `!important` that the page style requires.

Verify that the style change is visible and that scrolling, scroll locks,
layout, and visuals work.

## Extended CSS rules (`#?#`)

Use extended CSS only when standard CSS cannot express the selector. Examples
include `:contains()`, `:upward()`, `:matches-css()`, `:matches-attr()`,
`:remove()`, and `:remove-attr()`. Use `:has()` in plain `##` rules.

Avoid extended pseudo-classes for work that plain CSS handles. Avoid deep or
brittle positional chains and `:remove()` when hiding suffices or removal could
break page script.

Verify that only the intended element matches and performance is acceptable.

## HTML filtering rules (`$$`)

Use a domain-scoped `$$` rule with narrow tag attributes and `tag-content`,
`min-length`, or `max-length` constraints.

- Use `site.example$$script[tag-content="banner-config"][max-length="50000"]`.
- Do not use `site.example$$script:contains(location)`, which matches many
  common scripts.

Avoid broad `$$` script rules without narrow constraints. Replace short or
generic `:contains()` tokens such as `location` or `poz` with a unique
substring, `tag-content`, or length bounds. Avoid HTML filtering when hiding or
a scriptlet solves the problem.

Verify that only the target node is removed and that page scripts and app state
work.

## Scriptlet rules

Use `example.org#%#//scriptlet('scriptlet-name', 'arg')` site-scoped with
string arguments only.

Avoid raw JavaScript when a scriptlet exists, unscoped scriptlets, and trusted
scriptlets when a normal one works. Trusted scriptlets are AdGuard-only.
Consult the Syntax and Examples sections there instead of guessing argument
names or order. Avoid overly broad regex or match arguments
that can match framework code.

Verify that the scriptlet runs early, neutralizes the symptom, and keeps site
functionality intact. Use the matching `debug-*` scriptlet or console when
needed.

## Trusted scriptlets and JavaScript rules

Use scriptlets first and JavaScript only as a last resort. Author short,
readable, domain-scoped JavaScript. Committed rules may be compact or minified
after review.

Avoid unreadable or unexplained code and minified source in the authored
revision. Avoid JavaScript for work that a scriptlet can do, unscoped or
cross-site rules, and rejecting products. Avoid persistent workarounds for a
temporary site change.

Verify that the rule is justified, site-limited, and verified in the target
product.

## Exception and allowlist rules

Use the narrowest exception. Prefer a more specific blocking rule, `$badfilter`
for the exact rule, or a scoped exception such as
`@@||example.com/path^$domain=example.org` or `example.org#@#.ad`. Use a
modifier-specific exception such as `$elemhide`, `$jsinject`, `$content`,
`$stealth`, or `$urlblock` only for that module's cause.

Avoid broad `@@||example.org^` or `$document` exceptions that disable site-wide
blocking. Avoid unblocking rules that restore ads or trackers for one broken
resource. Avoid shared-rule exceptions without site scope. Check
syntax-reference priorities before you assume `$important` fixes a conflict.

Verify that the broken element works, the exception is narrow, and blocking
stays active elsewhere.

## `$removeparam` rules

Use `||example.org^$removeparam=tracking_id` with one `$removeparam` modifier.
Add content type or `$domain` scope when needed.

Avoid removing authentication, session, unsubscribe, search, payment, or
redirect parameters. Avoid generic parameters unless documented as widely used
tracking parameters. Use a plain parameter name when possible and avoid regex.
Avoid removing parameters that the server needs.

Verify that the tracking parameter is gone and that links, redirects, searches,
and forms work. Verify that the site keeps its state.

## `$cookie` rules

Use `||example.org^$cookie=exact_cookie_name` with only the `$cookie` modifier
and an exact name or narrow regex.

Avoid generic cookie names that break login, consent, cart, or preferences.
Avoid blocking every cookie on a domain and matching the wrong cookie. Inspect
cookies with browser tools first.

Verify that the non-essential cookie is blocked, login and preferences work,
and the site still functions.

## Redirect, replace, and response modifiers

Use `$redirect`, `$redirect-rule`, `$replace`, `$jsonprune`, or `$hls` only when
needed. Use other response modifiers only when request blocking or a scriptlet
cannot solve the problem. Chromium browser extensions do not support `$jsonprune`,
`$hls`, `$replace`, or `$redirect-rule`. `$redirect` has limitations there.
Check the compatibility table and the redirects reference linked from
`SKILL.md` for resources.

Avoid rewriting responses because site updates can break them. Avoid broad regex
in `$replace`, `$jsonprune`, or `$hls`.

Verify that the intended response or media behavior changes and that the player
and page work. Verify that unrelated requests remain unaffected.

## Comments and organization

Put a short `!` comment with evidence above non-obvious rules, especially
anti-adblock or generic rules. Group rules by site, never duplicate a rule,
and read current user rules first.
