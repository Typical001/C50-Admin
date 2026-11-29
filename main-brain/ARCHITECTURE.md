# Architecture — Admin CMS

## Release checkpoint — November 19, 2026

The production backend controls Google Play checkout availability for mapped batches. Android manifest compatibility is owned by the mobile build. See [batch mapping and purchase verification](../../C50-Project/docs/google-play-billing.md) and [Android release evidence](../../c50-mobile/main-brain/CURRENT-STATE.md).

Initial consolidation on 2026-11-09. Source/configuration reviewed locally; test/build/hosted evidence is historical unless explicitly stated. No live service inspection or application test rerun occurred in this documentation task.

Standalone Vite/React static app with authenticated shell and Batches, Syllabus and Homepage CMS views. Selecting Content on a batch passes its ID into the syllabus editor. The standalone panel is the sole management UI; the embedded Web console was removed from local source November 12.

## Authorization

Supabase Auth supplies session identity. App verifies server user, profile admin role and matching current token before showing CMS. Generation guards, cancellation/timeouts and deferred auth/visibility checks reject stale results. Logout locks the panel immediately across same-origin tabs and reloads using a persistent local lock, and signs out locally. Only a successful explicit login releases the lock; failed login cannot reopen an old offline session. This does not revoke all sessions. Database/Storage policies remain authoritative against direct client requests.

## Data flow

CMS → authenticated Supabase SDK → batches/subjects/chapters/lectures/homepage_settings and Storage. Database snake_case is mapped to UI types. Editor drafts are not published until save; uploaded files can exist before save. Payment settings are metadata, never authority to mark payments successful or insert paid enrollment.

Batch overview uses shared validated overview_content JSONB, bounded plain text/lists and allowed icons. Mobile reads on focus/foreground/pull and active polling. Price/free/payment fields remain distinct from cosmetic captions/statistics. Image uploads use unique non-overwriting paths, admin precheck and public URLs; picker validation is not a bucket-wide guarantee.

[Shared architecture](../../C50-Project/main-brain/ARCHITECTURE.md) owns schema/auth/payment/storage contracts. [Batch overview runbook](../../c50-mobile/docs/batch-overview-cms.md) owns editing details. [Admin session helper](../src/lib/adminSession.ts), [types](../src/types.ts), and [Supabase client](../src/lib/supabaseClient.ts) are local evidence.

Never add secret/service-role keys to the static client. Actual paid-media protection must be implemented at the storage/provider boundary, not only in CMS/player visibility.

## Test Series integration — 2026-11-12

Dedicated Test Series section supports create/edit, thumbnail/banner images, free/paid price settings, preview, draft/publish and removal from sale. Content opens the existing syllabus editor. Stable create IDs and a synchronous save guard prevent duplicate submissions.

Shared schema, catalog visibility, role policies and purchase/access rules are canonical in [Web/backend architecture](../../C50-Project/main-brain/ARCHITECTURE.md). Removal only sets catalog visibility false. Enrolled students retain their existing learning access; direct enrollment writes are blocked and clients use the shared authenticated backend. No new exam-attempt or results schema is introduced.

## Payment synchronization — 2026-11-12

Follow the [canonical payment contract](../../C50-Project/main-brain/ARCHITECTURE.md). Web and direct Android share the backend purchase ledger and Supabase enrollments. The standalone Admin Payments view reads those records with administrator RLS, pagination and refresh. No client possesses the Razorpay secret; no parallel client-owned payment status writes were added.

## Session privacy — 2026-11-13

Admin retains authoritative Auth/profile/role verification. Logout persists across reloads and same-origin tabs, clears CMS state and invalidates delayed checks. New login waits for prior sign-out; only a successful password response proceeds to independent authorization. Local logout locks prevent cached identity from reopening the UI. Successful local-scope sign-out revokes the associated refresh session; already issued JWTs can remain valid until expiry. This is not immediate global token revocation. Shared contracts: [Web architecture](../../C50-Project/main-brain/ARCHITECTURE.md).


## Homepage app promotion — 2026-11-14

homepage_settings.app_promotion is an additive non-null JSONB object containing visible, badge, heading, description, phone_name, phone_caption and google_play/app_store {status,url}. Web GET /api/homepage uses safe defaults and no-store; administrator-only PUT validates partial updates and preserves omitted fields. Standalone Admin saves through authenticated Supabase; existing RLS permits public reads and authoritative is_admin writes. A security-invoker CHECK helper enforces structure/text bounds/store URL restrictions. Client validators are identical copies for independent deployments. External available links use noopener noreferrer. No subscriber table or sending service exists.

## Google Play Billing — 2026-11-15

See the [canonical Google Play contract and rollout workflow](../../C50-Project/docs/google-play-billing.md). Paid Play batches use verified non-consumable Google purchases; website/direct APK retains Razorpay. Shared enrollment is server-owned. Google tokens are private, product mappings immutable, store prices come from Google. Checkout remains disabled until configuration and Internal acceptance.


## Premium Notes contract — 2026-11-18

Premium Notes uses dedicated products, requests and append-only decision events through the authenticated Express API; it never grants batch enrollments or fabricates gateway payments. Customers see only their own status. External delivery remains with the seller. Android Play and direct variants both include the configured external Buy flow; batch Razorpay/Play gates remain separate. [canonical Premium Notes runbook](../../C50-Project/docs/premium-notes.md) owns endpoints, constraints and permission details.
