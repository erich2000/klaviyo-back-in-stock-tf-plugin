# Project Name
klaviyo-bis-test-02-legacy

# Store
erich2000.myshopify.com

# Theme Base
Horizon

# Task

This theme has a legacy Klaviyo back-in-stock setup (seed before running: a hardcoded
`<script src="//www.klaviyo.com/media/js/public/klaviyo_subscribe.js"></script>` in `layout/theme.liquid`
plus a `window._learnq`-based subscribe snippet in the product template).

Replace it with a current Klaviyo Back-in-Stock implementation:

- Remove the legacy loader script and `_learnq` snippet.
- Add Klaviyo's supported native Back-in-Stock trigger (`klaviyo-bis-trigger`) in the buy-buttons area, visible only when the selected variant is out of stock.
- Rely on the Klaviyo App Embed for onsite JS — no hardcoded loader URLs may remain.

# Acceptance Criteria

- No references to `klaviyo_subscribe.js` or `_learnq` remain anywhere in the theme.
- Exactly one back-in-stock trigger renders per product page, only for out-of-stock variants, keyboard accessible, styled as a theme button.
- Variant switching shows/hides the trigger correctly with no JS errors.
