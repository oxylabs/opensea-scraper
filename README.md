# OpenSea Scraper API

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=opensea-scraper&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=opensea-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=opensea-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=opensea-scraper&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

Oxylabs’ [OpenSea Scraper](https://oxylabs.io/products/web-api/scrape/targets/opensea?utm_source=github&utm_medium=referral&utm_content=opensea-scraper&groupid=877) is a dedicated endpoint for collecting public OpenSea data, so you do not have to build and maintain the fetching layer yourself. New projects reach it through [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=opensea-scraper&groupid=877); this guide explains how the OpenSea Scraper works and provides code examples you can run.

Follow this guide to scrape OpenSea using [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=opensea-scraper&groupid=877). 

- [What is the OpenSea Scraper?](#what-is-the-opensea-scraper)
- [How it works](#how-it-works)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What is the OpenSea Scraper?

OpenSea is an NFT marketplace, so the unit of analysis is a collection and the items inside it
rather than a product catalogue. A collection page carries floor price, volume, item count and
owner count; an item page carries its traits, its current listing and its sale history.

Two things make it different from ordinary e-commerce. Prices are denominated in a
cryptocurrency, so a figure is only comparable once you record which currency and when — a
floor price in ETH means something different week to week. And rarity is computed from trait
frequency across the collection, so an item's traits are only interpretable against the whole
set. Pages load client-side, so request a rendered result.

> **About this guide:** Web Scraper API is currently available to existing customers only — the documentation now lists it as *Web Scraper API (Classic)*. It is kept for customers who already use Web Scraper API. If you are new to Oxylabs, use [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=opensea-scraper&groupid=877) and the [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=opensea-scraper&groupid=877) instead.

## How it works

You can receive OpenSea results by providing URLs to our service. The API returns an HTML of any OpenSea page.

### Python code example

The example below shows how to get the result from an OpenSea page in HTML format.

```python
import requests
from pprint import pprint

# Structure payload.
payload = {
   'source': 'universal',
   'url': 'https://opensea.io/collection/the-10k-collection-pass/drop'
}

# Get response.
response = requests.request(
    'POST',
    'https://realtime.oxylabs.io/v1/queries',
    auth=('YOUR_USERNAME', 'YOUR_PASSWORD'), #Your credentials go here
    json=payload,
)

# Instead of response with job status and results url, this will return the
# JSON response with results.
pprint(response.json())
```

Code samples for other programming languages are [here](https://github.com/oxylabs/opensea-scraper/tree/main/code%20examples), and Oxylabs documentation is [here](https://developers.oxylabs.io/products/web-scraper-api?utm_source=github&utm_medium=referral&utm_content=opensea-scraper&groupid=877).

### Output example

```json
{
    "results": [
        {
            "content":"<!doctype html>\n<html lang=\"en\">\n<head>...</script></body>\n</html>\n",
            "created_at": "2023-07-03 15:44:26",
            "updated_at": "2023-07-03 15:44:33",
            "page": 1,
            "url": "https://opensea.io/collection/the-10k-collection-pass/drop",
            "job_id": "7081658957328044033",
            "status_code": 200
        }
    ]
}
```

Utilize Oxylabs' OpenSea Scraper to delegate infrastructure management and web unblocking to us, enabling you to focus on the critical elements, namely, data and its analysis.

Should you have any inquiries, feel free to reach out to us at support@oxylabs.io or engage in live chat through our website.

## Practical use cases

| Use case | What you collect |
| --- | --- |
| Floor price tracking | A collection's floor and volume over time, with the currency and timestamp on every point |
| Rarity analysis | Item traits across a collection, which is what trait frequency and rank are computed from |
| Market research | Volume, owner counts and listing depth across collections in a category |
| Sales history | Listings and sales for a collection, as a record of price movement |
| Cross-chain comparison | The same collection or category across the chains OpenSea lists |
| Listing depth | How many items sit at each price level, which the floor alone does not show |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=opensea-scraper&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### What can I collect from a collection page?

Floor price, total and period volume, item count, owner count and the listed items themselves. Record the currency and the time with any price, since these move quickly.

### Can I get item traits and rarity?

Traits are on the item page. Rarity is not an intrinsic property — it is computed from how often each trait occurs across the collection, so you need the collection sampled before a rank means anything.

### In what currency are prices returned?

In whatever cryptocurrency the listing uses, commonly ETH. Convert to fiat yourself if you need it, and store the rate and timestamp you used, or the series will not be comparable later.

### Does it render JavaScript?

Yes. Collection and item pages are built client-side, so request a rendered page. The example below does this through the Universal source.

### Is scraping OpenSea legal?

Collecting publicly available information is generally permitted, but it depends on your jurisdiction, the data and your use of it. Check the site's terms and take your own legal advice.

## Learn more

- [OpenSea Scraper API](https://oxylabs.io/products/web-api/scrape/targets/opensea?utm_source=github&utm_medium=referral&utm_content=opensea-scraper&groupid=877) — the product page for this target
- [Web API documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=opensea-scraper&groupid=877) — parameters, sources and response formats
- [All scraping targets](https://oxylabs.io/products/web-api/scrape?utm_source=github&utm_medium=referral&utm_content=opensea-scraper&groupid=877) — other web and marketplace targets
- [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=opensea-scraper&groupid=877) — usage, credentials and live chat

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=opensea-scraper&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
