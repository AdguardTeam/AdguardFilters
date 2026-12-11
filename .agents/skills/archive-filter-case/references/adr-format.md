# Case record format

Based on the ADR format in
[mattpocock/skills](https://github.com/mattpocock/skills/blob/main/skills/engineering/domain-modeling/ADR-FORMAT.md).

```markdown
# {What was decided, as a short sentence}

{1-3 sentences: what happened, what we decided, and why.}

Source: {link to the public issue or pull request, or the site}. {Status: what
was merged or tested, and what was not.}
```

Optional, only when they add something:

- **Considered Options**: a rejected fix that someone would likely try again.
- **Consequences**: an effect that is not obvious from the decision.

## Rules for this archive

- One real case per file, named `adr/NNNN-slug.md` in the archive. The number
    is the highest one there plus one.
- At most one code block: the rule or probe that mattered.
- Link only public pages. No names of reporters, no HAR contents, no cookie
    values, no local paths.
- Record a case only when the obvious fix failed or the cause was surprising.
    This replaces the original format's "hard to reverse" test, which filter
    rules rarely meet.
- When a decision changes, write a new record and delete the old one. Git keeps
    the history.

## Index line

One row in the archive's `adr/README.md`: the symptom a maintainer would see,
then the link.
