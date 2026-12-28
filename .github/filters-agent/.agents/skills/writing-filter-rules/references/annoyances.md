# Annoyance rules

How to compose rules for cookie notices, popups, subscription prompts, push
notifications, mobile app banners, widgets, self-promotion, and page tweaks.

## Cookie notices and CMPs

- Check whether the consent script or request can be blocked cleanly with a
  network rule. A network rule is the preferred fix when it removes the notice
  without breaking the site.
- If a request cannot be blocked safely, hide the banner and its backdrop with a
  plain element hiding rule and a scoped selector:
  `site.example##.cookie-banner` or a selector matching the consent container.
  Hide the smallest container that includes the overlay and backdrop.
- If a known consent platform (CMP) such as iubenda, OneTrust, Cookiebot, or a
  shop platform has a shared platform rule pattern, reuse its selector or
  script-blocking approach instead of inventing a site rule.
- If the banner locks scrolling, restore scrolling with a CSS rule:
  `site.example#$#html { overflow: auto !important; }` (add `body` only if
  needed).
- If hiding leaves the page unusable or consent is required for content,
  neutralize the banner with a narrow scriptlet. Set the exact consent cookie or
  storage key with `set-cookie`, `trusted-set-cookie`, `set-local-storage-item`,
  or `trusted-set-local-storage-item`, or click the decline or necessary
  control with `trusted-click-element`. Some CMPs store URL-encoded JSON or
  timestamp placeholders (`$now$`, `$currentISODate$`); copy the observed value
  format instead of guessing. Prefer declining non-essential cookies when the
  site supports it.
- If the consent script itself causes the notice and hiding leaves side effects,
  block its first-party path (`||site.example/js/consent.js`) or the shared CMP
  script. If blocking breaks required functionality, add a narrow allowlist
  exception for that CMP script.
- When a consent manager replaces a required widget script with `text/plain`, a
  scoped `$replace` rule can change only that widget to `text/javascript`. Verify
  the widget loads and consent is still respected.
- Group domains that share the same banner markup or selector in one rule.
- Do not hide only the visual banner while leaving a full-screen blocking
  overlay.
- Check login, preferences, embedded content, and forms. Consent changes must
  not break the site or revert after a reload.

- Good: `site.example##div[data-testid="cookie-consent"]`
- Bad: `site.example##[class*="cookie"]` matches unrelated content.
- Good: `site.example#$#html { overflow: auto !important; }`
- Bad: `#$#html { overflow: auto !important; }` is unscoped and affects every
  site.

## Popups, newsletters, and subscriptions

- Hide the popup container and close overlays and backdrops. Remove scroll locks
  with a scoped CSS rule. Check that the page still scrolls and works after the
  popup is hidden.
- For newsletter blocks and "follow us" prompts, hide the smallest block that
  contains only the prompt. If a link is hidden but an empty box remains, use
  `:has()` to hide the wrapper rather than hiding the whole article.
- Known newsletter and Google News or Follow patterns often have reusable
  selectors. Check the page and reuse the narrowest matching pattern instead of
  a broad generic selector.
- For prompts built around a link, hide the smallest wrapper with `:has()`
  matching stable link targets or form actions: Google preferred-source links
  (`a[href^="https://www.google.com/preferences/source?q="]`), FeedBurner
  newsletter forms (`form[action="https://feedburner.google.com/fb/a/mailverify"]`),
  or community invite links such as WhatsApp and Discord. This removes the text
  and icon left behind when only the link is hidden.
- Known popup and subscription scripts can be blocked by URL, scoped to the site
  or shared in general popup rules:
  `||cdn.shopify.com/*/popupboost-*/popup-boost.js^`,
  `||static-forms.klaviyo.com^$domain=site.example`.
- Push notification prompts: hide only the prompt UI. Do not break notification
  features on sites where notifications are part of the workflow, such as mail
  or work tools. Known push-notification script hosts can be blocked in shared
  general rules (`||nf.cybar.xyz^`).
