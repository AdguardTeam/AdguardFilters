<!-- markdownlint-disable MD013 -->

# Placing a DNS fix

The AdGuard DNS filter has no hand-written main list. It is built by
`AdguardTeam/AdGuardSDNSFilter` from sections of AdguardFilters and from
third-party lists. The list of sources is in
[configuration.json](https://github.com/AdguardTeam/AdGuardSDNSFilter/blob/master/configuration.json):
read it before choosing a file, because only listed files reach DNS users.

## Which file

| Problem | Where the fix goes |
| --- | --- |
| An ad domain is not blocked | AdguardFilters, an `adservers.txt` or `adservers_firstparty.txt` section that is a source |
| A tracker domain is not blocked | AdguardFilters, `SpywareFilter/sections/` tracking server files that are sources |
| A domain is blocked and should not be, and the rule comes from AdguardFilters | Fix the rule in AdguardFilters |
| The same, and the rule comes from a third-party list | AdGuardSDNSFilter, `Filters/exclusions.txt` removes the rule from the build |
| The same, blocked through a CNAME | AdGuardSDNSFilter, `Filters/exceptions.txt`, an `@@\|\|domain^\|` rule |
| A DNS-only block that fits no AdguardFilters section | AdGuardSDNSFilter, `Filters/rules.txt` |

In the table, `\|` stands for a literal `|`.

In `exclusions.txt` and `exceptions.txt`, put a comment with the issue link
above the rule, as the neighbor entries do.

## What DNS cannot do

DNS blocks a whole domain. It cannot hide an element, block one URL path, or
apply a rule on one site only. When the ad comes from the same domain as the
content, there is no DNS fix: say so.
