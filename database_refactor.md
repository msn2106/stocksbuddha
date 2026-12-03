# Database refactor review and proposed plan

**Review date:** November 22, 2026

**Status:** Analysis only; awaiting approval. No application, schema, or business-data changes have been made.

**Scope:** Repository migrations and application SQL, plus read-only inspection of the configured **local development** MariaDB database. This is not a production audit or a legal-retention assessment.

## 1. Executive decision

The schema has grown incrementally, but **most tables represent genuinely different relationships or lifecycles**. Reducing table count alone would not address the largest identifiable problems.

My recommendation is:

1. **First optimize queries and strengthen tenant-scoped relationships, retaining all 46 tables.** There are concrete N+1 query patterns, expensive snapshot reads, missing database-enforced relationships, and queue-index candidates.
2. **Optionally consolidate two configuration tables into `tenant_integrations`**, if simpler maintenance is a priority: `sms_settings` and `ra_qr_settings`. This would reduce the final count from **46 to 44**, after a compatibility and verification period. It is not a demonstrated latency or storage win.
3. **Do not merge current state with history, identities with memberships, purchased rights with current plan offerings, or payment evidence with retry queues.** Those apparent duplications are mostly intentional and useful.
4. **Do not delete anything yet.** Even currently empty tables have live code paths and correctness responsibilities.

There is no evidence supporting a target such as "get down to 20 tables." A good result could be **46 better-constrained tables with far fewer database round trips**, rather than 44 tables with unchanged query behavior.

### The 41-table discrepancy

The current repository and the inspected local database both have **46 base tables: 44 application tables and 2 migration-management tables**.

- Migration 23, `ResearchPublishing1794700800000`, brought the count to 41, including migration metadata.
- Migration 24, `TelegramDelivery1794787200000`, added `telegram_bots`, `telegram_links`, `telegram_invites`, `telegram_updates`, and `telegram_deliveries`.
- All 24 migrations are recorded in the inspected database. Source checksums match a succeeded/reconciled attempt for each migration.
- Attempt history contains 23 succeeded entries and 1 reconciled entry. Reconciliation is not, by itself, evidence of an unresolved failure.
- A different environment could still have 41 tables; **production was not connected to or inspected**.

Evidence: `database/catalog.ts:29`, `database/metadata.ts:5`, `database/migrations/1794700800000-ResearchPublishing.ts:8`, `database/migrations/1794787200000-TelegramDelivery.ts:7`, and the read-only database inventory.

## 2. What was checked, and confidence limits

### Completed

- Read the 24 migration definitions, metadata bootstrap, migration runner, and schema/configuration documentation.
- Inspected live metadata for **46 tables, 382 columns, 142 indexes, and 67 foreign-key constraints**. Index totals include primary, unique, and supporting indexes, not just manually named performance indexes.
- Obtained exact `COUNT(*)` results for every table in a read-only consistent-snapshot transaction.
- Traced application queries across authentication, organisations, tenancy/websites, documents, onboarding/KYC, payments, SMS, integrations, market setup, research publishing, and Telegram.
- Checked key test coverage and fixtures, including real-MariaDB integration tests. Tests were inspected, **not executed** for this documentation-only task.
- Ran ten aggregate relationship-integrity checks and six ordinary `EXPLAIN` plans. No personal row values, credentials, plaintext evidence, or decrypted configuration were collected in this report.
- Checked aggregate encrypted-payload sizes and the two apparent placeholder JSON columns.

### Important boundaries

- Server observed: **MariaDB 11.4.8**. The configured target is local `dev`.
- Local data is tiny: only six orders, eight research items, and four memberships. Its query plans are useful diagnostics, **not production-scale benchmarks**.
- `information_schema.TABLES.TABLE_ROWS` estimates differed materially from exact counts. The inventory below uses exact counts; allocated storage figures remain engine metadata, not a measurement of reclaimable filesystem space.
- No `ANALYZE TABLE`, executing query-profile command, DDL, migration runner, seed, application endpoint, or outbound provider call was used. `EXPLAIN` used read-only equivalents without row-lock clauses.
- Migration checksum agreement does not prove complete live DDL equivalence. Metadata was inspected, but a fresh-schema-versus-target `SHOW CREATE TABLE` comparison, including checks/triggers/defaults, remains a deployment prerequisite.
- No production workload, slow-query history, p95 latency, replication behavior, backup restore, or concurrent-load benchmark was available. Estimated benefits below are **query-count/structural benefits**, not promised speedup percentages.
- The report treats the repository's evidence-retention and security behavior as requirements to preserve. It does not independently certify regulatory compliance or prescribe new deletion periods.

## 3. Complete table-by-table disposition

Counts are a local development snapshot taken during this review, not product usage forecasts. "Keep" means retain the entity, not that every index or constraint is already ideal.

### 3.1 Identity, tenant boundaries, and website content: 10 tables

| #   | Table                      | Rows | Grain / principal relationship                                          | Decision and reason                                                                                                                                                                                                     |
| --- | -------------------------- | ---: | ----------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | `tenants`                  |    3 | One RA/tenant; PK `id`, unique `slug`                                   | **Keep.** Canonical identity/lifecycle and publication pointer. Do not turn this frequently locked/publicly projected row into a container for private configuration or PDFs. Review unused `settings_json` separately. |
| 2   | `auth_users`               |    5 | One shared login identity; unique `email`                               | **Keep.** A user can participate in multiple tenant contexts. Platform role, signup provenance, and global identity must remain separate from tenant-specific role/KYC.                                                 |
| 3   | `auth_accounts`            |    5 | Provider account/credential; FK `user_id`; unique provider/account pair | **Keep.** Better Auth maps this separately. One account per user in today's data does not establish a permanent 1:1 invariant.                                                                                          |
| 4   | `auth_sessions`            |   12 | Multiple sessions per user; unique token                                | **Keep.** Independent expiry, revocation, login provenance, and authentication-insert audit trigger. Never put a single current token on `auth_users`.                                                                  |
| 5   | `auth_verifications`       |    0 | Expiring identifier/value proofs                                        | **Keep.** Authentication-library lifecycle; an empty table is not unused functionality. Do not combine with SMS challenges.                                                                                             |
| 6   | `auth_rate_limits`         |    2 | Expiring counter per hashed bucket                                      | **Keep.** Fixed-window bucket semantics differ from recovery-send ledgers and OTP evidence. Existing bounded expiry cleanup is meaningful.                                                                              |
| 7   | `tenant_memberships`       |    4 | Tenant/user association; unique `(tenant_id,user_id)`                   | **Keep.** Tenant role, active/revoked state, verified mobile, capability policy, and onboarding projection. Do not merge into identity or KYC. Review unused `profile_json` separately.                                 |
| 8   | `organisation_invitations` |    5 | Invitation grant before membership exists                               | **Keep.** Expiry, hashed token, intended role, acceptance/revocation, and mail status have a different lifecycle from membership.                                                                                       |
| 9   | `website_revisions`        |   13 | Tenant/revision; mutable draft or published snapshot                    | **Keep.** Publication pointer, checksum, ancestry, and published content cannot be replaced by the latest tenant values.                                                                                                |
| 10  | `audit_events`             |  168 | Attributed event, tenant or platform scope                              | **Keep.** Common audit index/metadata and operation idempotency. It is not a substitute for encrypted domain snapshots or transport state machines.                                                                     |

