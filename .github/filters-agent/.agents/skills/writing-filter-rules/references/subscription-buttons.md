# Subscription and news-source buttons: extend the existing rule

Many sites promote a newsletter or a news source with a button or a small
block. A generic rule often hides some of these elements on every site, for
example Google's "preferred source" links. Such an element needs no rule for
the reported site.

When the fix fits an existing rule for these buttons, add the reported domain
to that rule. When text, an icon or an empty box stays around a hidden link,
hide the smallest block that holds only the button. Use `:has()` or a similar
selector.

Example, AdguardTeam/AdguardFilters#246399 (prothomalo.com): a generic rule
hides the link. The fix for what stays around it is
`prothomalo.com##.story-content > div:has(> span + a[href^="https://www.google.com/preferences/source?q="])`.
