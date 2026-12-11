<!-- markdownlint-disable MD013 -->

# Native apps: guided steps

The agent cannot operate AdGuard for Mac, Windows or iOS, although it can inspect Safari on a connected
iPhone (see [ios-safari.md](ios-safari.md)). The maintainer performs each step and pastes back the
result. These are guided steps.

## Reproducing

### How to guide

1. Give one step at a time, and say what to paste back.
2. Wait for the answer. Never assume a step succeeded.
3. Mark every observation `maintainer`.

### Reproduction steps for every app

1. Update the app and its filters.
2. Enable the filters listed in the report.
3. Open the reported site or app. Send a screenshot of the problem.
4. Send the log entries listed in the table below for that page load.
5. Turn protection off, reload, and say whether the problem is still there.

Before pasting a log, the maintainer removes cookies, tokens, and personal
addresses.

### Where to look

| Product | User rules | Request log | Status of these paths |
| --- | --- | --- | --- |
| AdGuard for Mac | *Filters* → user rules, `+` | Filtering log | Rules path from the Knowledge Base; not yet tried |
| AdGuard for Windows | *Ad blocking* → user rules | *Ad blocking* → *Filtering log* | From the Knowledge Base; not yet tried |
| AdGuard for iOS, Safari | *Protection* → *Safari protection* → *User rules* | None for Safari content blockers | From the Knowledge Base; not yet tried |
| AdGuard for iOS, DNS | *Protection* → *DNS protection* → *DNS filtering* | *Activity* screen, DNS requests only | From the Knowledge Base; not yet tried |

If a menu does not match, ask the maintainer what they see.

### Platform limits

- Safari on iOS ignores many rule types. A problem that reproduces only there
    can need a different rule than the one that works in the extension.
- Mac and Windows filter at the system level. A browser extension left enabled
    in the same browser changes the result: ask the maintainer to disable it.

## Verifying a rule

### Verification steps

1. Add the rule to user rules:

    | Product | Path |
    | --- | --- |
    | AdGuard for Mac | *Filters* → user rules, `+` |
    | AdGuard for Windows | *Ad blocking* → user rules |
    | AdGuard for iOS, Safari | *Protection* → *Safari protection* → *User rules* |
    | AdGuard for iOS, DNS | *Protection* → *DNS protection* → *DNS filtering* → blocklist or allowlist |

2. Fully reload the page, or restart the app that showed the problem.
3. Send a screenshot of the same place.
4. Say whether anything else on the page stopped working.
5. Disable the rule, reload, and say whether the problem returns.

These paths come from the AdGuard Knowledge Base and have not been tried with
these steps. If a menu does not match, ask the maintainer what they see.

### Platform limits when verifying

Safari on iOS ignores many rule types. A rule that works in the extension can
do nothing there, so verify it on the platform the reporter uses.
