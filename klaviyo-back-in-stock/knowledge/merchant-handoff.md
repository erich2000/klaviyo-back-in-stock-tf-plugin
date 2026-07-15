# Merchant handoff — never do these silently, never fabricate

These are Klaviyo-account-side or store-policy actions. The theme integration can be complete while the feature stays dark until a human does them. When one applies, list it explicitly in the plan/report as a handoff item with the reason — do NOT silently change settings, invent values, or mark the feature "working."

1. **Create/publish the Klaviyo signup form** (Pattern A). The form must be **embed type** and **published**. If no form ID was provided via store settings or the task, hand off: "publish an embed-type Klaviyo signup form for back-in-stock and provide its form ID." Never guess an ID.
2. **Build/verify the restock Flow.** The embedded form only collects signups; a Flow (merchant-built, or Klaviyo's native BIS flow for Pattern B) sends the actual notification. Verifying the Flow triggers on restock is account-side.
3. **Enable Back in Stock in the Klaviyo Shopify integration** (Pattern B prerequisite).
4. **Enable the Klaviyo App Embed** in theme settings if it's off. (You may note the exact toggle location; flipping merchant theme settings for a live theme is their call.)
5. **Consent settings** (email/SMS consent config on the form and list) — account-side.
6. **Inventory policy**: switching products off "continue selling when out of stock" so availability actually reports out-of-stock (see variants knowledge). This changes selling behavior — always merchant's decision.
7. **Klaviyo account configuration generally**: lists, segments, company ID, API keys. This integration never needs a private API key in the theme; if a task seems to require one, stop and flag it — that's a design smell, not a handoff item.
