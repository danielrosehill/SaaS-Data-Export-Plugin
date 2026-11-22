---
name: facebook-data-export
description: Export/download your Facebook information (posts, photos, Messenger) as HTML or JSON via Meta's Export your information tool.
---

# Facebook data export

Request a copy of the account's Facebook information through Meta's **Export your information**
tool (formerly "Download your information"). A settings action in the user's logged-in browser.

Source of truth: https://www.facebook.com/help/212802592074644 ("Export a copy of your Facebook
information"; confirmed 2026-11-22). Facebook help pages render client-side: plain fetches return
only titles, so read them in a browser (`?locale=en_US` forces English).

## Inputs

Ask for any the user hasn't given:
- **Profile** to export (ads information is only in the main profile's export).
- **Scope:** all information, or specific categories.
- **Date range.**
- **Format:** HTML (browsable, an `index` file plus folders) or JSON (machine-readable).
  Default to JSON if the data is going to be processed, HTML if the user just wants to look.
- **Media quality** (higher means larger files).
- **Notification email.**

## Route A: Export your information (default)

1. Navigate straight to `https://www.facebook.com/dyi` (the help page links the tool there).
   Meta is moving accounts from Accounts Center to "Meta Account" settings, so the screen may
   be labelled either way.
2. If a login screen appears, stop and ask the user to sign in.
3. Click **Create export**, select the profile, choose **Export to device**, set the Inputs
   options, then **Start export**.
4. Meta asks for the password (sometimes extra verification) before starting: hand over to the user.
5. Screenshot the confirmation. Log the request (see `request-data-export`, Data storage) with
   route `settings`. The wait isn't documented: set `expected_by` to request date + 3 days and
   adjust from experience.

Manual path: profile picture (top right) > **Settings & privacy** > **Settings** > **Meta Account**
> **Your information and permissions** > **Export your information** > **Create export** >
profile > **Export to device** > options > **Start export**. Android: **Menu** (top left) >
**Settings & privacy** > **Settings**, then the same, with **Next** after choosing the profile.

**Export to external service** (same tool) sends the data straight to another service, optionally
on a schedule; offer it only if the user wants a transfer rather than a file.

## Route B: no active profile

Use the privacy contact at `https://www.facebook.com/help/support/privacy`. Log with route
`privacy-form`.

## Delivery

- An email and a Facebook notification when it's ready.
- **The export stays in Available downloads for 4 days.** Tell the user when you log it.
- Past requests (to delete or review) are listed in the tool.

## Notes

- Deactivated profiles, or ones scheduled for deletion, can't be exported until reactivated or the
  deletion is cancelled.
- Deleted content is not included; categories are kept for different periods
  (https://www.facebook.com/help/930396167085762).
- **Messenger end-to-end encrypted chats are not in this export.** They are downloaded separately,
  on a computer only: Messenger > **Options** > **Chat history** > **Last backup** >
  **Download chat backup** (https://www.facebook.com/help/messenger-app/677912386869109).
- Facebook Pages have their own download (https://www.facebook.com/help/466076673571942).
- Not documented: typical wait, whether big exports are split into parts, Instagram via the same
  tool (Instagram deserves its own skill).
