# jiilna-opportunities

Live feed of training opportunities for the Jiilna platform: co-op training (`coop`), online training (`online`) and hackathons (`hackathon`).

- `opportunities.json` — the feed the platform reads
- `opportunities.csv` — same data for Excel

Raw feed URL:
https://raw.githubusercontent.com/maa5l/jiilna-opportunities/main/opportunities.json

## Fields
`id, type, status, title_ar, title_en, org, org_en, mode, region, city, locality_type, location, location_en, eligibility, eligibility_en, start_date, deadline, days_left, apply_url, contact_email, source_url, notes, notes_en, verified_official_link, updated_at`

`region`: `riyadh, makkah, madinah, qassim, eastern, asir, tabuk, hail, northern_borders, jazan, najran, baha, jouf` (the 13 regions), or `national`, `online`, `outside_ksa`.
`locality_type`: `city | village | national | online | other`. `city` holds the city or village name (Arabic).
`apply_url` is where to apply; `contact_email` only if it appears in the source (never guessed). At least one of the two must be present for new items.

`status`: `open` (show), `verify` (admin must check before publishing), `closed` (hide).
`source_url` is the unique key for upserts. Many sources are aggregator sites, not the official application page: check `verified_official_link` before publishing.
