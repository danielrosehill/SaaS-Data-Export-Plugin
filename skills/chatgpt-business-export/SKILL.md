---
name: chatgpt-business-export
description: Export a member's ChatGPT history (account details + chats, ZIP) from a ChatGPT Business workspace, where the member's own Settings > Data controls has no Export option and the privacy portal refuses migrated data. Done by a workspace owner/admin in the OpenAI admin console, Members > ••• > Export data. Use on "export my ChatGPT Business chats", "ChatGPT Team export", "no export button in my workspace", "privacy portal says use the Compliance API".
---

# ChatGPT Business workspace export

The non-obvious route. In a ChatGPT **Business** (formerly Team) workspace:

- A member's **Settings > Data controls** has no **Export data** button.
- The privacy portal (privacy.openai.com, "Download my data") covers the personal workspace only and
  auto-closes Business requests with a pointer to the Compliance API, which is Enterprise-only.
- Chats migrated from a personal account into the workspace are no longer exportable from the
  personal side.

What does work: the workspace **owner or admin** exports any member's data, including their own,
from the admin console. Confirmed working 2 December 2026.

## Steps

1. In the user's logged-in browser, open `https://chatgpt.com/admin/members`. It redirects to the
   OpenAI admin console, `https://admin.openai.com/workspace/<workspace-id>/members`. If several
   workspaces exist, pick the Business one in the workspace switcher (top left).
   Needs the owner or admin role; a plain member sees no admin console. Then the member has to ask
   their admin.
2. In **Members > Users**, find the member's row and click its **•••** (accessible name
   "Open actions for <name>"). The menu has **Export data**, **Delete data**, **Log out**.
   Never click **Delete data**.
3. Click **Export data**. The dialog "Request data export - are you sure?" says the member's
   account details and chats are included, the file goes to the **member's** email, the download
   link expires 24 hours after it arrives, and processing may take a while.
4. **Confirm export** is a submit action: get the user's yes (and the member's consent, if it is
   someone else's data) before clicking. If sign-in is required, the confirmed export resumes
   within five minutes; after that, confirm again.
5. Log it (see `request-data-export`, Data storage) with route `business-admin-members`.

## Delivery

- Email to the member's address with a download link valid for **24 hours**. Download on arrival.
- Contents are expected to match the personal export (`conversations.json` and others; check the
  first one and note any differences here).

## Notes

- Support and privacy-team replies describe this route as "Workspace settings → Members ... Choose
  Export data, if available"; the menu lives in the admin console, not in the chat app's settings.
- Enterprise workspaces use the Compliance API instead; this skill doesn't cover them.
