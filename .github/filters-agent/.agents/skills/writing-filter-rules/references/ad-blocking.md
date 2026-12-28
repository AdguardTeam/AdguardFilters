# Ad blocking rules

How to compose rules for ads and the things sites do to keep them. Covers
network ad blocking, cosmetic leftovers, direct-sold ads, ad reinsertion,
anti-adblock walls, and click popups.

## What belongs here

- Ads served for third parties, including banners, video ads, interstitials,
  native ads, and ads the site sells itself and serves from its own host, API,
  CDN, or ad server.
- Alternative ads shown after blocking, ad reinsertion, and anti-adblock scripts
  that prevent use of the site.
- Ad leftovers that occupy space or stand out after the ad request is blocked.
- Click popups and popunders that open ads in a new tab.

Self-promotion (the site's own products and services with no third-party
advertiser) belongs in [annoyances.md](annoyances.md). Paywalls are not targeted
by these rules.

## Choose the rule

1. **Block the request.** Start with the request that loads the ad:
   - `||ads.example.com/banner.js^$script,third-party`
   - For a first-party ad path:
     `||site.example/api/ads/*$xmlhttprequest,domain=site.example` or a narrow
     host/path rule.
   - If the domain is clearly an ad-serving or tracker domain, a domain-level
     rule such as `||ads.example^` is preferred and can be reused by DNS
     filters. Otherwise keep `||host/path` patterns specific and do not block a
     shared CDN host if a path identifies the ad.
   - Add `$third-party` only when the request is actually third-party. When
     `$third-party` is present, do not also add `$domain`: the third-party
     condition already scopes the rule and lets it protect other sites too. Use
     `$domain` for site-specific requests that are not defined by third-party
     context.
   - Use `$redirect` to a neutral resource only when blocking breaks the page
     script. Choose the resource from the redirects reference linked from
     `SKILL.md` and verify the result.
2. **Hide the leftover.** If the ad slot, placeholder, or empty frame remains:
   - Hide the smallest container: `site.example##.ad-slot`
   - Fix layout or scroll lock with a scoped CSS rule:
     `site.example#$#.ad-overlay { display: none !important; }`
   - Use extended CSS only when a standard selector cannot reach the node.
3. **Handle direct-sold and first-party ads.** Ads sold by the site or served
   from its own host are still ads. Block the request path or hide the slot; do
   not add `$third-party` just because the policy category is ads.
4. **Handle video and streaming ads.** Inspect the player requests. Prefer
   blocking ad segments or requests. In Chromium browser extensions,
   `$jsonprune`, `$hls`, `$replace`, and `$redirect-rule` are not supported; use
   request blocking or a narrow scriptlet instead. Use response modifiers only
   when the target product supports them, check the compatibility table, and
   verify the video still plays.
5. **Handle ad reinsertion.** When a site reloads or re-injects ads after
   blocking:
   - Find the script or request responsible in the network log and DOM.
   - Block it with a narrow rule or neutralize the single property it checks
     with a narrow scriptlet: `set-constant`, `abort-on-property-read`,
     `abort-current-inline-script`, or `remove-node-text`.
   - Keep the rule domain-scoped. Use a scriptlet only after checking that
     network and cosmetic blocking are insufficient.
6. **Handle anti-adblock walls and popups.**
   - Capture evidence first: the detector script or request in the network
     requests and the popup or wall DOM in the page snapshot and JavaScript
     evaluation.
   - First check whether the detector script or request can be blocked with a
     narrow network rule. Network blocking is the preferred fix when it works.
   - If a popup or wall remains and hiding unlocks the content, hide it with a
     plain element hiding rule. Prefer element hiding over CSS when hiding alone
     removes the problem. Check that content unlocks, scrolling works, and the
     popup does not come back.
   - If the content stays locked, neutralize the detector with the narrowest
     scriptlet that matches the observed code, usually `set-constant` or
     `abort-on-property-read`. Do not use a generic detector rule unless the
     same script or bait element is proven shared across sites, and document
     why.
   - Avoid blocking paywalls and anti-bot, captcha, or error-reporting requests.
     Target the adblock detection logic, not the site's general protection.
   - For detectors that check bait elements or test requests, restore the bait
     node with CSS (`display: block !important; visibility: visible !important;`),
     exclude it from generic hiding with `#@#`, or allowlist the exact test
     script or request for the affected site, for example
     `@@||pagead2.googlesyndication.com/pagead/js/adsbygoogle.js$domain=site.example`.
     Add `@@$generichide,domain=...` only for those sites and verify that real
     ads remain blocked elsewhere.
   - When a detector reads a flag, response, or storage value, use the narrowest
     scriptlet that matches the observed code: `set-constant`,
     `set-local-storage-item`, `remove-node-text`, `prevent-fetch`,
     `trusted-replace-fetch-response`, or `trusted-replace-argument`. Some pages
     need both an allowlisted test request and a scriptlet. Keep both scoped to
     the same site.
   - Where a complex JavaScript detector must run on Chromium MV3 or Firefox, a
     `trusted-create-element` scriptlet can replace a JavaScript rule. Verify
     the rule in the target product before relying on a JavaScript rule.
   - Verify content unlocks, scrolling works, the popup does not return, and the
     site remains usable after a reload.
7. **Handle click popups.** When clicking anywhere opens an ad tab:
   - Find what opens the tab. Block the ad script or the request that loads the
     ad settings.
   - If an inline handler opens it, remove the handler with `remove-attr`, for
     example on `onclick`.
   - Use `prevent-window-open` only when the source cannot be identified. It
     stops the tab but leaves the ad code running.
8. **Ad leftovers.** Hide the leftover container only when it is empty or an ad
   placeholder. Do not hide content placeholders that lazy-loaded content uses.

## Quality checklist

- The ad request or ad element is identified with concrete evidence.
- The rule scope matches the target: domain-level for clearly ad-serving or
  tracker domains, narrower for shared hosts and specific requests.
- Network blocking and element hiding were tried before scriptlets or
  JavaScript.
- Anti-adblock rules target the observed detector or wall and do not block
  paywalls or anti-bot protection.
- Any anti-adblock allowlist, `$generichide`, `#@#`, or CSS bait exception is
  scoped to the affected site and keeps real ads blocked.
- The popup or wall stays gone after reload. Content, scrolling, login, video,
  and forms still work.
- No test rules remain in user rules after verification.
