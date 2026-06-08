<div align="center">

<img src="./assets/n8n-logo.png" alt="n8n logo" width="140" />

# n8n Workflow Lab

<strong>Public-safe automation workflows for AI content, social publishing, Microsoft 365 assistance, local file operations, and data processing.</strong>

<br>

<a href="#1-ai-social-media-publisher"><img alt="AI Social Media Publisher" src="https://img.shields.io/badge/AI_Social_Publisher-0f172a?style=for-the-badge"></a>
<a href="#privacy-first"><img alt="Privacy First" src="https://img.shields.io/badge/Privacy_First-0f766e?style=for-the-badge"></a>
<a href="#importing"><img alt="Importing" src="https://img.shields.io/badge/Import_Into_n8n-2563eb?style=for-the-badge"></a>

<br><br>

<img alt="n8n" src="https://img.shields.io/badge/n8n-workflows-FF6D5A?style=flat-square&logo=n8n&logoColor=white">
<img alt="AI" src="https://img.shields.io/badge/AI_Automation-111827?style=flat-square">
<img alt="Sanitized" src="https://img.shields.io/badge/Public_Safe-Sanitized-0F766E?style=flat-square">

</div>

---

## Workflow Index

| # | Workflow | Focus | Export |
| --- | --- | --- | --- |
| 1 | [AI Social Media Publisher](#1-ai-social-media-publisher) | Telegram command flow, AI poster generation, approval, multi-platform publishing | [JSON](./workflows/ai-social-media-publisher.json) |
| 2 | [AI LinkedIn Poster Approval Flow](#2-ai-linkedin-poster-approval-flow) | Prompt-to-poster generation with Telegram approval and LinkedIn publishing | [JSON](./workflows/ai-linkedin-poster-approval.json) |
| 3 | [Local File And Microsoft 365 Assistant](#3-local-file-and-microsoft-365-assistant) | Chat assistant with local file tools and Microsoft 365 lookup actions | [JSON](./workflows/local-file-and-microsoft-365-agent.json) |
| 4 | [Microsoft 365 MCP Agent](#4-microsoft-365-mcp-agent) | Minimal MCP-based Microsoft 365 chat assistant | [JSON](./workflows/microsoft-365-mcp-agent.json) |
| 5 | [Statement To Table Parser](#5-statement-to-table-parser) | Local export command, JSON parsing, and table formatting | [JSON](./workflows/statement-to-table-parser.json) |

## 1. AI Social Media Publisher

<p align="center">
  <img src="./screenshots/ai-social-media-publisher.svg" alt="AI Social Media Publisher workflow preview" width="920" />
</p>

```mermaid
flowchart LR
    A["Telegram command"] --> B["Load channel config"]
    B --> C{"Mode"}
    C -->|Generate| D["AI caption + Gemini poster"]
    C -->|Manual| E["Pick latest approved asset"]
    D --> F["Preview in Telegram"]
    E --> F
    F --> G{"Approve, edit, or cancel"}
    G -->|Edit| H["Gemini edit + logo overlay"]
    H --> F
    G -->|Approve| I["Upload final asset"]
    I --> J{"Publisher route"}
    J --> K["Instagram"]
    J --> L["LinkedIn"]
    J --> M["Telegram channel"]
    K --> N["Write post log"]
    L --> N
    M --> N
    N --> O["Final summary"]
```

This is the flagship workflow in the set. It models a full social media production pipeline: a user starts from Telegram, selects a channel or brand configuration, chooses generated or manual content, previews the output, edits if needed, approves the final asset, publishes to the configured platform, and writes a post log.

Built around:

- Telegram command and approval loop
- Google Sheets channel/config lookup
- Google Drive template, logo, and final asset handling
- Gemini image generation and editing
- Ollama-powered caption/hashtag agent pattern
- Instagram Graph API, LinkedIn, and Telegram channel publishing
- final summary and post-log writeback

Files:

- [Workflow JSON](./workflows/ai-social-media-publisher.json)
- [Setup Notes](./docs/ai-social-media-publisher.md)

## 2. AI LinkedIn Poster Approval Flow

<p align="center">
  <img src="./screenshots/ai-linkedin-poster-approval.svg" alt="AI LinkedIn Poster Approval Flow workflow preview" width="920" />
</p>

```mermaid
flowchart LR
    A["Telegram prompt"] --> B["Local caption agent"]
    B --> C["Gemini poster generation"]
    C --> D["Send preview"]
    D --> E{"Approve or edit"}
    E -->|Edit| F["Gemini image edit"]
    F --> D
    E -->|Approve| G["Archive to Drive"]
    E -->|Approve| H["Create LinkedIn post"]
    G --> I["Done"]
    H --> I
```

This workflow is a tighter content-generation loop for LinkedIn. It takes an idea through Telegram, produces the creative output, gives the user an approval/edit path, and only publishes after explicit confirmation.

Useful for:

- AI-generated poster drafts
- human-in-the-loop approval before publishing
- Drive archiving of final creative output
- LinkedIn post automation patterns

Files:

- [Workflow JSON](./workflows/ai-linkedin-poster-approval.json)
- [Setup Notes](./docs/ai-linkedin-poster-approval.md)

## 3. Local File And Microsoft 365 Assistant

<p align="center">
  <img src="./screenshots/local-file-and-microsoft-365-agent.svg" alt="Local File And Microsoft 365 Assistant workflow preview" width="920" />
</p>

```mermaid
flowchart LR
    A["Chat input"] --> B["Local LLM agent"]
    B --> C["File manager toolset"]
    B --> D["Resolve Microsoft 365 user"]
    D --> E{"Resolved?"}
    E -->|No| F["Ask for clearer target"]
    E -->|Yes| G{"Action"}
    G --> H["Show user info"]
    G --> I["Mailbox size command"]
    H --> J["Chat reply"]
    I --> J
    F --> J
```

This workflow shows a more advanced assistant pattern. It combines a chat agent with tool-style local file operations and Microsoft 365 lookup actions. The public export keeps the structure, but the private file logic and command details were replaced with placeholders.

Useful for:

- local assistant patterns
- file/folder tool orchestration
- Microsoft 365 user resolution
- mailbox/admin lookup flow design
- separating agent decisions from action execution

Files:

- [Workflow JSON](./workflows/local-file-and-microsoft-365-agent.json)
- [Setup Notes](./docs/local-file-and-microsoft-365-agent.md)

## 4. Microsoft 365 MCP Agent

<p align="center">
  <img src="./screenshots/microsoft-365-mcp-agent.svg" alt="Microsoft 365 MCP Agent workflow preview" width="920" />
</p>

```mermaid
flowchart LR
    A["Chat input"] --> B["Local LLM"]
    B --> C["MCP client tool"]
    C --> D["Microsoft 365 capability"]
    D --> E["Chat reply"]
```

This is the cleanest minimal agent workflow in the repo. It demonstrates the idea of connecting an n8n chat agent to external Microsoft 365 capabilities through an MCP client.

Useful for:

- simple MCP agent demos
- Microsoft 365 assistant experiments
- local LLM plus tool-use architecture
- small, easy-to-understand n8n agent examples

Files:

- [Workflow JSON](./workflows/microsoft-365-mcp-agent.json)
- [Setup Notes](./docs/microsoft-365-mcp-agent.md)

## 5. Statement To Table Parser

<p align="center">
  <img src="./screenshots/statement-to-table-parser.svg" alt="Statement To Table Parser workflow preview" width="920" />
</p>

```mermaid
flowchart LR
    A["Manual start"] --> B["Run export command"]
    B --> C["Read result file"]
    C --> D["Parse JSON"]
    D --> E["Build clean table"]
```

This workflow is small but practical. It demonstrates how n8n can wrap a local export command, read the generated result, parse structured JSON, and transform it into a table-ready output.

Useful for:

- turning CLI/script output into workflow data
- lightweight local data extraction
- JSON-to-table formatting
- manual internal reporting flows

Files:

- [Workflow JSON](./workflows/statement-to-table-parser.json)
- [Setup Notes](./docs/statement-to-table-parser.md)

## Privacy First

These are sanitized public exports. The private originals were cleaned before publishing. Removed or replaced items include:

- n8n credential references
- workflow IDs, node IDs, version IDs, metadata, webhook IDs, and pinned data
- company/client names and internal labels
- Telegram chat IDs and channel IDs
- Google Drive file/folder IDs and Google Sheets IDs
- LinkedIn organization IDs and Instagram account IDs
- MCP endpoints, local file paths, shell commands, and private prompt content
- internal Code node business logic
- original screenshots that contained private node labels

## Importing

1. Download or clone this repository.
2. Import a JSON file from `workflows/` into n8n.
3. Reconnect your own credentials.
4. Replace all `YOUR_*` placeholders.
5. Review each placeholder Code node before running.
6. Test in a sandbox workspace before connecting production accounts.

## Repository Structure

```text
n8n-workflows-public/
├── assets/         # README logo
├── workflows/      # Sanitized n8n JSON exports
├── screenshots/    # Public-safe visual workflow previews
├── docs/           # Per-workflow notes and setup placeholders
├── README.md
├── SECURITY.md
└── .gitignore
```
