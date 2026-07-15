# Gotchas — real failure modes to prevent

## Duplication (the #1 failure mode)

- **Two loaders**: a hardcoded `klaviyo.js`/`klaviyo_subscribe.js` script plus the App Embed. Remove hardcoded loaders; the App Embed is the only loader.
- **Auto-inject + manual trigger**: Klaviyo's app auto-inject placement plus a hand-placed `klaviyo-bis-trigger` = two buttons. Detection knowledge tells you how to spot auto-inject; pick one.
- **Native theme notify form + Klaviyo form**: two email fields for the same purpose. Disable the one the task doesn't want and state the override in the plan.
- **Form div rendered from multiple places**: theme sections can render the same snippet from featured-product sections, quick-view drawers, and the PDP. Confirm the snippet renders once per product context; quick-view/featured-product duplication is easy to miss.

## Legacy initialization

`window._learnq`, `klaviyo.init()`, `klaviyo_subscribe.js` are legacy. Mixing them with the modern App Embed causes double-registration and intermittent form failures. When touching a theme that has them, consolidate to the App Embed + modern `window.klaviyo` API — remove the legacy pieces you're replacing (per detection knowledge), don't build on top of them.

## Graceful failure

Klaviyo's JS can be blocked (ad blockers, consent managers) or the account misconfigured. The page must degrade cleanly:

- Pattern A: an empty div — acceptable, but do not reserve large fixed vertical space for the form; let it size to content so a blocked form leaves no hole.
- Pattern B: a trigger whose click does nothing is worse than no trigger. Keep it `hidden` until it is actually needed; nothing in the buy flow may depend on Klaviyo JS having loaded.
- No JavaScript errors in the console in any state, including when Klaviyo never loads.

## Accessibility

- The Pattern B trigger must be a real `<button type="button">` (not a styled `<a href="#">`), keyboard reachable and operable, with a visible focus state matching the theme's focus styles.
- The rendered Klaviyo form's inputs come from Klaviyo, but the surrounding placement must not trap focus or hide the form from screen readers (`display:none` toggling is fine; `aria-hidden` on a visible form is not).
- Announce nothing automatically; the surface appears through normal DOM rendering.

## Styling

- Reuse the theme's button classes and spacing variables; the BIS surface should look native to the PDP, not like an injected widget.
- Verify at mobile widths: the embedded form must not overflow the buy-buttons column or push the add-to-cart button out of the initial viewport.
- Klaviyo embedded forms bring their own inline styles; scope any CSS overrides to the wrapper class (`.product-bis-form`) — never global `form`/`input` selectors.
