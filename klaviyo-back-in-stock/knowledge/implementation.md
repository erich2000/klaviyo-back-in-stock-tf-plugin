# Implementation — exact markup for both patterns

Create the markup in a dedicated snippet, `snippets/klaviyo-back-in-stock.liquid`, and render it from the product page's buy-buttons area (in Horizon-family themes, the buy-buttons block inside the product form / product-information section), immediately after the add-to-cart / sold-out button. Keeping it in one snippet makes the duplicate-prevention rule enforceable: the snippet is rendered from exactly ONE place.

## Pattern A — embedded signup form (in-page)

```liquid
{%- comment -%} Klaviyo Back-in-Stock embedded form (renders in-page, not a popup) {%- endcomment -%}
{%- unless product.available -%}
  <div class="klaviyo-form-XXXXXX product-bis-form"></div>
{%- endunless -%}
```

- Replace `XXXXXX` with the real form ID. Sourcing chain, in order:
  1. **Store-provided credentials** — if this plugin's `klaviyo_bis_form_id` store setting is injected into your prompt, bake that literal value in.
  2. **The task file** — a `klaviyo-form-XXXXXX` ID or "form ID: XXXXXX" given in the task.
  3. **Neither available** — implement with a clearly marked placeholder (`klaviyo-form-REPLACE_ME`), fail the acceptance criterion for a live form, and report "publish an embed-type Klaviyo signup form and supply its ID" as merchant handoff. **NEVER invent or guess a form ID.**
- The Klaviyo form must be a **published, embed-type** form. A popup/flyout-type form ID in this div will not render inline — if the rendered result is a popup, the form type is wrong (merchant-side fix; report it).
- Klaviyo's onsite JS (via the App Embed) finds the div and renders the form into it. Do not add any loader script.

### Tag scoping (only when the task specifies it)

Some tasks scope the feature to tagged products (e.g. products tagged `back-in-stock`). Then wrap:

```liquid
{%- if product.tags contains 'back-in-stock' -%}
  {%- unless product.available -%}
    <div class="klaviyo-form-XXXXXX product-bis-form"></div>
  {%- endunless -%}
{%- endif -%}
```

Use the exact tag from the task. If the task doesn't mention tag scoping, do not add a tag gate.

## Pattern B — native BIS trigger (custom placement)

Supported per Klaviyo's custom-placement guidance (https://help.klaviyo.com/hc/en-us/articles/38767539287323):

```liquid
{%- comment -%} Klaviyo native Back-in-Stock trigger — opens Klaviyo's variant-level modal {%- endcomment -%}
<button type="button" class="klaviyo-bis-trigger button" hidden>
  {{ 'products.product.notify_me_when_available' | t | default: 'Notify me when available' }}
</button>
```

- Klaviyo's onsite JS binds the click to open the BIS modal for the **currently selected variant**; the subscription feeds Klaviyo's "Subscribed to Back in Stock" metric.
- Visibility is the theme's job: show the trigger only when the selected variant is unavailable (see the variants knowledge for the show/hide logic). Render it `hidden` by default and toggle on variant state so a briefly-flashing button never appears for in-stock variants.
- Style it as a theme button (reuse the theme's existing button classes); do not invent a new design system.
- Requires Back in Stock to be enabled in the merchant's Klaviyo Shopify integration — if unconfirmed, list as merchant handoff.
- If Klaviyo auto-inject placement is active (see detection knowledge), do NOT add a manual trigger — you'd get two buttons.

## Rules that apply to both patterns

- **Exactly one** back-in-stock surface per product page. One snippet, one render site, one pattern.
- No hardcoded Klaviyo `<script>` loaders anywhere — the App Embed is the only loader.
- Use the modern `window.klaviyo` object if any JS interaction is genuinely needed; never `window._learnq` (legacy).
- Add a translation key rather than hardcoded English when the theme uses locales (it does in Horizon/Dawn); fall back gracefully if the key is absent.
- Keep styling responsive within the buy-buttons column; the form/button must not overflow on mobile widths.
