<img src="logo.png" alt="Valuecase logo" width="80" height="80">

# Valuecase MCP server

**Run customer onboarding and digital sales rooms from your AI assistant.**

[Valuecase](https://www.valuecase.com) is a client collaboration platform for sales and customer onboarding. Each customer gets their own branded Space: one shared link with the action plan, forms, files and chat. This MCP server lets Claude, ChatGPT, Cursor and other AI tools create and update those Spaces for you.

Official server · Hosted by Valuecase · OAuth sign-in · Included in all plans

[Connect your assistant](#connect) · [What it can do](#what-it-can-do) · [Documentation](https://help.valuecase.com/en/articles/682732-valuecase-mcp-server) · [Start a free trial](https://www.valuecase.com/try-for-free)

```text
https://mcp.valuecase.com/mcp
```

## Try asking

| What you need | Try asking |
| :--- | :--- |
| **Open a deal room** | "Create a deal room for Acme from our enterprise sales template. Check which properties are required and ask me for anything missing." |
| **Follow up on a demo** | "Here's the transcript of today's demo. Add the agreed next steps to Acme's mutual action plan." |
| **Start an onboarding** | "Create an onboarding Space for Acme from our standard template." |
| **Find what's stuck** | "Which of my onboarding Spaces have overdue tasks? Group them by customer." |
| **Read a form** | "Summarize what Acme submitted in the intake form and list what's still missing." |
| **Chase politely** | "Draft a follow-up for every customer with overdue tasks and include their Space link. Don't send anything." |
| **Build a template** | "Create a partner onboarding template with an intake form, an action plan and a resources page." |

## Connect

You need a Valuecase account. Your assistant can do what your Valuecase role allows. No account yet? [Try Valuecase free for 14 days](https://www.valuecase.com/try-for-free), no credit card required.

### Claude

1. Open [Valuecase in the Claude directory](https://claude.ai/directory/valuecase-v2).
2. Click **Connect**, sign in to Valuecase and approve access.
3. Enable Valuecase in your conversation.

On Claude Team and Enterprise, an owner may need to add the connector first.

### ChatGPT

1. Open [Valuecase in ChatGPT](https://chatgpt.com/apps/valuecase/asdk_app_6a4c0124dce4819180dd36a67ad256d4).
2. Click **Connect**, sign in to Valuecase and allow access.

### Claude Code

```sh
claude mcp add --transport http valuecase https://mcp.valuecase.com/mcp
```

Then run `/mcp`, select **valuecase** and sign in.

### Cursor

Add this to `~/.cursor/mcp.json`, then authenticate in Cursor's MCP settings:

```json
{
  "mcpServers": {
    "valuecase": {
      "url": "https://mcp.valuecase.com/mcp"
    }
  }
}
```

### VS Code

Add this to `.vscode/mcp.json`, start the server and sign in when prompted:

```json
{
  "servers": {
    "valuecase": {
      "type": "http",
      "url": "https://mcp.valuecase.com/mcp"
    }
  }
}
```

### Any other MCP client

| Setting | Value |
| :--- | :--- |
| Server URL | `https://mcp.valuecase.com/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth 2.0 |
| Client registration | Dynamic Client Registration (DCR) |

There is nothing to install or host. Never put tokens or passwords in the URL.

## What it can do

| Area | Your assistant can | Main tools |
| :--- | :--- | :--- |
| **Spaces** | Find, review, create and archive Spaces | `list_spaces`, `get_space_summary`, `create_space`, `archive_space` |
| **Content** | Add, edit, reorder and remove pages and blocks | `create_page`, `create_block`, `edit_content_item`, `reorder_content_items`, `delete_content_items` |
| **Action plans** | Review plans, complete tasks, change dates and assignees | `list_space_action_plans`, `set_task_completion`, `update_task_dates`, `set_task_assignees` |
| **Forms and comments** | Read form submissions, read and add comments | `list_space_form_submissions`, `list_space_comments`, `create_space_comment` |
| **People and properties** | Add stakeholders, update Space properties | `add_space_stakeholder`, `update_space_property` |
| **Templates** | Review, create and edit templates, set visibility rules | `list_templates`, `get_template`, `create_template`, `set_content_visibility_rules` |
| **Asset library** | Find existing content and add it to a Space | `search_asset_library`, `insert_asset_library_item` |

**Not available through MCP:** permanently deleting a Space, uploading new files, and setting up workflows, branding, integrations or sharing. Use the Valuecase app for these.

## Security and privacy

- Your assistant signs in through your Valuecase account and only reaches data you can access.
- Valuecase never trains LLMs on your customer data.
- Content in a Space is visible to your customer. Review tool approvals before your assistant edits content, adds stakeholders or posts comments.
- Valuecase is ISO 27001 certified and hosted in Germany. Data your assistant retrieves is also processed by your AI provider under its own terms.

More: [Security](https://www.valuecase.com/security) · [Privacy policy](https://www.valuecase.com/company/privacy-policy)

## Help

- [MCP documentation](https://help.valuecase.com/en/articles/682732-valuecase-mcp-server)
- [AI use cases with ready-made prompts](https://www.valuecase.com/ai-use-cases)
- [support@valuecase.com](mailto:support@valuecase.com)

This repository contains documentation and configuration for the hosted Valuecase MCP server, released under the MIT licence. The Valuecase product itself is not open source.
