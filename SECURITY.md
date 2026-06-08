# Security Policy

These workflows are sanitized public examples. Do not commit private n8n exports, credentials, API keys, OAuth secrets, webhook URLs, account IDs, chat IDs, customer data, or pinned execution data.

Before publishing updates, check for:

- `credentials` objects in exported workflow JSON
- `pinData` with real execution payloads
- hardcoded URLs, tokens, IDs, paths, emails, and phone numbers
- company/client-specific names in workflow names, node names, sticky notes, prompts, and screenshots

Use placeholders such as `YOUR_GOOGLE_SHEET_ID`, `YOUR_TELEGRAM_CHAT_ID`, and `YOUR_LINKEDIN_ORGANIZATION_ID`.