Primary consumers: `backend/src/auth/config.ts:109`, `backend/src/auth/workspaces.ts:141`, `backend/src/organisations/service.ts:204`, `backend/src/database/operations.ts:409`, `backend/src/database/repositories.ts:19`.

### 3.2 Documents, onboarding, payments, and configuration: 13 tables

| #   | Table                     | Rows | Grain / principal relationship                                                     | Decision and reason                                                                                                                                                               |
| --- | ------------------------- | ---: | ---------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 11  | `documents`               |   11 | Immutable metadata for one external object; tenant/customer scope where applicable | **Keep.** Shared object authorization, checksum, MIME/size validation, and upload provenance. Different document kinds need different scopes.                                     |
| 12  | `document_storage_leases` |    0 | One fenced storage lease per tenant/platform scope                                 | **Keep.** Protects external transfers while releasing DB connections. A lease may exist before a document does; it is not a document column.                                      |
| 13  | `ra_agreement_settings`   |    1 | Optional current legal configuration per tenant                                    | **Keep.** Typed fields, reviewed state, annual-limit value, and its own version. Do not combine its approval/version with stationery or provider settings.                        |
| 14  | `subscription_plans`      |    3 | Multiple current product definitions per tenant                                    | **Keep.** Purchased orders must survive edits to plans. Prices/duration/descriptions are not customer entitlements by themselves.                                                 |
| 15  | `discount_codes`          |    1 | Multiple discount rules per tenant, optional plan scope                            | **Keep.** Independent code uniqueness, dates, limits, and scope. One plan may have multiple codes; a code may apply more broadly than one plan.                                   |
| 16  | `investor_kyc`            |    2 | Current KYC per membership; unique tenant/PAN hash                                 | **Keep.** Optional sensitive subscriber-specific state, not a mandatory property of every staff membership. Batch reads instead of merging.                                       |
| 17  | `kyc_history`             |    4 | Encrypted snapshot per tenant/member/version                                       | **Keep.** Multiple historical decisions must survive updates to the current KYC row. Generic audit metadata lacks equivalent evidence.                                            |
| 18  | `subscription_orders`     |    6 | Multiple frozen checkout/payment records per membership                            | **Keep, optimize access.** Historical agreement/pricing/signature and payment/entitlement facts. Its large snapshot deserves narrower list reads, not more merged payloads.       |
| 19  | `onboarding_deliveries`   |    2 | One retryable delivery job per paid order                                          | **Keep.** Although 1:1, mutable claim/retry state should not enlarge or increase contention on the retained financial/evidence row. Add a measured queue index.                   |
| 20  | `tenant_integrations`     |    2 | Versioned encrypted settings per `(tenant_id,kind)`                                | **Keep; optional consolidation target.** Currently only Telegram/payment kinds. Preserve per-kind validation and service ownership.                                               |
| 21  | `ra_qr_settings`          |    1 | Optional current encrypted QR configuration per tenant                             | **Optional merge** into `tenant_integrations`, kind `qr`. Same storage/version pattern; do not merge with order-frozen QR evidence.                                               |
| 22  | `qr_payment_attempts`     |    1 | At most one QR claim/review record per order, despite plural name                  | **Keep.** Frozen receiving details, image proof, unique tenant/reference digest, independent review version and status. Subtype payload is substantial.                           |
| 23  | `ra_letterhead_settings`  |    1 | Optional encrypted stationery/PDF configuration per tenant                         | **Keep for now.** Large `LONGTEXT` payload with distinct validation/default/reset semantics and optimistic version. The benefit of putting it in a shared config table is weaker. |

Primary consumers: `backend/src/documents/service.ts`, `backend/src/documents/lease.ts:15`, `backend/src/onboarding/service.ts:360`, `backend/src/onboarding/service.ts:905`, `backend/src/onboarding/service.ts:1452`, `backend/src/onboarding/service.ts:1919`, `backend/src/integrations/service.ts:113`.

### 3.3 SMS and account recovery: 7 tables

| #   | Table                      | Rows | Grain / principal relationship                                       | Decision and reason                                                                                                                                                  |
| --- | -------------------------- | ---: | -------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 24  | `sms_settings`             |    1 | Encrypted tenant sender/templates plus indexed vendor-account digest | **Optional merge** into `tenant_integrations`, kind `sms`. Preserve `vendor_user_hash` as a searchable relational field, not only encrypted JSON.                    |
| 25  | `sms_mutex`                |    1 | Singleton row for cross-replica SMS decisions                        | **Keep.** A global quota lock, not business data. Deleting it saves almost nothing and causes SMS operations to fail. Replacing it is a separate concurrency design. |
| 26  | `sms_challenges`           |    3 | OTP/recovery challenge scoped to tenant, membership, user, purpose   | **Keep.** Mutable proof state, expiration/consumption, credential binding, and sends/attempts. Distinct from delivery-attempt history.                               |
| 27  | `sms_events`               |    3 | Send reservation/outcome or wrong-code attempt                       | **Keep.** Durable retry idempotency, rolling quotas, encrypted communication evidence, and multiple events per challenge. Tighten tuple integrity.                   |
| 28  | `sms_security_notices`     |    0 | Retryable security-email notice per event/user                       | **Keep.** A user can require multiple notices. Queue lifecycle must not be collapsed into a single user flag.                                                        |
| 29  | `account_recovery_mobiles` |    0 | Optional explicitly enrolled recovery number per global identity     | **Keep.** Global uniqueness and enrollment/disable semantics differ from tenant-scoped verified membership mobiles and KYC snapshots.                                |
| 30  | `recovery_email_sends`     |    0 | Durable timestamp reservation per password-reset email attempt       | **Keep.** A rolling-window ledger, not a fixed-window rate bucket or "last emailed" user timestamp. Failed mail still consumes an attempt.                           |

Primary consumers: `backend/src/sms/service.ts:101`, `backend/src/sms/service.ts:525`, `backend/src/sms/service.ts:727`, `backend/src/sms/service.ts:921`, `backend/src/auth/recovery-limits.ts:13`, `backend/src/auth/rate-limit.ts:18`.

### 3.4 Market declarations and research: 9 tables

