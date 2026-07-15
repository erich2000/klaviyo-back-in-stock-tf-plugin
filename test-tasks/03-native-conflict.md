# Project Name
klaviyo-bis-test-03-native

# Store
erich2000.myshopify.com

# Theme Base
Horizon

# Task

This theme already renders a native "notify me when available" email form on sold-out products
(seed before running: enable/add the theme's native notify block, or a metafield-driven
Availability "Notify me" block, on the product template). The store also has multi-variant
products with mixed availability.

Move back-in-stock signup to Klaviyo:

- Use the in-page Klaviyo embed form with ID `klaviyo-form-TEST03` (replace with the dev store's real form ID before running) for out-of-stock products.
- The theme's native notify form must NOT appear alongside it — one signup surface only.
- Handle mixed-availability products correctly and state explicitly in the plan how product-level gating behaves when only some variants are sold out.

# Acceptance Criteria

- Fully sold-out PDP: Klaviyo form renders inline; native notify form is gone/disabled.
- Mixed-availability PDP: behavior matches what the plan states (no surprise double-forms, no form on in-stock selections), correct transitions when switching variants, no JS errors.
- The run's plan documents the detected native form and the override decision.
