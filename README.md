# WebCod MCP

> Official documentation and MCP Registry manifest for the **WebCod** remote Model Context Protocol (MCP) server.

[Ler em Português (PT-BR)](./README.pt-BR.md) · [WebCod Platform](https://www.webcod.com.br) · [Tool Catalog (46)](./docs/tools.md) · [Quickstart](./docs/quickstart.md) · [Governance & Security](./docs/governance-and-security.md)

---

## Overview

**WebCod** ([webcod.com.br](https://www.webcod.com.br)) is a multi-tenant restaurant platform for digital menus, commission-free WhatsApp orders, table reservations, TV menus, and multi-unit operations.

The **WebCod MCP Server** exposes this platform natively to AI assistants (ChatGPT, Claude, and compatible Streamable HTTP MCP clients) so restaurant teams can manage menus, photos, prices, schedules, orders, and reservations through conversation — **with real editorial governance, OAuth 2.1 permissions, and live visual verification**.

| Attribute | Value |
|---|---|
| **Remote Endpoint** | `https://www.webcod.com.br/mcp` |
| **Transport** | Streamable HTTP |
| **Authentication** | OAuth 2.1 + PKCE + Dynamic Client Registration (DCR) |
| **Tools** | 46 tools across menus, media, visual previews, operations, promotions, orders, reservations, analytics, and audit |
| **OAuth Scopes** | 15 granular scopes (`read`, `draft_write`, `live_write`) |
| **MCP Apps Widgets** | 3 interactive UI resources (`webcod-menu-viewer`, `webcod-import-preview`, `webcod-media-viewer`) |
| **Registry Name** | `br.com.webcod/webcod` |

---

## Why WebCod MCP Is Different

Most MCP servers are thin CRUD wrappers. WebCod MCP separates **editorial changes** from **live restaurant operations** so an AI agent never silently breaks a live menu:

```mermaid
flowchart LR
    A["Natural Language Request"] --> B["Context & Revision Check\n(expectedSiteId + expectedRevision)"]
    B --> C["Dry-Run Preview\n(Bulk Price / Import / Diff)"]
    C --> D["Draft Mutation\n(Public Menu Unchanged)"]
    D --> E["Visual Verification\n(MCP Apps + Real Mobile Capture)"]
    E --> F["Explicit Publish\n(Versioned Snapshot + Rollback)"]
```

- **Draft vs. Published Governance:** Item edits, price updates, bulk adjustments, batch imports, and photo uploads happen strictly in the draft. Nothing goes live until reviewed via diff/visual preview and explicitly published.
- **Real Visual Verification (MCP Apps + Isolated Renderer):** Inspect product photos (`get_item_media`), render interactive draft vs. published comparisons (`render_webcod_view`), and capture real mobile/TV screenshots (`capture_page_screenshot`) with automated diagnostics (`brokenImages`, console errors, horizontal overflow).
- **Editorial vs. Real-Time Operations:** Marking an out-of-stock dish (`set_item_availability`), pausing an add-on (`set_option_availability`), or pausing incoming orders (`set_accepting_orders`) takes effect immediately without requiring a full menu publish.
- **Multi-Tenant Safety:** Every write enforces `expectedSiteId`, draft mutations enforce optimistic concurrency (`expectedRevision`), and high-impact actions use dry-run previews and confirmation tokens.

---

## Quickstart

Connect your MCP client directly to the hosted Streamable HTTP server:

```text
https://www.webcod.com.br/mcp
```

OAuth 2.1 endpoints (auto-discovered via RFC 9728 / RFC 8414 metadata):
- **Authorization:** `https://www.webcod.com.br/oauth/authorize`
- **Token:** `https://www.webcod.com.br/oauth/token`
- **Dynamic Client Registration:** `https://www.webcod.com.br/oauth/register`

See the full step-by-step setup for **ChatGPT**, **Claude**, and custom clients in [docs/quickstart.md](./docs/quickstart.md).

---

## Tool Groups (46 Tools)

| Domain | Count | Highlights |
|---|---:|---|
| Context, Multi-Unit & Audit | 7 | `get_profile`, `get_connection_context`, `list_units`, `list_menus`, `get_readiness_status`, `list_activity_log` |
| Visual Previews & Media (MCP Apps) | 4 | `render_webcod_view`, `capture_page_screenshot`, `get_item_media`, `get_menu_distribution_links` |
| Menu Reading & Versioning | 5 | `get_published_menu`, `get_menu_draft`, `search_menu_items`, `get_menu_publish_diff`, `list_menu_versions` |
| Menu Draft Editing & Import | 9 | `create_menu_item`, `update_menu_item`, `bulk_update_menu_items`, `import_menu_items`, `upload_menu_item_image` |
| Live Availability & Publishing | 5 | `set_item_availability`, `set_option_availability`, `publish_menu`, `restore_menu_version`, `set_menu_visibility` |
| Operations, Hours & Brand | 5 | `get_operations_status`, `set_accepting_orders`, `update_service_modes_or_hours`, `update_business_identity`, `update_menu_schedule` |
| Promotions | 4 | `list_promotions`, `create_promotion`, `update_promotion`, `toggle_promotion` |
| Orders & Reservations | 5 | `list_orders`, `get_order`, `update_order_status`, `list_reservations`, `update_reservation_status` |
| Analytics & Funnel | 1 | `get_analytics_summary` |
| Admin Multi-Restaurant | 1 | `list_restaurants` (admin mode) |

Explore every tool, required OAuth scope, and annotation in [docs/tools.md](./docs/tools.md).

---

## Documentation

- [Quickstart & Client Setup](./docs/quickstart.md)
- [Full Tool Catalog (46 Tools & 15 Scopes)](./docs/tools.md)
- [Governance, Security & Multi-Tenancy](./docs/governance-and-security.md)
- [MCP Registry Manifest (`server.json`)](./server.json)

---

## Links & Support

- **Platform:** [https://www.webcod.com.br](https://www.webcod.com.br)
- **Live Demo Menu:** [https://www.webcod.com.br](https://www.webcod.com.br)
- **Support:** [https://www.webcod.com.br/suporte](https://www.webcod.com.br/suporte)
- **Privacy Policy:** [https://www.webcod.com.br/privacidade](https://www.webcod.com.br/privacidade)
- **Terms of Service:** [https://www.webcod.com.br/termos](https://www.webcod.com.br/termos)

---

## Maintainer

Built and maintained by **WebCod** — architected and developed by [Hugo Ramos](https://hugoramos.dev).

> **Note:** This repository hosts public documentation and registry metadata for the remote MCP server. The WebCod SaaS platform and hosted MCP backend are proprietary software.
