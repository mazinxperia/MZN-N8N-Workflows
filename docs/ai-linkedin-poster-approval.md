# AI LinkedIn Poster Approval Flow

Generate a LinkedIn poster from a chat prompt, preview it in Telegram, approve or edit it, then publish and archive the final asset.

## Public Sanitization

This workflow is a sanitized public export. Private credentials, account IDs, company names, chat IDs, Drive/Sheet IDs, endpoint URLs, local paths, pinned data, and internal code logic were removed or replaced with placeholders.

## Services

- Telegram
- Ollama
- Gemini
- Google Drive
- LinkedIn

## Placeholder Values To Configure

- `TELEGRAM_CHAT_ID`
- `GOOGLE_DRIVE_FOLDER_ID`
- `LINKEDIN_PERSON_OR_ORG_ID`
- `GEMINI_API_CREDENTIAL`
- `OLLAMA_BASE_URL`

## Import Notes

1. Import the JSON into n8n.
2. Reconnect your own credentials.
3. Replace placeholder IDs and URLs.
4. Review every Code node placeholder before running.
5. Test with a private sandbox account before using production data.
