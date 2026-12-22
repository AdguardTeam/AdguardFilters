# Subscription and news-source buttons: add the domain to the existing rule

Many sites promote a newsletter or a news source with a button or a small
block. These buttons and blocks often have an existing rule in
`AnnoyancesFilter/Popups/sections/subscriptions_specific.txt`.

1. Start with the `! SECTION: Subscriptions - Popular rules` section.
2. Search the button's link as a selector, or the block as its class or
    attribute. Write it as the rule writes it.
3. Read the window around the match. Then add the reported domain to the rule
    that fits.
4. When no existing rule fits, write a rule for the reported site in the same
    file, in the `! SECTION: Subscriptions - Regular rules` section.

A generic rule in `AnnoyancesFilter/Popups/sections/subscriptions_general.txt`
already hides some of these elements on every site, for example Google's
"preferred source" links. Such an element needs no rule for the reported site.

When text, an icon or an empty box stays around a hidden link, hide the
smallest block that holds only the button. Do it in the same file, for example
with `:has()`.

Example, AdguardTeam/AdguardFilters#246399 (prothomalo.com): a generic rule
hides the link. The fix for what stays around it is
`prothomalo.com##.story-content > div:has(> span + a[href^="https://www.google.com/preferences/source?q="])`
in `AnnoyancesFilter/Popups/sections/subscriptions_specific.txt`.

The same search finds the shared rules for Google News, Follow on Google and
common newsletter classes such as `.newsletter`, `.subscribe-widget` and
`.mc4wp-form`.
