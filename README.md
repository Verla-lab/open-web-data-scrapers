![Verla Lab — Python data tools](verla.svg)

[Search all tools](https://verla-lab.github.io/open-web-data-scrapers/#tools) · [Try sample reports](https://verla-lab.github.io/open-web-data-scrapers/#samples) · [Download inventory CSV](inventory.csv)

# Open Web Data Scrapers · Python project directory

Find a Python tool by the task you want to complete. Each link opens the project with its own setup instructions. Most examples work from saved files. The Hacker News exporter also supports a live public API.

[Commerce](#commerce) · [Search and local listings](#search-and-local-listings) · [News and communities](#news-and-communities) · [Media and sports](#media-and-sports) · [Testing](#testing)

## Featured reports

- [Compare Google Play ratings by country](https://github.com/Verla-lab/google-play-rating-comparison#readme) — compare matched package IDs and keep missing scores blank. [App ratings CSV](play.csv)
- [Calculate Transfermarkt club shares](https://github.com/Verla-lab/transfermarkt-ranking-analysis#readme) — include every player tied at the cutoff. [Club shares CSV](ranks.csv)

## Start with a sample

Compare two inventory files in Python 3.9 or later. The example uses the standard library and fictional seller data.

```sh
git clone https://github.com/Verla-lab/amazon-seller-sku-diff.git
cd amazon-seller-sku-diff
python3 src/compare.py examples/before.csv examples/after.csv > report.csv
```

Open `report.csv` and look for `BLUE-01`. Its price drops from $24.90 to $19.90 and its quantity drops from 8 to 0. [Check the expected report](https://github.com/Verla-lab/amazon-seller-sku-diff/blob/main/examples/report.csv).

## Commerce

| Project | Input | Result |
| --- | --- | --- |
| [Mercado Libre prices](https://github.com/Verla-lab/mercado-libre-scraper#readme) | Item IDs · seller API | Compare Mexican product prices, promotional discounts and pack sizes. [Demo CSV](mercado.csv) |
| [eBay auction calendar](https://github.com/Verla-lab/ebay-scraper#readme) | Keyword · Browse API | Review current bids, Buy It Now offers and UTC closing times. [Demo CSV](auctions.csv) |
| [Shopify storefront check](https://github.com/Verla-lab/shopify-storefront-check#readme) | Launch plan CSV + saved product JSON | Compare prices and availability by variant ID · [Sample CSV](shopify.csv) |
| [TikTok Shop variant audit](https://github.com/Verla-lab/tiktok-shop-variant-audit#readme) | Normalized seller CSV | Missing SKUs, shared codes and incomplete stock · [Sample CSV](variants.csv) |
| [Walmart store stock](https://github.com/Verla-lab/walmart-store-stock-check#readme) | Shopping list + store inventory CSVs | Check which stores can fill the basket and distinguish shortages from missing quantities · [Sample CSV](store-stock.csv) |
| [Amazon inventory comparison](https://github.com/Verla-lab/amazon-seller-sku-diff#readme) | Two seller CSV exports | Price, stock and promotion changes by SKU |
| [Amazon product search](https://github.com/Verla-lab/amazon-product-data-python#readme) | Sample search results | Titles, prices, ratings and product links |
| [eBay listings](https://github.com/Verla-lab/ebay-listing-data-python#readme) | Sample listings | Asking prices, condition and shipping details |

## Search and local listings

| Project | Input | Result |
| --- | --- | --- |
| [Google search rank tracker](https://github.com/Verla-lab/google-search-rank-tracker-python#readme) | Two saved result sets | Ranking changes by keyword · [Sample CSV](https://github.com/Verla-lab/google-search-rank-tracker-python/blob/main/sample-output/rankings.csv) |
| [Google Play country ratings](https://github.com/Verla-lab/google-play-rating-comparison#readme) | Local JSON | Compare Android app ratings by package ID across two markets for ASO research. [Demo CSV](play.csv) |
| [Yelp business listings](https://github.com/Verla-lab/yelp-business-listings-python#readme) | Saved search page | Business names, categories, ratings and review counts |

## News and communities

| Project | Input | Result |
| --- | --- | --- |
| [Hacker News top stories](https://github.com/Verla-lab/hacker-news-scraper-python#readme) | Sample data or official API | Headlines, links, scores and UTC timestamps |
| [Reddit discussion links](https://github.com/Verla-lab/reddit-thread-links-csv#readme) | Saved community page | A reading list with duplicate threads removed |

## Media and sports

| Project | Input | Result |
| --- | --- | --- |
| [IMDb Top 250](https://github.com/Verla-lab/imdb-top250-csv-python#readme) | Saved chart | Film titles, ranks and available ratings |
| [Transfermarkt club shares](https://github.com/Verla-lab/transfermarkt-ranking-analysis#readme) | Local JSON | Calculate club shares of listed market value without splitting tied ranks or counting player profiles twice. [Demo CSV](ranks.csv) |
| [Transfermarkt market values](https://github.com/Verla-lab/transfermarkt-market-values-python#readme) | Fictional player table | Players, clubs, positions and displayed values |

## Testing

[Offline integration QA](https://github.com/Verla-lab/captcha-solver-integration-qa-harness#readme) tests how an integration handles simulated responses without contacting live websites.

## Using and maintaining this directory

- [Machine-readable index](catalog.json) · [Contribution guidelines](CONTRIBUTING.md) · [Verla Lab](https://github.com/Verla-lab)
- A listing means the repository and instructions are public. A sample that works offline does not establish live access or official platform support.
- When reporting an issue, include your Python version, a minimal synthetic input and the result you expected. Remove credentials and personal data.

## Repository standard

Every published scraper should include:

- A focused, site-specific use case
- A minimal local quick start
- Typed output models and JSON/CSV exporters
- Sanitized example output
- Offline fixtures and tests
- Pagination, rate-limit, and failure handling
- A last-verified date and maintenance status
- Responsible-use and security guidance

## Access-state model

Example of an access state for projects that support structured errors:

```json
{
  "status": "verification_required",
  "checkpoint": "interactive_verification",
  "retryable": false,
  "manual_action_required": true
}
```

When a site requires login, private access, payment, or human verification, the default behavior is to stop safely.

## Suggested repository layout

```text
project/
├── README.md
├── LICENSE
├── SECURITY.md
├── CONTRIBUTING.md
├── pyproject.toml
├── src/
├── examples/
├── fixtures/
├── tests/
├── sample-output/
│   ├── records.json
│   └── records.csv
└── .github/workflows/test.yml
```

## Responsible use

These projects are intended for public data, authorized research, QA, and personal automation. Users are responsible for reviewing website terms, robots guidance, rate limits, copyright, privacy obligations, and applicable laws.

Do not use these examples to access private or restricted data, automate account actions, collect sensitive personal information, or interfere with a service.

## Disclaimer

Verla Lab is not affiliated with the websites referenced by individual projects. Names and trademarks belong to their respective owners.
