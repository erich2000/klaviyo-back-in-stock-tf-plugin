# Klaviyo Back-in-Stock — Theme Factory Plugin

A **knowledge-only Stark integration plugin** that teaches the Theme Factory pipeline how to implement and validate **Klaviyo Back-in-Stock signup** on Shopify product pages — so out-of-stock PDPs let shoppers sign up to be notified on restock, correctly, on the first pass.

- **Version:** 0.1.0 · **Kind:** `integration` · **Core API:** `^1.0.0`
- **Contributes:** knowledge + one store setting. No MCP tools, no SDK script, no npm dependencies.

---

## What problem it solves

Klaviyo Back-in-Stock on custom themes is a recurring support gap: implementations get duplicated against native notify forms, wired to legacy loaders, or built with the wrong Klaviyo mechanism for the requirement (a modal when the client asked for an in-page form). This plugin injects the domain knowledge so the pipeline's analyzer plans the right pattern, the dev agent emits the right markup, and the validator checks the states that actually break.

## How it works

When a Theme Factory task involves Klaviyo restock notifications, the LLM plugin selector reads this plugin's `description` and engages it. On engagement, every file in `knowledge/` is injected into the analyzer, dev, and validator prompts. The plugin never runs code — it shapes what the agents plan, write, and check.

```
klaviyo-back-in-stock/
  plugins.json                 # manifest — selector description, store settings
  knowledge/
    overview.md                # the two placement patterns + decision rule
    detection.md               # pre-build sweep for existing BIS surfaces
    implementation.md          # exact Liquid for both patterns, form-ID sourcing
    variants.md                # availability semantics, variant switching, states
    gotchas.md                 # duplication, legacy init, a11y, graceful failure
    merchant-handoff.md        # account-side actions to report, never perform
```

### Engagement scope

Engages for: Klaviyo Back-in-Stock / restock-notification work on product pages.
Does **not** engage for: general Klaviyo signup forms or popups, email/SMS campaigns, flow configuration, reviews, or event tracking. (A negative-control test task is included to verify this.)

## The two placement patterns

Klaviyo offers two mechanisms, and they are **not interchangeable** — picking the wrong one fails real acceptance criteria:

| | Pattern A — Embedded form | Pattern B — Native BIS trigger |
|---|---|---|
| Markup | `<div class="klaviyo-form-XXXXXX"></div>` | `<button class="klaviyo-bis-trigger">` |
| UX | Form renders **in-page**, inline on the PDP | Button opens Klaviyo's **modal** |
| Granularity | Product-level | **Variant-level** (selected variant) |
| Feeds | A Klaviyo list + merchant-built Flow | Klaviyo's native "Subscribed to Back in Stock" metric and restock Flow |
| Needs | A published **embed-type** form + its ID | Back in Stock enabled in the Klaviyo Shopify integration |

**Decision rule the analyzer follows:** task asks for in-page / "not a popup" / supplies a form ID → Pattern A. Task wants Klaviyo's native variant-level BIS and a modal is acceptable → Pattern B ([Klaviyo custom-placement guidance](https://help.klaviyo.com/hc/en-us/articles/38767539287323)). Exactly one pattern, one surface, per page.

## Detection before building

The single most common failure mode is adding a *second* back-in-stock experience. The knowledge directs a pre-build sweep for:

- Existing Klaviyo BIS markup (`klaviyo-bis-trigger`, `klaviyo-form-*`)
- Legacy loaders and APIs (`klaviyo_subscribe.js`, `window._learnq`, hardcoded `static.klaviyo.com` scripts)
- Native theme notify-me forms (including metafield-driven Availability blocks)
- Third-party BIS apps (Back In Stock, Restock Rocket, …)
- Klaviyo's auto-inject button placement

Outcomes: an existing surface that satisfies the task → a **config-only** plan (that's a success, not a failure); legacy/broken pieces → **consolidation** to exactly one implementation; nothing found → clean build.

## Key rules the knowledge enforces

1. **The Klaviyo App Embed is the only loader.** Hardcoded loader URLs go stale and duplicate the embed — never added, always removed when found.
2. **Form IDs are never fabricated.** Sourcing chain: the `klaviyo_bis_form_id` store setting → the task file → merchant handoff with a clearly marked placeholder.
3. **`product.available` ≠ `variant.available`.** Product-level gating for the embedded form, variant-level for the trigger; mixed-availability behavior is stated in the plan, not discovered in production.
4. **Variant switching must update the surface** — preferably by placing the markup inside the theme's re-rendered buy-buttons container, otherwise by hooking the theme's own variant-change event.
5. **"Continue selling when out of stock" defeats the feature** (availability never reports false). The run must warn explicitly and hand off the inventory-policy decision — never silently no-op, never gate on raw inventory quantity as a workaround.
6. **Account-side work is handoff, not automation:** creating forms/Flows, consent settings, enabling the App Embed or BIS integration, inventory policy. Reported, never silently changed.
7. **Accessibility and graceful failure:** real `<button>` triggers with theme focus styles, no reserved empty space when Klaviyo is blocked, zero console errors in every state.

## Store settings

| Key | Purpose |
|---|---|
| `klaviyo_bis_form_id` | The store's published **embed-type** Klaviyo form ID. Injected at build time from the backend Setting table; when absent, knowledge falls back to a task-supplied ID, then to merchant handoff. |

## Installation

```bash
# Development — point a run at the local directory:
tf run <task.md> --with-plugin ./klaviyo-back-in-stock

# Permanent — install the packaged zip:
tf plugin install ./klaviyo-back-in-stock.zip
```

Confirm engagement via `[plugins] Engaged: klaviyo-back-in-stock` in the run output and the `INTEGRATION PLUGINS` section in `logs/<runId>.log`.

## Testing

[`test-plan.md`](./test-plan.md) is the full procedure — Klaviyo and Shopify prerequisites, a six-product state matrix, run commands, storefront verification, and the pass bar. [`test-tasks/`](./test-tasks/) contains four ready-to-run task files:

| Task | Scenario |
|---|---|
| `01-clean-install.md` | Clean theme → in-page embedded form with tag + OOS gating |
| `02-legacy-cleanup.md` | Seeded legacy loader/`_learnq` → consolidation to one native trigger |
| `03-native-conflict.md` | Native notify form + mixed variants → detection and explicit override |
| `04-non-engagement-check.md` | Negative control: Klaviyo *newsletter* task must not engage the plugin |

## Limitations (v0.1.0)

- Knowledge-only: no external validation tool; the validator works from injected criteria plus the pipeline's standard checks. An MCP-based live-storefront check is a possible later version if production runs show the need.
- Pattern A is product-level by design; per-variant inline forms are out of scope (use Pattern B for variant-level).
- The plugin cannot make the feature work on stores using "continue selling when out of stock" — it can only warn.

## Repository layout

```
klaviyo-back-in-stock/   # the plugin (this is what gets zipped and submitted)
test-tasks/              # four TF task files for validation
test-plan.md             # end-to-end test procedure
assets/                  # plugin icon
```
