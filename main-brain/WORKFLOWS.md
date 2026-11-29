# Workflows — Admin CMS

## Release checkpoint — November 19, 2026

For a new paid batch follow the runbook for [batch mapping and purchase verification](../../C50-Project/docs/google-play-billing.md). During acceptance, match the Google purchase to the student and batch in Admin, then confirm website access with the same student account. Track Play bundle eligibility in the [Android release evidence](../../c50-mobile/main-brain/CURRENT-STATE.md).

Initial consolidation on 2026-11-09. Source/configuration reviewed locally; test/build/hosted evidence is historical unless explicitly stated. No live service inspection or application test rerun occurred in this documentation task.

## Develop and verify

From admin-panel: npm ci; configure ignored public values using [.env.example](../.env.example); npm run dev (normally port 5173), npm run lint, npm run build. Existing tests use Node's test runner: node --experimental-strip-types --test tests/login-security.test.mjs tests/image-upload.test.mjs on a compatible Node runtime. There is no npm test script. Lint historically had HomepageCMS/SyllabusCMS warnings; do not claim a fresh pass without running it.

## Content operations

Login as authorized admin → select batch → edit metadata/overview or Content → subject → chapter → lecture. Validate draft, save, then refetch on Web/Android. Homepage CMS manages faculty/images and visibility sections. Batch title/banner/thumbnail/overview changes should be checked on a small phone with large text. Use truthful display stats. See [editing details](../../c50-mobile/docs/batch-overview-cms.md).

Images: choose HTTPS URL or valid JPG/PNG/WebP file; wait for upload before saving/closing. Confirm saved-image display in both clients. Cancellation can leave uploaded objects; do not bulk-delete old objects without reference checks. Lecture/PDF uploads are separate from the batch-image picker.

## Payment metadata

Configure paid/free, effective positive price and payment_enabled deliberately. Optional button ID is an administrative reference. The development-only static test button does not grant access. Verify its mode/amount in the provider dashboard before testing. Real purchase follows [shared payment workflow](../../C50-Project/docs/payments.md). Never accept a UI toggle as proof of successful payment validation.

## Release and access checks

Build the static site and deploy to the existing intended host after confirming its URL/settings; exact host not established in current records. Where Express requests are used, ensure that host's exact origin is configured. Record deployed revision/date and check real admin login/logout/refresh, student denial, stale in-flight auth rejection, file upload/save, and cross-client display. Local-scope logout does not replace global credential/session remediation.

Routine CMS edits can affect shared live content. Use approved content and controlled tests; do not publish sample changes merely to verify documentation.

## Test Series workflow — 2026-11-12

1. In standalone Admin open Test Series → Add Test Series. Enter metadata/images and free or paid settings. New series start unlisted; use Preview to inspect metadata. Save keeps a stable row ID.
2. Use Content to configure existing subjects/chapters/lectures/attachments. Publish with the catalog checkbox when ready. For paid series, set a positive price and explicitly enable payments. Do not use public files for confidential paid content without addressing the existing shared media-security gap.
3. Website desktop/mobile navigation and Android Test Series display the same records. Both customer catalogs refresh on entry/foreground/manual refresh and every 30 seconds while active (Android also requires focus). Verify free/paid filters and loading/error/empty states.
4. Remove from sale to hide a series and prevent new purchases. Existing students keep access in their learning dashboard; payment/enrollment records are preserved. Edit and recheck the catalog checkbox to republish. Do not delete database rows to remove a listing.
5. Test one free and one paid series with controlled accounts: student/Admin permissions, duplicate submits, withdrawn discovery, retained access and delayed capture. Supabase verification used rolled-back fixtures; actual user/payment/device E2E is still pending.
6. Deploy backend/web and Admin before expecting the UI to appear on hosted services. Build a fresh Android APK and test both themes; a Metro export is not an APK or a release.

## Payment verification — 2026-11-12

