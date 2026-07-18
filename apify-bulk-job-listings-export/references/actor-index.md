# Actor index: bulk job listings export

The primary Actor for this skill, plus the job-data Actors worth chaining when an export needs more than listings. The agent reads this after `SKILL.md` to pick the right Actor for a specific user intent.

| Platform | User intent | Actor ID | Tier | Notes |
|----------|-------------|----------|------|-------|
| Google Jobs | Bulk export listings to CSV, Excel, Sheets, or JSON at a known cost | `johnvc/google-jobs-scraper---pay-per-result` | community | Pay per result, so batch cost equals row count times price. Inputs: `query` (required), `location`, `country`, `language`, `google_domain`, `num_results` (10 to 1000), `company_filter_list`, `via_filter_list`. One flat row per listing, export-ready. |

## Chain with other job-data Actors

| User intent | Actor ID | Notes |
|-------------|----------|-------|
| Same Google Jobs data billed per page instead of per row | `johnvc/Google-Jobs-Scraper` | Page billing makes bulk totals harder to quote in advance, since partial pages cost the same as full ones. |
| LinkedIn-hosted listings and salary ranges to enrich the export | `johnvc/linkedin-jobs-api` | By keyword and location. |
| Employer reviews to append as a quality column | `johnvc/glassdoor-reviews-api` | Feed `company_name` from an exported row into it. |

## How to extend

1. Search candidates: `apify actors search "google jobs" --json --limit 20 --user-agent apify-awesome-skills/apify-bulk-job-listings-export 2>/dev/null`
2. Fetch the input schema: `apify actors info "johnvc/google-jobs-scraper---pay-per-result" --input --json --user-agent apify-awesome-skills/apify-bulk-job-listings-export 2>/dev/null`
3. Add a row above with the user intent that should trigger it.

Note: `Tier` here is `community` because these are third-party Actors published by John Cole on the Apify Store, not Apify-maintained Actors.
