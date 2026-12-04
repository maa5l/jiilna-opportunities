# jiilna-opportunities

Live feed of training opportunities for the Jiilna platform: co-op training (`coop`), online training (`online`) and hackathons (`hackathon`).

- `opportunities.json` — the feed the platform reads
- `opportunities.csv` — same data for Excel

Raw feed URL:
https://raw.githubusercontent.com/maa5l/jiilna-opportunities/main/opportunities.json

## Fields
`id, type, status, title_ar, org, mode, location, eligibility, start_date, deadline, days_left, source_url, notes, verified_official_link, updated_at`

`status`: `open` (show), `verify` (admin must check before publishing), `closed` (hide).
`source_url` is the unique key for upserts. Many sources are aggregator sites, not the official application page: check `verified_official_link` before publishing.
