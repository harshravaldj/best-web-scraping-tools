# Best Web Scraping Tools for Developers Who Ship to Production

A scraper that works on your own laptop tells you absolutely nothing. In production, it has to cope with blocks, layout changes, retries, rate limits, and, of course, the finance team coming in and asking about the bill.

This guide looks at six of the tools from that perspective: **Scrapy, Zyte API, Bright Data, Oxylabs, Firecrawl and Apify**.

> **Method:** taken from vendor documentation and published pricing as at December 2026. These are not head-to-head comparisons. Prices are subject to change at short notice, so always check before you commit.

## Contents

- [TL;DR](#tldr)
- [What "production-ready" means](#what-production-ready-means)
- [1. Scrapy](#1-scrapy)
- [2. Zyte API](#2-zyte-api)
- [3. Bright Data](#3-bright-data)
- [4. Oxylabs](#4-oxylabs)
- [5. Firecrawl](#5-firecrawl)
- [6. Apify](#6-apify)
- [JavaScript rendering at a glance](#javascript-rendering-at-a-glance)
- [What 100,000 pages a month might cost](#what-100000-pages-a-month-might-cost)
- [Cheap first, escalate on failure](#cheap-first-escalate-on-failure)
- [Production checklist](#production-checklist)
- [Which one should you pick?](#which-one-should-you-pick)

## TL;DR

| Tool | What it is | Who runs the crawler | Anti-blocking | Entry pricing | Pick it when |
|---|---|---|---|---|---|
| [Scrapy](https://docs.scrapy.org/) | Open-source Python framework | You | You add it | Free | You want full control |
| [Zyte API](https://docs.zyte.com/zyte-api/) | Fetch, render and extract API | You | Managed | Per successful request, tiered by site | You use Scrapy and get blocked |
| [Bright Data](https://docs.brightdata.com/products/web-unlocker/introduction) | Unlocker API and proxy network | You | Managed | $1.50 per 1k successful requests | Targets are heavily protected |
| [Oxylabs](https://developers.oxylabs.io/products/web-api) | Search and scrape API | You | Managed | Subscription, from $15/month | You want search and scraping on one key |
| [Firecrawl](https://docs.firecrawl.dev/) | URL to Markdown or JSON API | You or Firecrawl | Managed (cloud only) | 1k free credits, then from $19/month | You feed LLMs or RAG pipelines |
| [Apify](https://docs.apify.com/) | Platform for running "Actors" | Apify | Via proxies and Actors | $5 free usage, then from $19/month | You want hosting and scheduling |

Scrapy is a framework; Zyte, Bright Data and Oxylabs are mainly access layers; Firecrawl is a content converter, and Apify is a runtime. Many stacks combine two.

## What "production-ready" means

- **Failure handling:** retries, backoff, and a very clear distinction between "blocked" and "empty".
- **Data validation:** a `200 OK` can still be a CAPTCHA page.
- **Safe reruns:** a restarted job will resume and not re-insert the rows.
- **Observability:** success rate, item count, and cost per run.
- **Exit path:** how much code change if you switch vendors.

## 1. Scrapy

**Best for:** high-volume crawling on sites that don't put up a real fight.

[Scrapy](https://github.com/scrapy/scrapy) is a BSD-licensed Python framework with scheduling, concurrency, retries, throttling, pipelines, and feed exports. This spider validates the records, upserts them, and will complain if a run comes up short:

```python
# books_spider.py
# pip install scrapy
# scrapy runspider books_spider.py -s JOBDIR=crawls/books-1
import sqlite3

import scrapy
from scrapy.exceptions import DropItem


class ValidateAndStore:
    def open_spider(self, spider):
        self.db = sqlite3.connect("books.db")
        self.db.execute(
            "CREATE TABLE IF NOT EXISTS books "
            "(url TEXT PRIMARY KEY, title TEXT, price REAL)"
        )

    def process_item(self, item, spider):
        try:
            price = float(item["price"].lstrip("£"))
        except (AttributeError, ValueError):
            spider.crawler.stats.inc_value("books/invalid")
            raise DropItem(f"bad price: {item['url']}")
        if not item["title"]:
            spider.crawler.stats.inc_value("books/invalid")
            raise DropItem(f"no title: {item['url']}")
        # Upsert: running the crawl again updates rows instead of duplicating them.
        with self.db:
            self.db.execute(
                "INSERT INTO books VALUES (?, ?, ?) ON CONFLICT(url) "
                "DO UPDATE SET title=excluded.title, price=excluded.price",
                (item["url"], item["title"], price),
            )
        return item

    def close_spider(self, spider):
        self.db.close()


class BooksSpider(scrapy.Spider):
    name = "books"
    start_url = "https://books.toscrape.com/"
    min_items = 900  # set this from your own normal runs

    custom_settings = {
        "ROBOTSTXT_OBEY": True,
        "AUTOTHROTTLE_ENABLED": True,
        "CONCURRENT_REQUESTS_PER_DOMAIN": 4,
        "RETRY_TIMES": 3,
        "DOWNLOAD_TIMEOUT": 30,
        "ITEM_PIPELINES": {ValidateAndStore: 100},
    }

    async def start(self):
        yield scrapy.Request(self.start_url)

    def parse(self, response):
        cards = response.css("article.product_pod")
        if not cards:
            # A 200 with no data is a failure: block page or changed layout.
            self.crawler.stats.inc_value("books/empty_pages")
            self.logger.error("No products found on %s", response.url)

        for card in cards:
            yield {
                "title": card.css("h3 a::attr(title)").get(),
                "price": card.css(".price_color::text").get(),
                "url": response.urljoin(card.css("h3 a::attr(href)").get()),
            }

        yield from response.follow_all(css="li.next a", callback=self.parse)

    def closed(self, reason):
        count = self.crawler.stats.get_value("item_scraped_count", 0)
        self.logger.info("Run ended (%s) with %d items", reason, count)
        if reason == "finished" and count < self.min_items:
            # Replace this log line with your pager or chat webhook.
            self.logger.critical("ALERT: only %d items", count)
```

`JOBDIR` saves the queue so that a stopped crawl can be resumed. Stop with a single `Ctrl-C` and let it shut down properly. Use a new directory for each new crawl. Item counts on a resumed run may well need to be combined prior to alerting.

### JavaScript pages

Scrapy does not render JavaScript on its own. [scrapy-playwright](https://github.com/scrapy-plugins/scrapy-playwright) adds a browser:

```python
# js_spider.py
# pip install scrapy scrapy-playwright
# playwright install chromium
import scrapy


class QuotesSpider(scrapy.Spider):
    name = "quotes_js"
    custom_settings = {
        "DOWNLOAD_HANDLERS": {
            "https": "scrapy_playwright.handler.ScrapyPlaywrightDownloadHandler",
        },
        "TWISTED_REACTOR": "twisted.internet.asyncioreactor.AsyncioSelectorReactor",
    }

    async def start(self):
        yield scrapy.Request(
            "https://quotes.toscrape.com/js/", meta={"playwright": True}
        )

    def parse(self, response):
        for quote in response.css("div.quote"):
            yield {"author": quote.css("small.author::text").get()}
```

**Trade-offs:** no built-in unblocking, and you own deployment, scheduling, and monitoring.

## 2. Zyte API

**Best for:** Scrapy teams tired of maintaining ban handling.

Zyte maintains Scrapy, and [scrapy-zyte-api](https://scrapy-zyte-api.readthedocs.io/) lets you keep your spiders. You can also call the API directly:

```python
import base64
import os

import requests

r = requests.post(
    "https://api.zyte.com/v1/extract",
    auth=(os.environ["ZYTE_API_KEY"], ""),
    json={"url": "https://books.toscrape.com/", "httpResponseBody": True},
    timeout=200,
)
r.raise_for_status()
html = base64.b64decode(r.json()["httpResponseBody"]).decode("utf-8")
```

- Use `"browserHtml": true` when the page requires a browser.
- You pay only for [successful responses](https://docs.zyte.com/zyte-api/pricing.html).
- Expect some 429s and 503s. The official client and the Scrapy plugin both have [retry rate limits](https://docs.zyte.com/zyte-api/usage/errors.html).
- Pay-as-you-go runs at $0.13 to $1.27 per 1k for HTTP and $1.01 to $16.08 for browser rendering, depending on the site tier.

**Trade-off:** you won't know a new target's rate until you check its tier.

## 3. Bright Data

**Best for:** protected targets and geo-specific data.

[Web Unlocker](https://docs.brightdata.com/products/web-unlocker/send-your-first-request) is a single endpoint that deals with proxies, CAPTCHAs, fingerprints, and retries.

```bash
curl https://api.brightdata.com/request \
  -H "Authorization: Bearer $BRIGHTDATA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "zone": "YOUR_UNLOCKER_ZONE",
    "url": "https://books.toscrape.com/",
    "format": "raw",
    "data_format": "markdown"
  }'
```

Pay-as-you-go is $1.50 per 1k successful requests (5,000 free a month). The $499/month plan brings the overage rate down to $1.30.

> **Billing trap:** if you enable certain custom features, you'll be billed for all requests (including the ones that fail).

For search result pages, use the separate SERP API.

**Trade-off:** there are a lot of products and zones to configure. Don't just send the easy sites through an unlocker.

## 4. Oxylabs

**Best for:** search, page scraping and a proxy network from a single vendor.

Oxylabs launched a new [Web API](https://developers.oxylabs.io/products/web-api) in October 2026, with `/search` and `/scrape` endpoints and Bearer authentication:

```bash
curl https://webapi.oxylabs.io/v1/scrape \
  -H "Authorization: Bearer $OXYLABS_WEB_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://books.toscrape.com/", "output": ["markdown"]}'
```

[Pricing](https://oxylabs.io/pricing) is subscription-based at $15/month. The effective rate will vary depending on target, rendering, and plan.

The older Web Scraper API (`realtime.oxylabs.io/v1/queries`) is a separate product with its own auth and its own payloads. Just check which one the tutorial is using.

**Trade-off:** the older benchmarks and examples won't necessarily reflect the new API.

## 5. Firecrawl

**Best for:** turning a website into clean input for an LLM.

```python
import os

import requests

r = requests.post(
    "https://api.firecrawl.dev/v2/scrape",
    headers={"Authorization": f"Bearer {os.environ['FIRECRAWL_API_KEY']}"},
    json={"url": "https://books.toscrape.com/", "formats": ["markdown"]},
    timeout=120,
)
r.raise_for_status()
markdown = r.json()["data"]["markdown"]
```

A basic scrape or crawled page costs 1 credit. JSON extraction adds 4.

> **Billing trap:** a returned 403 or 404 still costs 1 credit.

The core is [AGPL-3.0](https://github.com/firecrawl/firecrawl/blob/main/LICENSE). Have someone check the terms before you build it into a product.

[Self-hosting](https://docs.firecrawl.dev/contributing/self-host) lacks some cloud features, including the advanced anti-bot layer.

**Trade-off:** Markdown suits language models, not exact fields. Validate prices and IDs.

## 6. Apify

**Best for:** getting a scraper hosted and scheduled quickly.

Apify runs Actors: containerized scrapers you write (often with [Crawlee](https://crawlee.dev/)) or take from its store.

```bash
curl "https://api.apify.com/v2/actors/apify~website-content-crawler/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"startUrls": [{"url": "https://docs.scrapy.org/"}], "maxCrawlPages": 5}'
```

The synchronous endpoint has a [300-second limit](https://docs.apify.com/api/v2/actor-run-sync-get-dataset-items-post). For longer jobs, you'll need to start a run and then retrieve the dataset at a later point.

One compute unit is 1GB of RAM for one hour at $0.13 to $0.20 by plan. Proxies and paid Actors can be added to it.

**Trade-off:** the Actors vary in quality. Always check who's looking after one before you rely on it.

## JavaScript rendering at a glance

Scrapy needs an add-on. The hosted tools can render on their side:

| Tool | How to get JavaScript pages |
|---|---|
| Scrapy | Add `scrapy-playwright` or an API plugin |
| Zyte API | Request `"browserHtml": true` |
| Bright Data | Web Unlocker manages much of it; use Browser API for clicks and forms |
| Oxylabs | Set `"run_js": true` on the Web API |
| Firecrawl | Built into scraping by default |
| Apify | Depends on the Actor; choose a browser-based one |

Browser rendering is slower and often costs more, so try plain HTTP first.

## What 100,000 pages a month might cost

Rough list-price estimates, before tax and discounts:

| Tool | Assumption | Approximate monthly cost |
|---|---|---|
| Scrapy | Your own server, no proxies | Server cost only |
| Zyte API | HTTP, pay as you go | $13 to $127 |
| Zyte API | Browser, pay as you go | $101 to $1,608 |
| Bright Data | Web Unlocker, pay as you go | About $150 |
| Firecrawl | Markdown only, Standard plan | $99 |
| Firecrawl | JSON on every page, Growth plan | $399 |
| Apify | Depends on memory, runtime, proxies, and Actor | Measure a sample run |
| Oxylabs | Depends on target, rendering, and plan | Check the pricing page |

**Track cost per valid record, not cost per request.**

## Cheap first, escalate on failure

This example keeps each vendor behind one small function:

```python
# fallback.py
import os
import random
import time
from typing import Callable

import requests

Fetcher = Callable[[str], str]  # url -> page content
RETRYABLE = {429, 500, 502, 503, 504}


def plain(url: str) -> str:
    r = requests.get(url, timeout=30)
    r.raise_for_status()
    return r.text


def unlocker(url: str) -> str:
    r = requests.post(
        "https://api.brightdata.com/request",
        headers={"Authorization": f"Bearer {os.environ['BRIGHTDATA_API_KEY']}"},
        json={"zone": os.environ["BRIGHTDATA_ZONE"], "url": url, "format": "raw"},
        timeout=90,
    )
    r.raise_for_status()
    return r.text


def is_valid(html: str) -> bool:
    return 'class="product_pod"' in html  # replace with a check for your target


def fetch_valid(
    url: str,
    fetchers: list[Fetcher],
    is_valid: Callable[[str], bool],
    attempts: int = 3,
) -> str:
    """Try fetchers from cheapest to most expensive."""
    for fetch in fetchers:
        for attempt in range(attempts):
            try:
                content = fetch(url)
            except requests.HTTPError as e:
                if e.response.status_code not in RETRYABLE:
                    break  # blocked or missing: don't hammer it
            except (requests.Timeout, requests.ConnectionError):
                pass
            else:
                if is_valid(content):
                    return content
                break  # got a page, but it is wrong: escalate
            if attempt < attempts - 1:
                time.sleep(2**attempt + random.random())
    raise RuntimeError(f"No valid content for {url}")


if __name__ == "__main__":
    page = fetch_valid("https://books.toscrape.com/", [plain, unlocker], is_valid)
    print(len(page))
```

## Production checklist

- Validate every record against a schema.
- Alert when item count or success rate drops.
- Make writes idempotent, so retries don't create duplicates.
- Confirm long crawls resume from saved state.
- Test parsers in CI against saved HTML pages.
- Save a sample of failed HTML for debugging.
- Set timeouts, retry limits, and spending caps.
- Keep API keys in a secrets manager, never in the repo.
- Review each site's terms, `robots.txt`, and privacy law. Use an official API if one is available.

## Which one should you pick?

- **Learning, or crawl-friendly sites:** Scrapy.
- **A Scrapy project that keeps getting blocked:** add Zyte API.
- **Hard targets or location-specific pages:** test Bright Data and Oxylabs on your own URLs.
- **RAG or AI agent pipeline:** Firecrawl.
- **No desire to run your own infrastructure:** Apify.

Before you pay, run the same 500 real URLs through your two finalists and compare the valid records, the latency, and the total cost. That test will tell you far more than any comparison article (including this one).

---

**Which tool stopped working for you first, and which one carried on?** Open an issue or a discussion.
