# AGENTS.md

## Table of Contents

- [Project Overview](#project-overview)
- [Technical Context](#technical-context)
- [Project Structure](#project-structure)
- [Build And Test Commands](#build-and-test-commands)
- [Contribution Instructions](#contribution-instructions)
- [Code Guidelines](#code-guidelines)
  - [System Design](#system-design)
  - [Architecture](#architecture)
  - [Code Quality](#code-quality)
  - [Testing](#testing)
  - [Dependency Management](#dependency-management)
  - [Configuration & Documentation](#configuration--documentation)
  - [Other](#other)

## Project Overview

AdguardFilters holds the source rules for AdGuard filter lists and other
compatible ad blockers. Contributors and maintainers add plain-text rules for
ads, trackers, social widgets, annoyances, and other content across general,
regional, and purpose-specific filters. The [FiltersRegistry][registry] compiles
the filter sections in this repository into the published filter lists.

[registry]: https://github.com/AdguardTeam/FiltersRegistry

## Technical Context

- **Language/Version**: Node.js `>=22`, npm `>=11.10.0`
- **Primary Dependencies**: `@adguard/aglint` `4.0.0-beta.5`, `markdownlint`,
  `markdownlint-cli`, `husky`, `lint-staged`
- **Storage**: Plain-text `.txt` filter files; no database
- **Testing**: No automated test suite; rules are verified in a browser or
  through DNS; linting uses AGLint and markdownlint
- **Target Platform**: AdGuard apps and extensions, and other ad blockers such
  as uBlock Origin
- **Project Type**: Filter-list data repository with Node lint tooling
- **Performance Goals**: N/A
- **Constraints**: Rules must follow the [AdGuard filter policy][policy], the
  [AdGuard filter syntax][syntax], and the [scriptlets][scriptlets] and
  [trusted scriptlets][trusted-scriptlets] documentation, and pass AGLint;
  Markdown must pass markdownlint; published lists are assembled outside this
  repository
- **Scale/Scope**: Large public filter lists maintained by a team and
  community reports

[policy]: https://raw.githubusercontent.com/AdguardTeam/KnowledgeBase/refs/heads/master/docs/general/ad-filtering/filter-policy.md
[syntax]: https://raw.githubusercontent.com/AdguardTeam/KnowledgeBase/refs/heads/master/docs/general/ad-filtering/create-own-filters.md
[scriptlets]: https://raw.githubusercontent.com/AdguardTeam/Scriptlets/master/wiki/about-scriptlets.md
[trusted-scriptlets]: https://raw.githubusercontent.com/AdguardTeam/Scriptlets/master/wiki/about-trusted-scriptlets.md

## Project Structure

```text
AdguardFilters/
├── BaseFilter/              # general ad-blocking rules
├── MobileFilter/            # mobile ads and in-app rules
├── SpywareFilter/           # Tracking Protection filter
├── TrackParamFilter/        # URL Tracking filter (removeparam rules)
├── SocialFilter/            # social widgets and social trackers
├── AnnoyancesFilter/        # cookie notices, popups, app banners, widgets, other
├── CyrillicFilters/         # Russian, Ukrainian, Belarusian, Bulgarian, Kazakh
├── *Filter/                 # regional filters (Chinese, Dutch, French, German, etc.)
├── ExperimentalFilter/      # rules under test
├── UsefulAdsFilter/         # unblocks useful search ads and self-promotions
├── MailTrackingFilter/      # email tracking pixels
├── .agents/                 # maintainer skills and docs
│   ├── skills/              # filter maintenance skills
│   └── docs/                # browser and policy guidance
├── .github/
│   ├── workflows/           # AGLint, markdownlint, issue automation, domain checker
│   ├── filters-agent/       # FiltersAgent guide and shared skills
│   └── ISSUE_TEMPLATE/      # GitHub issue forms
├── CONTRIBUTING.md          # contribution workflow and rule placement
├── README.md                # project landing page
├── package.json             # npm scripts and dev dependencies
├── config.yml               # rotating domains checker configuration
├── watchers.yml             # rotating domains checker watched sites
├── .aglintrc.yaml           # AGLint configuration
└── .markdownlint.json       # markdownlint configuration
```

Each filter has a `sections/` directory of `.txt` files. Most filters share
these file roles:

| File | Role |
| --- | --- |
| `specific*.txt` | Domain-specific rules for the filter's purpose |
| `allowlist*.txt` | Domain-specific exceptions that fix incorrect blocking |
| `antiadblock.txt` | Rules against ad-block detection and ad reinjection |
| `general_elemhide.txt` | Generic cosmetic element hiding rules |
| `general_extensions.txt` | Advanced rules: CSS, scriptlets, HTML filtering, JS |
| `general_url.txt` | Generic blocking rules that match URL parts |
| `adservers.txt` | Third-party advertising or tracking network domains |
| `adservers_firstparty.txt` | Advertising or tracking subdomains hosted on regular sites |
| `tracking_servers*.txt` | Third-party and first-party tracking network domains |
| `replace.txt` | Domain-specific content replacement rules |
| `allowlist_stealth.txt` | Exceptions for Stealth Mode issues |
| `content_blocker.txt` | Rules for content blockers with limited syntax |
| `banner_sizes.txt` | Generic rules for common banner sizes |
| `foreign.txt` | Rules for languages without a dedicated filter |

Filter-specific notes:

- `AnnoyancesFilter/` splits into `Cookies`, `MobileApp`, `Popups`, `Widgets`,
  and `Other`. Files use area prefixes (`cookies_`, `mobile-app_`, `popups_`,
  `push-notifications_`, `subscriptions_`) and `Other` holds `annoyances`,
  `self-promo`, and `tweaks`.
- `MobileFilter` has `specific_app`, `specific_web`, `allowlist_app`, and
  `allowlist_web`.
- `CyrillicFilters` shares `common-sections/` and gives some languages their
  own `sections/`.
- `ExperimentalFilter` groups files by language and purpose under `sections/`.
- `SpywareFilter` has `cookies_*`, `mobile*`, and `tracking_servers*` files.
- `MailTrackingFilter` stores email tracking pixels in `specific.txt`;
  `UsefulAdsFilter` stores search ad exceptions in `usefulads.txt`.
- `filter.txt` holds rules for a sublist that has no finer split.

## Build And Test Commands

- **Build**: N/A; filter lists are compiled by FiltersRegistry
- **Test**: N/A; there is no test suite
- **Lint**: `npm run lint` (runs AGLint and markdownlint)
- **AGLint**: `npm run aglint`
- **Markdownlint**: `npm run markdownlint`
- **Run**: N/A

Husky runs lint-staged on pre-commit, which invokes AGLint on `.txt` files and
markdownlint on `.md` files. Install hooks with `npm install`.

## Contribution Instructions

- You MUST verify every change with the matching linter.

  Use the following commands:
  - `npm run lint` to run both linters
  - `npm run aglint` to check filter `.txt` files
  - `npm run markdownlint` to check Markdown files

- There is no unit or integration test suite. You MUST verify each filter rule
  in a browser or through DNS, as described in [Testing](#testing).

- You MUST follow the contribution workflow and rule placement rules in
  `CONTRIBUTING.md`.

- For filter maintenance tasks, use the matching skill in `.agents/skills/`.

- Update `README.md`, `CONTRIBUTING.md`, or other documentation only when the
  change makes their current descriptions inaccurate or incomplete.

- When making changes to the project structure, ensure the Project Structure
  section in `AGENTS.md` is updated and remains valid.

- If the prompt essentially asks you to refactor or improve existing files,
  check whether you can phrase it as a guideline. If possible, add it to the
  relevant Code Guidelines section in `AGENTS.md`.

- After completing the task, you MUST verify that the change follows the Code
  Guidelines in `AGENTS.md`.

- Even for a documentation-only task, you MUST run `npm run markdownlint` to
  verify and fix Markdown formatting.

## Code Guidelines

### System Design

This repository is a set of declarative rule files, not an application. Keep
changes in the filter sections and in the guidance that describes them.

- Put a rule in the filter and section that owns its purpose. Follow
  `CONTRIBUTING.md`.
- Extend an existing shared rule when the rule text fits. Add a new rule only
  when no existing rule covers the site.
- Write a rule that matches the filter policy and the filter syntax
  documentation.
- Keep allowlist rules in the matching `allowlist` section, not in a general
  rule.
- Treat the Knowledge Base pages and `CONTRIBUTING.md` as the source of truth
  for policy, syntax, and rule placement.

### Architecture

- **Separation of Concerns** — each filter and section covers one purpose or language.
- **Single Responsibility Principle** — each file holds one rule category.
- **Dependency Direction** — published lists depend on source sections, never the reverse.
- **Explicit Boundaries** — rules stay in the filter and section that owns them.
- **Data Flow Clarity** — a report or policy check becomes a rule in a source section.
- **Minimize Coupling, Maximize Cohesion** — shared rules are extended in place; site rules stay specific.
- **Automated Quality Gates** — AGLint and markdownlint enforce static checks through pre-commit hooks and CI.
- **Observability Built-in** — CI lint workflows report filter and Markdown errors.
- **Keep It Boring** — prefer existing sections, shared rules, and simple rules.

This project has three layers:

```text
Published filter lists (compiled by FiltersRegistry)
      ↑
Filter sections (<Filter>/sections/*.txt)
      ↑
Filter policy and contribution guide (CONTRIBUTING.md, Knowledge Base)
```

A report or task leads to a rule change in a filter section. FiltersRegistry
compiles the sections into published lists. Contribution documents and workflow
files guide the change but do not compile into filter lists.

**Known exclusions**: No known layering violations.

### Code Quality

- Filter files use `!` for comments. Keep `! SECTION:`, `! START:`, and
  `! END:` markers and comment structure intact.
- Place new rules in the section and position described in `CONTRIBUTING.md`.
  Extend shared rules as `CONTRIBUTING.md` describes.
- Static analysis gates are `npm run aglint` and `npm run markdownlint`. Keep
  `.aglintrc.yaml` exclusions documented with an issue link, as the existing
  entries are.
- Do not weaken `.aglintrc.yaml`, `.aglintignore`, `.markdownlint.json`, or
  `.markdownlintignore` without a documented reason.
- File names in filter sections use lowercase words joined by `_` or `-`, as in
  `mobile-app_specific.txt` and `adservers_firstparty.txt`.

### Testing

- This repository has no conventional unit or integration test suite.
- A filter rule is verified only when the reported problem appears without the
  rule and disappears with it.
- Record the observed evidence, such as screenshots or captured requests, with
  the change.
- Run the matching linter before handing off a change. CI runs the same linter
  workflows.
- Verify browser rules in a browser with a blocker, or DNS rules with DNS
  queries, as the report requires.

### Dependency Management

- **Pin all dependency versions explicitly** — no ranges that allow untested
  upgrades.
  - Known exclusions: `husky`, `lint-staged`, `markdownlint`, and
    `markdownlint-cli` currently use caret ranges in `package.json`.
- **Prefer vanilla solutions** — use Node.js built-ins and existing scripts when
  they solve the problem.
- **Reputable sources only** — use well-established, actively maintained
  packages such as AdGuard's own `@adguard/aglint`.
- **Prefer established libraries** — avoid obscure or unmaintained packages.
  Prefer packages with an established user base, active maintenance, and a
  reliable source.
- **Minimize dependency count** — justify every addition; each one adds attack
  surface and maintenance burden.
- **Use the latest stable version** — check the registry when adding a
  dependency instead of using a remembered version.
- Do not update existing dependencies unless explicitly requested or required
  to complete the task. Avoid unrelated dependency updates.
- Keep `package-lock.json` in sync with `package.json`, and use `npm ci` in CI.

**Rationale**: fewer, well-vetted dependencies reduce security, supply-chain,
and maintenance costs.

### Configuration & Documentation

- Configuration lives in `package.json` (scripts), `.aglintrc.yaml`,
  `.markdownlint.json`, `.aglintignore`, `.markdownlintignore`, `config.yml`,
  and `watchers.yml` (rotating domains checker).
- Keep maintainer skills in `.agents/skills/`; keep the shared
  `writing-filter-rules`, `placing-filter-rules`, and `checking-filter-policy`
  skills in `.github/filters-agent/.agents/skills/`.
- In Claude Code, run the command in
  `.agents/skills/setup-maintainer-skills/SKILL.md` once to link
  `.agents/skills/` into `.claude/skills/`.
- CI workflows read the `SLACK_WEBHOOK_URL` secret for lint failure
  notifications. Do not hardcode secrets or tokens in the repository.
- Update the affected document in the same change only when the change makes
  its current description inaccurate or incomplete: `README.md`,
  `CONTRIBUTING.md`, or other affected documentation.
- Do not restate policy from the Knowledge Base or `CONTRIBUTING.md`; link to it
  instead.
- Write issue references as `#number`, such as `#250239`, or as
  `AdguardTeam/AdguardFilters#number`. Both forms mean issues in
  `AdguardTeam/AdguardFilters`.

### Other

- Follow `CONTRIBUTING.md` for branch naming and commit messages. Use
  `Fix #ISSUE_NUMBER example.org optional description` to close an issue and
  `Upd #ISSUE_NUMBER example.org description` when the issue stays open.
- Edit local files at most. Do not commit, push, comment, label, or close an
  issue unless the user asks.
