# Shared rules: extend them, but not the ones grouped by project

Many rules in every filter are shared by several sites: one rule listing every
domain, often under a comment naming the script or service it targets. When
the fix fits an existing shared rule, add the reported domain to that rule
instead of writing a new one. Do not add a domain to a group of rules kept for
one project: those belong to that project's sites only.

Example, AdguardTeam/AdguardFilters#243463 (wzielonej.pl, anti-adblock popup):
the site runs a detector that `BaseFilter/sections/antiadblock.txt` already
handles, so the fix is `wzielonej.pl` added to the shared rule under
`! 'tie.ad_blocker_detector' (tie-popup-adblock)`, which is
`#%#//scriptlet("set-constant", "tie.ad_blocker_detector", "")`.