| #   | Table                      | Rows | Grain / principal relationship                          | Decision and reason                                                                                                                                                                                                                                                                                                                                                                    |
| --- | -------------------------- | ---: | ------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 31  | `ra_market_state`          |    1 | Current encrypted declaration/register state per tenant | **Keep, but investigate growth.** State holds arrays capped operationally at 10,000 aggregate entries, while each mutation also saves a full encrypted snapshot in `ra_market_events`. The mutable projection/version guard is useful; measure ciphertext size, write amplification, and history-read requirements before considering normalized current records or periodic archives. |
| 32  | `ra_market_events`         |    7 | Encrypted immutable state snapshot per tenant/version   | **Keep.** Historical declarations and publication-related register evidence cannot be overwritten with current state.                                                                                                                                                                                                                                                                  |
| 33  | `research_plan_offerings`  |    7 | Multiple offerings per current plan                     | **Keep.** Small relational association; add its missing plan FK and offering-domain check. Do not replace a many-valued relationship with comma-separated text.                                                                                                                                                                                                                        |
| 34  | `research_order_offerings` |    4 | Multiple frozen offering grants per order               | **Keep.** Quote-time rights deliberately diverge from later plan edits. Add missing order FK; preserve purchase history.                                                                                                                                                                                                                                                               |
| 35  | `research_items`           |    8 | Editable/current recommendation projection              | **Keep.** Draft and latest-revision pointer differ from immutable publication history. Batch its read projection.                                                                                                                                                                                                                                                                      |
| 36  | `research_revisions`       |    2 | Immutable report snapshot per recommendation/version    | **Keep.** Multiple revisions per item. Add item relationship and tenant-safe keys.                                                                                                                                                                                                                                                                                                     |
| 37  | `research_recipients`      |    4 | Frozen recommendation/member audience grant             | **Keep.** Recommendation-level historical authorization differs from revision-level transport/read state.                                                                                                                                                                                                                                                                              |
| 38  | `research_deliveries`      |    4 | Per revision/member/channel outcome and read timestamp  | **Keep.** Currently dashboard/delivered rows. Strengthen revision/member scope; do not remove recommendation grants in its favor.                                                                                                                                                                                                                                                      |
| 39  | `research_groups`          |    1 | Reusable audience group with encrypted membership list  | **Keep.** Current group membership is not an immutable delivery audience. Consider normalization only if group querying becomes a demonstrated bottleneck.                                                                                                                                                                                                                             |

Primary consumers: `backend/src/market/service.ts:79`, `backend/src/market/entitlements.ts:5`, `backend/src/research/service.ts:153`, `backend/src/research/service.ts:395`, `backend/src/research/service.ts:792`.

### 3.5 Telegram and migration management: 7 tables

| #   | Table                 | Rows | Grain / principal relationship                                     | Decision and reason                                                                                                                                                                              |
| --- | --------------------- | ---: | ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 40  | `telegram_bots`       |    0 | Verified connected bot identity per tenant; globally unique bot ID | **Keep.** Saved credentials are in `tenant_integrations`; this is verified runtime connection state and webhook secret. Token changes intentionally invalidate the connection until reconnected. |
| 41  | `telegram_links`      |    0 | Verified membership-to-Telegram-account binding                    | **Keep.** Current verified state, unique tenant/account pair, encrypted contact proof, bot identity, and mobile digest. Add composite membership FK.                                             |
| 42  | `telegram_invites`    |    0 | At most one pending expiring linking proof per membership          | **Keep.** An invitation is not an established link; proof expiry/replace/consume differ from binding lifetime. Add composite FK and assess lookup index.                                         |
| 43  | `telegram_updates`    |    0 | Deduplication key per tenant/provider update ID                    | **Keep.** Webhook replay protection, not a membership attribute or delivery row. Empty before connection is normal.                                                                              |
| 44  | `telegram_deliveries` |    0 | Retry/outcome state per tenant/revision/member, bound to bot       | **Keep for now.** Potential future shared research-delivery model, but ambiguity/retry semantics and worker locking make immediate consolidation risky.                                          |
| 45  | `migrations`          |   24 | Applied migrations managed by TypeORM                              | **Keep.** Do not merge with attempt history or manually delete entries.                                                                                                                          |
| 46  | `migration_attempts`  |   24 | Each migration execution/recovery attempt and checksum             | **Keep.** Multiple attempts can exist for a migration; applied-state tracking and recovery evidence are different concepts.                                                                      |

Primary consumers: `backend/src/telegram/service.ts:94`, `backend/src/telegram/service.ts:296`, `backend/src/telegram/service.ts:440`, `backend/src/telegram/service.ts:471`, `database/runner.ts:9`.

## 4. Highest-value improvements: no table deletion required

### 4.1 Eliminate the onboarding roster N+1

**Evidence:** `backend/src/onboarding/service.ts:508` fetches up to 51 members and then performs one KYC query per member at line 513. These run sequentially inside the surrounding transaction.

**Plan:** Add a tenant-scoped `LEFT JOIN investor_kyc` to the member page, or fetch the page and batch-fetch KYC once. The relationship is at most one KYC row per membership, so this does not multiply roster rows.

- Preserve members with no KYC row, existing cursor ordering, 50-row output plus lookahead, and masking of PAN/DOB/family/document fields.
- Use explicit selected columns/aliases; do not expose the encrypted profile or accidentally shadow membership fields.
- Keep authorization and lock-order behavior intact; do not combine every authorization query into one locking join.
- Structural target: **1-2 roster/KYC queries instead of up to 51**, excluding authorization and other settings queries.

**Why not merge tables:** A join/batch resolves the round trips without mixing sensitive investor data into every staff/member record.

### 4.2 Batch research list projection

**Evidence:** `backend/src/research/service.ts:199` fetches a page, then calls `item()` for each of 20 results. The helper at line 153 independently queries latest revision, read state, owner recipient count, and optionally Telegram summary.

For a fully published 20-item page, this is up to **40 extra SELECTs for a subscriber**, **60 for an owner**, or **80 for an owner with the Telegram service**, in addition to authorization and page selection.

**Plan:** Read the authorized item page first, then batch latest revisions, current-user delivery state, grouped recipient counts, and grouped Telegram counts for only those IDs. Alternatively join the 1:1 projections into the page query and keep aggregations separate.

- Keep the item page as the cardinality anchor: never join recipients/deliveries before pagination in a way that duplicates items.
- Maintain draft privacy, historical grants, active-membership checks, unread semantics, ordering, and `hasMore`.
- Owner drafts with no latest revision must remain visible.
- Structural target: **at most four batched projection queries per page**, independent of item count, plus page selection and existing authorization.
- Consider cursor pagination for deep pages after the basic batch rewrite; do not change the external page contract casually.

The local subscriber list `EXPLAIN` uses `research_member` and item-PK lookups, with temporary/filesort work. That is not proof a new index will remove sorting: access is through a many-valued audience relation. Benchmark the rewritten query before denormalizing a feed.

### 4.3 Batch research eligibility and publication writes

**Evidence:** `backend/src/research/service.ts:434` allows up to 2,000 candidate subscribers. Lines 446 and 457 perform KYC and eligible-order reads inside the member loop. Up to roughly **4,000 per-member SELECTs** are possible before publication inserts. Dashboard inserts at line 809 and Telegram deduplication/inserts at lines 450/455 are also per recipient.

**Plan:** Load candidate IDs, KYC state, and qualifying order/offering rows in bounded set-based queries; group the result by membership. Batch dashboard/outbox inserts in bounded chunks within the publication transaction. The ~4,000 SELECT figure is the loop's upper bound at its 2,000-candidate limit, not proof every request reaches it; inspect actual publication/preview call paths to size the real workload.

Critical invariants:

