# Commit and reply conventions

## Commit message and branch

The formats are in `CONTRIBUTING.md` of AdguardFilters, sections
`Commit message format` and `Workflow for submitting changes`. Read them
there, in the checkout or at
<https://raw.githubusercontent.com/AdguardTeam/AdguardFilters/master/CONTRIBUTING.md>.

Match the form to the verification result:

- Verified: `Fix`.
- Partial, or the reporter must confirm: `Upd`. Then also suggest the label
  `A: Waiting for data` to the user.

For a program bug that a filter cannot fix, the entry goes to
`KNOWN_ISSUES.md` with the message `Upd #<number> added to known issues`.

## Reply to the reporter

- Two or three short sentences, in English, without em-dashes.
- State only what was verified, and on which product.
- Say that the fix arrives with the next filter update.
- When something must be confirmed, ask for one specific thing, such as a
  screenshot after updating filters.

Example:

```text
Fixed for AdGuard Browser Extension. It will work after the next filter update.
If you still see the banner, please send a new screenshot.
```
