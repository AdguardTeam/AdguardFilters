<!-- markdownlint-disable MD013 -->

# Browser tools

Which tool does what in the three browser MCP servers.

| Task | Chrome DevTools | Firefox | Safari (Mac) |
| --- | --- | --- | --- |
| Open a URL | `navigate_page` | `navigate_page` | `navigate_to_url` |
| Read the page structure | `take_snapshot` | `take_snapshot` | `get_page_content` |
| List requests | `list_network_requests` | `list_network_requests` | `list_network_requests` |
| Inspect one request | `get_network_request` | `get_network_request` | `get_network_request` |
| Run JavaScript | `evaluate_script`, takes a function | `evaluate_script`, takes a function as a string | `evaluate_javascript`, takes a function body with `return` |
| Screenshot | `take_screenshot` | `screenshot_page` | `screenshot` |

## Which browser to use

Use the reporter's browser. If you cannot, say which one you used under
"Differences".

## Per server

- **Chrome DevTools**: with `--autoConnect` it drives the user's running
    Chrome, including its extensions. Open a new tab and leave the user's tabs
    alone.
- **Firefox**: starts its own profile, so AdGuard Browser Extension has to be
    installed there and kept in the profile. Turn it on only for reports that
    came from the Extension; turn it off for other blockers, such as an
    AdGuard app. See [browser-setup.md](browser-setup.md) for installing and
    toggling it.
- **Safari**: opens a separate automation window. AdGuard for Mac filters it.
    Whether Safari extensions run in it is unverified, so do not use it to test
    AdGuard for Safari. Request capture starts at the first
    `list_network_requests` call: call it, then reload. The full list is large,
    so filter it by URL.
- **Safari on an iPhone**: the MCP server cannot reach it. See
    [ios-safari.md](ios-safari.md).

## Safari request capture

`navigate_to_url` can return the previous route before navigation finishes.
The request list also races with the page action: `clear: true` in parallel
can drop the new requests or return the previous buffer. Follow this sequence:

1. Call `list_network_requests` with `clear: true`. Wait for the call to
   return.
2. Navigate, reload, or click the element.
3. Call `wait_for_navigation` after an action that changes the page.
4. Read `location.href` with `evaluate_javascript` before reading the page.
5. Call `list_network_requests` again and filter it by URL.

Full page `textTree` dumps are large and slow to read. To list loaded API
paths, evaluate:

```js
performance.getEntriesByType('resource').map((r) => r.name)
```

Save the full page structure with `get_page_content` and `savePath` when you
need it.

## Confirm the blocker is active

Open <https://adguard.com/en/test.html> before testing. It shows whether an
AdGuard app, extension, or DNS server is filtering this browser. The page also
shows the IP address and location: leave them out of anything you share.

Requests to `local.adguard.org` mean an AdGuard app is filtering the browser.
When testing the Extension, ask the user to pause the app first; otherwise the
result shows what the app does. When testing an AdGuard app, turn the Extension
off; otherwise the result shows what the Extension does.
