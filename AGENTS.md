# ShopLedger contributor guide

Use Node.js 22 or newer. Run `node --test` at the repository root for all three workshop tickets. The npm test script in the starter is a placeholder. The tests use the built-in runner and strict assertions, so they run without installing Express.

## Boundaries

- Keep CommonJS, two spaces, single quotes and semicolons. Keep HTTP parsing and response codes in routes/ and business rules in lib/.
- Keep the existing browser client in public/. Open the affected screen locally for any UI change.
- Use pricing.computeTotals as the checkout contract. Check GST per line, coupon caps and split rounding against explicit expected amounts.
- Store dates in DD/MM/YYYY and compare sortable keys. Validate payments before changing a balance, settlement sequence or audit log.
- Match order lines by id. A sale changes stock. Wholesale reserved units belong to a different workflow. Check cancellation retries.
- Keep tests in test/ and use synthetic in-memory fixtures. Never call lib/store.js from unit tests.
- For HTTP checks, copy the project without .git or node_modules to a temporary directory. Use only synthetic data there. Run `npm install --no-package-lock` and `npm start` in that copy on a trusted machine, then stop the server. Never edit the checkout's data/db.json or add a lockfile for these tickets.
- Keep real credentials, customer details and operational data out of source control. Keep this teaching app local. Review the admin configuration and access controls before deployment.

## Review

Make one scoped change per commit. Record the failing case, passing result and any effect on stored records. Include screenshots with browser changes and run `git diff --check` before handoff.
