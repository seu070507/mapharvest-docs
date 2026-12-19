# MapHarvest: Google Maps Leads & Email Export

Official documentation, FAQ, and issue tracker for **MapHarvest** (v1.2.1), a local browser extension for exporting Google Maps business leads, phone numbers, website emails, and social profiles into Excel CSV or Google Sheets.

- **Official Website:** https://mapharvest.mifangame.fun/
- **Chrome Web Store:** https://chromewebstore.google.com/detail/bfijhmndmibnnjhdeanpgobmalffgihj
- **Microsoft Edge Add-ons:** https://microsoftedge.microsoft.com/addons/detail/cghephjemnngmjdpajimbhknmndemfam
- **Firefox Add-ons:** https://addons.mozilla.org/en-US/firefox/addon/mapharvest-leads-exporter/
- **Privacy Policy:** https://mapharvest.mifangame.fun/privacy
- **Support:** support@mifangame.fun

## What MapHarvest Does

MapHarvest exports public Google Maps business listings into Excel CSV or Google Sheets TSV locally in your browser without requiring an account, login, credit card, or Google Maps API key.

- **Free Per-Search Limit:** Up to 120 leads per search query (matching Google Maps' single-query feed cap) with instant Pause and Resume.
- **13 Exported Columns:** Search Query, Business Name, Category, Rating, Reviews, Phone, Email, Website, Facebook, Instagram, LinkedIn, Address, Google Maps URL.
- **Local Website Email & Social Extraction:** Visits each listing's website and contact page inside your browser to extract public emails and Facebook, Instagram, and LinkedIn links while filtering out `noreply`, `sentry.io`, `wixpress.com`, and asset filenames (such as `logo@2x.png`).
- **Pinned Side Panel & Folder Routing:** Dock MapHarvest as an in-page side panel on Google Maps while working, and save UTF-8 BOM RFC-4180 CSV files automatically under `{RootFolder}/{SearchQuery}/timestamp.csv` (with Excel phone protection) or copy TSV rows directly into Google Sheets.
- **Ads & Tracking Stripped:** Skips Sponsored ad cards and strips Google redirect wrappers plus `utm_*`, `gclid`, and `fbclid` parameters.
- **15 Regional Google Maps Domains:** Works across `.com`, `.co.uk`, `.ca`, `.com.au`, `.de`, `.fr`, `.es`, `.it`, `.co.jp`, `.com.hk`, `.com.sg`, `.com.br`, `.com.mx`, `.co.in`, and `maps.google.com`.

## Feature Comparison

| Feature | MapHarvest | Outscraper | Instant Data Scraper |
| :--- | :--- | :--- | :--- |
| Runs Locally in Browser | Yes (Chrome, Edge, Firefox) | No (Cloud) | Yes |
| Account / Login Required | No | Yes | No |
| Website Email & Socials | Built-in local scan | Paid add-on | No |
| Pinned Panel & Query Subfolders | Yes | Web dashboard | No |
| Excel Phone Protection & UTM Cleanup | Yes | Partial | No |
| Best Use Case | Fast local lists (up to 120/query) | 10,000+ nationwide cloud jobs | Generic non-Maps HTML tables |

## Guides & Troubleshooting

- [How to Export Google Maps Leads to Excel or Google Sheets](https://mapharvest.mifangame.fun/how-to-export-google-maps-to-excel)
- [MapHarvest vs Outscraper vs Instant Data Scraper](https://mapharvest.mifangame.fun/mapharvest-vs-outscraper-instant-data-scraper)
- [How to Extract Business Emails from Google Maps Listings](https://mapharvest.mifangame.fun/how-to-extract-business-emails-from-google-maps)
- [Why Google Maps Stops at 120 Results (and How to Collect More)](https://mapharvest.mifangame.fun/google-maps-120-results-limit-explained)

## Report an Issue

Open a [GitHub Issue](https://github.com/seu070507/mapharvest-docs/issues) or email `support@mifangame.fun` with your browser name, MapHarvest version, and the regional Google Maps domain you were using.
