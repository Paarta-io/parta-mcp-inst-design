# Parta Instructional Design — MCP server

<img src="https://parta.io/wp-content/themes/parta/favicon.ico" alt="Parta" width="64" height="64" align="left" />

Design and build Parta courses with your AI assistant. This is Parta's hosted **Instructional Design** MCP server: explore and edit course projects, sections, pages, and template-based content blocks, upload media, apply branding, translate courses, and export them for your LMS — from Claude or any other [MCP](https://modelcontextprotocol.io)-compatible client.

<br clear="left"/>

It's a single **remote** server — no local install, no dependencies. Point your client at the URL below and sign in with your Parta account when prompted.

| Field | Value |
| --- | --- |
| Name | `parta-inst-design` |
| Transport | Streamable HTTP (`http`) |
| URL | `https://mcp.parta.io/inst-design/v1` |
| Auth | OAuth — sign in with your Parta account on first use |

## Requirements

- A [Parta](https://parta.io) account.
- MCP access enabled for your company in Parta. If sign-in succeeds but the tools answer
  *"MCP Instructional Design is not enabled for this company"*, contact support@parta.io.

## What it does

Once connected, your assistant can use the Parta Instructional Design tools to:

- **Explore and organize courses** — browse projects, project groups, and the tree of sections and pages; create, move, duplicate, and delete projects, sections, and blocks
- **Build from templates** — start courses, chapters, pages, covers, and quizzes from Parta templates, fill template-based content blocks, import HTML as blocks, and save blocks as reusable templates
- **Manage files and media** — upload files (including from a URL), organize folders, and replace assets used in blocks
- **Brand courses** — create and edit brandings (theme colors, typography, font groups) and apply them to projects
- **Translate courses** — machine-translate a course into other languages, or exchange translations as XLIFF/CSV files
- **Export and publish** — build SCORM 1.2/2004, HTML5, PDF, or Markdown exports and push SCORM packages to a connected LMS
- **Review and collaborate** — comments, tasks, and proposed block changes with a before/after comparison

To compose new custom blocks from grids, flex layouts, and repeatables, connect the companion [Parta Block Builder](https://github.com/Paarta-io/parta-mcp-block-builder) server.

## Connect

Pick your client. Everything reduces to one URL: `https://mcp.parta.io/inst-design/v1`. On first use the client opens an OAuth sign-in — complete it with your Parta account to authorize access.

### Claude (web, desktop, and mobile apps)

1. Open the **Connectors** settings — [claude.ai/customize/connectors](https://claude.ai/customize/connectors) — and add a **custom connector**.
2. Name it `Parta Instructional Design` and paste the URL `https://mcp.parta.io/inst-design/v1`.
3. Click **Connect** and sign in with your Parta account.

On Team and Enterprise plans, an organization owner may need to add the connector for the organization first.

### Claude Code

Install as a plugin (bundles the server, no config file needed):

```text
/plugin marketplace add Paarta-io/parta-mcp-inst-design
/plugin install mcp-inst-design@parta-io
/reload-plugins
```

Or add the server directly from the CLI:

```bash
claude mcp add --transport http parta-inst-design https://mcp.parta.io/inst-design/v1
```

Then run `/mcp` and complete the OAuth flow when prompted.

### Cursor

Add to `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (per project):

```json
{
  "mcpServers": {
    "parta-inst-design": {
      "url": "https://mcp.parta.io/inst-design/v1"
    }
  }
}
```

### VS Code (GitHub Copilot)

Add to `.vscode/mcp.json` in your workspace:

```json
{
  "servers": {
    "parta-inst-design": {
      "type": "http",
      "url": "https://mcp.parta.io/inst-design/v1"
    }
  }
}
```

### Windsurf

Add to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "parta-inst-design": {
      "serverUrl": "https://mcp.parta.io/inst-design/v1"
    }
  }
}
```

### Any other MCP client

Most other clients accept a standard `mcpServers` block with an HTTP transport:

```json
{
  "mcpServers": {
    "parta-inst-design": {
      "type": "http",
      "url": "https://mcp.parta.io/inst-design/v1"
    }
  }
}
```

## MCP registry

This repository ships a [`server.json`](server.json) that follows the [official MCP registry](https://github.com/modelcontextprotocol/registry) schema, so the server can be published to the registry and discovered from any registry-aware client (including the [GitHub MCP Registry](https://github.com/mcp)).

Namespace: `io.parta/inst-design` (verified via the `parta.io` domain). Publishing is automated by the manual [`Publish to MCP Registry`](.github/workflows/publish-mcp.yml) GitHub Actions workflow — see [PUBLISHING.md](PUBLISHING.md) for setup and how to run it.

## Repository layout

```text
.
├── server.json                        # MCP registry manifest (universal — any MCP client)
├── .github/workflows/publish-mcp.yml  # manual workflow that publishes to the MCP registry
├── PUBLISHING.md                      # how to configure and run publishing
├── .claude-plugin/
│   ├── icon.png                       # icon for the plugin directory and the MCP registry (1024×1024)
│   ├── plugin.json                    # Claude Code plugin manifest (declares the remote server)
│   └── marketplace.json               # Claude Code marketplace catalog (enables /plugin marketplace add)
└── README.md
```

## Links

- Parta MCP: https://parta.io/mcp/
- Privacy policy: https://parta.s3.us-east-1.amazonaws.com/Parta.io+Privacy+Policy.pdf
- Support: support@parta.io
