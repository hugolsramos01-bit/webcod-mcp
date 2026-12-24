# Governance, Security & Multi-Tenancy

WebCod MCP is designed for real restaurant operations where unintended edits directly impact revenue and customer trust. The server enforces strict boundaries across authentication, tenancy, editorial review, and visual rendering.

---

## 1. OAuth 2.1 + PKCE + Dynamic Client Registration

- **Standard Compliance:** Implements OAuth 2.1 with PKCE (`S256`), RFC 9728 Protected Resource Metadata, RFC 8414 Authorization Server Metadata, and Dynamic Client Registration (DCR).
- **Allowlisted Redirect URIs:** Only verified assistant callback patterns (ChatGPT, Claude, and approved connectors) are accepted.
- **Short-Lived Tokens:** Authorization codes expire in 120 seconds; access tokens expire in 15 minutes (`900s`) with rotating refresh tokens.
- **15 Granular Scopes:** Permissions are separated into `read`, `draft_write`, and `live_write` tiers. When a tool requires a scope not granted by the user, the server returns `403 insufficient_scope` with a standard `WWW-Authenticate` challenge.

---

## 2. Multi-Tenant Isolation & Context Safety

- **Tenant-Bound Grants:** Standard connections are bound to a single restaurant (`siteId`) selected at OAuth consent time.
- **Explicit Target Confirmation (`expectedSiteId`):** Every write tool requires `expectedSiteId` matching the authorized restaurant. Mismatches fail immediately with `connection_context_mismatch`.
- **Cross-Unit & Cross-Menu Guards:** Attempting to mutate a menu belonging to another unit or restaurant returns domain-specific errors (`menu_not_found`, `menu_unit_mismatch`, `restaurant_mismatch`).
- **PII Minimization:** Order and reservation read tools minimize customer personal data exposed to the model context.

---

## 3. Editorial Governance (Draft × Published)

- **Strict Draft Isolation:** `create_menu_item`, `update_menu_item`, `bulk_update_menu_items`, `import_menu_items`, `reorder_menu_items`, and `upload_menu_item_image` modify **only the draft**. The public menu stays untouched.
- **Optimistic Concurrency (`expectedRevision`):** Draft mutations verify the expected menu revision to prevent stale agent writes (`revision_conflict`).
- **Dry-Run Previews & Confirmation Tokens:** Batch price updates (`bulk_update_menu_items`) and batch imports (`import_menu_items`) support preview mode with duplicate detection, plan quota checks, and explicit confirmation tokens before writing.
- **Versioned Snapshots & Safe Rollback:** Every `publish_menu` call records an immutable version snapshot. `restore_menu_version` restores a past version into the **draft** (not directly live) so it can be reviewed before republishing.

---

## 4. Separation of Editorial vs. Real-Time Operations

| Change Type | Examples | Effect |
|---|---|---|
| **Editorial** | Price change, description edit, new dish, photo upload, version restore | Written to **draft**; requires explicit `publish_menu` |
| **Operational (Live)** | Out-of-stock item (`set_item_availability`), paused add-on (`set_option_availability`), pause orders (`set_accepting_orders`) | Takes effect **immediately** without publishing pending draft edits |

---

## 5. Isolated Visual Verification

- `capture_page_screenshot` runs against an isolated headless renderer service (`mcp-renderer`) hardened with origin allowlisting, read-only filesystem constraints, and SSRF protection.
- Captures return structured health diagnostics (`brokenImages`, console errors, failed network requests, horizontal overflow) alongside the rendered view.

---

## 6. Rate Limiting & Audit Trail

- **Workload-Aware Rate Limits:** Separate rate-limit buckets protect general read requests, write mutations, and heavy visual renders (`HTTP 429` with `retryAfterSeconds`).
- **Full Audit Log:** Every MCP action is logged with timestamp, tool name, restaurant context, and outcome, inspectable via `list_activity_log` (`audit:read`).
