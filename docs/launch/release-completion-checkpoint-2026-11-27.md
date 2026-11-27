# YoMart release completion checkpoint — 27 November 2026

This checkpoint records the coordinated local verification pass. It does not claim a deployment, a Play Console upload, or a live health check where external access was unavailable.

## Results from this pass

| Project | Source state inspected | Verification | Result |
|---|---|---|---|
| Mobile | `main`, `8fb428fed0a3d97e0f05bfb7994409de403a9772`; clean after verification | `flutter analyze --no-pub`; `flutter test --no-pub` (43 tests) | Analysis clean; all 43 tests passed. The current release build was attempted with the production API origin and preview-catalogue restrictions. Gradle could not download Kotlin 1.8.22 dependencies because outbound connections to Maven Central were refused. No new AAB was produced. |
| Admin | `main`, `f51c9cb715c6b236649eb727d04c3e81c3d0f624`; existing local changes preserved; branch reports 13 commits behind its cached remote ref | `npm test` (21 tests); guarded staging build | 21 tests passed; staging artifact built and validated. This was built from a dirty local checkout, so it is not a release artifact and was not deployed. |
| Storefront | `main`, `877bc8ef2a8754f72c89a712e76bea1f1b0246c1`; two existing untracked review documents preserved | `npm test` (68 tests); guarded staging build | 68 tests passed; staging artifact built and validated with staging noindex. No production artifact was generated. |
| API | Current checkout is `feat/product-photo-enhancement` at `333b9e982a3a425424926b87b0df0bfb1cd99b39`; its registered local `main` worktree is stale/unavailable | `npm test` (225 tests) | 225 passed, 0 failed. This is not the published `main` source and does not verify the live Render revision. No API changes were made. |

Flutter release configuration inspected in published mobile `main`:

- Application ID and namespace: `com.yomobiles.client`.
- Version: `1.0.0+5` (version name `1.0.0`, version code `5`).
- Target and compile SDK: 36. Minimum SDK: 24 with the inspected Flutter 3.44.9 SDK.
- Release signing is guarded by local `android/key.properties`; the source tree contains no signing material. The ignored local key and properties are stored only in the original Flutter workspace, with restrictive permissions. No signing values were added to this repository.
- Required production Dart defines are `YOMART_BUILD_ENV=production`, `MAIN_URL=https://yomart-api.onrender.com`, `YOMART_EXPECTED_API_ORIGIN=https://yomart-api.onrender.com`, `YOMART_NO_STAGING_API=true`, and `YOMART_NO_STAGING_SITE=true`. Closed testing must also set `YOMART_PREVIEW_CATALOG=true`.
- The code requires an HTTPS `PRIVACY_POLICY_URL`. The currently documented URL is `https://yomart.onrender.com/privacy-policy.html`, but the page remains a noindex legal draft and is not approved for Play submission.
- An older signed AAB exists in the original working copy, timestamped 20 October 2026. It is not the artifact built from the current published `main` source and must not be treated as this release candidate. Its certificate fingerprint is not evidence that it matches the Play Console upload certificate.

## Deployment and network verification

No repository was pushed, no Render service was deployed, no environment variables were changed, and no database or provider was contacted for writes.

Fresh read-only requests to the API health and public legal-page URLs failed at connection establishment. DNS resolved GitHub hosts, but outbound TCP was refused for GitHub HTTPS/API, GitHub SSH, Render HTTPS, Maven Central, and alternate Maven/Google HTTPS endpoints. No HTTP response was received, so the current live API health, current legal-page availability, and current Render deployment SHAs remain unverified in this pass. `gh auth status` reports the cached GitHub credentials as invalid. The admin cached remote ref is stale by 13 commits; the API published `main` cannot be safely compared from the stale local worktree.

The API remains documented as production on the existing Atlas Free cluster with sales disabled; this is based on the existing 12 November 2026 live workflow and audit evidence, not a fresh live check. The database's historical name is `yomart_staging`; no separate staging database is used. Do not create synthetic orders or alter inventory on this active database.

## Product and legal release boundary

- The latest existing database audit documents synthetic/unapproved catalog records. Do not present these as genuine inventory or enable checkout until the owner supplies and approves real products, ETB prices, stock, variants/condition, warranty and business terms.
- Keep customer order creation and payment disabled. Keep the mobile closed-test build in preview catalogue mode, which hides price/stock values and disables cart/checkout submission.
- Storefront and admin stay staging/noindex until production content and approvals are complete. Admin remains noindex in every environment.
- Privacy and account-deletion pages remain drafts. The owner/legal approver must provide or confirm monitored support email, required public business contact/address, applicable jurisdiction, retained-record legal basis/period, and approve actual deletion wording. Do not invent these values or remove draft/noindex markers before approval.
- Payment-proof provider-level privacy acceptance remains an independent release gate. Do not claim provider privacy guarantees based on this checkpoint.

## Play Console owner actions

1. Confirm the Play developer account type/creation date, package ID, and highest version code already uploaded.
2. Compare the release upload certificate SHA-256 from the *current* candidate against Play Console **Setup → App integrity → Upload key certificate**. Do not use the old October AAB as proof of this match.
3. Finalize, approve, and publish the privacy policy and external account-deletion page; verify both return public successful HTTPS responses and contain final approved content.
4. Complete truthful Data safety, content-rating, target-audience, ads, app-access, contact, category, listing-artwork and release-notes declarations in Play Console. These require actual account/provider/business information and must not be guessed.
5. Install and accept a signed candidate on physical Android devices. No Android device was connected during this pass (`adb devices` was empty).
6. After the policy/catalog gates are satisfied and a current AAB builds successfully, upload first to internal testing, then prepare the closed-testing track. If the account is a personal account created after 13 November 2023, Google currently requires 12 testers opted in continuously for 14 days before applying for production access.

The current blockers are therefore concrete: campus/network egress prevents external service and Maven access; the current `main` revisions for admin/API cannot be safely refreshed/compared; no current AAB was built; legal approval and real catalog/business inputs remain outstanding; and Play Console access/declarations/tester status have not been verified.
