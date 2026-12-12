# Browser setup

Configure the server for the browser you test in. One is enough to start.

- [Chrome DevTools]
  - Needs: Node.js LTS, Chrome 144 or newer.
  - Command: `npx -y chrome-devtools-mcp@latest --autoConnect`
- [Firefox]
  - Needs: Node.js 20.19 or newer, Firefox 153 or newer.
  - Command: `npx -y @mozilla/firefox-mcp@latest --tool-preset developer`
- [Safari]
  - Needs: Safari 27.
  - Command: `/usr/bin/safaridriver --mcp`

[Chrome DevTools]: https://github.com/ChromeDevTools/chrome-devtools-mcp
[Firefox]: https://github.com/mozilla/firefox-mcp
[Safari]: https://webkit.org/blog/18136/introducing-the-safari-mcp-server-for-web-developers/

Add it to your agent. In Claude Code and Codex, put the command after `--`
(replace `claude` with `codex` for Codex):

```bash
claude mcp add chrome-devtools -- npx -y chrome-devtools-mcp@latest --autoConnect
claude mcp add firefox -- npx -y @mozilla/firefox-mcp@latest --tool-preset developer
claude mcp add safari-mcp -- /usr/bin/safaridriver --mcp
```

Clients with a JSON configuration use the same command and arguments. For
example:

```json
{
  "mcpServers": {
    "chrome-devtools": {
      "command": "npx",
      "args": ["-y", "chrome-devtools-mcp@latest", "--autoConnect"]
    }
  }
}
```

OpenCode and VS Code use their own key names: see the [Chrome DevTools client
guide][client-configurations].

[client-configurations]: https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/main/docs/client-configurations.md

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

## Check it

Ask the agent:

```text
Open https://adguard.com/en/test.html and tell me what AdGuard reports
```

The page shows your IP address and location, so do not paste its screenshot
into an issue.