- Keep tenant/user/session/member authorization and current locking-read semantics. Do not compute an audience outside the transaction and blindly publish it later.
- Match the selected plan and selected offering **on the same paid order**. Two different orders must not accidentally satisfy half the condition each.
- Require active subscriber membership, accepted KYC state, valid paid dates, agreement evidence, and the existing production/dev distinction.
- Preserve frozen audiences for subsequent revisions, recipient-summary exclusion categories, group intersections, and preview/publication fingerprint behavior.
- Preserve unique delivery keys and idempotency. Prefer explicit conflict handling to blanket `INSERT IGNORE`, which could hide unrelated bad data.
- Order locks deterministically; test changes against concurrent cancellation, revocation, KYC edits, and publication.

Related smaller opportunity: `offeringEligible()` in `backend/src/market/entitlements.ts:19` first runs generic research eligibility and then rechecks paid orders with offering grants. A shared carefully scoped eligibility query can remove repeated order reads without eliminating either offering table.

### 4.4 Stop loading every full order snapshot for ordinary lists

**Measured:** Six local `subscription_orders` rows contain **1,879,469 bytes** of `snapshot_cipher`, averaging **313,245 bytes**, maximum **463,928 bytes**. These are encrypted-column byte counts, not decoded file sizes.

**Evidence:** `backend/src/onboarding/service.ts:501` selects up to 50 whole orders, and `orderView()` at line 436 decrypts each snapshot. Snapshots intentionally include rendered agreement/document, stationery, customer facts, and settings frozen at quote time (`quote()` around lines 1004-1062).

**Plan, in order:**

1. Separate the lightweight order-list contract from selected-order agreement/detail/signature APIs. Inspect frontend and shared `OrderView` consumers before changing responses.
2. Select only operational columns for lists. If needed, add a small **encrypted, versioned list projection** for frozen fields such as plan name; do not silently put names or customer facts into plaintext.
3. Load the complete snapshot only for agreement preview/signing/detail/evidence operations.
4. Measure again. A physical `subscription_order_evidence` split or immutable external artifact store is a later option, not an initial requirement. Either may add tables rather than remove them.

Do not replace historical artwork, terms, pricing, or signatures with pointers to mutable current settings. Do not rebuild signed evidence during a migration. Preserve original bytes/hashes and all existing verification behavior.

### 4.5 Concurrency is a more important boundary than table count

Several read operations acquire `FOR UPDATE` on users, tenants, and memberships. The repository intentionally standardizes lock ordering in onboarding/integrations/SMS. Telegram sending additionally holds tenant/member/link locks across the provider call to prevent a completed relink racing a stale destination (`backend/src/telegram/service.ts:542`).

**Plan:** Measure transaction duration, lock waits, and pool saturation separately from SQL execution time. First shorten transactions by removing N+1 work. Any subsequent reduction in lock scope requires a fresh concurrency design and regression tests; do not simply remove locks or move provider calls out and assume behavior is equivalent.

`sms_mutex` and document fencing solve different problems. A generic lock table, an advisory lock, and an expiring fenced lease are not interchangeable.

## 5. Integrity improvements before consolidation

The earlier onboarding tables consistently use several composite tenant FKs. Some later research and Telegram tables rely more heavily on application validation. The local checks found **no violations in the checked data**, but several invalid combinations remain representable by direct SQL or a future faulty writer.

This is a hardening finding, **not evidence that the current public APIs allow cross-tenant access**.

### 5.1 Proposed relationship constraints

| Child relationship                                             | Current gap                                                       | Proposed enforcement                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| -------------------------------------------------------------- | ----------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `research_plan_offerings(tenant_id,plan_id)`                   | Only tenant FK                                                    | Composite FK to `subscription_plans(tenant_id,id)`, which already has the parent key.                                                                                                                                                                                                                                                                                                                                                                                             |
| `research_order_offerings(tenant_id,order_id)`                 | Only tenant FK                                                    | Composite FK to `subscription_orders(tenant_id,id)`, which already has the parent key.                                                                                                                                                                                                                                                                                                                                                                                            |
| `research_revisions(tenant_id,recommendation_id)`              | Only tenant FK                                                    | Add explicit scoped item key and FK to `research_items(tenant_id,id)`.                                                                                                                                                                                                                                                                                                                                                                                                            |
| `research_items` latest revision pointer                       | No revision FK; wrong-item revisions representable                | **Potential circular-FK design; do not assume this exact three-column constraint is valid.** First test a normalized unique parent key for `(tenant_id,recommendation_id,id)` against the child `(tenant_id,id,latest_revision_id)`, including nullable-pointer semantics, insert ordering, cyclic dependency, and InnoDB/MariaDB behavior. If awkward or unsupported, keep transactionally verified application invariant and enforce the simpler revision-to-item composite FK. |
| `research_recipients` item/member references                   | Separate ID FKs do not prove matching tenant                      | Composite item and membership FKs. Preserve existing PK and historical grants.                                                                                                                                                                                                                                                                                                                                                                                                    |
| `research_deliveries` revision/member references               | Only tenant FK                                                    | Scoped revision and membership FKs, with the required parent scoped key.                                                                                                                                                                                                                                                                                                                                                                                                          |
| `telegram_links`, `telegram_invites` membership references     | Separate tenant and membership FKs                                | Composite `(tenant_id,membership_id)` FK to `tenant_memberships(tenant_id,id)`.                                                                                                                                                                                                                                                                                                                                                                                                   |
| `telegram_deliveries` revision/member references               | ID-only parent references                                         | Composite scoped revision/member FKs; keep the unique delivery key.                                                                                                                                                                                                                                                                                                                                                                                                               |
| `sms_challenges` user/member relationship                      | Membership is tenant-scoped, but user is independently referenced | Consider an explicit `(tenant_id,membership_id,user_id)` FK to a suitable membership tuple key.                                                                                                                                                                                                                                                                                                                                                                                   |
| `sms_events` challenge scope                                   | Challenge ID FK only; copied tenant/user can disagree             | Consider tuple FK `(tenant_id,user_id,challenge_id)` against a corresponding unique challenge tuple. Preserve event indexes and request idempotency.                                                                                                                                                                                                                                                                                                                              |
| `investor_kyc.evidence_id`, order agreement/invoice references | Document ID FKs do not prove customer/tenant scope                | Retain application checks; design scoped document tuple keys/FKs for these customer-bound usages after validating legacy document kinds and scope. Do not make all documents customer-bound.                                                                                                                                                                                                                                                                                      |

Additional guardrails:

- Add offering-domain checks for the current contract values: `equity`, `futures`, `options`, `hedges` (`packages/contracts/src/market.ts:3`). Keep the contract and database evolution coordinated.
- Evaluate positive version and status/channel checks for research/Telegram tables currently using unconstrained strings. Inventory every writer and legacy value first.
- Keep `ON DELETE RESTRICT` for retained evidence; do not add cascades merely to make migrations easier.
- Match column type, length, charset, collation, and index order exactly. A globally unique `id` does not itself enforce that a second `tenant_id` column is correct.
- Parent scoped keys for latest-revision ownership and delivery references may require distinct indexes. Inspect existing left-prefix coverage; account for added write/storage cost rather than blindly adding every suggested index.
- Do **not** FK historical Telegram delivery `bot_id` to the current bot row: reconnecting/replacing a bot must not erase or invalidate past outcomes. Do not force every market-event actor string to be an auth-user FK without checking supported actor formats.

