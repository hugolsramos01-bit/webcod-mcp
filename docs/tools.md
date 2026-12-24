# Tool Catalog & OAuth Scopes

WebCod MCP exposes **46 tools**, **15 OAuth 2.1 scopes**, and **3 interactive MCP Apps widgets**.

---

## OAuth 2.1 Scopes (15)

| Scope | Tier | Description |
|---|---|---|
| `business:read` | Read | Read restaurant profile, units, address, hours, readiness, and plan quotas |
| `menu:read` | Read | Read published menus, drafts, versions, dietary/allergen tags, and QR/distribution links |
| `menu:write` | Draft Write | Create, update, reorder, import, and upload photos in menu drafts (never changes live menu) |
| `menu:availability` | Live Write | Pause, hide, or reactivate items and add-on options immediately on the public menu |
| `menu:publish` | Live Write | Publish drafts live, restore previous versions to draft, or toggle secondary menu visibility |
| `operations:read` | Read | Read service modes (dine-in/pickup/delivery), hours, order pause state, and menu schedules |
| `operations:write` | Live Write | Pause/resume orders, update hours/service modes/payments, brand identity, and menu schedules |
| `promotions:read` | Read | List active, scheduled, or ended promotions |
| `promotions:write` | Live Write | Create, edit, and toggle promotions within plan limits |
| `orders:read` | Read | List and inspect operational order details (PII minimized) |
| `orders:write` | Live Write | Accept, advance preparation/delivery, or decline pending orders |
| `reservations:read` | Read | List table reservations and requests for enabled units |
| `reservations:write` | Live Write | Confirm, complete, or cancel reservation requests |
| `analytics:read` | Read | Read menu views, order funnel, item rankings, and period comparisons |
| `audit:read` | Read | Inspect integration activity history and outcomes |

---

## MCP Apps Interactive Widgets (3)

| Resource Name | Used By | Purpose |
|---|---|---|
| `webcod-menu-viewer` | `render_webcod_view`, `get_readiness_status`, `get_menu_distribution_links` | Interactive visual preview comparing published vs. draft menu, publish diffs, version history, readiness, and QR links |
| `webcod-import-preview` | `import_menu_items` | Batch import preview showing new items, detected duplicates, and plan quota impact before committing to draft |
| `webcod-media-viewer` | `get_item_media` | Product photo gallery for inspecting real menu item images |

---

## Full Tool Reference (46 Tools)

### 1. Context, Multi-Unit & Audit (7)

| Tool | Required Scope | Mode | Description |
|---|---|---|---|
| `get_profile` | Authenticated | Read | Identify the authenticated account and connection profile |
| `list_restaurants` | `business:read` or `menu:read` | Read | List accessible restaurants (admin multi-restaurant mode) |
| `get_connection_context` | `business:read` or `menu:read` | Read | Identify the active restaurant, plan, capabilities, and granted scopes |
| `list_units` | `menu:read`, `business:read` | Read | List all units/branches of the restaurant |
| `list_menus` | `menu:read`, `business:read` | Read | List menus across units with status and draft/published revision info |
| `get_business_profile` | `business:read` | Read | Read business identity, contact info, address, and operational profile |
| `list_activity_log` | `audit:read` | Read | Paginated audit trail of MCP actions for the restaurant |

### 2. Readiness, Distribution & Visual Verification (5)

| Tool | Required Scope | Mode | Widget / Visual | Description |
|---|---|---|---|---|
| `get_readiness_status` | `business:read` | Read | `webcod-menu-viewer` | Check publication state, readiness blockers, and operational warnings |
| `get_menu_distribution_links` | `menu:read` | Read | `webcod-menu-viewer` | Retrieve public menu URLs, TV mode links, and QR codes per unit |
| `render_webcod_view` | `menu:read` | Read | `webcod-menu-viewer` | Render interactive published vs. draft comparison, diffs, and version history |
| `capture_page_screenshot` | `menu:read` | Read | Headless mobile/TV capture | Capture a real rendered screenshot with broken-image, console, and overflow diagnostics |
| `get_item_media` | `menu:read` | Read | `webcod-media-viewer` | Retrieve real photos of menu items for visual inspection |

### 3. Menu Reading & Versioning (5)

