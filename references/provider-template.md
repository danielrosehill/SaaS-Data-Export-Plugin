# Provider skill template

Copy to `skills/<provider>-data-export/SKILL.md`, fill in, add a row to the table in
`skills/request-data-export/SKILL.md`, and list it in the README.

```markdown
---
name: <provider>-data-export
description: Request a <Provider> data export (<what you get>) via <route>. ≤140 chars, name the verbs and nouns a user would say.
---

# <Provider> data export

Source of truth: <official help URL> (steps confirmed against it on <YYYY-MM-DD>).

## Inputs

## Route A: <name> (default)
1. Navigate straight to <direct URL of the request page>.
2. If not signed in, stop and ask the user to sign in.
3. <Exact clicks, button labels verbatim>.
4. Screenshot the confirmation; log the request (request-data-export, Data storage).

Manual fallback: <the same steps for the user, plus mobile paths if different>.

## Route B: <privacy portal / formal request>, if any

## Delivery
- How it arrives, typical wait, link expiry, file format and contents.

## Notes
- Account types that can't self-export, rate limits, gotchas.
```

Rules: start from the request page's direct URL; quote button labels verbatim; mark anything not
on the official page as assumed; date the confirmation.
