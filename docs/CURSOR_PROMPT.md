You are working in the Jiilna platform repo (maa5l/jiilna-system). First inspect the repo and detect the stack (framework, DB/ORM, auth, i18n, admin area, UI kit, deployment) and follow its existing conventions. Where this prompt says "Supabase" or "Postgres" and the repo uses something else, adapt the same design to that stack. Do not refactor unrelated code.

## Goal
Add an "Opportunities" feature (co-op training, online training, hackathons) that is fed automatically and updates almost instantly from a public JSON feed, with an admin review step before anything is shown to visitors. The site and the feed are bilingual (Arabic default, RTL; English toggle).

## Data source (read-only)
- Feed: https://raw.githubusercontent.com/maa5l/jiilna-opportunities/main/opportunities.json
- Shape: { updated_at, count, items[] }. Item fields:
  id, type (coop|online|hackathon), status (open|verify|closed), title_ar, title_en, org, org_en, mode (in_person|online|hybrid), region, city, locality_type (city|village|national|online|other), location, location_en, eligibility, eligibility_en, start_date, deadline (YYYY-MM-DD|null), days_left, apply_url, contact_email, source_url (UNIQUE KEY), notes, notes_en, verified_official_link (bool), updated_at.
- region is one of: riyadh, makkah, madinah, qassim, eastern, asir, tabuk, hail, northern_borders, jazan, najran, baha, jouf, national, online, outside_ksa.
- The feed is rewritten daily with ~20 new items, all new items arrive with status "verify".

## 1. Database
- Table `opportunities` with the fields above (snake_case, same names), plus: `feed_id`, `admin_status` (pending|published|rejected, default pending), `locked_fields` (text[]), `first_seen_at`, `last_synced_at`, `created_at`, `updated_at`. Unique index on `source_url`. Indexes on (admin_status, deadline), region, type.
- Table `opportunity_sync_runs` (started_at, finished_at, feed_updated_at, feed_hash, inserted, updated, closed, errors jsonb, trigger: cron|webhook|manual).
- Public read policy: only rows with admin_status='published' AND (deadline IS NULL OR deadline >= current_date). Writes only for admins and the sync service role.

## 2. Sync job
- Function `syncOpportunities(trigger)`: fetch the feed (timeout 15s, send If-None-Match/ETag and skip when the content hash is unchanged), validate every item with a schema (zod or equivalent; reject the item, not the whole run, on a bad item and log it), then upsert by source_url.
- Merge rules: on INSERT set admin_status='pending'. On UPDATE never touch admin_status or any field listed in locked_fields; refresh the other fields from the feed. If the feed says status='closed' or deadline < today, set the row closed/hidden (it stops showing publicly) but never delete rows. Items missing from the feed are left untouched.
- Sanitise: apply_url/source_url must be http(s); contact_email must match a strict email regex; strip HTML from all text fields.
- Run it (a) hourly by cron (Supabase Edge Function + pg_cron, or the platform's scheduler), (b) instantly from a webhook, (c) from an admin "Sync now" button.
- Webhook endpoint POST /api/webhooks/opportunities: verify the GitHub `X-Hub-Signature-256` HMAC with env `OPPORTUNITIES_WEBHOOK_SECRET`, accept only push events on `main`, then run the sync. (The repo maa5l/jiilna-opportunities will have a GitHub webhook pointing to it, content type application/json.) Rate-limit it and return 200 quickly (run the sync async if needed).

## 3. Admin (inside the existing admin area, reuse its layout and auth)
- Page "الفرص / Opportunities" with tabs: Pending review (default), Published, Rejected, Closed.
- Table with filters (type, region, locality_type, verified link yes/no, search) and bulk actions: Publish, Reject.
- Detail/edit drawer: edit any field (AR and EN), mark verified_official_link, replace apply_url/contact_email. Editing a field adds it to locked_fields so the next sync does not overwrite it; show a lock icon and an "unlock" action.
- Warn before publishing an item whose verified_official_link is false or whose apply_url and contact_email are both empty (block publish if both are empty).
- Show last sync run (time, counts, errors) and the "Sync now" button.

## 4. Public page `/opportunities` (and `/en/opportunities` or the existing i18n pattern)
- Cards for published, not-expired items, sorted by nearest deadline; items without a deadline last. Each card: type badge, title (current language), organisation, region/city (+ "قرية/Village" tag when locality_type is village), mode (Online / In person / Hybrid), eligibility summary, deadline with "X days left" badge (highlight when ≤ 7 days), Apply button (apply_url, opens in a new tab with rel="noopener noreferrer") or "Email" button (mailto:) when only contact_email exists. Show a small note "check the official link" when verified_official_link is false.
- Filters: type, region (13 regions + online + national), locality (city/village), mode, "closing soon"; keyword search over AR and EN fields; filters reflected in the URL query.
- Realtime: subscribe to changes of published rows (Supabase Realtime or polling every 60s) so new opportunities appear without a refresh.
- Empty, loading and error states. SEO metadata and JSON-LD where suitable. Fully responsive, RTL-correct.
- Design: follow the existing platform UI. Jiilna identity: font Nunito (Latin and numbers), colours cream #fff5ec, orange #f49065, teal #065465, dark #302b2b; keep it simple, no visual clutter.

## 5. Security and quality
- Secrets only from env (OPPORTUNITIES_FEED_URL default to the URL above, OPPORTUNITIES_WEBHOOK_SECRET, service role key). Never expose the service role to the browser.
- Idempotent sync; safe to run concurrently (advisory lock or unique run guard).
- Tests: schema validation, merge rules (locked fields, admin_status preserved, closing), webhook signature (valid/invalid), URL/email sanitising.
- Migration files and a short README section: env vars, how to add the GitHub webhook (Payload URL, secret, push events), how to run the sync locally.

## Acceptance criteria
1. Running the sync on the current feed inserts 14+ rows as pending; none are visible publicly.
2. Publishing a row in admin makes it appear on /opportunities within a minute without reload.
3. A push to the feed repo triggers the webhook and the sync runs within seconds; an unchanged feed is a no-op.
4. Editing a field in admin survives the next sync.
5. Expired items disappear from the public page automatically.
6. Arabic and English both work, RTL layout correct, filters by all 13 regions work.

Before coding, show a short plan (files to add/change) and then implement it step by step.
