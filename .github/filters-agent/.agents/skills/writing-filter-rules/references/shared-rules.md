# Shared rules: extend them, but not the ones grouped by project

Several sites share many rules in every filter. One rule lists every domain,
often under a comment that names the script or service it targets. When the fix
fits an existing shared rule, add the reported domain to that rule. Do not write
a new rule.

Do not add a domain to a group of rules kept for one project. Those rules belong
to the sites of that project only.

Example, AdguardTeam/AdguardFilters#243463 (wzielonej.pl, anti-adblock popup):
the site runs a detector that `BaseFilter/sections/antiadblock.txt` already
handles. The fix is `wzielonej.pl` added to the shared rule under
`! 'tie.ad_blocker_detector' (tie-popup-adblock)`. That rule is
`#%#//scriptlet("set-constant", "tie.ad_blocker_detector", "")`.
