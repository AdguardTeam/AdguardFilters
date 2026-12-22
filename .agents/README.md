# Maintainer skills

Skills for the own coding agents of filter maintainers. The skills cover these tasks:

- Reproduce a filter report.
- Check the reported site against the filter policy.
- Write and place a rule.
- Verify a rule.
- Prune outdated rules.

These skills are proof-of-concepts. Their purpose is to learn what maintainers need from AI tools.
Try the skills on real issues and report what breaks.

The skills are general-purpose. Any maintainer's coding agent can use them. `writing-filter-rules`
and `checking-filter-policy` are shared with FiltersAgent, the bot that investigates new reports.
Each has one copy in `.github/filters-agent/.agents/skills/`, and `.agents/skills/<name>` is a
symlink to it.

The other skills are only for maintainers.

[`docs/`](docs) holds these files, written for people:

- Browser setup.
- Browser tool names.
- Debugging Safari on an iPhone.

The skills point agents at the browser and Safari files. `docs/` also holds `kb-llm.txt`,
an index of Knowledge Base pages for agents.

## Context

### Repositories

| Repository                       | What it holds                                                      |
| -------------------------------- | ------------------------------------------------------------------ |
| AdguardFilters (this repository) | The filter lists and the filter reports                            |
| [AdGuardSDNSFilter]              | The build of the AdGuard DNS filter, its exclusions and exceptions |
| [FiltersRegistry]                | The scripts that compile the published filters                     |
| [FiltersAgent]                   | The bot that investigates new filter reports                       |

[AdGuardSDNSFilter]: https://github.com/AdguardTeam/AdGuardSDNSFilter
[FiltersRegistry]: https://github.com/AdguardTeam/FiltersRegistry
[FiltersAgent]: https://github.com/AdguardTeam/FiltersAgent

The setup of FiltersAgent is in [`.github/filters-agent/`](../.github/filters-agent) of this
repository. The shared `writing-filter-rules` and `checking-filter-policy` skills live in that
folder. Maintainers use them through the symlinks in `.agents/skills/`.

### Vocabulary

| Term          | Meaning                                                                        |
| ------------- | ------------------------------------------------------------------------------ |
| Filter report | The issue a user files in AdguardFilters                                       |
| Agent report  | The comment FiltersAgent posts on a filter report                              |
| FiltersAgent  | The bot that investigates new filter reports                                   |
| Blocker       | The AdGuard product doing the filtering: browser extension, native app, or DNS |
| Shared rule   | One rule listing many domains, extended instead of duplicated                  |
| Guided step   | A step the maintainer performs and reports back to the agent                   |

## Installation

Codex, OpenCode and VS Code load the skills from `.agents/skills/` in this checkout, including the
links to the shared skills. These agents need no setup.

Claude Code loads skills from `.claude/skills/`. Run `/setup-maintainer-skills` from an agent that
loads `.agents/skills/` to create one link for each skill. If Claude Code cannot find the setup skill
yet, run the command in `.agents/skills/setup-maintainer-skills/SKILL.md` once from the repository
root. Do not link `.claude/skills/` as one folder. Claude Code writes its own state into that
folder, so each skill needs its own link.

On Windows, enable Developer Mode before you create the links. For the tracked shared-skill
symlinks, run `git config core.symlinks true` and create a new checkout.

## Requirements

`/setup-maintainer-skills` checks these items:

- A local checkout of AdguardFilters, opened in your agent.
- The `gh` CLI, or another way for the agent to read GitHub issues.
- For browser reports: a browser MCP server (see
  [Browser setup](docs/browser-setup.md)) and a blocker for that browser:
  AdGuard Browser Extension or an AdGuard app.
- For DNS reports: `curl`.

## Skills

| Skill                        | Description                                                           |
| ---------------------------- | --------------------------------------------------------------------- |
| `ask-filters`                | Entry command: choose the flow and chain the skills                   |
| `setup-maintainer-skills`    | Setup command: create links and check tools and blocker               |
| `reproducing-filter-reports` | Establish whether the reported problem happens and record evidence    |
| `checking-filter-policy`     | Check the site for other problems under the filter policy             |
| `writing-filter-rules`       | Rule choice: shared rules, popups, cookies, subscriptions, scriptlets |
| `placing-filter-rules`       | Find the file, line, shared rule, or DNS file where a rule belongs    |
| `verifying-filter-rules`     | Test a rule and report what is still visible or broken                |
| `pruning-filter-rules`       | Check old rules, delete or rewrite outdated ones, leave reviews       |

