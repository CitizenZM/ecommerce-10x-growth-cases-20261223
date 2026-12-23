# 10xgrowth.club: analysis of 26 e-commerce brands that grew 10x

This dataset holds one row (CSV) or one record (JSON) per case in the 10xgrowth.club case database: 26 brands whose published, dated figures show a growth multiple of at least 10x within a window of up to 36 months. Each record gives the start and end figures, the multiple, the window in months, the sales model, the levers and channels named in the case file, the evidence level and the linked public sources.

- Site: https://10xgrowth.club
- Research page (method, limits, citation, licence): https://10xgrowth.club/research
- Licence and attribution: see [LICENSE.md](LICENSE.md)
- Citation metadata: see [CITATION.cff](CITATION.cff)

## Files

| File | Contents | Size |
|------|----------|------|
| [data/cases.csv](data/cases.csv) | 26 rows, 23 columns, UTF-8 | 27 KB |
| [data/cases.json](data/cases.json) | 26 full records (timelines, facts, checklists, sources) | 126 KB |

The two files are the same files served at https://10xgrowth.club/data/cases.csv and https://10xgrowth.club/data/cases.json, byte for byte. Both hold the same 26 cases in the same order. The CSV is a flat table of the main fields; the JSON holds the full case records, including fields that the CSV does not carry.

## Column table (CSV, 23 columns)

| Column | Meaning |
|--------|---------|
| `slug` | URL slug of the case page |
| `brand` | Brand name |
| `url` | Brand website |
| `vertical` | Category used for the category hubs |
| `business_model` | Business model as written in the case file |
| `sales_model` | Grouped sales model (DTC, Hybrid, Retail-first, Online retailer, Marketplace-first, Other) |
| `evidence_level` | Verified, Reported or Estimated |
| `confidence` | Editor's confidence in the figures (high, medium, low) |
| `status` | `published`, or `review` while an editor check is pending |
| `start_type` | Metric at the start (for example revenue or net sales) |
| `start_value` | Start figure in the currency given |
| `start_currency` | ISO currency code |
| `start_period` | Period the start figure covers |
| `end_type` | Metric at the end (same type as the start) |
| `end_value` | End figure |
| `end_currency` | ISO currency code |
| `end_period` | Period the end figure covers |
| `window_months` | Months from the start period end to the end period end |
| `multiple` | `end_value` divided by `start_value`, one decimal |
| `source_count` | Number of linked sources |
| `source_urls` | Source URLs, separated by ` \| ` |
| `levers` | Levers named in the case file, separated by ` \| ` |
| `channels` | Channels named in the case file, separated by ` \| ` |

The JSON file has 21 top-level fields per record: `slug`, `brand`, `url`, `vertical`, `vertical_raw`, `business_model`, `one_liner`, `start_metric`, `end_metric`, `window_months`, `multiple`, `levers`, `channels`, `facts`, `timeline`, `steal_checklist`, `mistakes_or_risks`, `evidence_level`, `confidence`, `status`, `sources`.

## How records were selected

- A case is listed only if it passed the 10x rule: its published, dated figures show a multiple of 10x or more within a window of up to 36 months.
- The dataset holds the 26 published cases. Held or unpublished cases are not included.
- Multiples are cut off at 10x from below and windows at 36 months from above. Medians describe qualifying cases.

## Limits

Read these before you quote a number. They are taken from https://10xgrowth.club/research.

- **Brands were picked for growth.** The dataset is a sample of winners, not a sample of e-commerce. It says nothing about brands that tried the same levers and did not grow, so it cannot show which levers cause growth.
- **Survivorship bias.** Brands that grew and then disappeared, or that never published their figures, are missing. Public companies and well-covered brands are over-represented.
- **Small groups.** 26 cases split across categories, models and themes leaves single digits in most groups. Differences of one or two cases are not evidence of a pattern.
- **Free-text grouping.** Themes come from what editors wrote down, matched by keyword. Absence of a theme means it was not named, not that it was not used.
- **Evidence varies.** 11 cases rest on company or press statements rather than filings. Reported start figures can be rounded or partial-year; each case page states its basis.
- **Sources.** Figures come from the public sources linked on each case page. Check the source before you quote a number.

## How to cite

Citation text from https://10xgrowth.club/research:

> 10xgrowth.club (2026). Analysis of our dataset of 26 e-commerce brands that grew 10x or more. Data as of 2026-11-27. https://10xgrowth.club/research

## Licence

Attribution required. The full terms are in [LICENSE.md](LICENSE.md) and at https://10xgrowth.club/research#license.

## Links

- 10xgrowth.club: https://10xgrowth.club
- Research page (dataset, method, limits): https://10xgrowth.club/research
- Case database: https://10xgrowth.club/cases
- Method for the 10x rule: https://10xgrowth.club/methodology/10x-rule
