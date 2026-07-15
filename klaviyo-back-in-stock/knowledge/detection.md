# Detect existing back-in-stock surfaces BEFORE building

Analyzer: run this sweep first and put the findings in the plan. Many stores already have a back-in-stock experience; adding a second one is the most common failure mode of this integration.

## What to search the theme for

Search all of `layout/`, `sections/`, `snippets/`, `blocks/`, `assets/`, and `config/settings_data.json` for:

1. **Existing Klaviyo BIS markup**: `klaviyo-bis-trigger`, `klaviyo-form-` (embedded form divs), `BISPopUp`, `catalog.$backInStock`.
2. **Legacy Klaviyo loaders and APIs**: `klaviyo_subscribe.js`, `window._learnq`, `_learnq.push`, `klaviyo.init`, any hardcoded `static.klaviyo.com` or `klaviyo.com/media/js` `<script>` tags. These are legacy: the only supported loader is the Klaviyo App Embed, and the modern API object is `window.klaviyo`.
3. **Native theme notify forms**: product sections/blocks that render an email field when sold out — including the **Availability-metafield "Notify me" pattern** (a metafield-driven block that shows a notify form when availability is set to `oos`). Horizon-family themes may ship one.
4. **Third-party BIS apps** (commonly seen on real storefronts): `backinstock.useamp.com` / Back In Stock app extension paths (`back-in-stock-*`), `app.restockrocket.io` (Restock Rocket), or similar app-block/app-embed entries in `settings_data.json`.
5. **Klaviyo auto-injected placement**: Klaviyo's Shopify app can auto-inject the BIS button on supported themes. If the app embed config indicates auto-inject is on, a manually placed trigger will DUPLICATE it.

## What to do with the findings

- **An existing surface already satisfies the task** (e.g. a native notify-me block that is enabled, or Klaviyo auto-inject already renders the button): do NOT build a parallel implementation. Plan a **config-only** outcome — state which existing surface covers it and what settings (if any) to flip — and report it. This outcome is a success, not a failure.
- **A legacy or broken implementation exists** (legacy loader, `_learnq` snippet, duplicate form divs, a daisy-chained third-party app the task says to replace): plan a **consolidation** — remove the legacy pieces you replace, end with exactly one back-in-stock experience on the page. Never leave two loaders or two signup surfaces live.
- **A native theme notify form exists but the task explicitly wants Klaviyo**: disable/bypass the native form for the affected products and say so in the plan ("use the Klaviyo form, NOT the theme's native notify block") — do not render both.
- **Nothing found**: proceed with a clean implementation per the implementation knowledge.
