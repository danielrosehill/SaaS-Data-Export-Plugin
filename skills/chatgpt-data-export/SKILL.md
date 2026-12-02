---
name: chatgpt-data-export
description: Request a ChatGPT / OpenAI data export (chat history zip) via chatgpt.com Data controls or the OpenAI privacy portal, in the browser.
---

# ChatGPT data export

Request the official ChatGPT account export (all conversations + account data as a ZIP).
There is no API for this: it is a UI action, done in the user's logged-in browser.

Source of truth: https://help.openai.com/en/articles/7260999-exporting-your-chatgpt-history-and-data
(steps below confirmed against it on 2026-11-22).

## Inputs

- Which route: **settings** (default, needs a logged-in chatgpt.com session) or **privacy portal**
  (use when the user cannot sign in, or wants a formal privacy request).
- The account (only needed to log it; never type credentials for the user).

## Route A: chatgpt.com settings (default)

1. Open a browser tab on the user's logged-in session (any browser automation tool available:
   Claude in Chrome, Playwright MCP, etc.). Navigate straight to
   `https://chatgpt.com/#settings/DataControls`.
   This deep link is not documented on the help page (assumed from the app's URL scheme).
   If it does not open the Data controls pane, go to `https://chatgpt.com`, open the profile menu,
   then **Settings**, then **Data controls**.
2. If the page shows a login screen, stop and ask the user to sign in, then continue.
3. Under **Export data**, click **Export**.
4. On the confirmation screen, click **Confirm export**. Take a screenshot as the record.
5. Log the request (see the `request-data-export` skill, Data storage) with status `requested`.

Manual fallback (no browser tools, or the user prefers to click): give the user the steps above,
including the mobile paths:
- iOS: account settings > **Data controls** > **Export data** > **Confirm export**.
- Android: profile menu > **Settings** > **Data controls** > **Export Data** > **Export Data**.

## Route B: OpenAI privacy portal

1. Navigate to `https://privacy.openai.com/`.
2. Click **Make a Privacy Request**, then **I have a consumer ChatGPT account**, then **Download my data**.
3. The form verifies the account by email. Let the user complete the verification code step;
   don't read their inbox unless they ask you to.
4. Submit, screenshot the confirmation, log the request with route `privacy-portal`.

## Delivery

- OpenAI sends an email (or SMS) when the export is ready: up to 7 days.
- The email's **Download data export** link **expires 24 hours after it arrives** and needs a session
  on the same account. Tell the user this when you log the request; it is the step people miss.
- Privacy-portal requests follow the expiry stated in their own notification.
- Contents: ZIP with `conversations.json` (chats as JSON), other account data (CSV and other
  formats), and an offline viewer `index.html` (older exports: `chat.html`).

## Notes

- Not available from a member's own settings in ChatGPT Business, Enterprise or ChatGPT for
  Healthcare workspaces. For **Business**, the owner/admin exports from the admin console: skill
  `chatgpt-business-export`. ChatGPT Edu depends on role and admin settings.
- Not available while logged out (use Route B).
- No numeric rate limit is documented, but wait for a pending export before requesting another.
- An export does not restore deleted chats.
- Moving a personal account into a managed workspace can break a pending export link: export first.
- To turn the ZIP into Markdown or PDF transcripts, a separate ChatGPT importer tool can read
  `conversations.json`; this plugin only requests and tracks the export.
