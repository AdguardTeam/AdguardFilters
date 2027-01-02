# Cookie banners of a consent platform: use the platform's shared rule

Many cookie banners come from a consent platform, such as iubenda, Real Cookie
Banner or the Shopware cookie notice. The file
`AnnoyancesFilter/Cookies/sections/cookies_specific.txt` already handles these
platforms for other sites.

Larger platforms have a group in the `Cookies - Popular rules` section at the
top of the file. A comment names the platform, its attribute or its script.
Other platforms have one rule or a few rules that list their sites further
down.

## Find the platform's rules

Search for its script host as a URL pattern. Write it as the rules write it
(`||cs.iubenda.com^`). Search for the banner's selector too. Write it as the
rule writes it.

When the platform's script is first-party, or its class names change on every
load, find the platform's group in the file, such as `! START: iubenda CMP`.
Other platform comments name the platform without a `! START:` marker, for
example `! real_cookie_banner`. Read the `Cookies - Popular rules` section to
find them.

Do not conclude that no shared rule exists because a host search returned
nothing. Read the lines around each rule you find. The other rules of the
platform are next to it, with comments that say which rule fits which banner.

## Extend the platform's rule

When the platform has a shared rule, add the reported domain to it. Do this even
if the rule works differently from the rule you would write. It may set the
consent cookie or storage item, click a button on the banner, block the
platform's script, or hide the banner. A consent platform's group is not a
project group. Extend it.

When the banner blocks scrolling, use one of these rules:

- A CSS rule that restores scrolling, for example `#$#html { overflow: auto !important; }`.
- The rule that blocks the platform's script by URL, for example
  `||cs.iubenda.com^$domain=<sites>`.

Use the rule that the group has. If the group has neither, add a CSS rule for
the reported site. This applies to every consent platform, not only to iubenda.

On iubenda, the group has both rules. Maintainers added antispyshop.de to the
blocking rule even though the hiding rule works. When the group holds only click
or set-cookie rules, add the domain to them, as on weingut-bienert.de (#245676)
and mycoffeedealer.de (#245266). Banners without such a platform rule are still
usually hidden.

Example, #245366 (antispyshop.de, iubenda): the group
under `! START: iubenda CMP` hides the banner with `##body #iubenda-cs-banner`.
It also blocks the platform's script with `||cs.iubenda.com^$domain=<sites>`.
The fix is `antispyshop.de` added to the blocking rule, not to the hiding one.
