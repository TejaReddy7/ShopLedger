# ShopLedger · Workshop fixes

All eight sample invoices now agree with checkout. Entering a ₹500 Khata payment leaves the example account with ₹732.01 due. A cashier can sell the last available unit and cancel the sale once without consuming wholesale holds.

This branch combines three independent changes to the [workshop starter](https://github.com/JayanGupta/ShopLedger). The ticket branches each start from `68c85a9`. The walkthrough and screenshot are on this combined branch so each PR contains only its own code and tests.

## Review the tickets

| Ticket | Characterization | Regression before fix | Final |
|---|---:|---:|---:|
| [1 · Invoice and GST](https://github.com/TejaReddy7/ShopLedger/tree/workshop/ticket-1-invoice-gst) | 4 passed | [1 failed](https://github.com/TejaReddy7/ShopLedger/commit/9c10a79) | 7 passed |
| [2 · History and Khata](https://github.com/TejaReddy7/ShopLedger/tree/workshop/ticket-2-history-khata) | 7 passed | [3 failed](https://github.com/TejaReddy7/ShopLedger/commit/910e0ce) | 10 passed |
| [3 · Stock and cancellation](https://github.com/TejaReddy7/ShopLedger/tree/workshop/ticket-3-stock-cancellation) | 3 passed | [2 failed](https://github.com/TejaReddy7/ShopLedger/commit/8b81fff) | 6 passed |

Run the in-memory tests with Node.js 22 or newer. They need no package installation or database access.

```sh
node --test
```

Verified on Windows with Node.js v24.0.0. The starter's `npm test` is a placeholder. To repeat the test-first sequence, check out any ticket branch in a disposable clone and run the same command at its last three commits in order. The first records the old behaviour. The second adds expectations for the correct behaviour, so failures are intentional at that commit. The last fixes the cause and updates the obsolete expectations.

## What changed in the demo

I ran the Express app on loopback in a temporary copy with the bundled synthetic data and reset the copy before repeating the checks. The figures below are observed results.

| Check | Before | After |
|---|---|---|
| GST audit across eight orders | 7 mismatches, ₹612.01 absolute difference | 0 mismatches, ₹0.00 |
| Order 1002 with SAVE10 | ₹1,083.24 including ₹183.60 GST | ₹963.90 including ₹45.90 GST |
| Order 1004 on ₹2,240 | ₹264.32 discount | ₹150 cap applied |
| Default order history | 1004 appeared first | 1008 appeared first |
| January 2022 filter | All eight orders | 1004, 1003, 1002 |
| Text payment of ₹500 | Balance became −₹11,98,067.99 | ₹1,700 settled, ₹732.01 due |
| Non-numeric payment | Accepted with HTTP 201 | HTTP 400, customer unchanged |
| Buy one with four physical and three held | HTTP 409 | HTTP 201, then 409 for a further sale |
| Cancel pending order 1007 | Status changed, stock did not | DRY-001 rose from 1 to 3 and OIL-001 from 22 to 24. A retry returned 400 |

I checked the invoice, January filter and payment confirmation in the browser. The screenshot uses a generic buyer and shop contact details are omitted.

![Printed order 1002 with ₹102 discount, ₹45.90 GST and ₹963.90 total](docs/invoice-example.jpg)

### Repeat the demo locally

Use a fresh disposable copy of this branch with the bundled fixtures. The app writes to its own `data/db.json`, so keep real customer records out of the demo.

```sh
npm install --no-package-lock
node -e "require('./server').listen(3000, '127.0.0.1')"
```

1. Open [GST Audit](http://127.0.0.1:3000/) and choose **Inventory & GST Audit**. Check the [printed invoice for order 1002](http://127.0.0.1:3000/orders/1002/invoice).
2. In **Order History**, apply 1–31 January 2022 and check the three matching orders. Reset the filter.
3. In **Customer Khata**, enter 500 for the demo account with ₹1,232.01 due. Reload to check persistence.
4. Sell one SPC-001. The three held units remain unavailable. Cancel that sale, then cancel order 1007 and check both affected products. Stop the server with Ctrl+C.

The fork's database SHA-256 remained `378042ACAEF84300A04A1B6EA043A3E279ED0969D76DC1F9DEFFD91D095CEB49` throughout verification. There was no lockfile before or after. No dependencies or configuration changed.

## How an order moves through ShopLedger

![Module map and six steps of order placement](docs/architecture.svg)

**Verified in the code.** The browser in `public/` sends a cart to Express in `server.js`. The four routers in `routes/` handle products, orders, customers and reports. The modules in `lib/` perform the calculations and persistence. Shop settings, GST rates and coupons come from `config.js`. The store in `data/db.json` contains the products, orders, accounts, settlement records, counters and audit log.

1. The place-order handler in `public/js/app.js` calls `POST /api/orders`. The handler in `routes/orders.js` reads the store, resolves product IDs with `inventory.find` and constructs lines with `id`, `sku`, `name`, `hsn`, `price` and `qty`.
2. `inventory.check` compares the combined requested quantity per product with stock less reserved quantities. `coupons.validate` checks the code. `pricing.computeTotals` apportions the discount and resolves tax per line through `tax.getRateForItem`. The invoice now uses that same calculation.
3. A Khata sale calls `ledger.chargeOrderToKhata` before deducting stock. `inventory.reserve` lowers physical stock. `orders.add` assigns an ID and date and records line items, payment details, status and monetary totals.
4. `store.appendAudit` records the creation and `store.write` writes the updated JSON before the route returns HTTP 201. On cancellation, the existing guard in `orders.cancel` protects both `inventory.release` and the Khata reversal from retries.

## Review notes

- The original checks for the standard 18% slab, numeric payments, non-positive payments, April fiscal-year boundary and wholesale reservations still apply. Tests that recorded incorrect invoice, sorting, text-payment and stock behaviour now assert the corrected results. Invalid payments must leave the entire in-memory database unchanged.
- Checkout still uses current coupon and tax configuration. The order route still parses quantities before the stock check. The app uses synchronous whole-file writes, has no dependency lock and includes a demo admin setting. Keep this teaching project local.
- **Assumptions to confirm with the shop.** Should reprints freeze historical tax rates and coupon rules? Should a customer be able to prepay more than the balance? Should a completed sale follow a different returns process from a pending order?
