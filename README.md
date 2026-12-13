# Lumorb Tools Hub

**15 pay-per-event Apify Actors** for lead generation, hiring intelligence and security audits — one static landing page, one price table, zero dark patterns.

Live page: <https://xiaokaizhou.github.io/lumorb-tools-hub/>

## What is this

Every tool is billed **per event** (`Pay per event`), has a **$0 start fee**, and offers a **Free plan tier** — you are never charged for failed or empty results.

The price table below was measured on **2026-12-13** directly from the public Apify Store API (`/v2/store`), not from memory: for each category we took the **median price of the comparable Store listings that publish a price**, and excluded this account's own listings from the pool.

## Tools and verified price position

| Actor | from /1K | Free tier /1K | Store median /1K | comparable listings |
|---|---|---|---|---|
| [AI Crawler, llms.txt & x402 Readiness Audit](https://apify.com/mr.xiao/ai-agent-x402-mcp-llms-txt-auditor) | $3.60 | $5.00 | $50.00 | 7 |
| [Greenhouse, Lever & Ashby ATS Jobs Scraper](https://apify.com/mr.xiao/ats-jobs-scraper-greenhouse-lever-ashby) | $0.65 | $0.90 | $1.43 | 18 |
| [Bulk Email Verifier & Validator (MX, SPF, DMARC)](https://apify.com/mr.xiao/bulk-email-verifier-mx-spf-dmarc) | $0.35 | $0.49 | $0.70 | 19 |
| [Bulk Domain DNS, SPF, DMARC & Security Auditor](https://apify.com/mr.xiao/domain-dns-spf-dmarc-ssl-security-auditor) | $0.32 | $0.45 | $1.30 | 6 |
| [EU VIES VAT, IBAN & Invoice Compliance Check](https://apify.com/mr.xiao/eu-vies-vat-iban-invoice-validator) | $2.16 | $3.00 | $4.00 | 3 |
| [EVM Token Honeypot, Tax & DEX Liquidity Scanner](https://apify.com/mr.xiao/evm-token-honeypot-dex-liquidity-scanner) | $0.36 | $0.50 | $5.50 | 4 |
| [GitHub Repo Contributors & Dev Leads Extractor](https://apify.com/mr.xiao/github-repo-contributors-leads-extractor) | $0.54 | $0.75 | $0.68 | 12 |
| [Hacker News Posts, Who Is Hiring Jobs & Comments](https://apify.com/mr.xiao/hacker-news-jobs-posts-comments-scraper) | $0.18 | $0.25 | $1.34 | 20 |
| [ISO 20022 XML Payment & Statement Validator](https://apify.com/mr.xiao/iso-20022-xml-payment-validator) | $2.88 | $4.00 | — | 0 |
| [SBOM & Dependency Security Auditor (OSV+KEV)](https://apify.com/mr.xiao/osv-kev-sbom-supply-chain-auditor) | $2.88 | $4.00 | $6.00 | 7 |
| [Remote Jobs Aggregator (Remotive, Arbeitnow & Jobicy)](https://apify.com/mr.xiao/remote-jobs-aggregator-remotive-arbeitnow) | $0.40 | $0.55 | $2.00 | 13 |
| [SEC EDGAR Form 4 Insider & 8-K Filings Tracker](https://apify.com/mr.xiao/sec-edgar-insider-form4-8k-filings-tracker) | $0.50 | $0.70 | $2.00 | 7 |
| [SEC EDGAR XBRL Company Financials & Ratios](https://apify.com/mr.xiao/sec-edgar-xbrl-financials-ratios) | $3.60 | $5.00 | $2.00 | 7 |
| [Shopify Store Products, Prices & Variants Scraper](https://apify.com/mr.xiao/shopify-store-products-prices-scraper) | $0.32 | $0.45 | $1.80 | 17 |
| [Website Email, Phone, Social & Tech Stack Finder](https://apify.com/mr.xiao/website-email-phone-social-tech-extractor) | $0.58 | $0.80 | $3.50 | 15 |

## How the pricing comparison was built

* Source: public Apify Store API, listings that publish a `payPerEvent` price.
* Pool per category: relevant listings only (same job family), with real usage history, excluding our own 15 actors.
* "Store median" = median price per 1,000 events of that pool. If a category has no comparable priced listing, the median is shown as `—` and no advantage is claimed.
* Raw data is committed in [`data/`](data/): `competitor-spotcheck.json` (every priced listing), `competitor-relevant.json` (filtered pool), `verified-price-claims.json` (final table).

## Rebuild

```bash
SITE_URL=https://xiaokaizhou.github.io/lumorb-tools-hub/ python3 build_tools_hub.py   # -> tools-hub.html
```

`build_tools_hub.py` reads `actors.json` (Store metadata) and `verified-price-claims.json` (measured market position) and emits a single self-contained HTML file — no external CSS, no tracking scripts.

## Notes

* The canonical home for this hub is intended to be `https://tools.lumorb.com/`; the copy published here uses its own URL as canonical until that domain is live.
* No dark patterns: prices shown are the actual per-event prices charged by the Apify platform.