### 5.2 Read-only checks completed

All returned zero violations:

1. Plan offering without a same-tenant plan.
2. Order offering without a same-tenant order.
3. Research revision without a same-tenant item.
4. Item latest revision not belonging to that same tenant/item.
5. Recipient with mismatched tenant/item/member scope.
6. Research delivery with mismatched revision/member scope.
7. SMS event whose tenant/user disagrees with its challenge.
8. SMS challenge whose user disagrees with its membership.
9. KYC evidence document with incorrect tenant/customer/kind.
10. Agreement/invoice document reference with incorrect tenant/customer scope.

These are selective relationship checks, not an exhaustive audit of every domain invariant. Telegram tables were empty, so their production-data compatibility remains untested. Rerun preflight checks against each actual migration target, then stop on conflicts rather than deleting or guessing repairs.

## 6. Index and query-plan worklist

These are **candidates to benchmark**, not a ready-to-run blanket migration. The live index inventory already includes automatically created FK-supporting indexes.

| Path                                                       | Observed / source issue                                                                            | Candidate action                                                                                                                                                                                                      | Acceptance condition                                                                                                                                                                   |
| ---------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Onboarding delivery claim (`onboarding/service.ts:1919`)   | Live table has only order PK; local `EXPLAIN` shows `ALL`, no candidate key, filesort              | Benchmark an `available_at`-leading index versus `(status,available_at,order_id)` with a suitable claim-query rewrite. Existing `status <> 'sent'` and lease OR predicate complicate a simple equality-prefix design. | Bounded rows examined as sent history grows; same retry/expired-lease behavior; no starvation or duplicate claim.                                                                      |
| Cashfree reconciliation (`onboarding/service.ts:2078`)     | Global pending scan ordered by `COALESCE(last_reconciled_at,created_at)`; local temporary/filesort | First test `(status,payment_method)` to narrow candidates. If scheduling volume warrants it, add a maintained `next_reconcile_at` field and query/index designed together.                                            | Correct legacy NULL-method eligibility, fair scheduling, stable backlog age, fewer examined rows. Do not claim a status index solves expression ordering.                              |
| Paid offering eligibility (`research/service.ts:457`)      | Existing member/time index is not specifically a status/expiry eligibility index                   | Compare `(tenant_id,membership_id,status,ends_at)` and workload-dependent offering-first lookup `(tenant_id,offering,order_id)`.                                                                                      | Representative active/expired-order cardinalities show improvement. Both date bounds cannot automatically become equally selective range scans. Avoid both additions unless justified. |
| Subscriber research page (`research/service.ts:214`)       | Recipient index then item PK; local temporary/filesort                                             | Batch projection first; benchmark cursor query. Do not duplicate recipient index already present as `research_member(tenant_id,membership_id)`.                                                                       | Stable bounded page cost on skewed recipient histories; grants remain correct.                                                                                                         |
| Telegram pending invite lookup (`telegram/service.ts:371`) | Tenant PK prefix only for lookup by Telegram user                                                  | Consider `(tenant_id,telegram_user_id,expires_at)`; separate expiry-leading index only if an approved cleanup job needs it.                                                                                           | Improve large-tenant lookup; do not infer urgency from an empty local table.                                                                                                           |
| Telegram expired send recovery (`telegram/service.ts:473`) | Existing queue index is `(status,available_at)`, but recovery filters `lease_until`                | Consider `(status,lease_until)` independently of the pending-work index.                                                                                                                                              | Efficient large-outbox recovery without replaying ambiguous sends.                                                                                                                     |
| Invitation history (`organisations/service.ts:306`)        | Tenant list orders by `created_at`, currently tenant/email and expiry indexes                      | Consider `(tenant_id,created_at,id)` with a deterministic ID tiebreaker in the query.                                                                                                                                 | Benefit under realistic invitation history, not five local rows.                                                                                                                       |
| Recovery-email cleanup                                     | Current `(user_id,created_at)` serves per-user quota reads, not global age pruning                 | Add an age-leading index only together with a reviewed retention/cleanup design.                                                                                                                                      | Preserve rolling quota windows, cooldown, audit needs, and holds.                                                                                                                      |

Do not remove apparently redundant indexes until checking FK requirements, uniqueness, actual query plans, and the exact MariaDB version. An index's presence is not proof it is used, and a tiny-table full scan is not automatically a defect.

### Local storage observations

- Engine-reported allocated table/index bytes total **5,865,472 bytes (about 5.59 MiB)**. This excludes broader database/server storage and is not a reclaim estimate.
- `subscription_orders` is the largest table by the observed allocation. The six large encrypted snapshots are more relevant to payload reads than having two additional small configuration tables.
- One QR attempt contains **173,931 bytes of configuration ciphertext** and **173,968 bytes of proof ciphertext**. Merging it into an order would move those bytes, not remove them.
- Exact current counts do not establish future growth rates. Estimate orders, revisions x recipients, SMS events, and webhook updates from anticipated traffic before capacity planning.

## 7. Optional approved consolidation: private settings, 46 -> 44

### 7.1 Scope and rationale

Merge only:

- `sms_settings` -> `tenant_integrations` with `kind='sms'`.
- `ra_qr_settings` -> `tenant_integrations` with `kind='qr'`.

All three use tenant-owned versioned encrypted configuration. Consolidating persistence helpers and migrations can reduce duplication. **The authorization, validation, audit actions, provider restrictions, and version scope remain domain-specific.** Sharing storage does not mean exposing a generic arbitrary-settings API.

Do not include `ra_agreement_settings`, `ra_letterhead_settings`, `ra_market_state`, or `telegram_bots` in this first consolidation.

### 7.2 Exact proposed column mapping

| Source                          | Target in `tenant_integrations`                                                | Preservation rule                                                                    |
| ------------------------------- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `sms_settings.tenant_id`        | `tenant_id`                                                                    | Same tenant FK and tenant UUID representation.                                       |
| SMS row type                    | `kind='sms'`                                                                   | Extend the allowed-kind constraint.                                                  |
| `sms_settings.config_cipher`    | `config_cipher`                                                                | Widen target `TEXT` to `MEDIUMTEXT`; preserve bytes, encryption format, and key.     |
| `sms_settings.version`          | `version`                                                                      | Preserve exact current version; independent of QR/Telegram/payment versions.         |
| `sms_settings.vendor_user_hash` | New nullable `vendor_user_hash CHAR(64) CHARACTER SET ascii COLLATE ascii_bin` | Required for SMS rows, NULL for non-SMS rows; retain non-unique digest lookup index. |
| `ra_qr_settings.tenant_id`      | `tenant_id`                                                                    | Same tenant scope.                                                                   |
| QR row type                     | `kind='qr'`                                                                    | Separate record from Cashfree `kind='payment'`.                                      |
| `ra_qr_settings.config_cipher`  | `config_cipher`                                                                | Preserve complete encrypted current configuration, including image.                  |
| `ra_qr_settings.version`        | `version`                                                                      | Preserve optimistic version, including absence-as-version-zero behavior.             |

