<!-- markdownlint-disable MD013 -->
# Ad blocking filters: check page elements and network requests

The policy section "Ad blocking filters" in the
[AdGuard filter policy](https://raw.githubusercontent.com/AdguardTeam/KnowledgeBase/refs/heads/master/docs/general/ad-filtering/filter-policy.md)
covers the AdGuard Base filter, the AdGuard Mobile Ads filter, and the regional
filters.

## Policy scope

Ad blocking filters block all ad types in the policy. The ad types include
banners, teasers, text ads, modal adverts, popunders, redirect ads, ads
disguised as site content, video ads, interactive ads, interstitial ads, and ad
leftovers.

They also block anti-adblock ads, bait elements, anti-adblock scripts that
prevent site use, malware-injected ads with reproduction details, and unwanted
mining scripts.

Limitations:

- Do not deliberately block the site's own advertising. A general rule can
  block it.
- Do not block paywalls.
- Do not block anti-adblock messages that let the user continue, offer a safe
  alternative, or do not overlay much content.
- Do not block public mining pools that are not solely malicious.
- Check low-traffic sites for third-party analytics and ad networks.

## What to check

- Inspect page elements: banners, teasers, text ads, modal windows, video
  slots, interactive ad frames, interstitial ads, and empty leftovers. Take
  screenshots at desktop and mobile widths.
- Capture network requests. Find ad servers, ad scripts, settings endpoints,
  bid and auction hosts, and ads served from first-party hosts or CDNs. Do not
  rely on page elements alone.
- Test click behavior: popunders, redirect ads, new tabs or windows, and
  clickbait entries.
- Check one page of each page type, the mobile version, and one more language
  version.

## Steps

1. Open the reported site with the filters from the report active.
2. Take a screenshot of each page type at desktop and mobile widths.
3. Clear the request list, reload the page, and capture all network requests.
4. Select requests that load ads, ad settings, or ad scripts. Note first-party
    hosts and paths that serve ads.
5. Inspect the page elements that match those requests. Record selectors and
    screenshots.
6. Click ad-like elements and check for new tabs, redirects, popunders, and
    interstitial ads.
7. Compare each finding with the policy scope and its limitations.
8. Record each finding, then use the `writing-filter-rules` skill.

## Examples by step

### Step 4: Ad requests, settings, scripts, and first-party hosts

`BaseFilter/sections/adservers.txt`

- `||taboola-display.com^`

`BaseFilter/sections/adservers_firstparty.txt`

- `||ads-configs-cdn.openweb.com^`
- `||prebid-server.newsbreak.com^`

`BaseFilter/sections/general_url.txt`

- `.net/ads.js?api_key=*000&header=*&p=*&file=`

`BaseFilter/sections/antiadblock.txt`

- Shared rule `! 'tie.ad_blocker_detector' (tie-popup-adblock)` with the domain from AdguardTeam/AdguardFilters#243463 (wzielonej.pl)

### Step 5: Page elements that match the requests

- `##ins.adsbygoogle[data-ad-slot]` in `BaseFilter/sections/general_elemhide.txt`

### Step 6: Click behavior and ad formats

`BaseFilter/sections/specific.txt`

- `startseite.to#%#//scriptlet('remove-attr', 'onclick', 'body[onclick]')` (AdguardTeam/AdguardFilters#245402)

`BaseFilter/sections/general_url.txt`

- `/page/bouncy.php?&bpae=*&redirectType=js&inIframe=$all`
- `?subPublisher=popunder:$all`
- `/sdk/v1/dd.interstitial.ts.js`