- Avoid hiding comments, share dialogs opened by the user, login or registration
  forms, or real page content.

- Good: `site.example##.newsletter-modal`
- Bad: `site.example##.modal` hides unrelated dialogs.
- Good: `site.example##.article-body > div:has(> a[href*="newsletter"])`
- Bad: `site.example##article` hides content.

## Mobile app banners

- Hide the app-install banner, smart app banner, or floating app CTA with a
  site-scoped selector.
- Target the promotional banner, not normal navigation links, menus, or footer
  links that are part of the site navigation. Store badges and app links are
  stable hooks: match links such as
  `a[href^="https://play.google.com/store/apps/details?"]` or images such as
  `img[src$="/images/play-color-24.svg"]`, and hide the wrapper with `:has()`.
- Smart app banners reserve page offset while shown. Pair the hide rule with CSS
  that resets the reserved margin, for example
  `site.example#$#html.smartbanner-show { margin-top: 0 !important; }`.
- If a banner reappears because dismissal is stored client-side, set the
  dismissed storage key with a narrow scriptlet (`set-local-storage-item` or
  `trusted-set-local-storage-item`).
- If the banner blocks content or scroll, hide its wrapper and restore scroll if
  needed. Test scrolling after hiding.
- After hiding a banner, topline, sticky header, or floating CTA, check the
  layout on desktop and mobile for reserved space, leftover offsets or margins,
  shifted content, and sticky elements overlapping the page.
- Check the mobile viewport and verify the page content is reachable.

- Good: `site.example##aside[data-testid="app-promo"]`
- Bad: `site.example##aside` hides all sidebars.

## Widgets

- Hide third-party recommendation widgets, chat and marketing widgets, weather
  and currency widgets, feedback widgets, and similar clutter with a site-scoped
  selector targeting the widget container. When the widget script host is
  identifiable, block it by URL first (`||intaker.azureedge.net/widget/chat.min.js`)
  and hide the container if a placeholder remains.
- Do not hide comments, live chat streams that are the content, social login, or
  core page features.
- If a widget injects an iframe or shadow DOM, hide the host container. Use
  `hide-in-shadow-dom` only when the host cannot be targeted or the widget lives
  inside shadow DOM.
- Reuse shared widget selectors when the same widget is used across sites, but
  keep the rule scoped when possible.

- Good: `site.example##.taboola-widget`
- Bad: `site.example##div[id*="widget"]` is too broad.

## Self-promotion, tweaks, and other annoyances

- Self-promotion (the site's own products and services, not third-party ads) may
  be hidden when the user asks for it or when it is clearly intrusive. Target
  the specific promo block, not the site's navigation. Prefer campaign, author,
  or test attributes over whole sections: `div[data-cora-campaign-id]`,
  `div[data-testid="ccr-holiday-offer"]`,
  `article:is([data-author-name="..."]])`, or wrappers containing
  `:has(> a[rel~="sponsored"])`.
- For page tweaks, use scoped CSS or a narrow scriptlet instead of broad
  JavaScript. Restore context menu or text selection with a targeted rule, or
  speed up a countdown timer only when the user asks.
- Do not bypass paywalls or content access controls.
- Verify the tweak works on the page and does not re-enable ads or trackers.

## Quality checklist

- The rule targets the annoyance's own container, not surrounding content.
- The overlay and any scroll lock are both gone. Scrolling works and the page
  can be used. Consent cookies or storage keys persist across reload and
  required embedded content still loads.
- Hiding banners, toplines, sticky bars, or CTAs leaves no blank reserved space,
  offset, shift, or covered content on desktop and mobile.
- Existing shared or platform rules were considered before writing a new
  selector.
- Mobile view and another page type remain usable.
- No content, comments, or core features are hidden by accident.
- No test rules remain in user rules after verification.
