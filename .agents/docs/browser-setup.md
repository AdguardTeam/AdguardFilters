# Browser setup

Configure the server for the browser you test in. One is enough to start.

We recommend [mcp-compress-router][router]. It connects the browser servers to
your agent and uses one configuration for all agents. It needs Node.js 24 or
newer. You can also add a server directly to your agent.

## Connect your agent

Register the router once at user scope:

```bash
claude mcp add mcp-compress-router --scope user -- npx -y mcp-compress-router@latest
codex mcp add mcp-compress-router -- npx -y mcp-compress-router@latest
opencode mcp add mcp-compress-router -- npx -y mcp-compress-router@latest
```

For VS Code and other agents, see the [router guide][connect].

## Add a browser server

Add the browser server you test in. You can add more browser servers later.
If you do not use the router, use the direct command for the browser.

- [Chrome DevTools]
  - Needs: Node.js LTS, Chrome 144 or newer.
  - Router command:

    ```bash
    npx mcp-compress-router@latest add chrome-devtools \
      --description "Control Chrome DevTools: open pages, list network requests, and run JavaScript." \
      -- npx -y chrome-devtools-mcp@latest --autoConnect
    ```

  - Direct command: `npx -y chrome-devtools-mcp@latest --autoConnect`
- [Firefox]
  - Needs: Node.js 20.19 or newer, Firefox 153 or newer.
  - Router command:

    ```bash
    npx mcp-compress-router@latest add firefox \
      --description "Control Firefox: open pages, list network requests, and run JavaScript." \
      --env MOZ_REMOTE_ALLOW_SYSTEM_ACCESS=1 \
      -- npx -y @mozilla/firefox-mcp@latest --tool-preset developer \
        --profile-path ~/.mcp-compress-router/firefox_mcp_profile
    ```

  - Direct command:

    ```bash
    MOZ_REMOTE_ALLOW_SYSTEM_ACCESS=1 npx -y @mozilla/firefox-mcp@latest \
      --tool-preset developer --profile-path ~/.mcp-compress-router/firefox_mcp_profile
    ```
- [Safari]
  - Needs: Safari 27.
  - Router command:

    ```bash
    npx mcp-compress-router@latest add safari \
      --description "Control Safari: open pages, list network requests, and run JavaScript." \
      -- /usr/bin/safaridriver --mcp
    ```

  - Direct command: `/usr/bin/safaridriver --mcp`

[router]: https://github.com/ameshkov/mcp-compress-router
[connect]: https://github.com/ameshkov/mcp-compress-router/blob/main/docs/guides/connect-coding-agent.md
[Chrome DevTools]: https://github.com/ChromeDevTools/chrome-devtools-mcp
[Firefox]: https://github.com/mozilla/firefox-mcp
[Safari]: https://webkit.org/blog/18136/introducing-the-safari-mcp-server-for-web-developers/

## Before the first use

- **Chrome**: open `chrome://inspect/#remote-debugging` and turn remote
  debugging on. The agent then drives your running Chrome, with your AdGuard
  extension and your logged-in sessions. Use a separate Chrome profile if you
  do not want the agent to reach them.
- **Firefox**: create the profile at
  `~/.mcp-compress-router/firefox_mcp_profile` and use it:

  macOS and Linux:

  ```bash
  mkdir -p ~/.mcp-compress-router/firefox_mcp_profile
  touch ~/.mcp-compress-router/firefox_mcp_profile/.firefox-mcp
  ```

  Windows (PowerShell):

  ```powershell
  $dir = "$HOME\.mcp-compress-router\firefox_mcp_profile"
  New-Item -ItemType Directory -Force $dir | Out-Null
  New-Item -ItemType File -Force "$dir\.firefox-mcp" | Out-Null
  ```

  Pass it with `--profile-path ~/.mcp-compress-router/firefox_mcp_profile`. On
  Windows, use `$HOME` in PowerShell or `%USERPROFILE%` in cmd instead of `~`.
  Keep the path absolute in `mcp.json`: the Firefox server does not expand `~`.
  The `.firefox-mcp` marker makes the server reuse that profile directly
  between runs. See [Firefox MV2 add-on](#firefox-mv2-add-on) for installing
  and toggling it.
- **Safari**: in *Settings* → *Advanced*, enable *Show features for web
  developers*. Then in *Settings* → *Developer*, enable *Allow remote
  automation and external agents*.
- **iPhone**: no MCP server needed. Connect it by cable, unlock it, and enable
  *Remote Automation* in *Settings* → *Apps* → *Safari* → *Advanced*. Keep the
  Mac Safari settings above enabled too. The agent drives the phone with
  `safaridriver`.

### Firefox MV2 add-on

Download the signed add-on from Firefox Add-ons:

```bash
curl -sSL -o adguard-mv2.xpi \
  https://addons.mozilla.org/firefox/downloads/latest/adguard-adblocker/latest.xpi
```

Install the add-on once in the Firefox MCP profile with `install_extension`
(`type: archivePath`, `path` to the downloaded XPI, `permanent: true`). Keep it
installed between reports. Turn it on only for MV2 add-on reports and off for
other blockers. Check with `list_extensions`: `adguardadblocker@adguard.com`,
manifest v2, `Active: yes` means on.

The Firefox MCP server has no enable/disable tool. To toggle the add-on
remotely, open `https://addons.mozilla.org/en-US/firefox/` and run this
`evaluate_script` (it needs `MOZ_REMOTE_ALLOW_SYSTEM_ACCESS=1` from the setup
above):

```js
async () => {
  const addon = await navigator.mozAddonManager.getAddonByID(
    'adguardadblocker@adguard.com'
  );
  await addon.setEnabled(true); // false to turn it off
}
```

`list_extensions` then shows `Active: yes` or `Active: no`.

## Check the setup

If you use the router, run this command to check its configuration:

```bash
npx mcp-compress-router@latest list
```

Start a new agent session after you add a server or change the router
configuration. Then ask the agent:

```text
Open https://adguard.com/en/test.html and tell me what AdGuard reports
```

The page shows your IP address and location, so do not paste its screenshot
into an issue.
