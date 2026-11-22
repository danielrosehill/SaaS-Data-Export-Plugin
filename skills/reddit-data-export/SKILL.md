---
name: reddit-data-export
description: Request a copy of your Reddit data (GDPR/CCPA data request) at reddit.com/settings/data-request, or by email if locked out.
---

# Reddit data export

Request Reddit's copy of the account's data. There is no API: it is a web form, done in the
user's logged-in browser on desktop (the help page says to use a computer's web browser).

Source of truth:
https://support.reddithelp.com/hc/en-us/articles/360043048352-How-do-I-request-a-copy-of-my-Reddit-data-and-information
(steps confirmed against it on 2026-11-22; the article was last updated 2026-11-21).

## Inputs

- The Reddit account (username) to request for. Never type credentials for the user.

## Route A: data request form (default)

1. Navigate straight to `https://www.reddit.com/settings/data-request` (URL stated on the help page).
2. If a login screen appears, stop and ask the user to sign in to the account they want data for.
3. Follow the form. The help page only says "Follow the instructions and click Submit"; it does
   not document the form's fields. Read the page, and ask the user about any choice it offers
   (for example a date range or which regulation to request under) rather than picking for them.
4. Click **Submit**. Screenshot the confirmation.
5. Log the request (see `request-data-export`, Data storage) with route `settings`,
   `expected_by` = request date + 30 days.

Manual fallback: give the user the URL and the same steps. Mobile apps are not a documented route.

## Route B: email (no account access)

If the user can't sign in, they email `redditdatarequests@reddit.com` **from the email address
verified on the Reddit account**. Draft the email (username, what is requested, the regulation
if they want to cite one); send it only from that address and only when the user asks.
Log it with route `email`.

## Delivery

- Can take **up to 30 days**.
- A message arrives in the Reddit inbox with a download link; in some cases it goes to the
  account's verified email instead.
- Link expiry, file format and contents are not documented on the help page. Record what
  actually arrives in the log's `notes`.

## Notes

- Much of the data is visible in the account straight away (posts, comments, votes, saved and
  hidden items, communities, chats, recent IP addresses, authorised apps). If the user only needs
  one of those, say so before filing a 30-day request.
- Reddit asks for a verified email address on the account; if the form refuses, check that first.
- Not documented on the official page: rate limits, 2FA behaviour, exclusions.
