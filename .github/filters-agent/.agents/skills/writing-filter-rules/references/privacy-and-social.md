# Privacy and social widget rules

How to compose rules for trackers, tracking cookies, URL tracking parameters,
mail tracking pixels, and social widgets.

## Trackers and analytics

- Block known third-party tracker requests by host or narrow path:
  `||tracker.example^$third-party` or
  `||site.example/analytics.js^$script,domain=site.example`.
- Prefer blocking the tracker host or script path over hiding the page. Verify
  the page still works.
- Avoid blocking anti-bot, fraud, captcha, error reporting (for example Sentry
  or Crashlytics-style crash reports), login, payments, or functional APIs. Do
  not block a tracker if it breaks site availability.
- First-party tracking subdomains: a domain-level rule is appropriate when the
  subdomain is clearly a tracking-only endpoint (`||snap.licdn.com^`,
  `||px.srvcs.tumblr.com^`, `||sqm.telemetry.microsoft.com^`). Otherwise block
  the site analytics path (`/analytics.js`, `/api/analytics/`, `/cdn-cgi/rum`,
  `/cdn-cgi/speculation`). Add `$xmlhttprequest` or `$script` when it narrows
  the match. Use `$third-party` only when the request is actually third-party.
  When `$third-party` is present, do not also add `$domain`.
- Tracking cookies: use one `$cookie` modifier with the exact cookie name:
  `||site.example^$cookie=tracking_id`. Avoid generic cookie names that log
  users out or clear preferences. Inspect actual cookies in the browser session
  first.
- If an analytics identifier is stored client-side, remove it with a narrow
  scriptlet such as `set-local-storage-item` with `$remove$` alongside the
  matching request rule.
- Mobile app trackers: use `$app=<package>` with the tracker host or path, and
  check that the app still works.

- Good: `||analytics.example^$third-party`
- Bad: `||cdn.example^` blocks a shared CDN.
- Good: `||site.example^$cookie=_tracking_session`
- Bad: `||site.example^$cookie=/.*/` removes functional cookies.

## URL tracking parameters

- Remove only confirmed tracking parameters with one `$removeparam` modifier:
  `||site.example^$removeparam=tracking_id` or a path-scoped rule. Batch
  related parameters as separate single-modifier rules for the same domain
  pattern instead of removing unrelated parameters together.
- Use a generic parameter rule only for widely used tracking parameters, and
  document which company uses it. Otherwise scope the rule to the site or path.
- Do not remove functional parameters: authentication or session, unsubscribe,
  search queries, payment, filters, redirect targets, or share links the user
  needs.
- Test searches, pagination, redirects, unsubscribe links, and forms after
  removing a parameter. If a site breaks, add a narrow domain-specific
  exception: `@@||site.example^$removeparam=param`.

- Good: `||shop.example^$removeparam=utm_source`
- Bad: `$removeparam=id` removes functional IDs everywhere.

## Mail tracking pixels

- Target tracking pixels with `$image` rules and the email's sender or domain
  pattern: `link.example.org$image` or a narrow path pattern such as
  `site.example/mr/*.gif?r=`.
- Because mail clients proxy and encode URLs, add both the original and
  percent-encoded variants when needed.
- Do not use `||` blindly when the pixel is proxied by the mail provider. Verify
  the rule matches in the target client or browser.
- Do not block normal images or scripts. Keep the rule specific to the tracking
  pixel path.

- Good: `/pix.gif?$image`
- Bad: `||mail.example.com^$image` blocks all images from the mail provider.

## Social widgets

- Hide social widgets (Like and Share buttons, follow buttons, embedded social
  buttons, social recommendation bars) with a site-scoped selector targeting the
  widget container: `site.example##.social-share`.
- Prefer stable hooks: share attributes (`data-share-button="twitter"`),
  `aria-label` values, intent links such as
  `a[href^="https://x.com/intent/post?"]` or
  `a[href^="https://twitter.com/intent/tweet"]` (use `:has()` on the wrapper to
  hide the whole widget), and share container classes.
- Use extended CSS `:contains(Share)` only when no attribute, link, or
  aria-label selector exists. It depends on page language and layout.
- Block third-party social scripts only when they are not needed for the page
  and are clearly social widgets or trackers.
- Do not hide comments, embedded posts, polls, social login, or links to the
  site's social pages. These are page functionality or content.
- Avoid broad selectors like `[class*="social"]` that can match unrelated layout
  classes. If a share control is part of site functionality, disable only that
  selector with a domain-scoped `#@#` exception.

- Good: `site.example##div.share-buttons`
- Bad: `site.example##[class*="social"]`

## Quality checklist

- The tracker, parameter, pixel, or widget is confirmed in network requests or
  the DOM.
- The rule is scoped to the domain or path and does not block required
  functionality.
- Anti-bot, error reporting, login, and payment requests remain working.
- URL removal and cookie changes preserve site state and links.
- Social widget rules do not hide comments, login, or embedded content.
- No test rules remain in user rules after verification.
