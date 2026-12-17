# MapHarvest — Local Google Maps Leads Exporter

Official documentation, FAQ, and bug/feature tracker for **MapHarvest** (v1.1.0).

- **Website:** https://mapharvest.mifangame.fun/
- **Chrome Web Store:** https://chromewebstore.google.com/detail/bfijhmndmibnnjhdeanpgobmalffgihj
- **Microsoft Edge Add-ons:** https://microsoftedge.microsoft.com/addons/detail/cghephjemnngmjdpajimbhknmndemfam
- **Privacy Policy:** https://mapharvest.mifangame.fun/privacy
- **Support:** support@mifangame.fun

## What MapHarvest Does

MapHarvest is a free, local browser extension that exports public Google Maps business listings into Excel CSV or Google Sheets TSV without requiring an account, login, or Google Maps API key.

- **Free Per-Search Limits:** 30, 60, or 120 leads per search query (matching Google Maps' ~120 single-query feed limit).
- **13 Exported Columns:** Search Query, Business Name, Category, Rating, Reviews, Phone, Email, Website, Facebook, Instagram, LinkedIn, Address, Google Maps URL.
- **Local Website Email & Social Extraction:** Optionally fetches each listing's website inside your browser to extract public emails and Facebook/Instagram/LinkedIn links while filtering out `noreply`, `sentry.io`, `wixpress.com`, and image filenames (e.g., `logo@2x.png`).
- **Clean Spreadsheet Output:** UTF-8 BOM RFC-4180 CSV (safe international phone formatting and CJK/accented text in Excel) plus one-click TSV clipboard copy for Google Sheets.
- **Ads & Tracking Stripped:** Skips Sponsored ad cards and strips `utm_*`, `gclid`, and `fbclid` tracking parameters.
- **Supported Domains:** Google Maps `.com`, `.hk`, `.co.uk`, `.de`, `.es`, `.fr`, `.co.jp`, `.com.br`, and `maps.google.com` with 6 UI languages (EN, ZH, ES, PT, FR, DE).

## Quick Comparison

| Feature | MapHarvest | Outscraper | Instant Data Scraper |
| :--- | :--- | :--- | :--- |
| Runs Locally in Browser | Yes | No (Cloud) | Yes |
| Account / Login Required | No | Yes | No |
| Website Email & Socials | Built-in local scan | Paid add-on | No |
| Excel Phone Protection & UTM Cleanup | Yes | Partial | No |
| Best Use Case | Fast local lists (30–120/query) | 10,000+ nationwide cloud jobs | Generic non-Maps HTML tables |

## Guides

- [How to Export Google Maps Leads to Excel or Google Sheets](https://mapharvest.mifangame.fun/how-to-export-google-maps-to-excel)
- [MapHarvest vs Outscraper vs Instant Data Scraper](https://mapharvest.mifangame.fun/mapharvest-vs-outscraper-instant-data-scraper)
- [How to Extract Business Emails from Google Maps Listings](https://mapharvest.mifangame.fun/how-to-extract-business-emails-from-google-maps)
- [Why Google Maps Stops at 120 Results (and How to Collect More)](https://mapharvest.mifangame.fun/google-maps-120-results-limit-explained)

## Report an Issue

Found a regional Google Maps layout change or missing field? Open an issue in this repository with your browser version, Google Maps domain (e.g. `.de`, `.co.uk`), and an example query.
