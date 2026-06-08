# AI Social Media Publisher

A multi-stage social publishing workflow with chat commands, channel configuration, AI poster generation, approval, publishing, and post logging.

## Public Sanitization

This workflow is a sanitized public export. Private credentials, account IDs, company names, chat IDs, Drive/Sheet IDs, endpoint URLs, local paths, pinned data, and internal code logic were removed or replaced with placeholders.

## Services

- Telegram
- Google Sheets
- Google Drive
- Gemini
- Ollama
- Instagram Graph API
- LinkedIn

## Placeholder Values To Configure

- `TELEGRAM_CHAT_IDS`
- `GOOGLE_SHEET_ID`
- `GOOGLE_DRIVE_FILE_IDS`
- `INSTAGRAM_ACCOUNT_IDS`
- `LINKEDIN_ORG_IDS`
- `GEMINI_API_CREDENTIAL`
- `OLLAMA_BASE_URL`

## Import Notes

1. Import the JSON into n8n.
2. Reconnect your own credentials.
3. Replace placeholder IDs and URLs.
4. Review every Code node placeholder before running.
5. Test with a private sandbox account before using production data.
