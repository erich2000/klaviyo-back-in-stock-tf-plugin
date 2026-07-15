# Project Name
klaviyo-bis-test-01-clean

# Store
erich2000.myshopify.com

# Theme Base
Horizon

# Task

Add a Klaviyo Back-in-Stock signup to product pages:

- On a product page for a product tagged `back-in-stock` that is out of stock, render the Klaviyo Back-in-Stock signup form **in-page (not as a popup)**, below the sold-out add-to-cart button.
- Use the existing published Klaviyo embed form with ID `klaviyo-form-TEST01` (replace with the dev store's real form ID before running).
- Products that are in stock, or not tagged `back-in-stock`, must show no back-in-stock UI at all.
- Submissions must feed the existing Klaviyo form/Flow — do not create or configure anything in Klaviyo.

# Acceptance Criteria

- Out-of-stock + tagged `back-in-stock` PDP: form renders inline, styled consistently with the theme, responsive on mobile.
- In-stock PDP and untagged PDP: no form, no trigger, no console errors.
- Exactly one back-in-stock surface on the page; no hardcoded Klaviyo loader scripts added.
