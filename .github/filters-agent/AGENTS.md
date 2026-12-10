# Run instruction: AdguardFilters

The run verifies a rule in one of two blockers, chosen per report by the routing guidance: the
built-in AdGuard Browser Extension in Chromium, or AdGuard CLI as a filtering proxy for reports
from AdGuard apps that filter at the network level. The host prepares, launches and reads both back
itself. This file adds nothing to those routes but the guidance documents this repository writes
its rules against.

application: adguard-extension

The run loads its filter guidance at start from these role documents:

- [AdGuard filter syntax](https://raw.githubusercontent.com/AdguardTeam/KnowledgeBase/refs/heads/master/docs/general/ad-filtering/create-own-filters.md)
- [AdGuard filter policy](https://raw.githubusercontent.com/AdguardTeam/KnowledgeBase/refs/heads/master/docs/general/ad-filtering/filter-policy.md)
- [AdguardFilters contributing guide](https://raw.githubusercontent.com/AdguardTeam/AdguardFilters/refs/heads/master/CONTRIBUTING.md)

Rule placement is deliberately not declared: this repository files rules per language and per
rule kind across `<Filter>/sections/*.txt`, and one declaration would force every rule into a
single file. Choose the file from where the repository already keeps rules like the new one: the
file that holds the reported site's rules, otherwise the one that holds rules of the same kind.

## Filter policy

The agent never closes an issue. "Recommend closing" below means the report says no rule is
needed; a maintainer checks it and decides.

- Ads for other companies get a rule like any other ad, wherever the site serves them from. That
  includes ads the site sells itself and serves from its own host, API, CDN or ad server:
  direct-sold banners, sponsored placements, gambling banners.
- The site's own advertising, as the AdGuard filter policy uses the term, is self-promotion: banners
  and other page elements in which the site promotes its own products and services, with no third
  party paying for it. Propose a rule for `AnnoyancesFilter/Other/sections/self-promo.txt`; whether
  it is annoying enough to block is the maintainer's call. Self-promotion that takes the place of a
  blocked ad or plays as a video ad before the content is an ad and gets a rule like any other ad.
- Paywalls: no rule; recommend closing.
- Anti-adblock walls: write a rule only once the page's requests the agent captured show the
  detector script; without it, hand the report to a maintainer. This covers a wall or popup that
  detects the ad blocker and asks to disable it or to allowlist the site. The reporter's choice of
  "anti-adblock" as the problem type is not evidence: check what the page itself shows. A notice
  that the ad blocker breaks the site's consent banner is a cookie-consent problem, not an
  anti-adblock wall.
- Not anti-adblock at all: scam, phishing, fake virus or tech-support pages, malware downloads.
  None of the rules above applies; handle the report like any other, for example with a rule
  that blocks the dangerous page.

## Maintainer rules

How this repository's maintainers write rules. These rules come on top of the documents above and
take precedence over the agent's own judgement of which rule is best. Maintainers add a rule here
whenever they keep fixing the agent's proposals the same way.

### The report is the start, not the whole fix

Fix the problem in the report first. Then check the reported site for other problems and fix them in
the same change.

A problem is an element or a request that AdGuard filters must block under the filter policy:

- [AdGuard filter policy](https://raw.githubusercontent.com/AdguardTeam/KnowledgeBase/refs/heads/master/docs/general/ad-filtering/filter-policy.md)

The policy lists them in the sections named "The purpose of these filters", one for each filter.

Check the whole site, including subdocuments. Open one page of each page type, for example the home
page, one article and one news item. Check the mobile version the same way. Language versions usually
share a layout: check one more version in addition to the version in the report.

Find the extra problems yourself: capture the requests and take the screenshots.

When the policy leaves the decision to a maintainer, do not add the rule. Describe the problem in the
answer.

Work on the reported site only. Do not add, change or remove rules for other domains. Add the
reported domain to a shared rule when the fix fits it.

A rule can stop working after a site redesign or an update. Do not remove a rule that no longer finds
anything. Report it in the answer: the file, the rule, and the reason to remove it. The report
includes shared rules and rules for other sites. The maintainer decides the removal.

When a rule now hides content or blocks a request that the reported site needs, remove the reported
domain from it. Leave the domains of other sites in place. When the rule lists only the reported
site, remove the whole rule.

### Anti-adblock popups: hide the popup when that is enough

A cosmetic rule that hides the popup is fine when the page then works: the content is unlocked,
scrolling works and the popup does not come back. Neutralize the detector with a scriptlet
(usually `set-constant` or `abort-on-property-read`) only when hiding is not enough.

### Shared rules: extend them, but not the ones grouped by project

Many rules in every filter are shared by several sites: one rule listing every domain, often under
a comment naming the script or service it targets. When the fix fits an existing shared rule, add
the reported domain to that rule instead of writing a new one. Do not add a domain to a group of
rules kept for one project: those belong to that project's sites only.

Example, AdguardTeam/AdguardFilters#243463 (wzielonej.pl, anti-adblock popup): the site runs a
detector that `BaseFilter/sections/antiadblock.txt` already handles, so the fix is `wzielonej.pl`
added to the shared rule under `! 'tie.ad_blocker_detector' (tie-popup-adblock)`, which is
`#%#//scriptlet("set-constant", "tie.ad_blocker_detector", "")`.

### Cookie banners of a consent platform: use the platform's shared rule

Many cookie banners come from a consent platform, such as iubenda, Real Cookie Banner or the
Shopware cookie notice, that `AnnoyancesFilter/Cookies/sections/cookies_specific.txt` already
handles for other sites. Larger platforms have a group in the `Cookies - Popular rules` section at
the top of the file, under a comment that names the platform, its attribute or its script. Others
have a rule or a few rules listing their sites further down. Find the platform's rules with
`search_rules`: search its script host as a URL pattern, written as the rules write it
(`||cs.iubenda.com^`), and the banner's selector. A selector query matches the rule's selector
exactly: write it as the rule writes it. A cookie or storage key cannot be searched. When the
platform's script is first-party or its class names change on every load, read the file outline
(`search_rules` with `filePath` alone). It lists the sections and the groups marked `! START:`,
such as `! START: iubenda CMP`. A comment that names a platform without that marker, for example
`! real_cookie_banner`, is not in the outline: read the `Cookies - Popular rules` section window by
window (`search_rules` with `filePath` and `line`) to find it. Do not conclude that no shared rule
exists because a host search returned nothing. Read the lines around a rule you found the same way:
the platform's other rules are next to it, with the comments that say which rule fits which banner.

When the platform has a shared rule, add the reported domain to it, even if it works differently
from the rule you would write: it may set the consent cookie or storage item, click a button on the
banner, block the platform's script or hide the banner. A consent platform's group is not a project
group: extend it.

When the banner blocks scrolling, use a CSS rule that restores scrolling, for example
`#$#html { overflow: auto !important; }`, or the rule that blocks the platform's script by URL, for
example `||cs.iubenda.com^$domain=<sites>`. Use the group's rule when the group has one. If the
group has neither, add a CSS rule for the reported site. This applies to every consent platform,
not only to iubenda. On iubenda, the group has both rules. Maintainers added antispyshop.de to the
blocking rule even though the hiding rule works. When the group holds only click or set-cookie
rules, add the domain to them, as on weingut-bienert.de (#245676) and mycoffeedealer.de (#245266).
Banners without such a platform rule are still usually hidden.

Example, AdguardTeam/AdguardFilters#245366 (antispyshop.de, iubenda): the group under
`! START: iubenda CMP` hides the banner with `##body #iubenda-cs-banner` and blocks the platform's
script with `||cs.iubenda.com^$domain=<sites>`. The fix is `antispyshop.de` added to the blocking
rule, not to the hiding one.

### Subscription and news-source buttons: add the domain to the existing rule

Many sites promote a newsletter or a news source with a button or a small block. These buttons and
blocks often have an existing rule in
`AnnoyancesFilter/Popups/sections/subscriptions_specific.txt`. Start with the
`! SECTION: Subscriptions - Popular rules` section. Search the button's link as a selector, or the
block as its class or attribute, written as the rule writes it. Read the window around the match,
then add the reported domain to the rule that fits. A generic rule in
`AnnoyancesFilter/Popups/sections/subscriptions_general.txt` already hides some of them on every
site, for example Google's "preferred source" links: such an element needs no rule for the
reported site. When text, an icon or an empty box stays around a hidden link, hide the smallest
block that holds only the button, for example with `:has()`, in the same file. When no existing
rule fits, write a rule for the reported site in the same file in the
`! SECTION: Subscriptions - Regular rules` section.

Example, AdguardTeam/AdguardFilters#246399 (prothomalo.com): a generic rule hides the link, and the
fix for what stays around it is
`prothomalo.com##.story-content > div:has(> span + a[href^="https://www.google.com/preferences/source?q="])`
in `AnnoyancesFilter/Popups/sections/subscriptions_specific.txt`.

The same search finds the shared rules for Google News, Follow on Google and common newsletter
classes such as `.newsletter`, `.subscribe-widget` and `.mc4wp-form`.

### Ads opened in a new tab on click: stop what opens them

When a click on the page opens an ad in a new tab or window, find what opens it and stop that:
block the ad script or the request that loads the ad's settings, or remove the click handler, for
example with `remove-attr` on an `onclick` attribute. `prevent-window-open` stops only the new tab,
while the ad code keeps running. Propose `prevent-window-open` only when you cannot find what opens
the tab.

Example, AdguardTeam/AdguardFilters#245402 (startseite.to): an `onclick` attribute on `body` opens
ddownload.com on every click, so the fix is
`startseite.to#%#//scriptlet('remove-attr', 'onclick', 'body[onclick]')`, not
`startseite.to#%#//scriptlet('prevent-window-open', 'ddownload.com')`.
