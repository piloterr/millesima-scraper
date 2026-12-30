<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=millesima-scraper"><img src="images/banner.png" alt="Millésima Scraper API by Piloterr – scrape Millésima data as JSON" width="100%"></a>
</p>

# Millésima Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=millesima-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Millésima Scraper API** lets you extract public data from Millésima as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Millésima Product API** — Read one Millésima wine from its URL and get price, price per bottle, vintage, appellation, producer and Parker score as JSON.
- **Millésima Search API** — Search wines on Millésima by keyword or search URL and get names, vintages, appellations, case and bottle prices in euros for price tracking.

Use it for listing monitoring, price benchmarks, stock sourcing or market analytics on second-hand and vehicle marketplaces.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Millésima Product API](#millésima-product-api) | `/v2/millesima/product` | 200 | Read one Millésima wine from its URL and get price, price per bottle, vintage, appellation, producer and Parker score as JSON. |
| [Millésima Search API](#millésima-search-api) | `/v2/millesima/search` | 100 | Search wines on Millésima by keyword or search URL and get names, vintages, appellations, case and bottle prices in euros for price tracking. |

## Table of contents

- [How it works](#how-it-works)
- [Millésima Product API](#millésima-product-api)
- [Millésima Search API](#millésima-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=millesima-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Millésima Product API

Read one Millésima wine from its URL and get price, price per bottle, vintage, appellation, producer and Parker score as JSON.

`GET | POST https://api.piloterr.com/v2/millesima/product` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | URL of a Millésima wine page ending with the vintage and .html. |
| `return_page_source` | boolean | — | Return the fetched HTML instead of the parsed wine. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/millesima/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.millesima.fr/chateau-peyrabon-2014.html",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type MillsimaProduct = {
  id?: string;
  url?: string;
  name?: string;
  color?: string;
  image?: string;
  price?: number;
  format?: string;
  region?: string;
  vintage?: number;
  currency?: string;
  in_stock?: boolean;
  producer?: string;
  unit_price?: number;
  appellation?: string;
  description?: string;
  parker_score?: number;
  price_display?: string;
  classification?: string;
  unit_price_display?: string;
};

const params = new URLSearchParams({
  "query": "https://www.millesima.fr/chateau-peyrabon-2014.html",
});

const response = await fetch(`https://api.piloterr.com/v2/millesima/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as MillsimaProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/millesima/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.millesima.fr/chateau-peyrabon-2014.html"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "1593/14",
  "url": "https://www.millesima.fr/chateau-peyrabon-2014.html",
  "name": "Château Peyrabon 2014",
  "color": "Rouge",
  "image": "https://static.millesima.com/s3/attachements/h531px/1593_2012NM_c.png",
  "price": 215,
  "format": "12 x 75CL",
  "region": "Bordeaux",
  "vintage": 2014,
  "currency": "EUR",
  "in_stock": true,
  "producer": "Château Peyrabon",
  "unit_price": 17.92,
  "appellation": "Haut-Médoc",
  "description": "Un vin rouge de Haut-Médoc fruité et gourmand La propriété Situé en appellation Haut-Médoc , aux portes de Pauillac, le Château Peyrabon …",
  "parker_score": 89,
  "price_display": "215,00 €",
  "classification": "Cru bourgeois",
  "unit_price_display": "17,92 €"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string | Millésima product identifier. |
| `url` | string | URL of the wine page. |
| `name` | string | Wine name with its vintage. |
| `color` | string | Wine color in French. |
| `image` | string | URL of the bottle picture. |
| `price` | integer | Price of the sales unit. |
| `format` | string | Sales unit, such as the number and size of bottles. |
| `region` | string | Wine region. |
| `vintage` | integer | Vintage year. |
| `currency` | string | Currency code. |
| `in_stock` | boolean | True when the page declares the wine in stock. |
| `producer` | string | Producer. |
| `unit_price` | number | Price per bottle. |
| `appellation` | string | Appellation. |
| `description` | string | Text about the wine, in French on millesima.fr. |
| `parker_score` | integer | Parker score shown on the page. |
| `price_display` | string | Price written the French way. |
| `classification` | string | Classification of the wine. |
| `unit_price_display` | string | Price per bottle written the French way. |

## Millésima Search API

Search wines on Millésima by keyword or search URL and get names, vintages, appellations, case and bottle prices in euros for price tracking.

`GET | POST https://api.piloterr.com/v2/millesima/search` · **100 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Keyword, or a search URL on www.millesima.fr or www.millesima.com, 400 characters at most. |
| `page` | number | — | Result page, a whole number from 1. |
| `return_page_source` | boolean | — | Return the fetched HTML in a result field instead of parsed data. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/millesima/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "margaux",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type MillsimaSearch = {
  results?: {
    id?: string;
    url?: string;
    name?: string;
    image?: string;
    price?: number;
    format?: string;
    region?: string;
    summary?: string;
    vintage?: number;
    currency?: string;
    producer?: string;
    unit_price?: number;
    appellation?: string;
    price_display?: string;
    unit_price_display?: string;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "margaux",
});

const response = await fetch(`https://api.piloterr.com/v2/millesima/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as MillsimaSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/millesima/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "margaux"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "1017/16",
      "url": "https://www.millesima.fr/chateau-prieure-lichine-2016.html",
      "name": "Château Prieuré-Lichine 2016",
      "image": "https://static.millesima.com/s3/attachements/h280px/1017_2016NM_c.png",
      "price": 684,
      "format": "Une caisse de 12 Bouteilles (75cl)",
      "region": "Bordeaux",
      "summary": "Un Margaux d'une élégance rare, juteux et floral, aux tannins crémeux et soyeux.",
      "vintage": 2016,
      "currency": "EUR",
      "producer": "Château Prieuré-Lichine",
      "unit_price": 57,
      "appellation": "Margaux",
      "price_display": "684,00 €",
      "unit_price_display": "57,00 €"
    },
    {
      "id": "1004/19",
      "url": "https://www.millesima.fr/chateau-lascombes-2019.html",
      "name": "Château Lascombes 2019",
      "image": "https://static.millesima.com/s3/attachements/h280px/1004_2012NM_c.png",
      "price": 438,
      "format": "Une caisse de 6 Bouteilles (75cl)",
      "region": "Bordeaux",
      "summary": "Un Margaux opulent, velouté, aux notes de fruits noirs et florales, de belle garde",
      "vintage": 2019,
      "currency": "EUR",
      "producer": "Château Lascombes",
      "unit_price": 73,
      "appellation": "Margaux",
      "price_display": "438,00 €",
      "unit_price_display": "73,00 €"
    }
  ],
  "pagination": {
    "next": "https://www.millesima.fr/search?searchTerm=margaux&page=2",
    "page": 1,
    "per_page": 45,
    "total_pages": 7,
    "total_results": 288
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Wines of the result page: id, name, url, price, price_display, currency, vintage, region, appellation, producer, format, image, summary, unit_price (per bottle) |
| `results[].id` | string |  |
| `results[].url` | string |  |
| `results[].name` | string |  |
| `results[].image` | string |  |
| `results[].price` | integer |  |
| `results[].format` | string |  |
| `results[].region` | string |  |
| `results[].summary` | string |  |
| `results[].vintage` | integer |  |
| `results[].currency` | string |  |
| `results[].producer` | string |  |
| `results[].unit_price` | integer |  |
| `results[].appellation` | string |  |
| `results[].price_display` | string |  |
| `results[].unit_price_display` | string |  |
| `pagination` | object | page, per_page (wines returned), total_results, total_pages and next (URL of the following page, or null). |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Product | Search |
|---|---|---|
| cURL (Bash) | [`product`](examples/curl/product.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`product`](examples/php/product.php) | [`search`](examples/php/search.php) |
| C# | [`product`](examples/csharp/Product.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`product`](examples/go/product.go) | [`search`](examples/go/search.go) |
| Java | [`product`](examples/java/ProductExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`product`](examples/ruby/product.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`product`](examples/nodejs/product.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Listing monitoring** — Get alerted when new ads matching your criteria are published.
- **Price benchmarks** — Compute market prices per model, category or location.
- **Sourcing** — Find stock, vehicles, parts or equipment faster than manual browsing.
- **Market analytics** — Measure supply, turnover and pricing trends over time.
- **Data products** — Feed valuation models and dashboards with structured listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Millésima plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=millesima-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Millésima?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/millesima/product` **200**, `/v2/millesima/search` **100**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=millesima-scraper) for plans.

### What data does the Millésima API return?

Each endpoint returns structured JSON: **Millésima Product** — `id`, `url`, `name`, `color`, `image`, `price`; **Millésima Search** — `results[]`, `results[].id`, `results[].url`, `results[].name`, `results[].image`, `results[].price`.

### How do I paginate Millésima results?

Use the `page` parameter and keep requesting while the response indicates more results.

### Can I get the raw HTML instead of JSON?

Yes. Set `return_page_source=true` and the response becomes `{"result": "..."}` with the page source.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [Agriaffaires Scraper API](https://github.com/piloterr/agriaffaires-scraper)
- [AllKeyShop Scraper API](https://github.com/piloterr/allkeyshop-scraper)
- [Amber Scraper API](https://github.com/piloterr/amberstudent-scraper)
- [Aqar Scraper API](https://github.com/piloterr/aqar-scraper)
- [Arabam Scraper API](https://github.com/piloterr/arabam-scraper)
- [Artnet Scraper API](https://github.com/piloterr/artnet-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=millesima-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=millesima-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=millesima-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=millesima-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Millésima is a trademark of its respective owner. This repository is not affiliated with or endorsed by Millésima. Examples are released under the MIT license.</sub>
