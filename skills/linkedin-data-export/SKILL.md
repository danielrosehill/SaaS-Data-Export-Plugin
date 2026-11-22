---
name: linkedin-data-export
description: Download your LinkedIn data archive (connections, messages, profile CSVs) via Settings > Data Privacy, or the data access form.
---

# LinkedIn data export

Request LinkedIn's archive of the account's data. Desktop web only: the help page says the
feature is not available on mobile.

Source of truth: https://www.linkedin.com/help/linkedin/answer/a1339364
(steps confirmed against it on 2026-11-22).

## Inputs

- **Scope:** specific categories (fast) or the larger full archive (slow). Ask if the user hasn't said.
  - Fast items include Profile, Positions, Education, Skills, Certifications, Verifications,
    Job Applications.
  - Connections, Messages, Logins, Comments, Shares, Search Queries, Reactions and Inferences
    are among the slower ones.

## Route A: Data Privacy settings (default)

1. Navigate straight to `https://www.linkedin.com/psettings/data-privacy/` (the link the help
   page gives; it is the Data Privacy settings page, not the download page itself).
2. If a login screen appears, stop and ask the user to sign in.
3. Under **How LinkedIn uses your data**, click **Download your data**.
4. Select the data wanted (per Inputs) and click **Request archive**. If a password prompt
   appears, hand over to the user.
5. Screenshot the confirmation. Log the request (see `request-data-export`, Data storage) with
   route `settings`.

Manual fallback / menu path: **Me** icon > **Settings & Privacy** > **Data Privacy** (left rail) >
**Download your data** > select data > **Request archive**.

## Route B: Data Access Request Form

`https://www.linkedin.com/help/linkedin/ask/TS-DCR`: a formal access request; the response may
take several days. Use it when the settings route doesn't cover what the user wants.
Log with route `privacy-form`.

Other official routes: EU/EEA/Swiss members can use the Member Portability APIs; California
residents can request a CCPA disclosure; Microsoft-account data sits in the Microsoft Privacy
Dashboard (`https://account.microsoft.com/account/privacy`).

## Delivery

- Emailed. Specific categories arrive "within minutes"; the larger archive "within 24 hours"
  (the same page's table says 10 minutes and 48 hours: set `expected_by` to 48 h for a full archive).
- **The download is available for 72 hours.** Tell the user when you log it.
- Contents: only categories that apply to the account. File format is not documented on the
  help page (record what arrives in `notes`).

## Notes

- Excluded: People You May Know, Who's Viewed Your Profile.
- Some connections' email addresses may be missing: members control whether others can download them.
- Closing the account removes access to the data: export first.
- Download on a personal machine, not a public one.
- Request frequency limits are not documented.
