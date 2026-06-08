# Statement To Table Parser

Run a local statement export command, read the generated JSON file, parse it, and format the result into a clean table.

## Public Sanitization

This workflow is a sanitized public export. Private credentials, account IDs, company names, chat IDs, Drive/Sheet IDs, endpoint URLs, local paths, pinned data, and internal code logic were removed or replaced with placeholders.

## Services

- Manual Trigger
- Local Command
- File Read
- JSON Parser
- Code

## Placeholder Values To Configure

- `LOCAL_EXPORT_COMMAND`
- `RESULT_FILE_PATH`

## Import Notes

1. Import the JSON into n8n.
2. Reconnect your own credentials.
3. Replace placeholder IDs and URLs.
4. Review every Code node placeholder before running.
5. Test with a private sandbox account before using production data.
