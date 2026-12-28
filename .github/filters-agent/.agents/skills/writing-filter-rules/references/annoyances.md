# Annoyance rules

This file describes rules for cookie notices, popups, subscription prompts, push
notifications, mobile app banners, widgets, self-promotion, and page tweaks.

## Cookie notices and CMPs

- Prefer a network rule that cleanly removes the consent script or request.
  Otherwise hide the banner, backdrop, and overlay with the smallest scoped
  plain selector, such as `site.example##.cookie-banner`.
- Reuse a known consent platform (CMP) pattern such as iubenda, OneTrust,
  Cookiebot, or a shop platform.
- Restore locked scrolling with
  `site.example#$#html { overflow: auto !important; }`. Add `body` only if
  needed.
- If hiding makes the page unusable or content requires consent, use a narrow
  scriptlet. Set the exact consent cookie or storage key with `set-cookie`,
  `trusted-set-cookie`, `set-local-storage-item`, or
  `trusted-set-local-storage-item`. Click the decline or necessary control with
  `trusted-click-element`. Copy the observed URL-encoded JSON or timestamp
  placeholder format (`$now$`, `$currentISODate$`). Prefer declining
  non-essential cookies.
- If the consent script causes the notice and hiding has side effects, block
  the consent script. Use its first-party path (`||site.example/js/consent.js`)
  or the shared CMP script instead. Add a narrow allowlist exception if
  blocking breaks functionality.
- If a consent manager replaces a required widget script with `text/plain`, use
  a scoped `$replace` rule. Change only that widget to `text/javascript`. Verify
  that the widget loads and consent is respected.
- Group domains sharing banner markup or a selector in one rule. Do not hide
  only the visual banner while a full-screen overlay remains.
- Check login, preferences, embedded content, and forms. Changes must not break
  the site or revert after reload.

- Use `site.example##div[data-testid="cookie-consent"]`.
- Do not use `site.example##[class*="cookie"]`, which matches unrelated content.
- Use `site.example#$#html { overflow: auto !important; }`.
- Do not use `#$#html { overflow: auto !important; }` because it is unscoped.

## Popups, newsletters, and subscriptions

- Hide the popup container, overlays, and backdrops. Remove scroll locks with
  scoped CSS. Verify that the page still scrolls.
- For newsletter and "follow us" prompts, hide the smallest block that holds only
  the prompt. If a link is hidden and an empty box remains, hide the wrapper with
  `:has()` instead of the whole article.
- Reuse the narrowest existing selector for known newsletter, Google News, or
  Follow patterns. Do not use a broad generic selector.
- Hide the smallest wrapper with `:has()` for prompts built around a link. Match
  stable link targets or form actions such as Google preferred-source
  (`a[href^="https://www.google.com/preferences/source?q="]`), FeedBurner
  (`form[action="https://feedburner.google.com/fb/a/mailverify"]`), WhatsApp,
  and Discord invites. This removes text and icons left when only the link hides.
- Block known popup and subscription scripts by URL, site-scoped or in shared
  popup rules, such as `||cdn.shopify.com/*/popupboost-*/popup-boost.js^` and
  `||static-forms.klaviyo.com^$domain=site.example`.
- Hide only the prompt UI for push notification prompts. Do not break
  notifications that are part of mail or work-tool workflows. Block shared push
  script hosts such as `||nf.cybar.xyz^`.
- Avoid hiding comments, user-opened share dialogs, login or registration forms,
  and real content.

- Use `site.example##.newsletter-modal`.
- Do not use `site.example##.modal` because it hides unrelated dialogs.
- Use `site.example##.article-body > div:has(> a[href*="newsletter"])`.
- Do not use `site.example##article` because it hides content.

## Mobile app banners

- Hide app-install banners, smart app banners, or floating app CTAs with a
  site-scoped selector. Target the promo, not navigation links, menus, or footer
  links. Match stable hooks such as
  `a[href^="https://play.google.com/store/apps/details?"]` or
  `img[src$="/images/play-color-24.svg"]`. Hide the wrapper with `:has()`.
- Smart app banners reserve page offset. Reset the margin, for example with
  `site.example#$#html.smartbanner-show { margin-top: 0 !important; }`.
- If client-side dismissal fails and the banner reappears, set the dismissed
  storage key with `set-local-storage-item` or
  `trusted-set-local-storage-item`.
- If the banner blocks content or scroll, hide its wrapper and restore scroll.
  Test scrolling after you hide it.
- After you hide a banner, topline, sticky header, or floating CTA, check
  desktop and mobile layout. Inspect reserved space, offsets, shifts, and
  overlapping sticky elements. Verify that mobile content is reachable.

- Use `site.example##aside[data-testid="app-promo"]`.
- Do not use `site.example##aside` because it hides all sidebars.

## Widgets

- Hide recommendation, chat and marketing, weather and currency, feedback, and
  similar third-party widgets with a site-scoped container selector. If the
  script host is identifiable, block it by URL first, for example
  `||intaker.azureedge.net/widget/chat.min.js`. Hide any placeholder.
- Do not hide comments, live chat streams that are the content, social login,
  or core page features.
- For iframe or shadow DOM widgets, hide the host container. Use
  `hide-in-shadow-dom` only when you cannot target the host or when the widget
  is inside shadow DOM.
- Reuse shared widget selectors across sites. Keep the rule scoped when possible.

- Use `site.example##.taboola-widget`.
- Do not use `site.example##div[id*="widget"]` because it is too broad.

## Self-promotion, tweaks, and other annoyances

- Hide self-promotion when the user asks or when it is clearly intrusive.
  Target the specific promo block, not navigation. Prefer campaign, author, or
  test attributes over whole sections: `div[data-cora-campaign-id]`,
  `div[data-testid="ccr-holiday-offer"]`, `article:is([data-author-name="..."]])`,
  or wrappers containing `:has(> a[rel~="sponsored"])`.
- For page tweaks, use scoped CSS or a narrow scriptlet instead of broad
  JavaScript. Restore context menu or text selection with a targeted rule.
  Shorten a countdown timer only when the user asks. Do not bypass paywalls or
  content access controls. Verify that the tweak works and does not re-enable
  ads or trackers.

## Quality checklist

- Target the annoyance's own container, not surrounding content.
- Verify that the overlay and scroll lock are gone, scrolling works, and consent
  state persists across reload. Verify that required embedded content loads.
- Verify that hiding banners, toplines, or CTAs leaves no blank space, offsets,
  shifts, or covered content on desktop and mobile.
- Reuse existing platform rules when possible. Verify that mobile and other page
  types remain usable, with no content or core features hidden by accident.
