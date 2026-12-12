# Reproducing a DNS report

For each domain in the report, compare two answers. One is from filtering
AdGuard DNS. The other is from the unfiltered AdGuard DNS server.

## Query over HTTPS

```bash
curl -s "https://dns.adguard-dns.com/resolve?name=<domain>&type=A"
curl -s "https://unfiltered.adguard-dns.com/resolve?name=<domain>&type=A"
```

Use HTTPS, not plain `dig`. A local blocker, router, or provider can intercept
port 53. It then answers in place of the server you named. Then even the
unfiltered server appears to block the domain. To test for interception, query
an address that runs no DNS server. Any answer means that plain queries are
intercepted:

```bash
dig +short +time=3 +tries=1 @192.0.2.1 example.com
```

## Read the answers

| Filtering | Unfiltered | Meaning |
| --- | --- | --- |
| `0.0.0.0` or no address | Real address | AdGuard DNS blocks the domain |
| Real address | Real address | AdGuard DNS does not block it |
| `0.0.0.0` or no address | `0.0.0.0` or no address | Not caused by filtering: the domain itself does not resolve |

## Find the domains

The report may name a site, while the problem is a third-party domain that the
site or app requests. Take the domains from the reporter's screenshots or DNS
log. Without them, load the site in a browser and list the requested hosts.

## Find what blocks it

A blocked domain can be listed directly, or its CNAME target can be. Check the
CNAME chain of the unfiltered answer, then search the published filter:

```bash
curl -s https://adguardteam.github.io/AdGuardSDNSFilter/Filters/filter.txt \
  | grep -F '<domain>'
```

The reporter may use other DNS filters. A domain AdGuard DNS answers normally
can still be blocked by a list they added.