Target design retains primary key `(tenant_id,kind)` and tenant FK. Extend allowed kinds to `telegram`, `payment`, `sms`, `qr`. Add a check equivalent to:

```sql
(kind = 'sms' AND vendor_user_hash IS NOT NULL)
OR (kind <> 'sms' AND vendor_user_hash IS NULL)
```

Do **not** make the SMS vendor digest globally unique: the current schema does not enforce it, so first check duplicates and obtain product approval. Do not put the digest only inside ciphertext, because quota ownership lookups need it.

A positive `version` check is desirable only after checking all existing rows and writers. Optional/unconfigured rows should remain absent, not be invented as empty configuration during backfill.

### 7.3 Application changes required

- Introduce a narrow private configuration repository with typed operations for SMS and QR; preserve separate service interfaces and route validation.
- Update SMS configuration reads/writes and shared vendor-account lookups in `backend/src/sms/service.ts`, including the query currently at line 500.
- Update QR configuration reads/writes in `backend/src/onboarding/service.ts:1452`; keep order-bound `qr_payment_attempts` unchanged.
- Keep Telegram/payment reads scoped by kind. Never fetch all configuration ciphertext to serve a single settings tab.
- Preserve existing encryption-key handling and redacted browser responses. Byte-copy current ciphertext where formats are identical; validate decryption compatibility in controlled tests without logging values.
- Preserve source-specific audit actions and per-kind optimistic concurrency. The existing payment credential lock must not begin blocking QR settings.
- Update SQL fixtures, migration tests, relevant service/integration tests, and schema docs. Do not edit previously applied migrations.

### 7.4 Expected benefit and trade-off

**Benefit:** Two fewer persistence schemas and less repetitive storage plumbing. Some combined settings reads could be batched within an already authorized transaction.

**Not established:** Faster individual settings queries, smaller evidence payloads, or meaningful storage savings. Each current settings read is already a tenant-key lookup. Changing two table names into two kinds does not eliminate a query unless the application changes too.

**Cost:** Conditional typed columns/checks in a shared table, broader access-review surface, compatibility migration, dual-write handling, and coupled schema evolution. The wider ciphertext column must not encourage unbounded configuration blobs.

**Decision:** Optional medium-priority maintenance refactor, after correctness/query improvements. If those costs outweigh the maintenance benefit, keep all three tables and only share repository code.

## 8. Other merge or column-move options considered

| Proposal                                                          | Verdict                         | Why / prerequisites                                                                                                                                                                                                                   |
| ----------------------------------------------------------------- | ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Merge `investor_kyc` into `tenant_memberships`                    | **Reject now**                  | Optional sensitive subtype; staff do not need KYC. Separate version/history/policy and PAN uniqueness remain necessary. Batch roster reads instead.                                                                                   |
| Move recovery-mobile fields into `auth_users`                     | **Reject now**                  | Physically possible 0:1 relationship, but broadens authentication-row privacy/locking responsibilities and requires adapter-safe extra fields. Minimal query benefit, substantial security regression surface.                        |
| Merge `auth_accounts` into `auth_users`                           | **Reject**                      | Provider-account relationship and Better Auth model mapping are not a guaranteed 1:1.                                                                                                                                                 |
| Move `onboarding_deliveries` columns into orders                  | **Reject now**                  | Would move `status`, attempts, availability, lease and sent timestamp into a hot financial/evidence table and require a second delivery-status namespace. A queue index fixes the immediate problem more directly.                    |
| Move `qr_payment_attempts` columns into orders                    | **Reject now**                  | Nullable payment-subtype fields, large proof/config payloads, separate review version/status and unique reference enforcement. No meaningful benefit from removing one already-scoped join.                                           |
| Combine `research_plan_offerings` and `research_order_offerings`  | **Reject**                      | Mutable catalog versus immutable purchased rights. A polymorphic owner column weakens FKs; using today's plan rights changes history.                                                                                                 |
| Replace offering tables with JSON/bitmasks                        | **Reject now**                  | Removes FK/checkable rows and makes eligibility queries harder to evolve. Current problem is batching/constraints, not a four-value association table.                                                                                |
| Merge `research_recipients` into deliveries                       | **Reject**                      | Grant grain is recommendation/member; delivery grain is revision/member/channel. Read/transport retention must not decide authorization. `research_deliveries` has a unique tenant/revision/member/channel key and a `read_at` field. |
| Merge `research_revisions` into items                             | **Reject**                      | Erases or complicates immutable multi-version evidence and draft-versus-published semantics.                                                                                                                                          |
| Merge `kyc_history` / `ra_market_events` into `audit_events`      | **Reject**                      | Dedicated encrypted snapshots and unique version boundaries do not match generic bounded audit metadata. Metadata audit and domain evidence complement each other.                                                                    |
| Drop `ra_market_state`, derive latest event on every read         | **Defer, not recommended**      | Possible projection simplification, but changes locking/current-state handling and couples every current read to retained history. Only one small current row per tenant is saved.                                                    |
| Put every private setting on `tenants`                            | **Reject**                      | Public/lifecycle row becomes a large private hot row with independent versions and domain policies. Table adjacency is not a security or query optimization.                                                                          |
| Move letterhead into `tenant_integrations`                        | **Defer**                       | Could reduce another table but requires `LONGTEXT`, PDF validation and independent reset/version handling. Current separate storage is reasonable; no demonstrated joint-read benefit.                                                |
| Move verified bot fields into the Telegram integration row        | **Defer**                       | Must add typed globally unique bot ID, connected-token digest, username and encrypted webhook secret. Saved token versus verified connection remains a required distinction. Avoid generic-config sprawl for one table.               |
| Merge Telegram invites and links                                  | **Reject now**                  | Pending proof and active binding can have different lifetimes; mixing them adds nullable proof/contact fields and risks deleting the binding when an invite expires.                                                                  |
| Generic outbox for onboarding, SMS notices, research and Telegram | **Reject as first step**        | Different payload FKs, authorization, retry rules and retention. A polymorphic entity ID gives up integrity unless a much larger typed design is introduced.                                                                          |
| Normalize encrypted research group members into a new join table  | **Conditional future addition** | Useful for reverse lookup/FKs at scale, but changes confidentiality of membership IDs and adds a table. Frozen recipients still remain separate.                                                                                      |

### 8.1 A credible later option: unify research transport records

`research_deliveries` already has a `channel` column. It could eventually host Telegram rows, eliminating `telegram_deliveries` without touching audience grants.

Mapping would require:

- Copy `id`, `tenant_id`, `revision_id`, `membership_id`, `status`, `attempts` unchanged, with `channel='telegram'`.
- Add nullable `bot_id`, `available_at`, and `lease_until` columns with channel-specific checks. Dashboard `read_at` retains its existing meaning.
- Preserve `(tenant_id,revision_id,membership_id,channel)` uniqueness; check UUID/key collisions before copying.
- Handle `created_at` explicitly: Telegram rows currently have no such field. Do not invent an authoritative enqueue timestamp from `available_at` after retries. Choose nullable/unknown provenance or another documented historical migration policy.
- Preserve Telegram `pending/sending/delivered/skipped/failed/unknown` behavior. Expired sending leases become **unknown**, not automatically pending. SMTP/document retry rules are different.
- Preserve bot-identity binding, mobile revalidation, latest-revision check, current membership authorization, 429 retry limits, and no automatic resend of ambiguous successes.
- Keep dashboard visibility/read state independent of Telegram success. A failed Telegram call cannot revoke the dashboard grant.
- Add channel-aware claim/recovery indexes and update both service implementations and dashboards.

