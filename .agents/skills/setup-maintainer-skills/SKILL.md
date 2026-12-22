---
name: setup-maintainer-skills
description: >-
  Use when starting the maintainer skills in an AdguardFilters checkout, after
  a new skill is added, or when a check reports a missing tool. Type
  /setup-maintainer-skills.
disable-model-invocation: true
argument-hint: "[checkout path]"
---

# Setup Maintainer Skills

## Overview

Set up one AdguardFilters checkout for the maintainer skills. Report what is
ready and what is missing.

## When to use

- First use of the maintainer skills in a checkout.
- After a new skill is added to `.agents/skills/`.
- When a check in another skill reports a missing tool.

## Prerequisites

An AdguardFilters checkout in the workspace. Use the path from the user if
given. Otherwise use the current checkout. If there is none, ask the user for
its path and STOP until you have it.

## If you are using Claude Code

Run this command from the repository root:

```sh
mkdir -p .claude/skills && for skill in .agents/skills/*; \
  do ln -sfn "../../$skill" ".claude/skills/$(basename "$skill")"; done
```

The command creates one link for each skill. Run it again after you add a
skill. Do not link `.claude/skills/` as one folder. Claude Code writes its own
state into that folder, so each skill needs its own link.

On Windows, enable Developer Mode before you create the links. For the tracked
shared-skill symlinks, run `git config core.symlinks true` and create a new
checkout.

## 1. Check the tools

- For `pruning-filter-rules`, check that the `gh` CLI works with
  `gh auth status`. If it is missing or not authenticated, tell the user.
- For `reproducing-filter-reports`, `gh` is one way to read the issue. Another
  GitHub tool or the issue text from the user also works.
- For browser reports, check for a browser MCP server. Read
  `.agents/docs/browser-setup.md` for the setup.
- Check for a blocker in that browser: AdGuard Browser Extension or an AdGuard
  app.
- For DNS reports, check that `curl` is available.

Do not install a tool or change a browser setting without the user's agreement.

## 2. Report

Tell the user each item that is ready and each item that is missing.

## Common mistakes