| Tool | Required Scope | Mode | Description |
|---|---|---|---|
| `get_published_menu` | `menu:read` | Read | Read the live published menu (`summary`, `standard`, or `full` verbosity with cursor pagination) |
| `get_menu_draft` | `menu:read` | Read | Read the current editable menu draft (`summary`, `standard`, or `full` with cursor pagination) |
| `search_menu_items` | `menu:read` | Read | Accent-insensitive search across draft items and categories |
| `get_menu_publish_diff` | `menu:read` | Read | Compare current draft against the live published snapshot |
| `list_menu_versions` | `menu:read` | Read | List saved historical menu snapshots available for inspection or restoration |

### 4. Menu Draft Editing & Batch Import (9)

> All tools in this group write **strictly to the draft** and never alter the live public menu.

| Tool | Required Scope | Mode | Description |
|---|---|---|---|
| `create_menu_item` | `menu:write` | Draft Write | Create a new dish/product in the draft |
| `update_menu_item` | `menu:write` | Draft Write | Edit price, description, category, dietary/allergen tags, options, or badges in draft |
| `discard_menu_item_draft` | `menu:write` | Draft Write | Discard pending draft changes for an item or delete an unpublished item |
| `remove_menu_item_from_draft` | `menu:write` | Draft Write | Mark an item for removal in the draft |
| `reorder_menu_items` | `menu:write` | Draft Write | Reorder items and categories in the draft |
| `create_or_duplicate_menu` | `menu:write` | Draft Write | Create a new menu or duplicate an existing menu as a draft |
| `bulk_update_menu_items` | `menu:write` | Draft Write | Dry-run and apply batch price/category/tag updates with confirmation token |
| `import_menu_items` | `menu:write` | Draft Write (`webcod-import-preview`) | Preview (with duplicate and quota checks) and import items in bulk into the draft |
| `upload_menu_item_image` | `menu:write` | Draft Write | Upload an image directly from chat and attach it to a draft menu item |

### 5. Live Availability & Publishing (5)

| Tool | Required Scope | Mode | Description |
|---|---|---|---|
| `set_item_availability` | `menu:availability` | Live Write | Pause, hide, or reactivate an item immediately on the live menu |
| `set_option_availability` | `menu:availability` | Live Write | Pause or reactivate an add-on/modifier option immediately on the live menu |
| `publish_menu` | `menu:publish` | Live Write | Publish the reviewed draft live, creating a new immutable version snapshot |
| `restore_menu_version` | `menu:publish` | Draft Write | Restore a previous published snapshot into the editable draft for review |
| `set_menu_visibility` | `menu:publish` | Live Write | Show or hide a secondary menu on the public storefront |

### 6. Operations, Hours & Brand Identity (5)

| Tool | Required Scope | Mode | Description |
|---|---|---|---|
| `get_operations_status` | `operations:read` | Read | Read unit operating status, service modes, hours, and active schedules |
| `set_accepting_orders` | `operations:write` | Live Write | Pause or resume incoming orders for a unit immediately |
| `update_service_modes_or_hours` | `operations:write` | Live Write | Update dine-in/pickup/delivery modes, payment methods, or business hours |
| `update_business_identity` | `operations:write` | Live Write | Update storefront copy, theme palette, logo, or cover image |
| `update_menu_schedule` | `operations:write` | Live Write | Configure time-based menu schedules for a unit |

### 7. Promotions (4)

| Tool | Required Scope | Mode | Description |
|---|---|---|---|
| `list_promotions` | `promotions:read` | Read | List active, scheduled, and ended promotions |
| `create_promotion` | `promotions:write` | Live Write | Create a new promotion within plan limits |
| `update_promotion` | `promotions:write` | Live Write | Edit an existing promotion |
| `toggle_promotion` | `promotions:write` | Live Write | Enable or disable a promotion |

### 8. Orders & Reservations (5)

| Tool | Required Scope | Mode | Description |
|---|---|---|---|
| `list_orders` | `orders:read` | Read | List orders filtered by unit, status, or reference |
| `get_order` | `orders:read` | Read | Inspect operational details of a specific order |
| `update_order_status` | `orders:write` | Live Write | Accept (with prep time), advance status, or decline a pending order |
| `list_reservations` | `reservations:read` | Read | List table reservation requests |
| `update_reservation_status` | `reservations:write` | Live Write | Confirm, complete, or cancel a reservation |

### 9. Analytics (1)

| Tool | Required Scope | Mode | Description |
|---|---|---|---|
| `get_analytics_summary` | `analytics:read` | Read | Retrieve menu traffic, order conversion funnel, top items, and period-over-period comparisons |
