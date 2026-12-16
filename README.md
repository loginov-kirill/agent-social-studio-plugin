# Agent Social Studio — Official Google Antigravity Plugin

Connect **Google Antigravity** (App, CLI, IDE extensions, and Remote Agents) to **[Agent Social Studio](https://agentsocialstudio.com)** via a hosted OAuth 2.1 Remote MCP control plane (`https://api.agentsocialstudio.com/mcp`).

Plan, lint, package, stage, and analyze multi-channel social media calendars, short-form video workflows (Reels, YouTube Shorts, TikTok), PDF carousels, and Threads/X/LinkedIn campaigns while keeping every outbound post gated behind a cryptographic **SHA-256 Human-in-the-Loop Approval Lock**.

---

## What Ships in This Plugin

| Component | Identifier | Summary |
| :--- | :--- | :--- |
| **Remote MCP Server** | `agent-social-studio_studio` | Streamable HTTPS MCP endpoint (`https://api.agentsocialstudio.com/mcp`) with 1-click OAuth 2.1 PKCE (CIMD & RFC 7591 Dynamic Client Registration) exposing **41 workspace, calendar, media vault, linting, strategy, and analytics tools**. |
| **Skill** | `/content-studio` | End-to-end workflow for brand guardrails, anti-AI-slop & PII linting (`studio_lint_content`), packaging validation (`studio_validate_packaging`), S3 media uploads, omni-channel repurposing waterfalls, and staging drafts in `pending_review`. |
| **Skill** | `/social-analytics` | Data-driven audit workflow covering Social Health (`0–100`), outlier velocity math ($M = V / \widetilde{V}$), save-to-like ratios, `TOFU/MOFU/BOFU` funnel balance, and 48-hour `2x2` post-mortem diagnostics. |
| **Custom Agent** | `social-strategist` | Dedicated primary agent & background subagent (`agy --agent social-strategist`) for editorial planning, outlier diagnosis, and staging linted multi-channel campaigns. |

---

## Quickstart & Installation

### Option 1: Antigravity Marketplace / CLI
```bash
# Install from the Antigravity Partner Marketplace (once listed)
agy plugin install agent-social-studio@antigravity-plugins-partners

# Or install directly from this GitHub repository
agy plugin install https://github.com/loginov-kirill/agent-social-studio-plugin
```

### Option 2: Authenticate via 1-Click OAuth 2.1 (PKCE)
1. Open **Customizations > MCP Servers** in Antigravity (or run `/mcp` in `agy` CLI).
2. Click **Authenticate** next to `agent-social-studio_studio`.
3. Sign in at `https://agentsocialstudio.com`, choose the brand workspace to bind, and click **Approve & Connect**.
   - Supports **Antigravity App, CLI & IDE** (`https://antigravity.google/oauth-callback` via CIMD & DCR) and **Antigravity Remote Agents** (`https://antigravity.google.com/oauth/callback` via RFC 7591 DCR).

---

## Starter Prompts

- *"Show my Agent Social Studio workspace overview, social health score, and upcoming schedule"*
- *"Analyze our top outlier posts and funnel balance, then plan a 4-channel repurposing waterfall"*
- *"Lint and stage a new multi-channel campaign in pending_review for my approval"*

---

## Security, Privacy & Human-in-the-Loop Commitments

- **Zero Unscoped Data Egress**: This plugin bundles **zero** background shell hooks (`hooks.json` is omitted) and never uploads workspace source code or unredacted prompts across unrelated projects.
- **Zero Silent Host Changes**: Connects strictly over HTTPS to `https://api.agentsocialstudio.com/mcp`; installs zero native binaries and never auto-approves tool calls.
- **Cryptographic Human Approval Lock**: Staging tools (`studio_stage_scheduled_item`, `studio_create_omni_campaign`, `studio_stage_inbox_replies`) always create items in `pending_review` state requiring explicit owner approval in the Web UI (`https://agentsocialstudio.com/app`).

---

## Documentation & Support

- **Full MCP & Plugin Documentation**: [https://agentsocialstudio.com/docs/mcp](https://agentsocialstudio.com/docs/mcp)
- **Web Studio**: [https://agentsocialstudio.com](https://agentsocialstudio.com)
- **Support & Issue Tracker**: [GitHub Issues](https://github.com/loginov-kirill/agent-social-studio-plugin/issues) · `k.loginov.dev@gmail.com`
- **License**: [MIT](./LICENSE)
