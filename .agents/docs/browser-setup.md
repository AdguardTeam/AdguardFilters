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
      -- npx -y @mozilla/firefox-mcp@latest --tool-preset developer
    ```

  - Direct command: `npx -y @mozilla/firefox-mcp@latest --tool-preset developer`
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
- **Firefox**: keep `--tool-preset developer`. Without it there are no network
  tools. The server starts its own profile: install AdGuard Browser Extension
  in it, and keep the profile between runs with `--profile-path <folder>`.
- **Safari**: in *Settings* → *Advanced*, enable *Show features for web
  developers*. Then in *Settings* → *Developer*, enable *Allow remote
  automation and external agents*.
- **iPhone**: no MCP server needed. Connect it by cable, unlock it, and enable
  *Remote Automation* in *Settings* → *Apps* → *Safari* → *Advanced*. Keep the
  Mac Safari settings above enabled too. The agent drives the phone with
  `safaridriver`.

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
