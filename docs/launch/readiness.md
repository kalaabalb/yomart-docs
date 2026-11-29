# YoMart launch readiness

**Updated:** 29 November 2026
**Disposition:** The existing Render API and Atlas-backed production runtime remain in use. The latest bounded read-only API check reached healthy production/database-connected status after one timeout. Checkout must remain disabled until real catalogue prices/stock and business terms are approved. No signed Play AAB or Play test release exists. This checklist records the older verified state below and the newer evidence in “Current verification”.

## Verified state

| Area | Evidence | Status |
|---|---|---|
| API runtime | [Backend workflow 43233324854](https://github.com/kalaabalb/yomart-api/actions/runs/43233324854) passed live smoke. Health HTTP 200, success true, production, database connected, Cloudinary image storage and authenticated private proof storage, version 1.0.4. | Verified |
| CORS | Same live workflow confirmed HTTP 204 exact allow-origin for customer storefront and admin. | Verified |
| Checkout guard | Render has explicit YOMART_SALES_ENABLED=false. The backend order path remains fail-closed until owner-approved catalogue data exists. | Protected |
| Database | Existing Atlas Free cluster yomart-staging, project YoMart-Staging, database yomart_staging. 20 collections; 1.44 MB at the latest audit. | Active production data store; no separate staging database. |
| Data | 10 products (8 active, 2 inactive), 4 categories, 4 subcategories, 2 brands, 2 collections, 2 posters, 1 admin account, 1 customer account, 1 settings record, 0 orders, 0 payment proofs. | No real order/payment evidence yet. No fake records created. |
| Catalogue | All 8 active products have isSearchVerified:false and source notes mark prices/stock as synthetic. Live smoke confirms public list/detail responses omit price, offerPrice, quantity and internal provenance. | Do not sell or index these as verified offers until owner approves prices/stock. |
| Payment | One enabled method: Cash at shop or handover; no proof required; delivery fee zero. | Manual cash at handover; no online gateway or bank/wallet method. |
| Storefront | [yomart.onrender.com](https://yomart.onrender.com), deployed from commit d50f052e8f2095b87692dda33cb7a9c203a295e4. | Preview catalogue notice visible; ordering unavailable. Not approved as a sales storefront. |
| Admin web | [yomart-admin.onrender.com](https://yomart-admin.onrender.com), deployed from commit dbe80bc26f718e2c54dae4446811936e9c771ba2. | Sign-in screen captured. Authenticated dashboard/role flows still need owner-assisted acceptance. |
| Web screenshots | [Screenshot artifact 13951200004](https://github.com/kalaabalb/yomart-web/actions/runs/43229601660) contains 12 genuine hosted PNGs: desktop/mobile storefront, listing, product detail, cart, login, support, privacy/account-deletion drafts, and admin sign-in. | Captured; admin screenshots are sign-in only, not authenticated dashboard. |
| Mobile | App ID com.yomobiles.client, source version 1.0.0+5, target SDK 36. [Split-ABI preview APK artifact 13951718520](https://github.com/kalaabalb/yomart-mobile/actions/runs/43234715460) contains arm32, arm64 and x86_64 debug APKs built with production API, privacy URL and YOMART_PREVIEW_CATALOG=true. | Format, analyze, Flutter tests and APK build passed. APKs are debug-signed for sideload testing, not Play submission. Emulator screenshot sub-job failed because the hosted emulator never reported sys.boot_completed. |
| Backend | Inventory reservation lifecycle deployed. Latest suite: 253 tests, 251 passed, 0 failed, 2 optional tests skipped. | Automated checks pass; live transactional checkout intentionally disabled. |
| Docs | Free-tier decision, production cutover runbook, live database audit, catalogue owner-approval CSV and Play listing draft committed. | Updated for production switch and preview-only testing. |

## Current verification — 29 November 2026

- Before this release-preparation pass, the synchronized `main` refs were API `dc83ccdb8da82883b9034db6897e541379a338b1`, admin `568ba4315640148214224519f1cda6a86218b5ed`, storefront `877bc8ef2a8754f72c89a712e76bea1f1b0246c1`, mobile `650deab44c47fc5b020393b943e71e601c5f2982`, and docs `8e6f49a12fac4051f79eaeff4262fff61f9e6d4c`. This pass pushed admin `5ed7f063e902c014812cbe17e9414f0b444863f8`, storefront `e8bc7a4b1ae7a73fe20fdf7f69762310f719cd5c`, and docs updates normally; API and mobile were unchanged. A subsequent documentation-only commit records the verified release state; its exact latest SHA is included in the completion report. There were no force-pushes or rewrites.
- Live `/health`: attempt 1 timed out without an HTTP response; attempt 2 returned HTTP 200 and attempt 3 returned HTTP 200. Safe response fields reported `success=true`, `environment=production`, `database=connected`, version `1.0.4`. Health does not disclose the configured database name; the latest documented Atlas audit identifies `yomart_staging`, but a fresh provider-side connection identity was not independently inspected in this check.
- Read-only public API: `/products` returned HTTP 200 with 8 records on retry; `/categories` 200/4, `/brands` 200/2, `/collections` 200/2, retailer contacts 200/0, and checkout settings 200 with one configured method. The catalog must still be treated as synthetic/unapproved per the owner approval inventory. No write or order request was sent.
- Live storefront, admin, privacy, and deletion page GET requests returned HTTP 200. Storefront/admin and both legal pages each contained a noindex directive. Live `/robots.txt` returned HTTP 200 text/plain; `/sitemap.xml` returned HTTP 200 text/html from the application fallback, not valid XML. This confirms the current Render storefront does not yet serve its required XML sitemap.
- `GET /events/catalog` returned HTTP 200 `text/event-stream` and an initial `catalog.resync` event. No catalog mutation was made, so live change-event delivery and deployed revision parity remain unverified. Exact CORS preflight for customer and admin origins returned HTTP 204 with the matching `Access-Control-Allow-Origin` and expected methods/headers.
- Admin and storefront production-build validation now supports `YOMART_NO_STAGING_API=true` and `YOMART_NO_STAGING_SITE=true` as explicit, production-only assertions when no separate staging deployment exists. If an assertion is absent, its corresponding staging denylist remains mandatory; supplied origins are still strictly validated. Admin tests: 26 passed; storefront tests: 71 passed; API tests: 265 passed, 2 skipped. Flutter format/analyze passed and 43 Flutter tests passed. Offline npm audits for API/admin/storefront found zero vulnerabilities.
- A local production admin bundle and storefront bundle both built successfully with the current approved Render origins and explicit no-staging assertions. The storefront build now stays `noindex` by default in production; indexing requires the explicit `YOMART_INDEXING_ENABLED=true` opt-in. The generated test artifact remains without a sitemap. There is still no static generation/SSR for route-specific catalog pages, no generated catalog sitemap, and no route-specific canonical metadata. The existing API contains only the documented synthetic catalog, so it must not be snapshotted or included as approved public inventory.
- No Render dashboard integration was available in this check. The exact live Render deployment commit was not verified. The privacy and account-deletion pages remain noindex legal drafts and are not approved for Play. No current signed production AAB was built; Play Console upload-certificate matching was not checked.

## Remaining technical and owner-assisted gates

- [ ] Verify customer registration/login and admin login/role restrictions with an authorized owner session.
- [ ] Capture authenticated admin dashboard and protected pages after the owner signs in.
- [ ] Install the arm64 preview APK on a real Android device and confirm launch, login, catalogue, images and preview-safe checkout messaging.
- [ ] Capture genuine Android screenshots on a physical device after owner sign-in. The GitHub-hosted emulator did not boot.
- [ ] Verify private payment-proof upload/retrieval authorization only under a controlled test plan; do not use real receipts.
- [ ] Confirm Free-tier storage/availability constraints and export/restore process.
- [ ] Rebuild storefront/admin as production only after legal details and approved catalogue are ready; configure indexing intentionally.

## Owner inputs required before Play submission or real selling

- [ ] Supply legal publisher/business name, monitored support email and public business contact/address.
- [ ] Approve privacy/account deletion retention language. Current implementation pseudonymizes some order/payment records; it does not erase every record.
- [ ] Add Android signing secrets to the mobile repository and set YOMART_PRIVACY_POLICY_URL as described in [owner-inputs-required.md](owner-inputs-required.md). Never paste keystore secrets into chat.
- [ ] Compare release keystore certificate with Play Console upload-key certificate. Private key/password remain local.
- [ ] Confirm the friend's Play Console account type/creation date, package ID availability and highest version code already used.
- [ ] Approve actual ETB prices, stock, exact variants/condition and warranty in [catalog-owner-approval.csv](catalog-owner-approval.csv) before enabling sales. These are not required for preview-only closed testing.
- [x] Cash fulfillment wording is configured as shop pickup or direct handover by YoMart staff; public checkout smoke confirms one enabled cash method, no proof requirement and zero delivery fee.
- [x] Closed-test preview decision implemented: products remain browseable, illustrative prices/stock are hidden, app/storefront ordering is disabled, and the API independently blocks new orders.

## Play release gates

- [ ] Finalize and publish privacy/account-deletion pages with owner-approved publisher/support details and retention wording.
- [ ] Build signed production AAB using verified production API and final privacy URL.
- [ ] Confirm package ID, incremented version code, target SDK, release manifest and upload signing certificate.
- [ ] Install Play-delivered build on physical Android devices.
- [ ] Complete Play listing, feature graphic, genuine phone screenshots, support details, app access, content rating, target audience, ads and Data Safety declarations.
- [ ] Publish closed testing only after the owner accepts the preview build and Play Console details.
- [ ] If the Play account is a new personal developer account created after 13 November 2023, maintain at least 12 opted-in testers continuously for 14 days before applying for production access.

## Safety boundary

Hosted legal drafts: [privacy policy](https://yomart.onrender.com/privacy-policy.html) and [account deletion](https://yomart.onrender.com/account-deletion.html). Both are noindex drafts; the deletion page is wired to the production API but must not be treated as Play-ready until owner/legal approval.

The existing Atlas Free cluster is the production database. Do not run synthetic write tests, stock mutations, dummy orders, fake payment uploads or destructive cleanup against it. Production checkout remains disabled until the owner approves actual prices and stock. No paid infrastructure is authorized.