Follow the [updated checkout test/deployment procedure](../../C50-Project/docs/payments.md). Check the same student purchase on website, direct Android and Admin Payments; pending/cancelled payments cannot grant access. Local checks passed as recorded in CURRENT-STATE; hosted deployment and actual payment/webhook/device tests remain outstanding.

## Per-lecture Google Drive PDF notes — 2026-11-12

In Admin → Batch Content Manager, select batch, subject and chapter, then add/edit a lecture. Paste a Drive PDF file-sharing URL into Notes PDF URL / Drive Link, optionally set Notes Title, use Open link to confirm the file and viewing permissions, then save. Alternatively retain Upload Note to Supabase. Folder links and non-HTTPS/credential-bearing URLs cannot be saved through this form. A valid link is not proof of PDF content or student access.

Reopen the lecture to verify its saved link and PDF indicator. On the website open the lecture's Notes tab → PDF Notes; Drive opens in a new tab, while direct PDFs also retain the reader. On Android open the lecture → PDF Notes; entitlement is checked before opening the external handler. Drive may require a Google account with permission. Public sharing allows anyone with the link to view; do not treat that as private paid-content delivery. Publish/deploy updated applications and rebuild Android separately from saving content.

## Session privacy — 2026-11-13

Release Web and backend together: the new frontend needs GET /api/auth/me, and the backend rejects legacy tokens/endpoints. Verify fresh confirmed-user login, reload, account switch, offline sign-out then failed login/reload, cross-tab logout (Web/Admin), browser Back and Android foreground/back behavior. Check profiles, purchases and CMS drafts from account A never appear for B or on login. Browser-managed password autofill is outside app cache control. No deployment, Supabase configuration/schema/data change, or new APK was performed. Deploy Web/backend together, deploy Admin and rebuild Android separately. Existing custom-token website sessions must sign in again. Physical-device and real-account production checks remain pending.


## Homepage app promotion — 2026-11-14

Open Homepage CMS > Mobile App Promotion. Edit copy and visibility; choose Hidden, Coming Soon or Available for each store. Available requires the real HTTPS listing URL. Save Settings and reload the public website. No deployment is needed for later content edits. Email subscriptions remain disabled until consent, collection, delivery and unsubscribe are implemented. Do not publish fixture store links. Apply the migration before updated Web/Admin releases. Focused checks: Web npx tsx --test server/app-promotion.test.ts; Admin node --experimental-strip-types --test tests/app-promotion.test.mjs.

## Google Play Billing — 2026-11-15

See the [canonical Google Play contract and rollout workflow](../../C50-Project/docs/google-play-billing.md). Paid Play batches use verified non-consumable Google purchases; website/direct APK retains Razorpay. Shared enrollment is server-owned. Google tokens are private, product mappings immutable, store prices come from Google. Checkout remains disabled until configuration and Internal acceptance.


## Premium Notes workflow — 2026-11-18

Admin publishes a listing with a genuine HTTPS checkout/form URL; customer signs in, opens details and taps Buy. Pending records a checkout request, not a payment. Admin independently matches form/payment records, records approval or rejection with a reason, and tracks delivery separately. Reopen retries use the same request. Archive listings instead of deleting history. Clients refresh on return and every 30 seconds while visible. See [canonical Premium Notes runbook](../../C50-Project/docs/premium-notes.md) for testing, safe rollout and the Play publication boundary.

## 2026-11-19 — Pending Razorpay attempts

In Admin → Payments, **Check with Razorpay** reconciles a pending attempt against the configured provider mode using the existing order, receipt and capture checks. For a test attempt more than 24 hours old with no provider references, check the receipt in the Razorpay Test dashboard first. If there was no payment, choose **Close test attempt** and confirm. With live checkout configured, the server conditionally marks that row failed and records the reason, administrator ID and update time. A concurrent change to status or references prevents closure. The operation preserves history and does not grant enrollment. Google Play status continues to use its provider-specific verification flow.
