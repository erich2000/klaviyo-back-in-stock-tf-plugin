# klaviyo-back-in-stock

Knowledge-only Theme Factory integration plugin: teaches the pipeline how to implement and validate **Klaviyo Back-in-Stock signup** on Shopify product pages.

## What it covers

- **Pattern A — embedded signup form** (`klaviyo-form-XXXXXX` div): in-page, product-level, feeds a merchant-built Flow. Use when the requirement is an in-page form, not a popup.
- **Pattern B — native BIS trigger** (`klaviyo-bis-trigger`): variant-level button that opens Klaviyo's modal and feeds Klaviyo's native restock Flow.
- Detection-first workflow (existing notify forms, legacy loaders, competing BIS apps, Klaviyo auto-inject) with a config-only outcome when a surface already exists.
- OOS gating (`product.available` vs `variant.available`), tag scoping, variant switching, continue-selling warning, dedup rules, accessibility, graceful failure.
- Merchant handoff boundaries — the plugin never fabricates form IDs or touches Klaviyo account config.

## What it deliberately excludes

General Klaviyo forms/popups, email/SMS, flow building, reviews, event tracking. No `tools.ts`, no `sdk` URL, no npm deps in v1.

## Store settings

Declares one optional store setting: `klaviyo_bis_form_id` — the store's published embed-type Klaviyo form ID. When absent, knowledge falls back to a task-supplied ID, then to merchant handoff (never a fabricated ID).

## Testing

```bash
tf run test-tasks/01-clean-install.md --with-plugin ./klaviyo-back-in-stock --local --no-push
```

Confirm `[plugins] Engaged: klaviyo-back-in-stock` in the run output and the `INTEGRATION PLUGINS` section in `logs/<runId>.log`. Test tasks live in `../test-tasks/`.

## Origin

Built for a real client need: surface a Klaviyo Back-in-Stock signup in-page (not as a popup) on out-of-stock PDPs, scoped to products carrying a specific tag, feeding an existing Klaviyo form and restock Flow. Generalized because the same need recurs across Klaviyo storefronts.

## Version

0.1.0 — knowledge-only MVP. Revisit an external validation tool (MCP) only if first production runs show the validator needs live-browser checks.
