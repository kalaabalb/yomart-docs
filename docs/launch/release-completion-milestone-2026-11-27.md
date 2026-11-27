# YoMart Release Completion Milestone — 2026-11-27

## Direction
YoMart services currently deployed to Render are intended to be production. Do not create staging services or spend money. Keep the five repositories on `main`; completed changes must be pushed to GitHub and verified on the remote branch. Never force-push, reset, discard user work, or create feature branches/PRs.

## Production services (Render, Free)
- Storefront: https://yomart.onrender.com
- API: https://yomart-api.onrender.com
- Admin: https://yomart-admin.onrender.com

Latest Render deployment records previously verified:
- API: `dc83ccdb8da82883b9034db6897e541379a338b1`
- Admin: `df935f102523954efb95e28f4b5ef16a722ae2ed`
- Storefront: `877bc8ef2a8754f72c89a712e76bea1f1b0246c1`

Deployment records confirm these revisions were deployed, but do not alone verify every production flow.

## Release completion goals
1. Remove misleading preview/demo/development UI copy while retaining necessary safety controls.
2. Confirm production origins and configuration across web, admin, API and mobile; no staging-only build guards in the production release.
3. Verify catalogue content is real and owner-approved. Do not invent product stock, pricing, variants, warranties, policies or payment settings.
4. Keep order/payment activation gated until accurate catalogue and business/payment terms are approved.
5. Publish owner-approved privacy policy and account-deletion page; legal owner/retailer is Yonas Ambelu. Do not fabricate support email, address, jurisdiction, retention basis/period.
6. Build a fresh release AAB from current mobile main, verify package/version, production endpoint, signing certificate and install/test result.
7. Prepare Play listing, declarations, closed-test track and reviewer/tester access; verify account-specific testing requirements.
8. Verify SSE catalogue refresh end-to-end; avoid polling.
9. Run relevant tests and security checks across repositories and document evidence.

## Previously reported test evidence (must be revalidated against current remote main)
- Mobile: analyze clean; 43 tests passed.
- Storefront: 68 tests passed.
- Admin: 21 tests passed.
- API: 225 tests were run on a feature branch, not verified as current main.
- A fresh AAB was blocked by outbound Maven dependency connectivity in the local build environment. An older AAB is not a valid current release candidate.

## External/owner blockers
- Build environment access to Maven dependencies or another permitted build path.
- Confirm release signing key and upload certificate match Play Console.
- Owner approval and missing legal/contact/retention inputs for public policy pages.
- Real catalogue details and business terms; no synthetic products or prices.
- Play account type/creation date, listing and declarations, tester/reviewer details.

## Work discipline
Treat this as one coordinated milestone. Continue through all actionable work without asking for approval after each item. Push each completed change directly to `main` and verify the remote commit. If a push is blocked, record the precise error and keep going on other actionable tasks.

## GitHub Actions verification added on 2026-11-27

Current main branch CI observations retrieved directly from GitHub Actions:
- API main CI unit/test job succeeded, but production smoke failed because `/health` returned HTTP 503 with database disconnected. This is a production DB availability incident and needs current health verification / Render logs; do not mislabel it as an API test failure.
- Mobile CI failed its Dart formatting gate on 3 changed Dart files (`lib/core/data/data_provider.dart`, `lib/services/catalog_event_subscription.dart`, `test/services/catalog_event_subscription_test.dart`); analyze/tests/build steps were skipped because formatting failed. Format with the Flutter SDK, rerun CI, then push.
- Storefront CI runs for the latest two main commits were cancelled. Latest commit remains deployed; CI needs a successful rerun/verification.
- Admin CI for current main passed.

Follow-up actions: repair mobile formatting using the actual Flutter/Dart formatter, verify mobile tests and build, diagnose API DB disconnect in production, and rerun storefront CI. Avoid claiming release readiness until evidence is current.

## Render runtime log check (2026-11-27)

- API logs show MongoDB connection succeeded after the earlier CI smoke-check outage: logs on Nov 27 show `Connected to Database` and `Connected to MongoDB` at 14:13, 14:28, 16:47, and 17:04 UTC on several instances. API restart events occurred between these times.
- Errors on Nov 27 08:14–08:19 UTC show repeated generic `API request failed` from the service, but do not expose a specific database error. The API health failure in CI was on Nov 22; this is not evidence of continuous outage. Live HTTP health was not independently accessible from this tool.
- Runtime log evidence also includes GET requests to `/products`, `/categories`, and `/events/catalog`, indicating clients were requesting the event endpoint; it does not prove SSE payload correctness or mutation-triggered refresh end-to-end.
