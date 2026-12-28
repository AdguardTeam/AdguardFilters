# Rule quality requirements

Quality requirements for AdGuard rule types: priority, preferred shape, what to
avoid, and what to verify. For exact syntax, use the filter rule syntax and
scriptlet references linked from `SKILL.md`.

## Rule type priority and compatibility

Choose the highest-priority rule type that fixes the observed problem without
breaking the page:

1. **Network blocking rules.** Block the request that loads the ad, tracker, or
   unwanted script. Network rules stop the resource before it loads. Use a
   domain-level rule such as `||ads.example^` when the domain is clearly
   ad-serving or tracking; DNS filters can reuse it. Use a path, content-type,
   or site-scoped rule when the host is shared or mixed-use.
2. **Plain element hiding rules (`##`).** If a request cannot be blocked safely,
   hide the element with a plain CSS selector. Plain rules work with more
   AdGuard versions and products than CSS rules. Standard CSS `:has()` is valid
   in plain `##` rules.
3. **Cosmetic CSS rules (`#$#`).** Use when a style or layout change is needed:
   scroll lock, overlay, or layout fix. Prefer plain hiding when hiding is
   enough. CSS hiding (`display: none !important`) is acceptable when plain
   hiding fails because of site CSS or specificity, or when paired with a
   layout or scroll fix.
4. **Extended CSS rules (`#?#`).** Use only when plain CSS cannot express the
   selector, for example `:contains()` or `:upward()`. Compatibility is lower
   and the cost is higher.
5. **Scriptlets.** Use when page JavaScript behavior must be changed or
   neutralized. Scriptlets do not work in iOS Safari unless advanced protection
   is enabled.
6. **HTML filtering rules (`$$`).** Use only when the response HTML must change
   before the page parses. HTML filtering does not work in Chromium browser
   extensions and is not supported on Safari or iOS.
7. **JavaScript rules and trusted scriptlets.** Last resort. Trusted scriptlets
   are AdGuard-only. Use a JavaScript rule only when no scriptlet fits.

Check the compatibility table for the target product before choosing an
advanced rule type.

## Cross-cutting requirements

- Fix the observed problem with the simplest appropriate rule. Do not add a rule
  for a problem you did not reproduce.
- Match the rule scope to the actual problem. Do not add broad rules that affect
  unrelated content.
- Write one rule per line. Keep rule text exact and unquoted unless syntax
  requires quotes.
- Solve the problem with the highest-priority rule type that works. Do not use
  a cosmetic or scriptlet rule when a network rule can eliminate the request.
- Prefer stable identifiers: semantic class names, IDs, `data-*` attributes,
  roles, and URLs. A domain-scoped generated prefix, hashed class, or
  state-dependent style attribute is acceptable when verified and when it
  targets the smallest relevant element. Never use broad substring selectors
  such as `[class*="ad"]`.
- Avoid regular expressions because they are slower. Use them only when plain
  wildcard or domain/path patterns cannot match, and keep their scope limited.
- Check the compatibility table for the target product. A rule that works in
  one AdGuard product may use modifiers or features not supported in another.
- Reuse an existing matching rule pattern for the same expression. List related
  domains, including brand locales or sites with the same template, in one rule
  instead of creating duplicates.
- Verify the positive effect and absence of breakage in the browser before
  reporting the rule.

## Network blocking rules

Preferred shapes: `||ads.example^` when the whole domain is clearly ad-serving
or tracking and safe to block, or
`||example.com/ads/banner.js^$script,domain=example.org` for a specific request
on a shared or mixed-use host. Add only the scope modifiers needed.

Avoid:

- Blocking an entire shared CDN, mixed-use host, or provider domain when a path
  identifies the ad or tracker.
- Generic URL fragments such as `/ads/` or `/banner.jpg` without a domain or
  `$domain` scope.
- `$important`, `$all`, `$document`, or `$redirect` when a normal rule works.
- Regex where a `||host/path^` wildcard pattern works.
- Blocking requests needed by login, payment, video playback, forms, or error
  reporting.

Check: the ad or tracker request disappears, and the page, media, login, and
required APIs still work.

## Element hiding rules

Preferred shape: `example.org##.ad-slot`, a domain-scoped standard CSS
selector. Standard CSS includes `:has()`.

Check whether the reported element has a wrapper before writing a cosmetic
rule. Hiding only the inner element can leave an empty box. Hide the smallest
wrapper that holds only the reported element, and use `:has()` to match that
wrapper by its content. Do not hide a wrapper that holds other content.

Avoid:

- Broad attribute selectors such as `[class*="ad"]` that match unrelated words
  such as `header` or `language`.
- Hiding a container that holds real content.
- Unstable full class names or random per-load tokens.
- Global generic cosmetic rules unless the same selector is reused across many
  sites.
- Using element hiding when the ad request itself should be blocked.

Check: the offending element is hidden, layout and content remain usable, no
blank reserved space or offset is left, and no other elements disappear.

## Cosmetic CSS rules (`#$#`)

Use when a page needs a style change such as scroll lock, overlay removal, or a
layout fix. Prefer plain element hiding when hiding is enough.

Preferred shape: `example.org#$#html { overflow: auto !important; }`

Avoid:

- Broad layout rewrites affecting unrelated pages or content.
- `!important` beyond what is required to override the page style.
- Hiding large containers when an element hiding rule suffices.

Check: the style change is visible, scrolling and layout work, scroll locks are
released, and there are no visual regressions.

## Extended CSS rules (`#?#`)

Use only when standard CSS cannot express the selector: `:contains()`,
`:upward()`, `:matches-css()`, `:matches-attr()`, `:remove()`,
`:remove-attr()`, or similar. `:has()` is standard CSS and belongs in plain
`##` rules.

