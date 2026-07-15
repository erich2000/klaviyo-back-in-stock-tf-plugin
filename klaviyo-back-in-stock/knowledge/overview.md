# Klaviyo Back-in-Stock — overview and pattern choice

This plugin covers ONE feature: letting a shopper sign up on a product page to be notified when an out-of-stock product (or variant) restocks, via Klaviyo.

## Hard prerequisite

Klaviyo's onsite JavaScript must load through the **Klaviyo Shopify App Embed** (Theme settings → App embeds → Klaviyo). The embed loads `klaviyo.js` with the store's company ID.

- NEVER hardcode a Klaviyo loader `<script>` URL in the theme. Loader URLs go stale and duplicate the app embed.
- If you cannot confirm the app embed is enabled, still implement the markup, and report "enable the Klaviyo app embed" as a merchant handoff step (see merchant-handoff knowledge).

## Two supported placement patterns — they are NOT interchangeable

| | Pattern A: Embedded signup form | Pattern B: Native BIS trigger |
|---|---|---|
| Markup | `<div class="klaviyo-form-XXXXXX"></div>` | `<button class="klaviyo-bis-trigger">…</button>` |
| Renders | Form **in-page**, inline in the PDP | Button that opens Klaviyo's **modal** |
| Granularity | Product-level (form doesn't know the variant) | **Variant-level** — subscribes to the selected variant |
| Feeds | A Klaviyo list/segment + whatever custom Flow the merchant built on it | Klaviyo's native "Subscribed to Back in Stock" metric and its automatic restock Flow |
| Form/ID source | A published **embed-type** Klaviyo signup form; the merchant owns its ID | No form ID needed; requires Back in Stock enabled in the Klaviyo Shopify integration |

## Decision rule (follow in order)

1. Task asks for an **in-page / inline / embedded form**, or says "not a popup", or supplies a `klaviyo-form-` ID → **Pattern A**.
2. Task asks for Klaviyo's **native Back-in-Stock** experience, variant-level restock notifications, or the "Notify me when available" button, and a modal is acceptable → **Pattern B** (supported custom placement per Klaviyo: https://help.klaviyo.com/hc/en-us/articles/38767539287323).
3. Task is ambiguous → default to **Pattern A** if a form ID is available (store settings or task), otherwise Pattern B, and state the choice and why in the plan.

Implement exactly ONE pattern per product page. Never both.

## Scope guardrails

- This plugin does not create Klaviyo forms, Flows, lists, or consent settings, and does not change Shopify inventory policy. Those are merchant-side; report them as handoff items.
- Do not engage this knowledge for generic newsletter signups, popups, or Klaviyo email/SMS work.
