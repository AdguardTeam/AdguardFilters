---
name: archiving-filter-cases
description: >-
  Use when a filter case has just been solved or closed with a conclusion (a
  rule was verified, a cause was found, an issue turned out to need no rule),
  when the user asks to archive or record a case, or when stuck on a filter
  problem and a similar earlier case would help.
---

# Archive a Filter Case

## Overview

The filters team keeps a private archive of cases: one short decision record per
real case, what happened, what was decided, and why. Search it when stuck. When
a case it does not cover is finished, suggest a record and let the maintainer
decide.

The archive is the repository `AdGuardSoftwareLimited/filters-maintenance-cases`. It is for
the team only.

## When to use

- A case was just solved or closed with a conclusion, or the user asks to
    archive or record one.
- The task is stuck and an earlier case may help.
- Do not use it for a routine case where the first obvious rule worked.

## Prerequisites

Check this first, every time. If the archive is not reachable, skip the archive
and continue the task; do not stop it.

1. If a checkout of `filters-maintenance-cases` is in the workspace, use it.
2. Otherwise read the index with the GitHub CLI:

    ```bash
    gh api repos/AdGuardSoftwareLimited/filters-maintenance-cases/contents/adr/README.md --jq .content | base64 -d
    ```

3. If neither works (no checkout, no access, or the repository is not found), say
    once, "The case archive is team-only and not available here", and continue
    the task without it. Do not ask for access, and do not suggest a record.

## Look up a case

1. Read `adr/README.md`, the index.
2. Open only the records whose symptom matches. Read one the same way, at
    `adr/<file>`.
3. Treat a record as a lead: sites change. Check that its cause is present
    before reusing its fix.

## Suggest a record

Do this without being asked, once the case has a conclusion and the archive is
reachable.

1. Read the index and open any record with a similar symptom.
2. Stop if a record already covers the same cause and the same decision.
3. Stop if the case was routine: the first obvious rule worked and nothing
    about it was surprising.
4. Read [references/adr-format.md](references/adr-format.md) and draft the
    record in the chat.
5. Say why the archive does not cover it, and ask: "Add this to the case
    archive?" STOP until the maintainer answers.

If the maintainer says no, drop it and do not ask again for the same case.

## Add the record

Only after a yes.

1. In a checkout of `filters-maintenance-cases`, write `adr/NNNN-slug.md` with the next free
    number, and add its line to `adr/README.md`.
2. If it replaces an older decision, mention the old approach under Considered
    Options and delete the old record and its line.
3. Without a checkout, print the file text and the index line for the
    maintainer to add.

Never commit or push.

## Common mistakes

| Mistake | Fix |
| --- | --- |
| Writing the file before the maintainer agrees | Show the draft and wait |
| Asking a user without access to request it | Say the archive is team-only and carry on |
| Turning the record into a how-to | One decision, its reason, at most one snippet |
| Stating a fix as working when nobody tested it | Say what was tested and what was not |
| Copying chat text, logs, cookie values, or local paths | Write the lesson only |
