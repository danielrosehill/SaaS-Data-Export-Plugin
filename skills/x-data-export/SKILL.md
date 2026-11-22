---
name: x-data-export
description: Download your X (Twitter) archive (posts, DMs, media, followers) via Settings > Your account > Download an archive of your data.
---

# X (Twitter) data archive

Request the account's X archive. There is no API for this: it is a settings action in the user's
logged-in browser, gated by a password and a one-time code.

Source of truth (confirmed 2026-11-22):
- https://help.x.com/en/managing-your-account/how-to-download-your-x-archive
- https://help.x.com/en/managing-your-account/accessing-your-x-data

help.x.com blocks plain fetches (403 / Cloudflare challenge): read it in a real browser.

## Inputs

- The X account. Never type the user's password or read their codes unless they ask.

## Route A: settings (default)

1. Navigate straight to `https://x.com/settings/download_your_data`. This URL is not on the help
   pages (assumed from the settings URL scheme). If it doesn't land on **Download an archive of
   your data**, go to `https://x.com/settings/account` (**More** > **Settings and privacy** >
   **Your account**) and click **Download an archive of your data**.
2. If a login screen appears, stop and ask the user to sign in.
3. **Password:** X asks for it under **Download an archive of your data**, then **Confirm**.
   Hand over to the user for this.
4. **Code:** click **Send code** (email and/or phone on file); the user enters the code.
5. Click **Request data** (older help text calls it **Request archive**). Screenshot the
   confirmation.
6. Log the request (see `request-data-export`, Data storage), `expected_by` = request date + 7 days
   (the help page says only "a few days").

Mobile manual path (iOS/Android): profile icon (or navigation menu) > **Settings and privacy** >
**Account** > under **Data and permissions**, **Your X data** > **Send code** and enter it >
under **Download your data**, next to X, **Request data**.

If the account was connected to Periscope, that archive is requested separately (desktop only).

## Route B: privacy form

`https://help.x.com/forms/privacy`: EU and EFTA users can request additional account information
here; also for questions. No DSAR email address is published. Log with route `privacy-form`.

## Delivery

- Email to the connected address, plus a push or in-app notification.
- Download from the email's **Download** button or from settings (**Download data** on web,
  **Download archive** on mobile). Must be logged in, in the same browser that downloads it.
- Link expiry is not documented: tell the user to download promptly and record what happens.
- Format: a .zip with a **Your archive** HTML viewer to open in a desktop browser, plus
  machine-readable data (HTML and JSON). Contents include profile, posts, DMs, Moments, media,
  followers, following, address book, Lists, inferred interests and demographics, and ad data.

## Notes

- The account's email must be confirmed first. With no email or phone on file, X redirects to the
  **Account information** page instead.
- The archive holds "the information we believe is most relevant and useful", not everything.
- A deactivated account is restorable for 30 days; after that the data is gone. Export first.
- Request frequency limits are not documented.
