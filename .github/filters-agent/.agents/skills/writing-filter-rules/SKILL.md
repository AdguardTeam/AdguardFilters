---
name: writing-filter-rules
description: >-
  Use when writing, fixing, testing, or categorizing AdGuard filter rules or
  user rules — network blocking, element hiding, CSS, extended CSS, HTML
  filtering, scriptlets, JavaScript rules, cookie notices, popups,
  anti-adblock, trackers, social widgets, or allowlists — including when
  another instruction tells you to fix a site, or when asked to explain how
  an AdGuard rule is composed.
---

<!-- markdownlint-disable MD013 -->

# Write a Filter Rule

## Overview

Compose high-quality AdGuard filter rules for real pages and verify them in a
real browser. A good rule fixes the observed problem with the smallest, most
stable rule that does not break the page.

## When to use

- You are about to write, fix, test, or categorize an AdGuard filter rule or
  user rule.
- Do not use it to decide where a rule goes in a filter list: use the
  repository's placement guidance.
- Do not use it to check a site for other problems: use the repository's
  policy check guidance.

## Prerequisites

Check these first. If one is missing, tell the user exactly what is needed and
STOP before reporting a rule as verified.

- A live page in a browser.
- A blocker that applies user rules and lets you inspect network requests,
  evaluate page JavaScript, and read console messages.

Do not compose, guess, or report an untested rule as verified.

## Workflow

1. Inspect the problem in the real browser session. Open the page, inspect its
   network requests, snapshot the DOM, evaluate JavaScript, check the browser
   console messages, and take a screenshot when visual state matters. Find the
   exact request, element, or script. Record concrete evidence: request URL,
   selector, script text, or console message. Check other page types, mobile
   view, and another language version when the page has one.
2. Read the references that match the situation and the rule type you are about
   to write:
   - [references/rule-quality.md](references/rule-quality.md): quality
     requirements, priority, preferred shapes, and avoid lists for every rule
     type.
   - [references/ad-blocking.md](references/ad-blocking.md): ads, direct-sold
     ads, ad reinsertion, anti-adblock walls, and click popups.
   - [references/annoyances.md](references/annoyances.md): cookie notices,
     popups, subscriptions, push notifications, mobile app banners, widgets,
     self-promotion, and page tweaks.
   - [references/privacy-and-social.md](references/privacy-and-social.md):
     trackers, tracking cookies, URL tracking parameters, mail tracking, and
     social widgets.
   - [references/allowlist-and-exceptions.md](references/allowlist-and-exceptions.md):
     fixing broken pages, narrowing blocking rules, exceptions, and allowlists.
   - [references/scriptlets-and-javascript.md](references/scriptlets-and-javascript.md):
     choosing and debugging scriptlets, trusted scriptlets, and last-resort
     JavaScript rules.
3. Compose the rule using rule-type priority. Solve the problem with a network
   rule whenever possible. When the domain is clearly an ad-serving or tracker
   domain, a domain-level rule is appropriate because DNS filters can reuse it.
   Otherwise scope the rule to the request path and site. If a request cannot be
   blocked safely, use a plain element hiding rule, then CSS and extended CSS,
   then scriptlets, and JavaScript rules last. Use HTML filtering only when the
   response HTML must change and the target product supports it. Follow the
   quality requirements for that rule type. Read the external docs below for
   exact syntax; do not write syntax from memory.
4. Test the rule in the target blocker. Add the candidate rule to user rules,
   reload or navigate again, verify the original problem is gone, and verify the
   page still works: content, login, video, forms, and links as applicable. After
   hiding banners, toplines, sticky bars, or overlays, check the layout for blank
   reserved space, leftover offsets, shifted or covered content on desktop and
   mobile, and test that scroll locks are released. Check other page types and
   mobile when relevant. Refine or change the rule type until it passes. Remove
   every test rule from user rules before finishing. Leave pre-existing user
   rules untouched.
5. Categorize and report. Put each verified rule under exactly one AdGuard
   category: Ad blocking, Privacy, Social widgets, Annoyances, Security, Other,
   or Language-specific. Keep one rule covering related domains with the same
   expression as a single rule. Within each category, group related rules by
   site, banner or CMP, or component. Do not include filter-list names or file
   placement. State what each rule does, its evidence, the baseline and result,
   and any caveats.

## External references

Read these upstream documents when you need exact syntax, arguments, or
compatibility. Do not reproduce their full contents in the skill or the answer.

- Filter rule syntax: <https://raw.githubusercontent.com/AdguardTeam/KnowledgeBase/refs/heads/master/docs/general/ad-filtering/create-own-filters.md>
- Scriptlets: <https://raw.githubusercontent.com/AdguardTeam/Scriptlets/refs/heads/master/wiki/about-scriptlets.md>
- Trusted scriptlets: <https://raw.githubusercontent.com/AdguardTeam/Scriptlets/refs/heads/master/wiki/about-trusted-scriptlets.md>
- Redirects: <https://raw.githubusercontent.com/AdguardTeam/Scriptlets/refs/heads/master/wiki/about-redirects.md>
- Scriptlets and redirects compatibility table: <https://raw.githubusercontent.com/AdguardTeam/Scriptlets/refs/heads/master/wiki/compatibility-table.md>

## Hard rules

- Never report an untested rule as verified. If a prerequisite is missing, stop.
- Solve the problem with a network rule whenever possible. Use a domain-level
  rule when the whole domain is clearly ad-serving or a tracker because DNS
  filters can reuse it. Otherwise scope the rule to the affected request, path,
  site, or element.
- Prefer plain element hiding over CSS because plain rules work with more
  AdGuard versions. Use CSS when a style or layout change is needed or when
  plain hiding fails because of site CSS or specificity. Use HTML filtering only
  where supported and testable. Scriptlets do not work in iOS Safari without
  advanced protection enabled.
- Use JavaScript rules and trusted scriptlets only as a last resort, after
  network, cosmetic, and scriptlet rules fail.
- A rule is verified only when the intended effect is observed and the page's
  normal functionality still works.
- Remove every test rule from user rules after testing. Do not reset the whole
  extension unless the user asks.
- Every reported rule belongs to exactly one AdGuard category. Never return a
  flat list of uncategorized rules.
- Do not write rule syntax from memory. Use the linked syntax and scriptlet
  references.

## Common mistakes

| Mistake | Fix |
| --- | --- |
| Hiding a large container that also holds real content | Hide the smallest node that holds only the target |
| Hiding only the inner element and leaving an empty box | Check the wrapper element and hide the smallest wrapper with `:has()` |
| Using a cosmetic, scriptlet, or JavaScript rule when a network rule works | Block the request first |
| Blocking a whole shared or mixed-use domain when one path is unwanted | Scope the rule to the path, request, or site |
| Hiding a banner or topline without checking for leftover space | Check reserved space, offsets, covered content, and scroll locks on desktop and mobile |
| Reporting a rule without reloading the page | Apply the rule, reload, and verify the symptom is gone and the page works |
| Leaving test rules in user rules | Remove every test rule after verification |
| Grouping rules by filter-list name or file path | Group rules by AdGuard category |
| Using a normal scriptlet that rejects an argument | Check the accepted values and use the matching `trusted-` scriptlet when needed |
