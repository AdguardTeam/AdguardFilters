<!-- markdownlint-disable MD013 -->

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

The scriptlet references are:

- [About scriptlets](https://raw.githubusercontent.com/AdguardTeam/Scriptlets/master/wiki/about-scriptlets.md)
- [About trusted scriptlets](https://raw.githubusercontent.com/AdguardTeam/Scriptlets/master/wiki/about-trusted-scriptlets.md)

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
  it is annoying enough to block is the maintainer's call. A self-promotion popup, modal, or overlay
  still goes to `AnnoyancesFilter/Popups/sections/popups_specific.txt`, like any other annoyance
  popup. Self-promotion that takes the place of a blocked ad or plays as a video ad before the
  content is an ad and gets a rule like any other ad.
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

How this repository's maintainers write rules is in the `writing-filter-rules` skill.
Read it before you propose a rule. Its rules come on top of the documents above and
take precedence over the agent's own judgement of which rule is best. Maintainers add
a rule there whenever they keep fixing the agent's proposals the same way.

How maintainers check the reported site for other problems is in the
`checking-filter-policy` skill. Read it after you fix the reported problem.

How to choose the file, line, or shared rule for a candidate is in the
`placing-filter-rules` skill. Read it before you report the place in the list.

Issue references in the skills, such as `#250239` or
`AdguardTeam/AdguardFilters#250239`, mean issues in
`AdguardTeam/AdguardFilters`.

## Searching the rules

The skills describe the search in general terms. In a run, use the `search_rules` tool:

- Search a host as a URL pattern, written as the rules write it (`||cs.iubenda.com^`), and a
  selector exactly as the rule writes it. A cookie or storage key cannot be searched.
- The file outline (`search_rules` with `filePath` alone) lists the sections and the groups marked
  `! START:`. A comment without that marker is not in the outline.
- To read a window of a file, call `search_rules` with `filePath` and `line`.
