---
name: request-data-export
description: Request your data from a SaaS provider (GDPR export, "download my data", Takeout): routes to the provider skill, tracks pending exports.
---

# Request a data export from a SaaS provider

Entry point for "get my data out of <service>". Routes to a provider skill, and keeps a small log
of requests, because most exports arrive days later by email with a short-lived download link.

## Providers

| Provider | Skill | Method |
|---|---|---|
| ChatGPT / OpenAI | `chatgpt-data-export` | Browser (settings) or privacy portal |
| ChatGPT Business workspace | `chatgpt-business-export` | Browser (admin console, Members > Export data) |
| Reddit | `reddit-data-export` | Browser (data request form) or email; up to 30 days |
| X (Twitter) | `x-data-export` | Browser (settings, password + code) or privacy form |
| Facebook | `facebook-data-export` | Browser (Export your information); 4-day download window |
| LinkedIn | `linkedin-data-export` | Browser (Data Privacy settings) or data access form; 72 h link |

Planned (not written yet): Google Takeout, Instagram. Add one with `references/provider-template.md`.

## Steps

1. Identify the provider from the user's request. If a provider skill exists, follow it.
2. If there is none, don't guess the flow from memory:
   1. Search the web for the provider's official help page on exporting or downloading account
      data, and its privacy/DSAR portal. Start from the official URL.
   2. Classify the method: **browser** (a UI action you can drive), **manual** (needs the user:
      ID checks, captchas, mobile-only, emailed codes), **API** (rare), or **formal request**
      (email/form citing GDPR Art. 15 / CCPA when there is no self-service tool).
   3. Do the request (driving the browser where possible, handing the user the exact steps
      otherwise), then offer to save it as a new provider skill from the template.
3. Log the request (below). Tell the user the expected wait and how long the download link lasts.
4. On "check my data exports" / "is my export ready": read the log, list pending ones with age,
   and flag any past their expected wait.

## Data storage

Requests are logged in `${WORKSPACE:saas-data-export}/requests.json` (created on first use),
an array of:

```json
{
  "provider": "chatgpt",
  "account": "user@example.com",
  "route": "settings | privacy-portal | email | ...",
  "requested_at": "2026-11-22T10:00:00Z",
  "expected_by": "2026-11-29",
  "link_expiry": "24h after delivery email",
  "status": "requested | ready | downloaded | expired | failed",
  "notes": ""
}
```

Nothing else is written. Downloaded archives go wherever the user says, not into the workspace.

## Notes

- Always work in the user's own logged-in browser session. Never type the user's password; if a
  login, captcha or 2FA prompt appears, stop and hand over.
- Screenshot each confirmation screen as the record of the request.
