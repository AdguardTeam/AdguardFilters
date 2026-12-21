# Cookie banners of a consent platform: use the platform's shared rule

Many cookie banners come from a consent platform, such as iubenda, Real Cookie
Banner or the Shopware cookie notice. A shared rule often already handles
these platforms for other sites.

## Extend the platform's rule

When the platform has a shared rule, add the reported domain to it. Do this
even if the rule works differently from the rule you would write. It may set
the consent cookie or storage item, click a button on the banner, block the
platform's script, or hide the banner. A consent platform's group is not a
project group. Extend it.

When the banner blocks scrolling, use one of these rules:

- A CSS rule that restores scrolling, for example
    `#$#html { overflow: auto !important; }`.
- The rule that blocks the platform's script by URL, for example
    `||cs.iubenda.com^$domain=<sites>`.

Use the rule that the group has. If the group has neither, add a CSS rule for
the reported site. This applies to every consent platform, not only to
iubenda.

Example, AdguardTeam/AdguardFilters#245366 (antispyshop.de, iubenda): the site
is in the group under `! START: iubenda CMP`. The group hides the banner and
blocks the platform's script with `||cs.iubenda.com^$domain=<sites>`. The fix
is `antispyshop.de` added to the blocking rule.