The skills edit local files at most. They never commit, push, comment, or
label. The one exception: on a pull request you opened, `pruning-filter-rules` leaves inline review
comments. Under your account the review stays pending until you submit it. Under a bot account it is
submitted as a comment.

## Usage

The agent loads a task skill automatically when the request matches.
`/ask-filters` and `/setup-maintainer-skills` are user-invoked commands.
`/ask-filters` is the entry command. It answers which skill or flow fits. It
also owns the main flow and the skill chains. The examples below show each
command and some single requests.

Run `/setup-maintainer-skills` to check the tools for your flow:

- A browser MCP server and a blocker for browser reports. Test the blocker at
  [AdGuard diagnostics].
- `curl` for DNS reports.
- The `gh` CLI for reading issues or pruning rules.

In Claude Code, the setup command creates one link for each skill in
`.claude/skills/`.

[AdGuard diagnostics]: https://adguard.com/en/test.html

```text
/setup-maintainer-skills
```

`/ask-filters` is the help command for the maintainer skills. If you do not
know which skill fits your question, run `/ask-filters`. Ask which skill or
flow fits, and it chooses the route for you.

```text
/ask-filters I've taken #<number>. how do I fix it?
```

```text
/ask-filters fix https://github.com/AdguardTeam/AdguardFilters/issues/<number>
```

Or ask for one task:

```text
Reproduce https://github.com/AdguardTeam/AdguardFilters/issues/<number>
```

```text
Check the items on https://example.com against the filter policy.
```

```text
Clean up the outdated rules for example.com
```

## Platform coverage

| Platform                                      | How it works                                        |
| --------------------------------------------- | --------------------------------------------------- |
| Browser extension                             | The agent drives the browser                        |
| AdGuard DNS                                   | The agent queries DNS and finds the file            |
| AdGuard for Mac                               | The agent drives the browser                        |
| AdGuard for Windows                           | The agent drives the browser                        |
| AdGuard for iOS, Safari on a connected iPhone | The agent inspects pages, the maintainer adds rules |
| AdGuard for iOS, other cases                  | The agent drives the browser                        |

Android, AdGuard Mini for Mac, AdGuard Mini for Android, and AdGuard CLI are not covered.

## Writing rules for the skills

- Do not restate upstream policy. The Knowledge Base pages listed in `.agents/docs/kb-llm.txt` (filter
  syntax, filter policy) and `CONTRIBUTING.md` are the source of truth. A skill points at them. Each
  rule lives in the skill that owns its task: rule choice in `writing-filter-rules`, policy checks
  in `checking-filter-policy`, placement in `placing-filter-rules`, and verification in
  `verifying-filter-rules`.
- Keep `ask-filters` and `setup-maintainer-skills` user-invoked with `disable-model-invocation: true`
  and `argument-hint` in their frontmatter.
- Stay within the FiltersAgent loader limits for the shared skills (`writing-filter-rules` and
  `checking-filter-policy`):
  - No scripts.
  - Other files only by relative path inside the skill folder.
  - `name` of lowercase letters, digits and hyphens, at most 64 characters.
  - `description` at most 1024 characters.

  The maintainer skills can refer to documents under `.agents/docs/` by their repository path. The
  shared skills must keep references inside their skill folder or use direct URLs.
- Do not add bot-specific exceptions to shared skills. Keep bot-only text in
  `.github/filters-agent/AGENTS.md`.
- Draft, never send. No skill commits, pushes, comments, labels or closes, except for the review
  comments of `pruning-filter-rules` (see [Skills](#skills)).
- When a case teaches a general rule, add the rule to the skill that owns the task without internal
  details.
- Say who observed what. Native app steps are performed by the maintainer.
- Verify facts before writing them, and mark a step that nobody has tried.
- Keep private data out: no personal paths, credentials, private channel names or session transcripts.
  Write the lesson, not the conversation.
- Keep `README.md` and other `.md` files out of the top of `.agents/skills/` and
  `.github/filters-agent/.agents/skills/`: each of them is read as a skill.
- Write in simplified technical English (ASD-STE100), as the `writing-simple-text` skill of the
  `docs-writer` plugin describes. Use at most 20 words in an instruction and 25 in a description. Use at
  most 6 sentences in a paragraph. Do not use semicolons or phrasal verbs. A `description` in the
  frontmatter can keep its long list of triggers, because the tests of the triggers depend on it.

## Reporting findings

For each run, note the skill, the client, and the issue. Add one of these items:

- A step you could not follow.
- A wrong assumption about the repository.
- A case that the skill does not cover.
