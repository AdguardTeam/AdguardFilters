<!-- markdownlint-disable MD013 -->
# Annoyance filters: check storage, popups, banners, and widgets

The policy section "Annoyance filters" in the
[AdGuard filter policy](https://raw.githubusercontent.com/AdguardTeam/KnowledgeBase/refs/heads/master/docs/general/ad-filtering/filter-policy.md)
covers the Cookie Notices, Popups, Mobile App Banners, Widgets, and Other
Annoyances filters.

## Policy scope

- Cookie Notices blocks cookie notices and CMP requests. Decline non-essential
  cookies when possible.
- Popups blocks push notification prompts, subscription forms, and other
  unnecessary popups. Do not block paywalls.
- Mobile App Banners blocks banners and popups that promote mobile apps. Small
  static banners in headers or menus stay. Footer banners are a maintainer
  decision.
- Widgets blocks content recommendation widgets, chat widgets not integrated
  with content, marketing widgets, assistant and bot chats, call-back forms,
  and other clutter. Comments, live chat streams, social widgets,
  self-promotion widgets, and most donation widgets stay.
- Other Annoyances blocks self-promotion when it is annoying, other elements,
  and page tweaks such as copy restrictions and countdown timers. Maintainers
  decide each rule.

## What to check

- Capture network requests to find CMP scripts, popup loaders, banner hosts,
  and widget scripts.
- Inspect cookies, session storage, and local storage for consent, session, and
  popup flags. Clear site data to see one-time notices again.
- Read the visible text of each page. Translate it if the page is in another
  language. Find subscribe, follow, and favorite prompts by their meaning.
- Inspect page elements: cookie notices, popups, subscription blocks, app
  banners, chat and recommendation widgets, and empty boxes.
- Inspect header buttons, floating launchers, menu entries, and lazy-loaded
  panels for chat and AI-chat widgets. Query the DOM for chat/AI classes and
  aria-labels, open each launcher, and check the resulting panel and its
  loaded assets. A clean default screenshot is not enough.
- Close each popup, reload, and open a second page. Note when it returns.
- Check scrolling, clicking, and page content after a popup or widget is
  hidden.
- Check desktop and mobile versions. Check one page of each page type.

## Steps

1. Open the reported site with the filters from the report active.
2. Clear cookies and site data, reload, and take a screenshot.
3. Capture network requests that load consent platforms, popups, banners, or
   widgets.
4. Read cookies, session storage, and local storage. Record keys and values
   that hold consent, session, or popup flags.
5. Close or answer each notice or popup, reload, and open a second page.
   Record what returns.
6. Inspect the DOM for the reported element and nearby leftovers.
7. Check for chat and AI-chat entry points in headers, floating buttons, and
   menus; click each launcher and inspect the panel and assets it loads.
8. Compare each finding with the policy scope and limitations.
9. Record each finding, then use the `writing-filter-rules` skill.

## Examples
