# Codex Rate-Limit Credits

A personal Codex skill for checking ChatGPT/Codex rate-limit reset credits from local Codex credentials and producing a sanitized daily report.

## What It Reports

- Current `available_count`
- Each credit's status and title
- Granted and expiry times converted to Beijing time
- Remaining time until expiry
- A once-daily 48-hour / 24-hour expiry reminder

## Privacy Boundary

The skill is designed to read only `~/.codex/auth.json` and never print or store access tokens, refresh tokens, cookies, Authorization headers, or full unique IDs.

The report should only contain sanitized credit information.

## Intended Use

Use it when you want a compact daily reminder for reset-credit expiry, especially before planning larger Codex tasks.

The bundled workflow is documented in [`SKILL.md`](./SKILL.md).