This would be a separate reviewed project. **Do not include its one-table reduction in the initial approved target.** There are no local Telegram deliveries with which to validate a real backfill yet; adversarial fixtures are necessary.

### 8.2 Column-level cleanup without merging entities

**Potentially unused placeholders:** `tenants.settings_json` and `tenant_memberships.profile_json` appear in insert/schema paths, without corresponding business-field reads in the inspected backend. Local aggregates show only default-shaped objects: three tenant rows and four membership rows. The foundation specification intentionally reserves both as bounded extension points, so removing them would be a deliberate specification change, not routine cleanup.

Before removing either:

1. Search all runtime, fixtures, seeds, scripts, exports, contracts, and external consumers, including implicit `SELECT *` behavior.
2. Inspect actual target keys and nondefault values, including missing/null schema versions; the local default-shape aggregate is not a full content audit.
3. Decide whether the extension point is intentionally reserved. Keep if it has an actual near-term owner.
4. If obsolete, stop writer dependence in one release and remove the column in a later forward migration after preserving any nondefault content.

Do not treat `capabilities_json` similarly: authorization actively reads it. Do not casually remove `onboarding_stage`: it is a maintained workflow projection whose consumers and transitions need an independent audit.

**Similar-looking fields with different meaning:**

- `auth_users.signup_phone`: initial unverified input/fallback, not proof.
- `tenant_memberships.mobile` / `mobile_verified_at`: tenant-specific operational verification.
- Encrypted KYC profile phone/name: reviewed/submitted identity facts.
- `account_recovery_mobiles`: explicitly enrolled global recovery destination.
- Frozen order profile/terms/price/stationery: historical checkout evidence.
- Tenant public profile versus `website_revisions.snapshot_json`: current canonical metadata versus published snapshot.

Document these sources of truth and their transition rules instead of consolidating them into one "phone," "profile," or "settings" field. Renaming or removing redundant data can happen later only with explicit semantic equivalence.

## 9. Retention, size, and operational housekeeping

The code has explicit cleanup for auth rate buckets and specific link/invite deletion paths. The inspected code does not provide a general age-based retention worker for every growing table.

Create a retention matrix before adding deletion jobs:

| Class                      | Examples                                                                                          | Policy direction                                                                                                                                       |
| -------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Expiring operational state | Auth rate limits, verifications/sessions, pending Telegram invites                                | Review library ownership and expiry semantics; bounded cleanup where permitted. Do not disable auditing or recovery protection.                        |
| Replay/quota reservations  | Telegram update IDs, recovery-email sends, SMS events                                             | Separate minimum security windows, provider replay behavior and evidence requirements. Do not delete all expired proofs as if attempts never happened. |
| Retained domain evidence   | Orders, QR claims, KYC history, market events, research revisions/grants, documents, audit events | Preserve under approved retention/hold policy with encryption-key custody and restore testing. No automatic cascade/drop policy proposed here.         |
| Delivery history           | Onboarding deliveries, SMS notices, research/Telegram outcomes                                    | Distinguish completed transport diagnostics from records needed for access, audit, deduplication, or ambiguous-send handling.                          |

The five empty Telegram tables and empty recovery tables are **not deletion candidates**. Conversely, an indefinitely growing event/outbox table can need a retention strategy even if the table count is small.

For large binaries, investigate immutable, authorized artifact storage only after the narrow-read change. Reusing the current `documents` table is not automatically safe: its kind/scope checks, Google Drive workflow, and customer authorization must accommodate QR proofs/stationery explicitly. No new blob bucket or public URL should bypass those controls.

## 10. Sequenced implementation plan for approval

### Phase 0 - Freeze a target baseline

**Deliverables:** Actual target schema/migration inventory, sanitized constraints/index report, workload/size baseline, agreed performance budgets and retention owners.

- Confirm which database/environment is being changed; repeat exact inventory there with bounded access.
- Compare target DDL, triggers, checks, collations and indexes with a freshly migrated **disposable** database. Never run bootstrap/seed/app migration commands just to inspect production.
- Save backup plus encryption-key recovery procedure; prove restore in isolation before destructive steps.
- Capture representative query counts, p50/p95 latency, bytes returned, rows examined, lock waits, pool saturation and queue age.
- Build synthetic fixtures at multiple scales, including many expired orders, many revisions/recipients, a skewed large tenant, and completed queue history. The six local orders are not a benchmark.

**Exit gate:** Known baseline, no unexplained drift, no unresolved orphan/scope conflicts, and test environment separated from retained development/production data.

### Phase 1 - Query improvements with the existing 46 tables

Implement as small independent changes:

1. Batch onboarding roster/KYC.
2. Batch research list projection and Telegram summaries.
3. Batch eligibility and publication/outbox inserts with current transaction guarantees.
4. Introduce lightweight order-list reads and selected-order detail loading.
5. Benchmark and add only justified queue/eligibility/lookup indexes.

**Exit gate:** Query-count targets from section 4 hold at page/audience limits; API behavior and concurrency tests pass; measured representative latency/lock duration does not regress. Table count stays **46**.

### Phase 2 - Constraint hardening

- Add the high-value offering, revision/item, recipient and delivery composite FKs first.
- Add SMS/document-scope improvements in smaller follow-ups after writer and legacy-row validation.
- Add carefully scoped domain checks; review parent keys and existing FK indexes.
- Use new registered migrations and updated manifests; never rewrite historical migration files.
- Test both a fresh install and an upgrade from the current 46-table baseline. Include intentionally corrupt fixtures to ensure the migration refuses unsafe data rather than silently dropping it.

**Exit gate:** Direct SQL cannot create the specifically prohibited tenant mismatches; normal application and rollback-compatible binaries still work. Recheck DDL cost and locking on the actual target version.

### Phase 3 - Optional two-table settings consolidation

Only if explicitly approved:

1. **Expand:** Widen `tenant_integrations.config_cipher`, extend kinds, add SMS digest column/index and compatible constraints. Do not drop sources.
2. **Compatibility release:** Introduce typed repository support. All relevant deployed API instances and workers must use one documented read authority and transactionally mirror old/new writes, preserving versions and deletions. Do not mix old-only writers with new-authoritative readers.
3. **Backfill:** Copy each source row under its existing tenant/domain serialization. Upsert only by an explicit version/conflict policy; do not overwrite a newer target with a stale snapshot. Preserve absence, ciphertext and digest exactly. Record resumable progress without secrets.
4. **Verify:** Compare exact row counts, tenant/type pairs, versions, ciphertext hashes, digest equality, missing-row behavior, and controlled read/decryption equivalence. Counts alone are insufficient.
5. **Cut over:** Flip reads to the target after fleet/version fencing. Retain transactional source mirroring through the rollback window. Exercise settings edits, unset/default behavior, SMS quotas, QR approval, token changes and Cashfree locks.
6. **Observe:** Monitor mismatch counters, version conflicts, latency, errors and stale writers for an agreed window covering real operations. Do not select a deletion date simply because a migration command passed.
7. **Retire writes:** After the rollback window, deploy target-only code and verify no active source readers/writers remain. Old binaries are now blocked from rollout.
8. **Contract:** In a separately approved, tested forward migration, drop only `sms_settings` and `ra_qr_settings` after checking no remaining FKs/consumers. Update the expected final inventory to **44**.

