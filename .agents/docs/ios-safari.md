# Safari on a connected iPhone

How to inspect a page in Safari on an iPhone from a Mac: DOM, computed styles,
ad slot state, and whether hosts are reachable. The maintainer changes AdGuard
settings and rules in the app.

## Two methods

| | A: WebDriver session | B: Web Inspector |
| --- | --- | --- |
| Window | A separate automation window | The tab the maintainer is looking at |
| Existing tabs, cookies, logins | Not visible | Visible |
| AdGuard content blockers | Applied | Applied |
| Advanced Protection (scriptlets, `#$#`, ExtendedCss) | Probably not applied, unverified | Applied |
| Who runs it | The agent | The maintainer pastes a snippet and returns the output |

Start with A. Switch to B when A shows the problem fixed but the maintainer
still sees it, or when the rule under test needs Advanced Protection. Always
say which window a result came from.

The Safari MCP server drives Mac Safari only. It cannot reach the phone.

## Requirements

- An iPhone connected to the Mac by cable, trusting it, and unlocked. A locked
    phone fails with "device is locked". Check the cable with
    `ioreg -p IOUSB | grep -i iphone`.
- On the iPhone, in *Settings* → *Apps* → *Safari* → *Advanced*: *Remote
    Automation* for method A, *Web Inspector* for method B.
- On the Mac, in Safari: *Show features for web developers*, then *Allow remote
    automation*.

These settings grant access to the device. Ask the maintainer to turn them on,
and never work around them. Without them, use the guided steps.

## Method A: WebDriver

Start the driver in the background, then create a session:

```bash
safaridriver -p 4455 &

curl -s -X POST http://127.0.0.1:4455/session \
  -H 'Content-Type: application/json' \
  -d '{"capabilities":{"alwaysMatch":{"browserName":"safari","platformName":"iOS"}}}'
```

Take `value.sessionId` from the answer and use it as `<id>` below. An error in
`value.message` usually names the missing setting: show it to the user. Safari
hosts one WebDriver session at a time.

Raise the timeouts first. The default script timeout of 30 seconds is too short
on a slow mobile connection:

```bash
curl -s -X POST http://127.0.0.1:4455/session/<id>/timeouts \
  -H 'Content-Type: application/json' \
  -d '{"script":90000,"pageLoad":90000}'
```

Open a page:

```bash
curl -s -X POST http://127.0.0.1:4455/session/<id>/url \
  -H 'Content-Type: application/json' \
  -d '{"url":"https://example.com/"}'
```

Run JavaScript. The script is a function body:

```bash
curl -s -X POST http://127.0.0.1:4455/session/<id>/execute/sync \
  -H 'Content-Type: application/json' \
  -d '{"script":"return document.title","args":[]}'
```

For asynchronous work, use `execute/async` and pass the result to
`arguments[arguments.length - 1]`. Race each `fetch` against a 20-second timer,
so that one hanging host does not fail the whole call.

Take a screenshot:

```bash
curl -s http://127.0.0.1:4455/session/<id>/screenshot \
  | python3 -c 'import sys,json,base64; sys.stdout.buffer.write(base64.b64decode(json.load(sys.stdin)["value"]))' \
  > iphone.png
```

WebDriver has no request log. To list what the page loaded, run
`return performance.getEntriesByType('resource').map(e => e.name)`. A blocked
request can be missing from that list, so absence alone proves nothing.

Always close the session, even after an error:

```bash
curl -s -X DELETE http://127.0.0.1:4455/session/<id>
pkill -f 'safaridriver -p 4455'
```

If starting the driver fails with "Address already in use", an earlier one is
still running: stop it with the same `pkill` command. When you finish, tell the
maintainer that Remote Automation can be turned off again.

## Method B: Web Inspector

1. Write the diagnostic as one self-contained async function that runs itself
    and ends with `console.log(JSON.stringify(result, null, 1))`.
2. Put it on the clipboard with `pbcopy < snippet.js`, and say that you
    replaced the clipboard.
3. Ask the maintainer to reload the page on the phone, open Mac Safari →
    *Develop* → the iPhone → the tab → *Console*, paste, and press Return.
4. Ask them to copy the logged output, then read it with `pbpaste`. Calling
    `copy()` after an `await` does not reach the clipboard.

The snippet runs after the page has loaded. To catch something that happens on
load, have the snippet install its hooks and then trigger the action itself.

## Is DNS blocking on the phone?

A content blocker and a DNS filter both make `fetch` fail the same way, and an
anti-adblock wall can come from DNS blocking that no browser rule can fix.

DNS blocking can come from AdGuard DNS protection, from a DNS configuration
profile on the phone, or from the Wi-Fi router. The line "AdGuard DNS: Not
running" on <https://adguard.com/en/test.html> only means AdGuard's public
servers are not in use: it does not rule out the other two.

To tell them apart:

1. Pick a few hosts from `Filters/rules.txt` of AdGuardSDNSFilter that no
    browser filter in AdguardFilters mentions, and that resolve on
    `unfiltered.adguard-dns.com`.
2. Open one directly on the phone. A Safari message that the address is invalid
    means DNS blocks it. A message that a content blocker blocked the URL means
    a content blocker did.
3. To rule out the router, ask the maintainer to switch the phone to mobile
    data and try again.

## What has been checked

On iOS 27.2, the method A commands for opening a session, loading a page,
running JavaScript, taking a screenshot, and closing the session all worked,
and <https://adguard.com/en/test.html> reported the AdGuard app as running.
Whether a newly added user rule takes effect in the automation window has not
been checked: confirm the first one with method B.
