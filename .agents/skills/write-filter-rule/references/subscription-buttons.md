# Subscription and news-source buttons: add the domain to the existing rule

Many sites promote a newsletter or a news source with a button or a small
block. These buttons and blocks often have an existing rule in
`AnnoyancesFilter/Popups/sections/subscriptions_specific.txt`. Start with the
`! SECTION: Subscriptions - Popular rules` section. Search the button's link as
a selector, or the block as its class or attribute, written as the rule writes
it. Read the window around the match, then add the reported domain to the rule
that fits. A generic rule in
`AnnoyancesFilter/Popups/sections/subscriptions_general.txt` already hides some
of them on every site, for example Google's "preferred source" links: such an
element needs no rule for the reported site. When text, an icon or an empty box
stays around a hidden link, hide the smallest block that holds only the button,
for example with `:has()`, in the same file. When no existing rule fits, write a
rule for the reported site in the same file in the
`! SECTION: Subscriptions - Regular rules` section.

Example, AdguardTeam/AdguardFilters#246399 (prothomalo.com): a generic rule
hides the link, and the fix for what stays around it is
`prothomalo.com##.story-content > div:has(> span + a[href^="https://www.google.com/preferences/source?q="])`
in `AnnoyancesFilter/Popups/sections/subscriptions_specific.txt`.

The same search finds the shared rules for Google News, Follow on Google and
common newsletter classes such as `.newsletter`, `.subscribe-widget` and
`.mc4wp-form`.
