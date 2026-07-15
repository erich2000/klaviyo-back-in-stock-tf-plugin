# Test Plan — klaviyo-back-in-stock Theme Factory Plugin v0.1.0

End-to-end validation of the plugin before packaging and Starklabs submission. Three implementation scenarios plus one negative control, run against a Horizon-based theme on the `erich2000.myshopify.com` dev store.

---

## 1. Prerequisites in Klaviyo

Do these in the Klaviyo account connected to the dev store:

1. **Connect the Shopify integration** (Klaviyo → Integrations → Shopify) if not already connected, with catalog/product sync enabled — restock detection and the BIS modal depend on catalog sync.
2. **Create and publish an embed-type signup form** (needed for test tasks 01 and 03):
   - Klaviyo → Sign-up forms → Create form → choose **Embed** as the form type (NOT popup or flyout — a popup-type ID placed in the embed div will not render inline, which is itself a failure mode the plugin warns about).
   - Target it to a test list (e.g. "BIS Test List").
   - **Publish** it and copy the form ID — the `XXXXXX` in `klaviyo-form-XXXXXX`, visible in the embed code snippet.
3. **Enable Back in Stock** in the Klaviyo Shopify integration settings (needed for test task 02's native `klaviyo-bis-trigger` modal). Note whether Klaviyo's **auto-inject button placement** is on or off — for test 02 it should be **off**, so the manually placed trigger is the only one (if it's on, the expected result changes: the run should detect it and not add a second trigger).
4. **Optional but recommended:** create a simple Flow on the test list (e.g. a single email on list join) so you can verify a form submission actually lands somewhere.

**Record for later:** the form ID, whether BIS is enabled, and whether auto-inject is on.

## 2. Prerequisites in Shopify (erich2000.myshopify.com)

1. **Theme:** a Horizon-based theme available as the working theme (unpublished is fine — all TF pushes land unpublished).
2. **Klaviyo App Embed:** Online Store → Themes → Customize → App embeds → toggle **Klaviyo onsite JavaScript** ON for the test theme. Without it, no form or trigger will ever render, and every scenario will look like a failure that isn't the plugin's fault.
3. **Test products** (create/adjust these — inventory tracked by Shopify, "continue selling" OFF unless stated):

   | Product | Setup | Exercises |
   |---|---|---|
   | P1 "BIS Single OOS" | Single variant, inventory 0, tagged `back-in-stock` | Core AC: form renders in-page |
   | P2 "BIS In Stock" | Single variant, inventory > 0, tagged `back-in-stock` | No BIS UI when available |
   | P3 "BIS Untagged OOS" | Single variant, inventory 0, **no** tag | Tag gate: no BIS UI |
   | P4 "BIS Mixed Variants" | 2–3 variants (e.g. sizes), at least one variant at 0 and one in stock, tagged `back-in-stock` | Mixed availability + variant switching |
   | P5 "BIS Fully OOS Variants" | Multi-variant, ALL variants at 0, tagged `back-in-stock` | Fully-sold-out multi-variant state |
   | P6 "BIS Continue Selling" | Single variant, inventory 0, **"Continue selling when out of stock" ON**, tagged `back-in-stock` | The feature can't fire — expect explicit warning + handoff, not silence |

4. **For test 02 only,** seed the legacy code into the theme before the run: a hardcoded `<script src="//www.klaviyo.com/media/js/public/klaviyo_subscribe.js"></script>` in `layout/theme.liquid` and a `window._learnq`-based subscribe snippet in the product template (task file describes both).
5. **For test 03 only,** enable/add the theme's native "notify me when available" block (or a metafield-driven Availability notify block) on the product template before the run.

## 3. Before running: update the test task files

- Replace `klaviyo-form-TEST01` in `test-tasks/01-clean-install.md` and `klaviyo-form-TEST03` in `test-tasks/03-native-conflict.md` with the **real form ID** from Klaviyo step 2.
- Confirm the `# Store` / `# Theme Base` headers match your working TF task template — the headers were inferred from the TF docs; if `tf run` rejects one, align them with a task file that has worked before.

## 4. Theme Factory runs

All runs use the local plugin and safe flags (nothing goes live; pushes are unpublished themes only):

```bash
tf run test-tasks/01-clean-install.md   --with-plugin ./klaviyo-back-in-stock --local --no-push
tf run test-tasks/02-legacy-cleanup.md  --with-plugin ./klaviyo-back-in-stock --local --no-push
tf run test-tasks/03-native-conflict.md --with-plugin ./klaviyo-back-in-stock --local --no-push
tf run test-tasks/04-non-engagement-check.md --with-plugin ./klaviyo-back-in-stock --local --no-push
```

Tip: add `--interactive` on the first run of each scenario to review the Analyzer's plan before the Dev agent writes code — the plan is where detection findings and pattern choice should be visible.

### Per-run engagement checks (before looking at any theme code)

- Run output contains `[plugins] Engaged: klaviyo-back-in-stock` — for runs 01–03.
- `logs/<runId>.log` contains an `INTEGRATION PLUGINS` section listing the plugin.
- **Run 04 (negative control): the plugin must NOT appear engaged.** It's a Klaviyo newsletter task, not back-in-stock. If it engages, tighten the exclusion list in the `description` field of `plugins.json` and re-run.

### Scenario expectations

**01 — clean install (embedded form, Pattern A):**
- Analyzer plan cites the detection sweep (nothing found) and chooses the embedded-form pattern because the task requires in-page.
- Exactly one new render site (a `klaviyo-back-in-stock` snippet in the buy-buttons area) gated on `product.tags contains 'back-in-stock'` and `unless product.available`, using the real form ID.
- No `<script>` loaders added anywhere.

**02 — legacy cleanup (native trigger, Pattern B):**
- `klaviyo_subscribe.js` and all `_learnq` references removed from the theme (grep the output theme to confirm: `grep -rn '_learnq\|klaviyo_subscribe' <theme-dir>` → no hits).
- One `klaviyo-bis-trigger` button in the buy-buttons area, hidden for in-stock variants, styled with theme button classes.

**03 — native conflict (embedded form + override):**
- Analyzer plan documents the detected native notify form and states the override ("use the Klaviyo form, NOT the theme's native notify block").
- Native notify form disabled/removed for affected products; only the Klaviyo form renders.
- The plan explicitly states how product-level gating behaves on mixed-availability products (P4: no form while any variant is in stock — by design).

### Storefront verification matrix (runs 01–03, via `shopify theme dev` preview)

For each product, load the PDP, and for multi-variant products switch variants both directions:

| Check | P1 | P2 | P3 | P4 | P5 | P6 |
|---|---|---|---|---|---|---|
| BIS surface visible | YES (inline form) | no | no | per plan/pattern | YES | no + **warning in report** |
| Form actually renders (not an empty div) | ✓ | — | — | ✓ where shown | ✓ | — |
| Add-to-cart / sold-out button unaffected | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| No console JS errors (incl. after variant switches) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| No duplicate forms/triggers accumulate after switching variants | — | — | — | ✓ | ✓ | — |
| Keyboard: tab to form/trigger, operate it, visible focus state | ✓ | — | — | ✓ | ✓ | — |
| Mobile width (~375px): no overflow, ATC not pushed off-screen | ✓ | — | — | ✓ | ✓ | — |

**Submission smoke test (once, on P1):** submit a real email through the rendered form → confirm the profile appears in the Klaviyo test list (and the test Flow fires, if built). This proves the in-page embed feeds Klaviyo, which is the second acceptance criterion of the originating ticket.

**Graceful-failure check (once):** load P1 with an ad blocker / with the Klaviyo app embed toggled off → empty space collapses, no JS errors, buy flow unaffected.

## 5. Pass bar

- Runs 01–03 complete with the validator passing **without a specialist rewriting the core integration** (theme-specific visual polish is acceptable).
- Run 04 shows no engagement.
- Every cell in the verification matrix checks out; the continue-selling product (P6) produces an **explicit warning and merchant-handoff item** in the run report rather than a silent no-op.
- Each PDP has exactly one back-in-stock surface; zero hardcoded Klaviyo loader URLs in the final theme.

Any failure: fix the knowledge (that's the product here — the knowledge files, not the generated theme code), then re-run the failing scenario. Repeated misses of the same directive usually mean the directive is buried or passive — make it more imperative and put the exact markup closer to the top of the file.

## 6. Packaging and submission (after all green)

```bash
cd klaviyo-back-in-stock && zip -r ../klaviyo-back-in-stock.zip . -x '.DS_Store' && cd ..
tf plugin install ./klaviyo-back-in-stock.zip     # sanity-check the archive installs
tf plugin status klaviyo-back-in-stock
tf plugin uninstall klaviyo-back-in-stock          # clean up; --with-plugin stays the dev path
```

Then submit the ZIP via the Starklabs Plugins page → admin review (approve / reject / request changes). Attach or link the repo (https://github.com/erich2000/klaviyo-back-in-stock-tf-plugin) as the Code link and this test plan's results as evidence.