Avoid:

- Extended pseudo-classes for something plain CSS handles.
- Deep or brittle chains of positional selectors.
- `:remove()` when hiding is enough or when removal could break the page script.

Check: the intended element is matched, nothing else is removed or hidden, and
performance is acceptable.

## HTML filtering rules (`$$`)

Use only when the response HTML must change before the page parses it. HTML
filtering does not work in Chromium browser extensions and is not supported on
Safari or iOS.

Preferred shape: a domain-scoped `$$` rule with narrow tag attributes and
`tag-content`, `min-length`, or `max-length` constraints.

- Good: `site.example$$script[tag-content="banner-config"][max-length="50000"]`
- Bad: `site.example$$script:contains(location)` matches many common scripts.

Avoid:

- Broad `$$` script rules with no narrow constraints.
- Short or generic `:contains()` tokens such as `location` or `poz`. Use a
  unique long substring, `tag-content`, or length bounds.
- HTML filtering when hiding or a scriptlet solves the problem.
- Rules that depend on HTML filtering in products that do not support it.

Check: the target node is removed, page scripts and app state still work, and no
other HTML is changed.

## Scriptlet rules

Scriptlets do not work in iOS Safari unless advanced protection is enabled.
Check the compatibility table for the target product.

Preferred shape: `example.org#%#//scriptlet('scriptlet-name', 'arg')`, scoped to
the site and using string arguments only.

Avoid:

- Raw JavaScript when a scriptlet exists.
- Unscoped scriptlets that run on every site.
- Scriptlet rules for iOS Safari without advanced protection.
- Trusted scriptlets when a normal scriptlet works, because trusted scriptlets
  are AdGuard-only.
- Guessing argument names or order. Look up the scriptlet's Syntax and Examples
  sections in the scriptlets reference.
- Overly broad regex or match arguments that can match framework code or
  unrelated messages.

Check: the scriptlet runs early enough, the symptom is neutralized, and site
functionality is intact. Use the matching `debug-*` scriptlet or browser console
when needed.

## Trusted scriptlets and JavaScript rules

Preferred shape: use scriptlets first. A JavaScript rule is a last resort.
Author it short, readable, and domain-scoped. Committed filter rules may be
compact or minified after review.

Avoid:

- Unreadable or unexplained code, minified source in the authored revision, or
  JavaScript for what a scriptlet can do.
- Unscoped or cross-site JavaScript rules.
- JavaScript rules in products or contexts that reject them.
- Persistent workarounds when the site change is temporary.

Check: the rule is justified, limited to the site, and verified in the target
product.

## Exception and allowlist rules

Use the narrowest exception that fixes the breakage. Prefer one of:

- A more specific blocking rule: remove the affected site from the blocking
  rule's scope.
- `$badfilter` for the exact blocking rule.
- A scoped exception: `@@||example.com/path^$domain=example.org` or a cosmetic
  exception `example.org#@#.ad`.
- A modifier-specific exception such as `$elemhide`, `$jsinject`, `$content`,
  `$stealth`, or `$urlblock`.

Avoid:

- Broad `@@||example.org^` or `$document` exceptions that disable ad and
  tracker blocking for the whole site.
- Unblocking rules that restore ads or trackers when only one resource is
  broken.
- Exceptions for shared rules without a clear site scope.
- Assuming `$important` fixes a conflict. Check rule priorities in the syntax
  reference first.

Check: the broken element or request works, the exception is limited to the
affected site or path, and blocking remains active elsewhere.

## `$removeparam` rules

Preferred shape: `||example.org^$removeparam=tracking_id`, one `$removeparam`
modifier, optionally with a content type or `$domain` scope.

Avoid:

- Removing functional parameters: authentication, session, unsubscribe, search,
  payment, or redirect targets.
- Generic parameters unless documented as widely used tracking parameters.
- Regex when a plain parameter name works.
- Removing parameters where the server depends on them.

Check: the tracking parameter is gone, links and redirects work, searches and
forms still work, and the site does not lose state.

## `$cookie` rules

Preferred shape: `||example.org^$cookie=exact_cookie_name`, only the `$cookie`
modifier with an exact name or narrow regex.

Avoid:

- Generic cookie names that break logins, consent, cart, or preferences.
- Blocking every cookie on a domain.
- Rules that match the wrong cookie name. Inspect cookies with browser tools
  first.

Check: the non-essential cookie is blocked or removed and login, preferences,
and site functionality remain intact.

## Redirect, replace, and response modifiers

Use `$redirect`, `$redirect-rule`, `$replace`, `$jsonprune`, `$hls`, or other
response modifiers only when request blocking or a scriptlet cannot solve the
problem. Availability differs by product. In Chromium browser extensions,
`$jsonprune`, `$hls`, `$replace`, and `$redirect-rule` are not supported, and
`$redirect` has limitations. Check the compatibility table, and use the
redirects reference linked from `SKILL.md` for available `$redirect` resources.

Avoid:

- Rewriting responses unless necessary. These rules break on site updates.
- Broad regex in `$replace`, `$jsonprune`, or `$hls` expressions.
- Redirect resources that do not exist in the target product.
- Unsupported modifiers for the target product.

Check: the intended response or media behavior changes, the player and page
still work, and the rule is narrow enough to survive unrelated requests.

## Comments and organization

- Put a short `!` comment above a non-obvious rule explaining what it fixes and
  the evidence, especially for anti-adblock or generic rules.
- Keep rules grouped by site in your notes or user rules so they are easy to
  remove or refine.
- Never write the same rule twice. Read the current user rules before adding.
