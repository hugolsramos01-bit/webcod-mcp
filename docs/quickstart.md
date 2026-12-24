# Quickstart

Connect **WebCod MCP** to your AI assistant in under 2 minutes. No local binaries, API keys, or npm packages are required — authentication uses OAuth 2.1 directly against your WebCod account.

---

## Prerequisites

- A WebCod restaurant account ([create a free account](https://www.webcod.com.br/cadastro)).
- An MCP-compatible client supporting **Streamable HTTP** and **OAuth 2.1** (such as ChatGPT or Claude).

---

## Connection Details

| Field | Value |
|---|---|
| **MCP Server URL** | `https://www.webcod.com.br/mcp` |
| **Transport** | Streamable HTTP |
| **Auth Method** | OAuth 2.1 (PKCE + Dynamic Client Registration) |
| **Authorization Endpoint** | `https://www.webcod.com.br/oauth/authorize` |
| **Token Endpoint** | `https://www.webcod.com.br/oauth/token` |
| **DCR Endpoint** | `https://www.webcod.com.br/oauth/register` |

---

## Connecting in ChatGPT / Claude

1. Open your assistant's **Connectors / MCP Integrations** settings.
2. Add a remote MCP server using the URL:
   ```text
   https://www.webcod.com.br/mcp
   ```
3. Click **Connect** to open the WebCod OAuth 2.1 consent screen.
4. Sign in with your WebCod account, select the target restaurant, and choose which permission scopes to grant (for example, read-only first, or draft editing + publishing).
5. Approve the connection and return to your chat.

> You can start with **read-only** scopes (`business:read`, `menu:read`) and expand permissions later as needed.

---

## Example Prompts to Try First

### 1. Inspect Your Connected Restaurant (Read-Only)
> "Check my connected WebCod restaurant, list its units and menus, and tell me if there are any pending draft changes."

### 2. Simulate a Batch Price Adjustment (Safe Dry-Run)
> "Simulate a 10% price increase on all items in the Cafés category. Show me the before/after preview without applying it yet."

### 3. Review Visual Differences Before Publishing (MCP Apps)
> "Compare my draft menu with the published menu visually and capture a mobile preview of the storefront."

### 4. Operational Real-Time Update
> "Mark Espresso Duplo as temporarily unavailable on the live menu without touching any pending draft edits."

### 5. Analytics & Funnel Check
> "Show me the last 7 days of menu views, order conversion funnel, and top-performing items."

---

## Need Help?

Visit [https://www.webcod.com.br/suporte](https://www.webcod.com.br/suporte) for onboarding help or account support.
