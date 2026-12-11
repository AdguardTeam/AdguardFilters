# Cookie banners of a consent platform: use the platform's shared rule

Many cookie banners come from a consent platform, such as iubenda, Real Cookie
Banner or the Shopware cookie notice, that
`AnnoyancesFilter/Cookies/sections/cookies_specific.txt` already handles for
other sites. Larger platforms have a group in the `Cookies - Popular rules`
section at the top of the file, under a comment that names the platform, its
attribute or its script. Others have a rule or a few rules listing their sites
further down.

## Find the platform's rules

Search for its script host as a URL pattern, written as the rules write it
(`||cs.iubenda.com^`), and for the banner's selector. A selector search
matches the rule's selector exactly: write it as the rule writes it. A cookie
or storage key cannot be searched.

When the platform's script is first-party or its class names change on every
load, read the file outline: the sections and the groups marked `! START:`,
such as `! START: iubenda CMP`. A comment that names a platform without that
marker, for example `! real_cookie_banner`, is not in the outline: read the
`Cookies - Popular rules` section window by window to find it. Do not conclude
that no shared rule exists because a host search returned nothing. Read the
lines around a rule you found the same way: the platform's other rules are
next to it, with the comments that say which rule fits which banner.

## Extend the platform's rule

When the platform has a shared rule, add the reported domain to it, even if it
works differently from the rule you would write: it may set the consent cookie
or storage item, click a button on the banner, block the platform's script or
hide the banner. A consent platform's group is not a project group: extend it.

When the banner blocks scrolling, use a CSS rule that restores scrolling, for
example `#$#html { overflow: auto !important; }`, or the rule that blocks the
platform's script by URL, for example `||cs.iubenda.com^$domain=<sites>`. Use
the group's rule when the group has one. If the group has neither, add a CSS
rule for the reported site. This applies to every consent platform, not only to
iubenda. On iubenda, the group has both rules. Maintainers added antispyshop.de
to the blocking rule even though the hiding rule works. When the group holds
only click or set-cookie rules, add the domain to them, as on weingut-bienert.de
(#245676) and mycoffeedealer.de (#245266). Banners without such a platform rule
are still usually hidden.

Example, AdguardTeam/AdguardFilters#245366 (antispyshop.de, iubenda): the group
under `! START: iubenda CMP` hides the banner with `##body #iubenda-cs-banner`
and blocks the platform's script with `||cs.iubenda.com^$domain=<sites>`. The
fix is `antispyshop.de` added to the blocking rule, not to the hiding one.
