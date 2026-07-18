# Gotchas: bulk job listings export (johnvc/google-jobs-scraper---pay-per-result)

Cost guardrails, export formats, and error recovery for batch exports. The agent reads this on demand when sizing a batch or when a run fails.

## Cost guardrails

Pricing model: pay per event, and the only event is `result`, defined as a single item in the default dataset. Live prices at the time of writing:

| Discount tier | Price per result |
|---|---|
| FREE | $0.015 |
| BRONZE | $0.014 |
| SILVER | $0.014 |
| GOLD | $0.013 |

Confirm the live price on the Store card or with:

```bash
apify actors info "johnvc/google-jobs-scraper---pay-per-result" --json --user-agent apify-awesome-skills/apify-bulk-job-listings-export 2>/dev/null
```

Look at `pricingInfo`. Batch math is straightforward:

- 100-row export: about $1.50.
- 1,000-row export: about $15.
- 12 markets at 250 rows each (3,000 rows): about $45.

Suggested confirmation thresholds:

- Batch estimate over $5: warn the user.
- Batch estimate over $20: get explicit confirmation before running.
- Always present cost as "around $X". Google often returns fewer listings than requested, and you are billed only for rows delivered, so the real number lands at or under the estimate.

## Filters shrink the file and the bill

`company_filter_list` and `via_filter_list` drop matching listings during collection. Excluded rows never reach the dataset and never get charged, which is why filtering out staffing agencies and aggregator boards is worth doing before a large export rather than in the spreadsheet afterward.

Matching is case sensitive by default. Set `company_filter_regex` to true to catch name variants such as "Acme", "ACME", and "Acme GmbH" with one pattern.

## Export formats

The dataset is flat, one row per listing, so Apify's native exports work without reshaping.

```bash
apify datasets get-items DATASET_ID --format json --user-agent apify-awesome-skills/apify-bulk-job-listings-export 2>/dev/null > job_listings.json
```

CSV and Excel come from the dataset export endpoint, which accepts `format=csv`, `format=xlsx`, and `format=xml`:

```bash
curl -sG "https://api.apify.com/v2/datasets/DATASET_ID/items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  --data-urlencode "format=csv" \
  > job_listings.csv
```

Notes on the tabular formats:

- `job_highlights`, `apply_options`, `extensions`, and `detected_extensions` are nested. CSV and Excel exports expand them into bracketed sub-columns, which is correct but wide. For a human-readable sheet, use a dataset view or select a narrow field list such as `title`, `company_name`, `location`, `via`, `source_link`, and `detected_extensions.posted_at`.
- `description` holds the full posting text, frequently 1,500 characters or more. It will blow out column widths in a spreadsheet. Drop it when the deliverable is a review sheet, keep it when the deliverable is a database load.
- Concatenating several runs is safe because every row carries `query`, `country`, `language`, `google_domain`, and `search_timestamp`.

## Common errors

| Error | Cause | Fix |
|-------|-------|-----|
| Empty dataset | No `country` and no `language` sent, so Google Jobs returned nothing | Send both explicitly on every run in the batch. |
| Row count below `num_results` | Google had fewer listings for that query | Expected. Billed on delivered rows only. |
| A single row describing insufficient funds | Balance below the estimated row count | Add funds or lower `num_results`. The Actor writes this row deliberately so the failure shows up in the export. |
| Duplicate postings across markets | Overlapping city or radius searches | Dedupe on `job_id` after merging. |
| Non-US city returns nothing on the first pass | Google location targeting missed | The Actor retries automatically with the location merged into the query. |

## Actor-specific notes

- `num_results` floor is 10 and ceiling is 1,000. Exports above 1,000 rows need several runs split by query or market.
- Keep one run per query and market pair. A failure then costs one slice of the batch instead of the whole thing.
- `title` and `job_title` are the same string on every row. Keep one column in the export.
- `pages_processed` came back as 0 on a verified 10-result run. Do not report it; count rows.
- `posted_at` inside `detected_extensions` is relative ("22 hours ago"). Convert to timestamps before the file goes into a database with a date column.
- `detected_extensions` carries `posted_at` and `schedule_type` on every row. `work_from_home` and `qualifications` appear only when that listing advertises them, so those columns will be sparse.
- No numeric salary field. Do not promise a salary column.
- `job_id` is the dedupe key. `source_link` and `apply_options` carry the links a job board or ATS needs.
