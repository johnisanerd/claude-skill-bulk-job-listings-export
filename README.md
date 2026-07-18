# claude-skill-bulk-job-listings-export

A [Claude and agent skill](https://agentskills.io/specification) that exports Google Jobs listings in bulk to CSV, Excel, Sheets, or JSON, powered by the [Google Jobs Scraper API, Pay Per Result](https://apify.com/johnvc/google-jobs-scraper---pay-per-result?fpr=9n7kx3&fp_sid=skillrepo) on Apify. Installs in Claude Code, Cursor, and other skills-compatible agents.

## What it does

Turns a list of roles and markets into a deliverable file. The Actor writes flat rows, one per opening, so a dataset export drops straight into a spreadsheet or a database load with no reshaping. The skill covers multi-query batches, exclusion filters that shrink the file and the bill at the same time, and `job_id` dedupe across overlapping searches.

Billing is per delivered result, so a 500-row export costs 500 charges no matter how many pages Google needed to produce them. That is what makes a bulk pull quotable before anyone approves it.

## Install

```bash
npx skills add johnisanerd/claude-skill-bulk-job-listings-export
```

The skill lives in the `apify-bulk-job-listings-export/` folder. You can also copy that folder straight into your agent's skills directory.

## Powered by

- Actor: [Google Jobs Scraper API, Pay Per Result](https://apify.com/johnvc/google-jobs-scraper---pay-per-result?fpr=9n7kx3&fp_sid=skillrepo) (pay per result, MCP-ready)
- Companion skill: [claude-skill-google-jobs-scraper](https://github.com/johnisanerd/claude-skill-google-jobs-scraper)
