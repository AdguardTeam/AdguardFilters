# Maintainer skills

Skills for the own coding agents of filter maintainers. The skills cover these tasks:

- Reproduce a filter report.
- Find the place for a rule.
- Write and verify a rule.
- Prune outdated rules.
- Find or archive the cases that taught us something.

This is a prototype. Its purpose is to learn what maintainers need from AI tools. Try the skills on
real issues and report what breaks.

The skills are general-purpose. Any maintainer's coding agent can use them. They are the single
source of truth for how rules are written and checked. FiltersAgent, the bot that investigates new
reports, is one consumer. It has its own setup in [`.github/filters-agent/`](../.github/filters-agent).

<!-- It
reads skills from its own folder only, so until it can read this directory it does not see these skills.
-->

[`docs/`](docs) holds these files, written for people:

- Browser setup.
- Browser tool names.
- Native app steps.
- Debugging Safari on an iPhone.

The skills point agents at the last two. `docs/` also holds `kb-llm.txt`, an index of Knowledge Base
pages for agents, and `scriptlets-llm.txt`, an index of the Scriptlets wiki pages.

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
repository. The skills do not depend on it.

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
link to `writing-filter-rules`. These agents need no setup.

Claude Code loads skills from `.claude/skills/`. The repository does not include these links, so
create them locally. Run this command from the repository root:

```sh
mkdir -p .claude/skills && for skill in .agents/skills/*; \
  do ln -sfn "../../$skill" ".claude/skills/$(basename "$skill")"; done
```

The command creates one link for each skill. Run it again after you add a skill. Do not link
`.claude/skills/` as one folder. Claude Code writes its own state into that folder, so each skill
needs its own link.

On Windows, enable Developer Mode before you create the links. For the tracked `writing-filter-rules`
symlink, run `git config core.symlinks true` and create a new checkout.

## Requirements

- A local checkout of AdguardFilters, opened in your agent.
- The `gh` CLI, or another way for the agent to read GitHub issues.
- For browser extension reports: a browser MCP server (see
  [Browser setup](docs/browser-setup.md)) and a browser with AdGuard Browser
  Extension.

## Skills

| Skill                        | Description                                                                       |
| ---------------------------- | --------------------------------------------------------------------------------- |
| `reproducing-filter-reports` | Establish whether the reported problem happens, and record the evidence           |
| `placing-filter-rules`       | Search the checkout for the file, line, or shared rule where a fix belongs        |
| `writing-filter-rules`       | How maintainers write the rule: shared rules, consent platforms, popups, and more |
| `verifying-filter-rules`     | Test a rule, report what is still visible, and draft the commit message and reply |
| `pruning-filter-rules`       | Check old rules against their past issues, then delete or rewrite outdated ones   |
| `archiving-filter-cases`     | Look up an earlier case, or suggest a record of a new one                         |

The skills edit local files at most. They never commit, push, comment, or
label. The one exception: on a pull request you opened, `pruning-filter-rules` leaves inline review
comments. Under your account the review stays pending until you submit it. Under a bot account it is
submitted as a comment.

## Usage

The skills load on their own when the request matches. Example prompts:

```text
Reproduce https://github.com/AdguardTeam/AdguardFilters/issues/<number>
Where should this rule go? example.com##.promo-popup
Verify that rule on the page and draft the commit message
Have we seen a page that stays locked after the popup is hidden?
Archive this case
Clean up the outdated rules for example.com
```

## Platform coverage

| Platform                                      | How it works                                        |
| --------------------------------------------- | --------------------------------------------------- |
| Browser extension                             | The agent drives the browser                        |
| AdGuard DNS                                   | The agent queries DNS and finds the file            |
| AdGuard for Mac                               | Guided steps                                        |
| AdGuard for Windows                           | Guided steps                                        |
| AdGuard for iOS, Safari on a connected iPhone | The agent inspects pages, the maintainer adds rules |
| AdGuard for iOS, other cases                  | Guided steps                                        |

Android, AdGuard Mini for Mac, AdGuard Mini for Android, and AdGuard CLI are not covered.

## Case archive

The `archiving-filter-cases` skill looks up earlier cases in a private repository,
`AdGuardSoftwareLimited/filters-maintenance-cases`, one short record per case. If you do not have access,
the skill says so once and skips the archive.

With access, the agent drafts a record after a case that the archive does not cover and that was not
routine. It asks whether to add the record. It writes the file in your checkout of
`filters-maintenance-cases`. You review the change and make the commit. You can also ask: "Archive this case".

## Writing rules for the skills

- Do not restate upstream policy. The Knowledge Base pages listed in `.agents/docs/kb-llm.txt` (filter
  syntax, filter policy) and `CONTRIBUTING.md` are the source of truth. A skill points at them. Rules
  for writing rules live in the `writing-filter-rules` skill, and nowhere else.
- Stay within the FiltersAgent loader limits, so text can be copied there:
  - No scripts.
  - Other files only by relative path inside the skill folder.
  - `name` of lowercase letters, digits and hyphens, at most 64 characters.
  - `description` at most 1024 characters.

  Refer to documents under `.agents/docs/`, such as `kb-llm.txt`, by their repository path.
- Draft, never send. No skill commits, pushes, comments, labels or closes, except for the review
  comments of `pruning-filter-rules` (see [Skills](#skills)).
- Say who observed what. Native app steps are performed by the maintainer.
- Verify facts before writing them, and mark a step that nobody has tried.
- Keep private data out: no personal paths, credentials, private channel names or session transcripts.
  Write the lesson, not the conversation.
- Keep `README.md` and other `.md` files out of the top of `.agents/skills/`: each of them is read as a
  skill.
- Write in simplified technical English (ASD-STE100), as the `writing-simple-text` skill of the
  `docs-writer` plugin describes. Use at most 20 words in an instruction and 25 in a description. Use at
  most 6 sentences in a paragraph. Do not use semicolons or phrasal verbs. A `description` in the
  frontmatter can keep its long list of triggers, because the tests of the triggers depend on it.

## Reporting findings

For each run, note the skill, the client, and the issue. Add one of these items:

- A step you could not follow.
- A wrong assumption about the repository.
- A case that the skill does not cover.
