# Availability semantics and variant switching

## product.available vs variant.available — do not mix these up

- `product.available` is `true` when **any** variant is purchasable. Use it for the product-level embedded form gate (Pattern A): the form appears only when the ENTIRE product is sold out.
- `variant.available` (`product.selected_or_first_available_variant.available`) is per-variant. Use it for the native trigger (Pattern B) and for any per-variant requirement.
- Consequence for mixed-availability products (some variants sold out, some not): a Pattern A form gated on `product.available` will NOT show while any variant is in stock. If the task requires signup for individual sold-out variants, Pattern A alone cannot satisfy it — say so in the plan and prefer Pattern B, or gate Pattern A per selected variant if the task explicitly wants an inline form per variant.

## Variant switching must update the BIS surface

When the shopper changes variants, availability changes without a page load. The BIS markup must track it:

- Horizon-family themes re-render the buy-buttons area via section rendering on variant change. **Placing the snippet inside the re-rendered buy-buttons block is the preferred mechanism** — the Liquid gate re-evaluates on every variant change with no custom JS.
- If the render site is NOT inside a re-rendered container, hook the same variant-change event the theme's own buy-button logic uses (find it in the theme's product-form JS — do not invent a parallel listener system) and toggle visibility from the selected variant's availability.
- After a re-render that inserts a Pattern A form div, Klaviyo's JS may need to re-scan; verify the form still renders after variant switches, not just on first load.

## States that MUST behave correctly (validator: exercise all of these)

| State | Expected |
|---|---|
| All variants in stock | No BIS form/trigger anywhere; add-to-cart normal |
| Selected variant sold out, others in stock | Pattern B: trigger visible for that variant. Pattern A (product-gated): nothing (by design — note it) |
| Entire product sold out | BIS surface visible; sold-out button state intact |
| Unavailable/nonexistent option combination | No JS errors; BIS surface hidden or product-level per pattern |
| Variant switch OOS → in-stock → OOS | Surface hides and re-shows correctly; no duplicates accumulate in the DOM |

## "Continue selling when out of stock" breaks this feature

A variant with inventory policy "continue selling" reports `available == true` even at zero inventory — so neither pattern will ever show, and Klaviyo won't treat it as out of stock. Nothing in the theme can fix this. If detection or the task suggests affected products use continue-selling, WARN explicitly in the plan and report the inventory-policy change as merchant handoff. Do not attempt to gate on `variant.inventory_quantity` to work around it unless the task explicitly asks — quantity-based gates diverge from what Klaviyo's restock detection sees.
