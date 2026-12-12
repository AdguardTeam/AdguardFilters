<!-- markdownlint-disable MD013 -->

# Verifying a DNS fix

A DNS fix cannot be tried on AdGuard DNS before it is published. Check two
things: the rule survives the build, and it has the intended effect locally.

## 1. The rule survives the build

The build takes only domain-level rules from its sources:

| Rule | In the DNS filter |
| --- | --- |
| `\|\|ads.example.com^` | Kept |
| `\|\|ads.example.com^$third-party` (also `$document`, `$popup`, `$all`) | Modifier removed: the domain is blocked everywhere |
| `\|\|example.com^$domain=site.com` | Dropped |
| `\|\|example.com/ads/` or a cosmetic rule | Dropped |

In the table, `\|` stands for a literal `|`.

Because modifiers are removed, a `$third-party` rule also blocks the domain
when the user visits it directly. Say so when that can break a site.

Confirm that the edited file is a source in
[configuration.json](https://github.com/AdguardTeam/AdGuardSDNSFilter/blob/master/configuration.json),
and that
[exclusions.txt](https://github.com/AdguardTeam/AdGuardSDNSFilter/blob/master/Filters/exclusions.txt)
does not remove the rule.

## 2. The effect

Ask the maintainer to add the rule to a DNS filter they control. It can be
AdGuard Home, a private AdGuard DNS server, or DNS filtering in an AdGuard app.
Then check that the site or app behaves as intended. Without that, the result is "Not
verified".

## 3. After publication

Live AdGuard DNS changes only after the filter is rebuilt and deployed. Never
report that AdGuard DNS blocks or unblocks the domain until this shows it:

```bash
curl -s "https://dns.adguard-dns.com/resolve?name=<domain>&type=A"
```
