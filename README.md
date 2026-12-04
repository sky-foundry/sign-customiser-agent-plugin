# Sign Customiser agent plugin

Connects an AI agent to a [Sign Customiser](https://www.signcustomiser.com/) Store through the hosted Sign Customiser MCP server.

Sign Customiser is the platform sign makers use to sell custom signs online: LED neon, channel letters, cut-out metal, stencil, lightbox and wooden signs. With this plugin, an agent can read and manage a Store's customisers, option families, pricing, products, orders and quotes, and start AI sign designs. Every call is limited to the one Store the merchant authorises.

- MCP endpoint: `https://mcp.signcustomiser.com` (Streamable HTTP)
- Overview: https://www.signcustomiser.com/mcp/
- Tool reference: https://www.signcustomiser.com/help/mcp/
- Support: https://www.signcustomiser.com/help/mcp/ or support@signcustomiser.com

## Contents

- `plugin.json` — the plugin manifest ([Agent Plugins](https://agent-plugins.org) 1.0.0)
- `mcp.json` — the hosted MCP server
- `skills/sign-customiser/SKILL.md` — how an agent should use the tools
- `assets/` — the Sign Customiser icon and logo

## Authentication

The server uses OAuth 2.1 with dynamic client registration. No credentials belong in these files.

1. Install the plugin and choose **Sign in** on the Sign Customiser server.
2. If you are already signed in to Sign Customiser at `web.signcustomiser.com` in the same browser, you go straight to the consent screen.
3. Otherwise you are asked for a connection code. In the Sign Customiser admin (Universal, or the Sign Customiser app in Shopify admin), open **MCP Server**, generate a code and enter it.
4. Approve the scopes the agent may use for your Store.

You can revoke a connection at any time from **MCP Server** in the Sign Customiser admin.

## Safety

Reads and writes are separate tools. Deletions, order and product creation, order exports, order email resends, language publication and AI sign designs need explicit confirmation and take an idempotency key. Most writes support a validation-only dry run.

## Licence and terms

Use of the Sign Customiser service is governed by the [Terms of Service](https://www.signcustomiser.com/terms-of-service/) and [Privacy Policy](https://www.signcustomiser.com/privacy-policy/). © Sky Foundry Pty Ltd.