During expansion/backfill the table count remains 46. Do not "get to 44" by dropping source tables before compatibility is proven.

### Phase 4 - Optional later work

Reassess only from measurements: unified research transports, large-artifact/evidence storage, research group membership normalization, placeholders, and approved retention workers. Each has its own migration and privacy/concurrency review; none is required to complete phases 1-2.

## 11. Migration safety and rollback requirements

- The repository has a checksum-controlled, explicitly executed, forward-recovery migration system (`database/runner.ts:9`, `database/manifest.ts:15`). Keep that discipline. Schema synchronization is disabled.
- Do not assume a multi-statement DDL migration rolls back atomically. Rehearse interrupted DDL, metadata failure and explicit reconciliation on the observed MariaDB version.
- Determine supported ALTER algorithms/locking for each operation against a production-shaped clone. Adding FKs or changing ciphertext column types can have operational cost; do not promise online/instant behavior without testing.
- Before settings cutover, rollback means the old source remains authoritative and the new structure is additive.
- During the dual-write/read-cutover window, rollback is allowed only after verifying source parity, including concurrent updates and deletion/default semantics. Revert application read authority, not applied migration history.
- After source writes stop, old binaries cannot safely run without resynchronizing sources under a reviewed procedure.
- After source tables are dropped, rollback requires a forward recreation/backfill from the target or a coordinated restore with post-backup-write handling. A backup alone is not zero-data-loss rollback.
- Keep domain evidence and payload hashes intact. Do not rotate encryption keys or change encryption formats in the same migration as table consolidation.
- Do not disable FK checks and then assume reenabling them validates old rows. Preflight and validate explicitly; stop on disagreement.
- No blanket cascade deletes, table renames as an implicit compatibility strategy, or edits to `migrations`/`migration_attempts` to make deployment appear successful.

## 12. Verification checklist and affected code

### Required tests before any implementation is accepted

| Area                      | Acceptance cases                                                                                                                                                                                                                            |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Authentication / identity | Multiple sessions/providers; signup/login audit triggers; account recovery revokes sessions; global recovery enrollment stays independent of tenant mobile changes.                                                                         |
| Tenant isolation          | Cross-tenant item/revision/member/offering/document references rejected; existing API authorization remains unchanged; inactive/revoked membership denied.                                                                                  |
| Roster / lists            | No KYC row, partial KYC, masked fields, owner drafts, empty page, page boundaries, stable ordering, historical subscribers, read markers; bounded query count at maximum page size.                                                         |
| Entitlements              | Plan offerings edited after checkout; expired subscriptions; selected plan and offering on different orders; future dates; missing agreement; dev data in production; KYC changes; historical report access retained as designed.           |
| Publication               | Concurrent revision/publish, duplicate request, frozen audiences, large audience, multi-tenant fixture, batched-insert failure rollback, preview fingerprint, no duplicated dashboard/Telegram rows.                                        |
| Payments / settings       | Independent QR/Cashfree locks; tenant/reference uniqueness; rejected claims retained; quote retry; concurrent settings version conflict; absence/default behavior; existing ciphertext remains readable.                                    |
| Delivery / external work  | Claim races, worker crash, lease expiry, bounded retries, unknown Telegram success, 429 behavior, relink/revoke/mobile-change races, superseded revisions, storage-fencing failure and remote orphan handling.                              |
| Migration                 | Fresh install, upgrade from actual current schema, interrupted backfill, rerun/idempotency, malformed legacy row, mismatch refusal, simultaneous config update, mixed-version guard, rollback rehearsal, restored backup plus retained key. |
| Performance               | Compare fixed fixture datasets and workload concurrency; record query counts, bytes, p95, rows examined, lock waits and queue backlog. Reject a table-count reduction that regresses these.                                                 |

### Main implementation touchpoints

- `backend/src/onboarding/service.ts`, `backend/src/onboarding/eligibility.ts`: roster, order projections, QR settings, queues and eligibility.
- `backend/src/research/service.ts`, `backend/src/market/entitlements.ts`: page batches, audience computation, frozen rights and publication.
- `backend/src/sms/service.ts`, `backend/src/integrations/service.ts`, `backend/src/telegram/service.ts`: configuration ownership, digest lookup, versioning and transport behavior.
- `packages/contracts/src/onboarding.ts` and frontend order consumers: verify actual type ownership before changing order-list/detail contracts.
- New files under `database/migrations/`, registration in `database/catalog.ts`, migration-manifest generation and tests.
- `backend/tests/onboarding-service.test.ts`, `backend/tests/research.test.ts`, `backend/tests/market.test.ts`, `backend/tests/telegram.test.ts`, `backend/tests/sms.test.ts`, `backend/tests/qr-payments.test.ts`, `backend/tests/storage-lease.test.ts`, `backend/tests/integration/database.test.ts`, and the affected real-MariaDB integration suites.
- Review SQL-string fixtures, not just production service code: query-shape tests/mocks must not hide real database behavior.

### Documentation to update when implementation is approved

Review root `README.md`, `database/README.md`, `docs/DATABASE_DESIGN.md`, `docs/DATABASE_IMPLEMENTATION.md`, and affected feature documentation (`INVESTOR_ONBOARDING`, `MOBILE_VERIFICATION`, `QR_PAYMENTS`, `RECOMMENDATIONS`, `MARKET_SETUP`, `TELEGRAM`, `WEBSITE_EDITOR`, `BRANDING_AND_AGREEMENTS`, rollout/testing docs).

Keep historical migration counts historically accurate. Add a new current count instead of changing "migration 23 produced 41" to something that did not happen. Update tests asserting a final count only when the contraction migration actually exists.

Before any future commit, follow `.agents/skills/precommit-check/SKILL.md`, including documentation review; repairs use the companion fix skill when requested. This report does not authorize a commit, staging, or implementation.

## 13. Approval recommendation

**Approve first:** phases 0-2, retaining 46 tables, with separate reviewable changes for query batching, payload reads, measured indexes and tenant constraints.

**Approve optionally:** phase 3, merging only SMS and current QR configuration into `tenant_integrations`, with the explicit mapping and compatibility sequence above. Final target: **44 tables**, not a promise of a particular speedup.

**Do not approve yet:** generic outbox, auth/user merges, removal of history or entitlement tables, binary-storage redesign, unverified data deletion, or a table-count target detached from workload measurements.

The schema's main weakness is not that 46 tables exist. It is that some services use many small queries and later schema additions are less consistently constrained than the earlier core. Address those first; consolidate only where the data's meaning, lifecycle, and access rules actually match.
