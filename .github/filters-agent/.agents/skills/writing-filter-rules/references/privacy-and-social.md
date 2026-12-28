# Privacy and social widget rules

This file describes rules for trackers, tracking cookies, URL tracking
parameters, mail tracking pixels, and social widgets.

## Trackers and analytics

- Block known third-party trackers by host or narrow path:
  `||tracker.example^$third-party` or
  `||site.example/analytics.js^$script,domain=site.example`. Prefer blocking
  the host or path over hiding the page. Verify that the page works.
- Do not block anti-bot, fraud, captcha, error reporting such as Sentry or
  Crashlytics, login, payment, or functional API requests. Do not block a
  tracker if it breaks site availability.
- For first-party tracking subdomains, use a domain-level rule for
  tracking-only endpoints (`||snap.licdn.com^`, `||px.srvcs.tumblr.com^`,
  `||sqm.telemetry.microsoft.com^`). Otherwise block the site analytics path
  (`/analytics.js`, `/api/analytics/`, `/cdn-cgi/rum`, `/cdn-cgi/speculation`).
  Add `$xmlhttprequest` or `$script` when it narrows the match. Use
  `$third-party` only for genuinely third-party requests, without `$domain`.
- For tracking cookies, use one `$cookie` modifier with the exact name:
  `||site.example^$cookie=tracking_id`. Inspect cookies in the browser first.
  Avoid generic names that end user sessions or clear preferences.
- Remove client-side analytics identifiers alongside the request rule with a
  narrow `set-local-storage-item` scriptlet using `$remove$`.
- For mobile app trackers, use `$app=<package>` with the tracker host or path.
  Check that the app works.

- Use `||analytics.example^$third-party`.
- Do not use `||cdn.example^` because it blocks a shared CDN.
- Use `||site.example^$cookie=_tracking_session`.
- Do not use `||site.example^$cookie=/.*/` because it removes functional
  cookies.

## URL tracking parameters

- Remove only confirmed tracking parameters with one `$removeparam` modifier:
  `||site.example^$removeparam=tracking_id` or a path-scoped rule. Batch
  related parameters as separate single-modifier rules for the same domain
  pattern.
- Use a generic parameter rule only for widely used tracking parameters, and
  document the company. Otherwise scope the rule to the site or path.
- Do not remove authentication, session, unsubscribe, or search parameters.
  Avoid removing payment, filter, redirect, and needed share link parameters.
- Test searches, pagination, redirects, unsubscribe links, and forms after
  removal. If a site breaks, add a narrow exception such as
  `@@||site.example^$removeparam=param`.

- Use `||shop.example^$removeparam=utm_source`.
- Do not use `$removeparam=id` because it removes functional IDs everywhere.

## Mail tracking pixels

- Target pixels with `$image` and the sender or domain pattern:
  `link.example.org$image` or a narrow path such as
  `site.example/mr/*.gif?r=`. Add original and percent-encoded variants when
  mail clients proxy or encode URLs.
- Do not use `||` blindly when the mail provider proxies the pixel. Verify the
  match in the target client or browser.
- Keep the rule specific to the pixel path. Do not block normal images or
  scripts.

- Use `/pix.gif?$image`.
- Do not use `||mail.example.com^$image` because it blocks all images from the
  mail provider.

## Social widgets

- Hide Like, Share, follow, embedded buttons, and recommendation bars with a
  site-scoped container selector such as `site.example##.social-share`.
- Prefer stable hooks such as share attributes
  (`data-share-button="twitter"`), `aria-label` values, intent links, and
  share container classes. Intent links include
  `a[href^="https://x.com/intent/post?"]` and
  `a[href^="https://twitter.com/intent/tweet"]`. Use `:has()` on the wrapper to
  hide the widget.
- Use extended CSS `:contains(Share)` only when no attribute, link, or
  aria-label selector exists. Page language and layout affect this choice.
- Block third-party social scripts only when they are unneeded and clearly
  widgets or trackers. Do not hide comments, embedded posts, polls, social
  login, or links to the site's social pages.
- Avoid `[class*="social"]`, which can match unrelated layout classes. If a
  share control is site functionality, disable only that selector with a
  domain-scoped `#@#` exception.

- Use `site.example##div.share-buttons`.
- Do not use `site.example##[class*="social"]`.

## Quality checklist

- Confirm the tracker, parameter, pixel, or widget in network traffic or the
  DOM. Scope the rule to the domain or path.
- Verify that anti-bot, error reporting, login, and payment requests work.
- Verify that URL removal and cookie changes preserve state and links. Verify
  that social rules do not hide comments, login, or embedded content.
