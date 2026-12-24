<!-- markdownlint-disable MD013 -->
# Tracking protection filters: capture requests and URL parameters

The policy section "Tracking protection filters" in the
[AdGuard filter policy](https://raw.githubusercontent.com/AdguardTeam/KnowledgeBase/refs/heads/master/docs/general/ad-filtering/filter-policy.md)
covers the Tracking Protection filter, the URL Tracking filter, and the Mail
Tracking Protection filter.

## Policy scope

Tracking Protection blocks analytics scripts, the site's own tracking scripts,
masked CNAME trackers, tracking cookies, tracking pixels, browser tracking
APIs, adblock detection for tracking, and Privacy Sandbox features such as the
Topics API and the Protected Audience API.

URL Tracking removes tracking parameters from web addresses.

Mail Tracking Protection blocks tracking pixels in emails.

Limitations:

- Do not block anti-bot or fraud protection when it interferes with site use,
  such as PerimeterX or hCaptcha.
- Do not block error tracking systems such as Sentry or Bugsnag.

## What to check

- Always capture network requests. Look for analytics, beacon, pixel, and
  telemetry hosts and paths. Check first-party endpoints too.
- List every first-party API path requested on each page. Search the app's
  main JavaScript bundle and lazy chunks for endpoint strings such as
  `/metrics`, `/visits`, `view-count`, `event`, `log`, `track`, and
  `collect`.
- "No third-party tracker hosts" does not mean there are no trackers.
- Inspect URL query parameters in page requests, links, and redirects for
  tracking parameters.
- Inspect cookies and storage items for tracking IDs and session identifiers.
- Inspect script resources for analytics SDKs and masked CNAME endpoints.
- For an email report, check remote image requests that act as tracking
  pixels.

## Steps

1. Open the reported site with the filters from the report active.
2. Clear the request list and reload the page. Capture all network requests,
   including XHR, fetch, and beacons. List every first-party API path as well
   as third-party hosts.
3. Select requests that send analytics, telemetry, pixels, or user data.
   Inspect their URLs, query parameters, headers, and hosts. Check both
   first-party and third-party requests.
4. Check links and redirects for URL tracking parameters.
5. Inspect cookies, local storage, and session storage for tracking
   identifiers.
6. Inspect JavaScript files for analytics SDKs and tracker endpoints. Search
   the main bundle and lazy chunks for endpoint strings; do not stop when only
   third-party hosts are absent. Confirm each endpoint with a network request
   or `performance` entry.
7. Compare each finding with the policy scope and exclusions.
8. Record each finding, then use the `writing-filter-rules` skill.

## Examples
