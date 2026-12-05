# Whop Checkout Guide — Sarah Miller website

Last updated: **2026-12-05**. Live checkout: **https://yumwithsarah.com/checkout/** (production, real charges since 2026-11-18).

## 1. Overview

- The checkout is an on-site page (`public/checkout/`) that embeds **Whop Elements** (Whop's embeddable checkout). Whop processes the payment, sends the receipt, creates the buyer's Whop account and delivers the PDFs. The site never handles card data and needs **no API key** in the browser.
- The main product is always in the order. The two add-ons (order bumps) are independent, optional checkboxes, **unchecked by default**.
- All four combinations are paid in **one transaction** containing one line per product.

| Selection | USD subtotal |
|---|---|
| Main only | **$24.97** |
| Main + 50 Breakfasts & Snacks | **$34.94** |
| Main + 30 Christmas Desserts to Share | **$29.94** |
| All three | **$39.91** |

## 2. Files

| File | Role |
|---|---|
| `public/checkout/index.html` | Page markup: product recap with struck reference price, 4-photo "taste" rail (carousel on mobile), the two add-on cards (`#cb-breakfasts`, `#cb-christmas`), order summary (`#co-lines`, `#co-total`), Whop mount (`#checkout-mount`), status/notice lines (`#co-status`, `#co-notice`), reassurance box, FAQ, hidden sandbox banner (`#co-env`), `?qa=1` log panel (`#co-qa`, `#log`). Loads `/checkout/config.js`, then `https://cdn.whop.com/elements/amber/elements.js` (with the `data-whop-elements` attribute), then `/checkout/checkout.js`. `noindex`. |
| `public/checkout/config.js` | **Plan IDs, display prices, product titles, environment, return path.** |
| `public/checkout/checkout.js` | Integration logic (below). |
| `public/checkout/checkout.css` | Checkout styles (scoped `.checkout-page` / `.co-*`), mobile-first; desktop grid from 900 px. |
| `public/checkout/assets/` | Add-on cover images. |
| `public/success.html` | Fallback return page (`noindex`), see §5. |

## 3. Configuration and Plan IDs

`public/checkout/config.js` (public file; never add keys or tokens):

```js
window.CHECKOUT_TEST = {
  ENVIRONMENT: "production",
  PRODUCTS: {
    main:       { title: "200 Delicious Recipes",          price: 24.97, planId: "plan_HUqKSzBbl524N" },
    breakfasts: { title: "50 Breakfasts & Snacks",         price: 9.97,  planId: "plan_JXhV2GKmRAa29" },
    christmas:  { title: "30 Christmas Desserts to Share", price: 4.97,  planId: "plan_4o4IJxtku7ETL" }
  },
  RETURN_PATH: "/success.html"
};
```

- `planId`: the Whop plan that is charged. **The amount charged is the plan's price in Whop**, not `price`.
- `price`: display only (order summary, computed in integer cents). Must match the Whop plan.
- `title`: shown in the order summary.
- `ENVIRONMENT`: `"production"` (real) or `"sandbox"` (sandbox.whop.com; shows the red "SANDBOX / TEST CHECKOUT" banner). Plan IDs are environment-specific: sandbox IDs only work with `"sandbox"`.
- The global name `CHECKOUT_TEST` is historical (it started as a test harness). It is used in production; rename only together with `checkout.js`.

### All Plan IDs (Plan IDs are public identifiers, not secrets)

| Set | Main | Breakfasts | Christmas | Where |
|---|---|---|---|---|
| **Production (official, live)** | `plan_HUqKSzBbl524N` ($24.97) | `plan_JXhV2GKmRAa29` ($9.97) | `plan_4o4IJxtku7ETL` ($4.97) | `public/checkout/config.js` |
| Sandbox (sandbox.whop.com) | `plan_wOUJTHkfpCmp6` | `plan_ROrOMB7Kn32RX` | `plan_JYf8I6gAgt7jc` | comment in `public/checkout/config.js`; `checkout-test/config.js` (local) |
| Reduced-price live test (hidden, real) | `plan_kw21fsInK8tlN` ($1.50) | `plan_N1VQiuN7uNgcD` ($1.25) | `plan_3thwVRsKKzFQV` ($1.00) | local backup only: `_backup/checkout-validated-2026-11-18/public/checkout-live-test/config.js` |

Production checkout URLs (Whop-hosted, not used by the site): `https://whop.com/checkout/<planId>`.

**Whop requirement:** every plan combined in one checkout must use **the same payment-method configuration**. Otherwise Whop refuses multi-item checkouts with `CHECKOUT_REQUEST_REFUSED / multi_item_payment_configuration_mismatch`. When creating or editing plans, give all three identical payment methods.

## 4. How `checkout.js` works (do not rewrite; it is validated)

1. Reads `window.CHECKOUT_TEST`. Shows the banner only when `ENVIRONMENT === "sandbox"`.
2. `selectedKeys()` → `["main"]` plus `"breakfasts"` / `"christmas"` for each checked box.
3. On load and on every checkbox `change`:
   - `renderSummary(keys)` updates the summary lines and USD subtotal immediately (cents arithmetic).
   - The current Whop instance is destroyed **immediately** (`handle.destroy()`), so a stale selection can never be paid.
   - After a 250 ms debounce, `mountCheckout()` creates a new one:
     ```js
     whop = WhopElements({ environment: C.ENVIRONMENT });          // created once
     handle = whop.checkout.create({
       items: keys.map(k => ({ plan: P[k].planId, quantity: 1 })), // main first
       returnUrl: location.origin + C.RETURN_PATH,
       metadata: { test: "sarah-miller-checkout-test", selection: "main+breakfasts" }, // historical label
       onComplete, onLoadingChange
     });
     handle.create("checkout", { onLoaderStart, onReady, onError }).mount("#checkout-mount");
     ```
   - A sequence counter (`seq`) ignores callbacks from destroyed instances.
4. Guards: a placeholder/empty Plan ID disables the checkout with a notice; if the Whop script is blocked, a notice asks the buyer to reload; `onError` shows "We couldn't load the secure checkout…" (with `?qa=1` the raw Whop error is logged).
5. `pageshow` (back/forward cache) rebuilds the order from the real checkbox state.
6. `onComplete` is only logged. The script never decides that a payment succeeded.

## 5. What the buyer sees after paying

Observed on 2026-11-18 in production (card payment):
1. Whop's own page `whop.com/checkout/return/?session=chs_…` → "Payment completed", asks for a **6-digit code sent to the buyer's e-mail** to finish account setup.
2. After the code: `whop.com/sarahmiller/?receipt_id=pay_…&payment_id=pay_…&checkout_status=success&status=success&state_id=chs_…` (Whop community page; products in the left sidebar).
3. The receipt e-mail is sent by Whop.

So the buyer normally does **not** land on the site's `success.html`. It remains the `returnUrl` for redirect-based payment methods. Its behavior: neutral text by default ("We couldn't confirm a completed payment from this page…"); with `?status=success` it shows "Thank you!" but explicitly says that **the Whop e-mail and account confirm the purchase, not this page** (a URL parameter is editable by anyone). Keep it that way.

## 6. Testing the checkout

### 6.1 Non-payment test (do this after every checkout-related change)
1. Open `/checkout?qa=1` (locally or live). The QA log appears at the bottom.
2. Confirm: no red banner in production; both add-ons unchecked; main price block shows ~~$35.67~~ 30% OFF $24.97 USD.
3. Toggle the four combinations; for each, wait ~4 s and check: summary subtotal (table in §1), the log line `Creating checkout, items=[…]` lists exactly the expected Plan IDs, `checkout ready` appears, no `ELEMENT ERROR`, and no notice above the form.
4. Scroll inside the Whop form: line items and total (possibly in local currency) must match. Example seen with all three for a Brazilian buyer: R$153.52 + R$61.30 + R$30.56 = R$245.38.
5. **Never submit a payment** during routine tests.

### 6.2 Real payment test (only with the owner's approval; the owner pays with their own card)
Procedure used successfully on 2026-11-18:
1. In Whop, create **hidden, one-time** plans with reduced prices for the same three products, with the same payment-method configuration as the official plans.
2. Restore the isolated route from `_backup/checkout-validated-2026-11-18/public/checkout-live-test/` into `public/checkout-live-test/`, put the test Plan IDs in its `config.js`, and add matching routes to `server.mjs` if testing locally (the backup's `server.mjs` and `netlify.toml` show the extra lines: noindex + `no-cache` headers). It is not linked from the site; `noindex` is not access protection.
3. Deploy, let the owner buy, verify in Whop: payment succeeded, amount and fees, all line items, receipt e-mail, product access for every product, no recurring subscription.
4. **Remove the test route** from `public/` (and its `netlify.toml`/`server.mjs` lines), deploy, confirm it returns 404. Optionally refund the test payments in Whop.

Results of the 2026-11-18 live test (all three products, $3.75 → R$23.05 charged; Whop fees $0.70; net $3.05): payment succeeded, all three products in the payment details and in the buyer's Whop account, all three PDFs opened, confirmation e-mail received.

### 6.3 Sandbox harness (local only)
`checkout-test/` is the original sandbox test bench. Run `node checkout-test/server.mjs` and open http://localhost:4180. It uses the sandbox Plan IDs and `ENVIRONMENT: "sandbox"`; `checkout-test/README.md` holds the full sandbox log (5 purchase scenarios and partial-refund tests). Sandbox charges BRL for a Brazilian buyer, and Whop's sandbox logs harmless 400/404 errors for PayPal lookups.

## 7. Refunds and access management (operational)

Policy (public, `/refund-policy`, effective November 18, 2026): 30-day money-back guarantee on the **entire order, including add-ons**; the buyer may request a refund for the complete order or for an individual product by e-mailing `millersarahj980@gmail.com`; approved refunds are processed through Whop to the original payment method.

### What has been tested and validated (owner reports)
- **Full refund**: tested successfully.
- **Manual termination of the main membership**: tested successfully.
- **Partial refund by amount, as a money operation** (sandbox, 2026-11-15, $9.97 on a main + Breakfasts payment): Whop processed it, status "Partially refunded", the buyer received a refund e-mail, Whop's original fees were not returned. **Access was not affected**: the refunded add-on stayed accessible.

### What has NOT been tested or validated
> **Selective access revocation after a partial refund has NOT been tested or validated.** There is no verified procedure for removing access to one refunded product (for example one add-on) while keeping access to the other products of the same order. Whop does not do it automatically, and the effect of manual actions on the remaining products is unknown.

Until this is tested (preferably in the Whop sandbox first, with a fresh test buyer, recording which products remain accessible after each step):
- Do not promise customers that a partially refunded product will be locked, and do not assume Whop locked anything.
- After a partial refund, check the buyer's access manually in Whop and record what you see.
- Do not use "terminate the main membership" as a way to revoke a single add-on: its effect on add-on access has not been documented here.

Open questions kept in `checkout-test/README.md` (local): exact per-add-on revocation procedure; what a full refund of a combined payment does to each product's access; what the buyer's "Request a refund" / "Leave" actions do to add-on access.

### Other known Whop behavior
- **Membership list shows only the main product** for a multi-product purchase (seen in sandbox and again in production on 2026-11-18), even though all products are in the payment details and in the buyer's library. When checking a customer's access, look at the **payment details** and the buyer's products, not only the membership list.

## 8. Changing prices, plans or products

1. Change or create the plans in the Whop dashboard (same payment-method configuration on all three).
2. Update `public/checkout/config.js` (`planId`, `price`, `title`) and every display location listed in `PROJECT_HANDOFF.md` §5.3.
3. Keep product names identical to Whop's names (the receipt uses Whop's names).
4. Run the non-payment test (§6.1) locally, then deploy with the owner's approval (`DEPLOYMENT_GUIDE.md` §6) and repeat §6.1 on the live site.
5. Do not delete or archive Whop plans that may still be referenced by the live site.

## 9. Pending owner decisions (not blockers)

- Whop community page shows the member list and "Created by Oxy Com" (the owner's company, Oxy Comunicação). The owner may hide the member list and/or rename the profile later.
- Optional cleanup: remove the sandbox Plan IDs comment from the public `config.js`, rename `CHECKOUT_TEST` and the `metadata.test` label. Purely cosmetic; re-test (§6.1) if done.
