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

## Chrome for Testing without a browser server

Use this route when no browser server can load the rules. It worked with
AdGuard Browser Extension 5.6.4.25 MV3 in headless Chrome for Testing. It does
not test Firefox or the MV2 extension.

You need Node.js 22 or newer, Chrome for Testing, and an unpacked extension
build. If one is missing, ask the user for it.

1. Start Chrome for Testing with these flags. Use a new temporary profile and a
   free port.

   ```bash
   "$BROWSER_BIN" --headless=new --remote-debugging-port="$PORT" \
     --user-data-dir="$PROFILE" --load-extension="$EXT_DIR" \
     --disable-extensions-except="$EXT_DIR" --no-first-run \
     --use-mock-keychain --password-store=basic about:blank
   ```

2. Find the service worker that ends with `/pages/background.js` in
   `http://127.0.0.1:$PORT/json/list`. Its host is the extension ID.
3. Open `chrome-extension://<id>/pages/fullscreen-user-rules.html` through the
   Chrome DevTools Protocol.
4. Send each message from that page with `chrome.runtime.sendMessage`:

   | Task | Message |
   | --- | --- |
   | Enable a filter | `{ handlerName: 'app', type: 'addAndEnableFilter', data: { filterId: 2 } }` |
   | Save user rules | `{ handlerName: 'app', type: 'saveUserRules', data: { value: rules } }` |
   | Read user rules | `{ handlerName: 'app', type: 'getUserRules' }` |

5. Read the user rules back. A save returns nothing when it succeeds.
6. If an AdGuard app filters the Mac, block `*local.adguard.org*` with
   `Network.setBlockedURLs`. The app can still filter network requests, so
   report it.
7. Stop the browser and delete the temporary profile.

## Confirm the blocker is active

Open <https://adguard.com/en/test.html> before testing. It shows whether an
AdGuard app, extension, or DNS server is filtering this browser. The page also
shows the IP address and location: leave them out of anything you share.

Requests to `local.adguard.org` mean an AdGuard app is filtering the browser.
When testing the Extension, ask the user to pause the app first; otherwise the
result shows what the app does. When testing an AdGuard app, turn the Extension
off; otherwise the result shows what the Extension does.

## Highlight an element in a screenshot

The screenshot tools do not show the inspector highlight of the browser. Draw the highlight with a script.

1. Add an overlay to `document.body` at the position of the element.
2. Add a label with the selector and the size of the element.
3. Wait for the page to paint the overlay.
4. Take the screenshot.
5. Open the image. Check that the highlight is visible and the page is not blank.

If the image is wrong, wait longer and take the screenshot again. This occurred in Safari.

This script is a function body for Safari `evaluate_javascript`:

```js
const selector = '.banner';
const rect = document.querySelector(selector).getBoundingClientRect();
const position = `position:absolute;z-index:2147483647;pointer-events:none;left:${rect.left + scrollX}px;`;
const box = document.createElement('div');
box.style.cssText = `${position}top:${rect.top + scrollY}px;width:${rect.width}px;height:${rect.height}px;`
    + 'background:rgba(111,168,220,.45);outline:3px solid #1a73e8';
const label = document.createElement('div');
label.textContent = `${selector} ${Math.round(rect.width)} x ${Math.round(rect.height)}`;
label.style.cssText = `${position}top:${Math.max(rect.top + scrollY - 28, 0)}px;`
    + 'background:#202124;color:#fff;font:14px monospace;padding:4px 8px';
document.body.append(box, label);
await new Promise((resolve) => setTimeout(resolve, 1000));
```
