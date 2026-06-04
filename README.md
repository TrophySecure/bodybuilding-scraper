[Bodybuilding Scraper](https://apify.com/fortuitous_pirate/bodybuilding-scraper?fpr=data)

# Bodybuilding.com Scraper

## Overview

Scrapes supplements, products, categories, and brand information from Bodybuilding. com (shop. bodybuilding.

## Features

- Filter results by category or type
- Export data in JSON, CSV, or Excel formats
- Built-in proxy support for reliable data collection

## Use Cases

- **Monitor** - Monitor competitor pricing and product availability
- **Track** - Track MAP (Minimum Advertised Price) compliance
- **Build** - Build product catalogs for comparison shopping
- **Analyze** - Analyze product assortment and inventory trends

## Input Parameters

| Parameter | Type | Description | Default |
| --- | --- | --- | --- |
| `scrapeMode` | string **(required)** | What to scrape: 'products' for supplements/products, 'categories' for categor... | `products` |
| `categoryUrls` | array | Specific category URLs to scrape (e.g., /collections/whey-protein). If empty,... | `[]` |
| `maxProducts` | integer | Maximum number of products to scrape | `100` |
| `scrapeProductDetails` | boolean | Visit each product page for detailed info (slower but more data) | false |
| `proxyConfiguration` | object | Proxy settings for handling Cloudflare protection | `{...}` |

## Output Example

Each result contains structured data like this:

```
{
  "category": "Standard"
}
```

## Pricing

This actor uses pay-per-result pricing:

- **$0.001** per result
- **$1.00** per 1,000 results

No monthly fees. You only pay for what you scrape. [Apify Free plan](https://apify.com/pricing) includes $5/month in platform credits.

## How to Run

### Apify Console

1. Go to the [Bodybuilding.com Scraper](https://apify.com/fortuitous_pirate/bodybuilding-scraper) actor page
2. Configure your input parameters
3. Click **Start** and wait for the results
4. Download data in JSON, CSV, or Excel format

### API

```
curl -X POST "https://api.apify.com/v2/acts/fortuitous_pirate~bodybuilding-scraper/runs?token=YOUR_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 10}'
```

### Python SDK

```
from apify_client import ApifyClient

client = ApifyClient("YOUR_API_TOKEN")
run = client.actor("fortuitous_pirate/bodybuilding-scraper").call(
    run_input={"maxItems": 10}
)

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

## Integration

Connect Bodybuilding.com Scraper with your existing tools and workflows:

- **API access** - Programmatic access via [Apify API](https://docs.apify.com/api/v2)
- **Webhooks** - Get notified when scraping completes
- **Scheduling** - Set up recurring runs on any schedule
- **Zapier / Make** - Connect with 5,000+ apps via [Apify integrations](https://apify.com/integrations)
- **Python / Node.js SDKs** - Native client libraries for easy integration