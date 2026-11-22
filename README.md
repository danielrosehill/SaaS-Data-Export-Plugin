# SaaS Data Export

Skills for requesting your own data from SaaS providers: the "download your data" / GDPR export
flows. Most have no API, so the skills drive the request in your logged-in browser where it is a
UI action, and give exact manual steps where it isn't (ID checks, captchas, mobile-only flows).
Pending requests are tracked, since exports usually arrive days later with a link that expires.

## Skills

- `request-data-export`: entry point. Routes to a provider skill, researches the official flow for
  providers without one, and tracks pending exports.
- `chatgpt-data-export`: ChatGPT / OpenAI export, via chatgpt.com Data controls or the OpenAI
  privacy portal.

## Planned providers

Google Takeout, Reddit. Contributions welcome: see `references/provider-template.md`.

## Requirements

A browser automation tool for the automated route (for example Claude in Chrome or a Playwright
MCP server), with you already signed in to the service. Without one, the skills give you the steps.

## Installation

```bash
claude plugins marketplace add danielrosehill/Claude-Code-Plugins
claude plugins install saas-data-export@danielrosehill
```

## License

MIT
