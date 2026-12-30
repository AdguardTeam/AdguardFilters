# Ad blocking rules

This file describes rules for ads, ad leftovers, direct-sold ads, ad
reinsertion, anti-adblock walls, and click popups.

## What belongs here

- Third-party ads such as banners, video, interstitials, and native ads.
- Ads that the site sells or serves from its own host, API, CDN, or ad server.
- Alternative ads, ad reinsertion, anti-adblock scripts, ad leftovers, click
  popups, and popunders.

See [annoyances.md](annoyances.md) for self-promotion rules. It covers the
site's own products with no third-party advertiser. These rules do not target
paywalls.

## Choose the rule

1. **Block the request.**
   - Use `||ads.example.com/banner.js^$script,third-party`.
   - Use `||site.example/api/ads/*$xmlhttprequest,domain=site.example` or a
     narrow host/path rule for a first-party ad path.
   - Use `||ads.example^` when the domain is clearly ad-serving or a tracker.
     DNS filters can reuse it. Otherwise keep `||host/path` specific and do not
     block a shared CDN when a path identifies the ad.
   - Use `$third-party` only for genuinely third-party requests. Do not add
     `$domain` because third-party scope already limits the rule and protects
     other sites. Use `$domain` for site-specific requests outside third-party
     context.
   - Use `$redirect` to a neutral resource only when blocking breaks page
     script. Select the resource from the redirects reference linked from
     `SKILL.md`. Verify the result.
2. **Hide the leftover.** Hide the smallest container with
   `site.example##.ad-slot`. Fix layout or scroll locks with scoped CSS such as
   `site.example#$#.ad-overlay { display: none !important; }`. Use extended CSS
   only when a standard selector cannot reach the node.
3. **Direct-sold and first-party ads.** Ads that the site sells or serves itself
   are still ads. Block the path or hide the slot. Do not add `$third-party`
   because the category is ads.
4. **Video and streaming ads.** Inspect player requests. Prefer blocking ad
   segments or requests. Chromium browser extensions do not support
   `$jsonprune`, `$hls`, `$replace`, or `$redirect-rule`. Use request blocking
   or a narrow scriptlet there. Use response modifiers only in supported
   products. Check compatibility and verify that the video plays.
5. **Ad reinsertion.** Find the responsible script or request in the network
   log and DOM. Block it narrowly or neutralize the single property it checks.
   Use `set-constant`, `abort-on-property-read`, `abort-current-inline-script`,
   or `remove-node-text`. Keep the rule domain-scoped. Use a scriptlet only when
   network and cosmetic blocking are insufficient.
6. **Anti-adblock walls and popups.**
   - Capture the detector script or request in the network log and the popup or
     wall DOM in the snapshot.
   - First try a narrow network rule for the detector script or request.
   - If hiding unlocks content, hide the popup or wall with plain element
     hiding. Prefer element hiding over CSS. Verify that content unlocks,
     scrolling works, and the popup does not return.
   - If content stays locked, use the narrowest matching scriptlet. Use
     `set-constant` or `abort-on-property-read` in most cases. Use a generic
     detector rule only when the same script or bait element is clearly shared
     across sites. Document why.
   - Do not block paywalls, anti-bot, captcha, or error reporting. Target
     adblock detection, not general protection.
   - For bait or test-request detectors, restore the bait with CSS
     (`display: block !important; visibility: visible !important;`). Exclude
     the bait from generic hiding with `#@#`. Alternatively, allowlist the exact
     test script or request for the site, for example
     `@@||pagead2.googlesyndication.com/pagead/js/adsbygoogle.js$domain=site.example`.
     Add `@@$generichide,domain=...` only for those sites. Verify that real ads
     stay blocked elsewhere.
   - For a flag, response, or storage value, use the narrowest matching
     scriptlet. Examples are `set-constant`, `set-local-storage-item`,
     `remove-node-text`, `prevent-fetch`, `trusted-replace-fetch-response`, and
     `trusted-replace-argument`. Some pages need both an allowlisted test
     request and a scriptlet. Keep both scoped to the same site.
   - On Chromium MV3 or Firefox, try a `trusted-create-element` scriptlet in
     place of a complex JavaScript detector rule. Verify the rule in the target
     product first.
   - Verify that content unlocks, scrolling works, the popup stays gone, and
     the site remains usable after reload.
7. **Click popups.** When a click opens an ad tab, block the ad script or the
   request that loads ad settings. If an inline handler opens it, remove the
   handler with `remove-attr`, for example on `onclick`. Use
   `prevent-window-open` only when you cannot identify the source. It blocks
   the tab but leaves the ad code running.
8. **Ad leftovers.** Hide the leftover container only when it is empty or an ad
   placeholder. Do not hide content placeholders that lazy-loaded content uses.

## Quality checklist

- Identify the ad request or element with concrete evidence.
- Match rule scope to the target. Use domain-level rules for ad-serving or
  tracker domains. Use narrower rules for shared hosts and specific requests.
- Target the observed detector or wall with anti-adblock rules, not paywalls
  or anti-bot protection. Keep allowlists, `$generichide`, `#@#`, and CSS bait
  exceptions site-scoped with real ads blocked elsewhere.
- Verify that the popup or wall stays gone after reload and that content,
  scrolling, login, video, and forms still work.
