# GitHub Scraper API

Scrape GitHub with a JSON API. This repo has working Python examples for DataGuru's GitHub scraper APIs: GitHub AI Dataset & Documentation Collection, GitHub Repository Details & Metrics and GitHub Developer Talent Sourcing & Profiles.

[DataGuru](https://dataguru.cc) runs the scraping, proxies, retries and parsing, and returns clean JSON. You pay only for successful requests, from $0.0006 per request, out of a prepaid balance: no subscription. New accounts get $1.00 of free credit.

## GitHub APIs

| API | What it returns | Price | Page |
| --- | --- | --- | --- |
| [GitHub AI Dataset & Documentation Collection](#github-ai-dataset-documentation-collection) | Extract structured documentation sections, code snippets, file trees, and issue QA instruction-tuning pairs from GitHub repositories and issues for training AI models. | $0.0006 | [https://dataguru.cc/apis/github-dataset-collection/](https://dataguru.cc/apis/github-dataset-collection/) |
| [GitHub Repository Details & Metrics](#github-repository-details-metrics) | Scrape comprehensive GitHub repository details including stars, forks, watchers, open issues, PR counts, topics, license, default branch, creation date, and description. | $0.0006 | [https://dataguru.cc/apis/github-repo-details/](https://dataguru.cc/apis/github-repo-details/) |
| [GitHub Developer Talent Sourcing & Profiles](#github-developer-talent-sourcing-profiles) | Scrape GitHub developer profile information for technical recruiting and talent sourcing, including contact links, company, location, followers, and pinned repositories with stars. | $0.0006 | [https://dataguru.cc/apis/github-talent-sourcing/](https://dataguru.cc/apis/github-talent-sourcing/) |

## Quick start

1. Create a free account and an API key at [dashboard.dataguru.cc](https://dashboard.dataguru.cc).
2. Install and run:

```bash
git clone https://github.com/dataguru-cc/github-scraper-api.git
cd github-scraper-api
pip install -r requirements.txt
export DATAGURU_API_KEY="your key"
python examples/sdk_example.py github-dataset-collection
```

## Examples

Every example covers all 3 GitHub APIs. Pass an API name to run just one; with no name each script runs them all, and each call is billed at the price above.

| File | Style | Run |
| --- | --- | --- |
| [`examples/sdk_example.py`](examples/sdk_example.py) | [DataGuru Python SDK](https://github.com/dataguru-cc/dataguru-python) (`pip install dataguru-sdk`), one function per API, saves JSON to `output/` | `python examples/sdk_example.py` |
| [`examples/requests_example.py`](examples/requests_example.py) | Plain `requests`, synchronous | `python examples/requests_example.py` |
| [`examples/async_example.py`](examples/async_example.py) | `asyncio` + `httpx`, concurrent with a limit | `python examples/async_example.py` |
| [`examples/scrapy_spider.py`](examples/scrapy_spider.py) | Scrapy spider, items to JSON/CSV | `scrapy runspider examples/scrapy_spider.py -O github.json` |

All requests use the header `Authorization: Api-Key YOUR_API_KEY`. Errors return `{"success": false, "error": {"code", "message", "request_id"}}`, with HTTP 402 when the balance runs out and 429 (with `Retry-After`) when rate limited. Failed requests are not charged.

## API reference

### GitHub AI Dataset & Documentation Collection

Extract structured documentation sections, code snippets, file trees, and issue QA instruction-tuning pairs from GitHub repositories and issues for training AI models.

- Endpoint: `POST https://api.dataguru.cc/api/v1/github/dataset-collection`
- Price: $0.0006 per successful request ($0.60 per 1,000)
- Rate limit: 100 requests/minute
- Page and live playground: https://dataguru.cc/apis/github-dataset-collection/
- Documentation: https://dataguru.cc/documentation/github-dataset-collection/

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `geolocation` | string | no | Optional two-letter country code to fetch the page from, e.g. US, GB Default: `US`. |
| `target` | string | yes | GitHub repository URL (e.g. psf/requests) or issue URL (e.g. psf/requests/issues/7650) |

**Response fields:** `dataset_type`, `url`, `date`, `has_readme`, `files_count`, `files`, `total_sections`, `records`, `title`, `author`, `status`, `instruction`, `input`, `output`, `all_comments`, `note`, plus `_metadata`

```bash
curl -X POST "https://api.dataguru.cc/api/v1/github/dataset-collection" \
  -H "Authorization: Api-Key $DATAGURU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"target": "psf/requests"}'
```

<details><summary>Response schema</summary>

Values are type placeholders from the API's published schema, not real data.

```json
{
  "dataset_type": "documentation_and_code",
  "url": "https://github.com/psf/requests",
  "date": "2011-02-13T18:38:17.000Z",
  "has_readme": true,
  "files_count": 20,
  "files": [
    ".github",
    "docs",
    "ext",
    "tests",
    ".coveragerc"
  ],
  "total_sections": 4,
  "records": [
    {
      "instruction": "Explain Requests",
      "context": "Requests is a simple, yet elegant, HTTP library.\nRequests allows you to send HTTP/1.1 requests extremely easily. There’s no need to manually add query strings to your URLs, or to form-encode your PUT & POST data — but nowadays, just use the json method!\nRequests is one of the most downloaded Python packages today, pulling in around 300M downloads / week — according to GitHub, Requests is…",
      "code_examples": [
        ">>> import requests\n>>> r = requests.get('https://httpbin.org/basic-auth/user/pass', auth=('user', 'pass'))\n>>> r.status_code\n200\n>>> r.headers['content-type']\n'application/json; charset=utf8'\n>>> r.encoding\n'utf-8'\n>>> r.text\n'{\"authenticated\": true, ...'\n>>> r.json()\n{'authenticated': True, ...}"
      ]
    },
    {
      "instruction": "Explain Installing Requests and Supported Versions",
      "context": "Requests is available on PyPI:\nRequests officially supports Python 3.10+.",
      "code_examples": [
        "$ python -m pip install requests"
      ]
    },
    {
      "instruction": "Explain Cloning the repository",
      "context": "When cloning the Requests repository, you may need to add the -c fetch.fsck.badTimezone=ignore flag to avoid an error about a bad commit timestamp (see this issue for more background):\nYou can also apply this setting to your global Git config:",
      "code_examples": [
        "git clone -c fetch.fsck.badTimezone=ignore https://github.com/psf/requests.git",
        "git config --global fetch.fsck.badTimezone ignore"
      ]
    }
  ],
  "_metadata": {
    "request_id": "3f6c1a2e-8b4d-4c1e-9a7f-2d5e6b7c8d9e",
    "execution_time_ms": 842,
    "endpoint": "GitHub AI Dataset & Documentation Collection",
    "mode": "live",
    "format": "json",
    "timestamp": "2026-01-01T12:00:00+00:00"
  }
}
```

</details>

### GitHub Repository Details & Metrics

Scrape comprehensive GitHub repository details including stars, forks, watchers, open issues, PR counts, topics, license, default branch, creation date, and description.

- Endpoint: `POST https://api.dataguru.cc/api/v1/github/repo-details`
- Price: $0.0006 per successful request ($0.60 per 1,000)
- Rate limit: 100 requests/minute
- Page and live playground: https://dataguru.cc/apis/github-repo-details/
- Documentation: https://dataguru.cc/documentation/github-repo-details/

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `geolocation` | string | no | Optional two-letter country code to fetch the page from, e.g. US, GB Default: `US`. |
| `target` | string | yes | Repository in 'owner/repo' format (e.g. tiangolo/fastapi) or full GitHub repository URL |

**Response fields:** `repository_url`, `owner`, `name`, `full_name`, `description`, `website`, `stars`, `forks`, `watchers`, `open_issues`, `open_pull_requests`, `topics`, `created_date`, `license`, `default_branch`, `is_fork`, `is_archived`, plus `_metadata`

```bash
curl -X POST "https://api.dataguru.cc/api/v1/github/repo-details" \
  -H "Authorization: Api-Key $DATAGURU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"target": "tiangolo/fastapi"}'
```

<details><summary>Response schema</summary>

Values are type placeholders from the API's published schema, not real data.

```json
{
  "repository_url": "https://github.com/tiangolo/fastapi",
  "owner": "fastapi",
  "name": "fastapi",
  "full_name": "fastapi/fastapi",
  "description": "FastAPI framework, high performance, easy to learn, fast to code, ready for production",
  "website": "https://fastapi.tiangolo.com/",
  "stars": 105408,
  "forks": 10390,
  "watchers": 799,
  "open_issues": "1",
  "open_pull_requests": "43",
  "topics": [
    "api",
    "async",
    "fastapi",
    "framework",
    "json"
  ],
  "created_date": "2018-12-08T08:21:47.000Z",
  "license": "MIT License",
  "default_branch": "master",
  "is_fork": false,
  "is_archived": false,
  "_metadata": {
    "request_id": "3f6c1a2e-8b4d-4c1e-9a7f-2d5e6b7c8d9e",
    "execution_time_ms": 842,
    "endpoint": "GitHub Repository Details & Metrics",
    "mode": "live",
    "format": "json",
    "timestamp": "2026-01-01T12:00:00+00:00"
  }
}
```

</details>

### GitHub Developer Talent Sourcing & Profiles

Scrape GitHub developer profile information for technical recruiting and talent sourcing, including contact links, company, location, followers, and pinned repositories with stars.

- Endpoint: `POST https://api.dataguru.cc/api/v1/github/talent-sourcing`
- Price: $0.0006 per successful request ($0.60 per 1,000)
- Rate limit: 100 requests/minute
- Page and live playground: https://dataguru.cc/apis/github-talent-sourcing/
- Documentation: https://dataguru.cc/documentation/github-talent-sourcing/

This API needs a real input value: replace the placeholder in the examples, then run it by name.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `geolocation` | string | no | Optional two-letter country code to fetch the page from, e.g. US, GB Default: `US`. |
| `target` | string | yes | GitHub username (e.g. torvalds, tiangolo) or full GitHub profile URL |

**Response fields:** `profile_url`, `username`, `full_name`, `bio`, `company`, `location`, `website`, `public_email`, `social_links`, `followers`, `following`, `pinned_repositories`, plus `_metadata`

```bash
curl -X POST "https://api.dataguru.cc/api/v1/github/talent-sourcing" \
  -H "Authorization: Api-Key $DATAGURU_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"target": "<github-username>"}'
```

<details><summary>Response schema</summary>

Values are type placeholders from the API's published schema, not real data.

```json
{
  "profile_url": "https://github.com/sindresorhus",
  "username": "sindresorhus",
  "full_name": "Sindre Sorhus",
  "bio": "Full-Time Open-Sourcerer. Focused on Swift & JavaScript. Makes macOS apps, CLI tools, npm packages.",
  "company": "",
  "location": "",
  "website": "https://sindresorhus.com/apps",
  "public_email": "",
  "social_links": [
    "https://twitter.com/sindresorhus",
    "https://mastodon.social/@sindresorhus",
    "https://bsky.app/profile/sindresorhus.com",
    "https://instagram.com/sindresorhus"
  ],
  "followers": "84.8k",
  "following": "16",
  "pinned_repositories": [
    {
      "name": "type-fest",
      "url": "https://github.com/sindresorhus/type-fest",
      "description": "A collection of essential TypeScript types",
      "language": "TypeScript",
      "stars": "17.6k",
      "forks": "744"
    },
    {
      "name": "ky",
      "url": "https://github.com/sindresorhus/ky",
      "description": "🌳 Tiny & elegant JavaScript HTTP client based on the Fetch API",
      "language": "TypeScript",
      "stars": "17.3k",
      "forks": "1.1k"
    },
    {
      "name": "KeyboardShortcuts",
      "url": "https://github.com/sindresorhus/KeyboardShortcuts",
      "description": "⌨️ Add user-customizable global keyboard shortcuts (hotkeys) to your macOS app in minutes",
      "language": "Swift",
      "stars": "2.7k",
      "forks": "253"
    }
  ],
  "_metadata": {
    "request_id": "3f6c1a2e-8b4d-4c1e-9a7f-2d5e6b7c8d9e",
    "execution_time_ms": 842,
    "endpoint": "GitHub Developer Talent Sourcing & Profiles",
    "mode": "live",
    "format": "json",
    "timestamp": "2026-01-01T12:00:00+00:00"
  }
}
```

</details>

## More

- Python SDK and examples for all DataGuru APIs: [github.com/dataguru-cc/dataguru-python](https://github.com/dataguru-cc/dataguru-python) ([docs](https://dataguru-python.readthedocs.io/))
- Every API, with a live playground: [https://dataguru.cc/apis/](https://dataguru.cc/apis/)
- Use DataGuru from Claude, ChatGPT or Cursor through the MCP server: [https://dataguru.cc/mcp/](https://dataguru.cc/mcp/)
- Run thousands of inputs from a CSV at half price with batch jobs: [https://dataguru.cc/documentation/](https://dataguru.cc/documentation/)
- Other scraper APIs: [1688](https://github.com/dataguru-cc/1688-scraper-api), [Airbnb](https://github.com/dataguru-cc/airbnb-scraper-api), [Alibaba](https://github.com/dataguru-cc/alibaba-scraper-api), [AliExpress](https://github.com/dataguru-cc/aliexpress-scraper-api), [Amazon](https://github.com/dataguru-cc/amazon-scraper-api), [Apple App Store](https://github.com/dataguru-cc/apple-app-store-scraper-api), [arXiv](https://github.com/dataguru-cc/arxiv-scraper-api), [ASOS](https://github.com/dataguru-cc/asos-scraper-api), [Best Buy](https://github.com/dataguru-cc/best-buy-scraper-api), [Booking.com](https://github.com/dataguru-cc/booking-scraper-api), [Brave Search](https://github.com/dataguru-cc/brave-search-scraper-api), [CA State Bar](https://github.com/dataguru-cc/california-state-bar-scraper-api), [Capterra](https://github.com/dataguru-cc/capterra-scraper-api), [CoinGecko](https://github.com/dataguru-cc/coingecko-scraper-api), [CoinMarketCap](https://github.com/dataguru-cc/coinmarketcap-scraper-api), [Companies House](https://github.com/dataguru-cc/companies-house-scraper-api), [Costco](https://github.com/dataguru-cc/costco-scraper-api), [CourtListener](https://github.com/dataguru-cc/courtlistener-scraper-api), [Crunchbase](https://github.com/dataguru-cc/crunchbase-scraper-api), [Direct Macro](https://github.com/dataguru-cc/direct-macro-scraper-api), [Discord](https://github.com/dataguru-cc/discord-scraper-api), [DoorDash](https://github.com/dataguru-cc/doordash-scraper-api), [eBay](https://github.com/dataguru-cc/ebay-scraper-api), [Etsy](https://github.com/dataguru-cc/etsy-scraper-api), [Expedia](https://github.com/dataguru-cc/expedia-scraper-api), [Fiverr](https://github.com/dataguru-cc/fiverr-scraper-api), [FL Attorneys](https://github.com/dataguru-cc/florida-attorneys-scraper-api), [Flipkart](https://github.com/dataguru-cc/flipkart-scraper-api), [Glassdoor](https://github.com/dataguru-cc/glassdoor-scraper-api), [Google Flights](https://github.com/dataguru-cc/google-flights-scraper-api), [Google Patents](https://github.com/dataguru-cc/google-patents-scraper-api), [Google Play](https://github.com/dataguru-cc/google-play-scraper-api), [Google Scholar](https://github.com/dataguru-cc/google-scholar-scraper-api), [Google Search](https://github.com/dataguru-cc/google-search-scraper-api), [Grubhub](https://github.com/dataguru-cc/grubhub-scraper-api), [Home Depot](https://github.com/dataguru-cc/home-depot-scraper-api), [Hotels.com](https://github.com/dataguru-cc/hotels-com-scraper-api), [Instagram](https://github.com/dataguru-cc/instagram-scraper-api), [Investing.com](https://github.com/dataguru-cc/investing-com-scraper-api), [Justia](https://github.com/dataguru-cc/justia-scraper-api), [Kayak](https://github.com/dataguru-cc/kayak-scraper-api), [Kick](https://github.com/dataguru-cc/kick-scraper-api), [Lazada](https://github.com/dataguru-cc/lazada-scraper-api), [LinkedIn](https://github.com/dataguru-cc/linkedin-scraper-api), [MarketWatch](https://github.com/dataguru-cc/marketwatch-scraper-api), [Mercado Libre](https://github.com/dataguru-cc/mercado-libre-scraper-api), [Monster](https://github.com/dataguru-cc/monster-scraper-api), [NY Attorneys](https://github.com/dataguru-cc/new-york-attorneys-scraper-api), [OpenCorporates](https://github.com/dataguru-cc/opencorporates-scraper-api), [OpenTable](https://github.com/dataguru-cc/opentable-scraper-api), [PACER](https://github.com/dataguru-cc/pacer-scraper-api), [Pennsylvania Attorneys](https://github.com/dataguru-cc/pennsylvania-attorneys-scraper-api), [PitchBook](https://github.com/dataguru-cc/pitchbook-scraper-api), [Product Hunt](https://github.com/dataguru-cc/product-hunt-scraper-api), [PubMed](https://github.com/dataguru-cc/pubmed-scraper-api), [Reddit](https://github.com/dataguru-cc/reddit-scraper-api), [Redfin](https://github.com/dataguru-cc/redfin-scraper-api), [Resy](https://github.com/dataguru-cc/resy-scraper-api), [Rightmove](https://github.com/dataguru-cc/rightmove-scraper-api), [SEC EDGAR](https://github.com/dataguru-cc/sec-edgar-scraper-api), [Seeking Alpha](https://github.com/dataguru-cc/seeking-alpha-scraper-api), [SHEIN](https://github.com/dataguru-cc/shein-scraper-api), [Shopee](https://github.com/dataguru-cc/shopee-scraper-api), [Skyscanner](https://github.com/dataguru-cc/skyscanner-scraper-api), [Stack Overflow](https://github.com/dataguru-cc/stack-overflow-scraper-api), [State Bar of Texas](https://github.com/dataguru-cc/state-bar-of-texas-scraper-api), [Taobao](https://github.com/dataguru-cc/taobao-scraper-api), [Target](https://github.com/dataguru-cc/target-scraper-api), [TikTok](https://github.com/dataguru-cc/tiktok-scraper-api), [TradingView](https://github.com/dataguru-cc/tradingview-scraper-api), [TripAdvisor](https://github.com/dataguru-cc/tripadvisor-scraper-api), [Trulia](https://github.com/dataguru-cc/trulia-scraper-api), [TrustRadius](https://github.com/dataguru-cc/trustradius-scraper-api), [Twitch](https://github.com/dataguru-cc/twitch-scraper-api), [Uber Eats](https://github.com/dataguru-cc/uber-eats-scraper-api), [Upwork](https://github.com/dataguru-cc/upwork-scraper-api), [USPTO](https://github.com/dataguru-cc/uspto-scraper-api), [Vrbo](https://github.com/dataguru-cc/vrbo-scraper-api), [Walmart](https://github.com/dataguru-cc/walmart-scraper-api), [Wayfair](https://github.com/dataguru-cc/wayfair-scraper-api), [WIPO](https://github.com/dataguru-cc/wipo-scraper-api), [X (Twitter)](https://github.com/dataguru-cc/twitter-scraper-api), [Yahoo Finance](https://github.com/dataguru-cc/yahoo-finance-scraper-api), [Yelp](https://github.com/dataguru-cc/yelp-scraper-api), [YouTube](https://github.com/dataguru-cc/youtube-scraper-api), [Zillow](https://github.com/dataguru-cc/zillow-scraper-api), [ZoomInfo](https://github.com/dataguru-cc/zoominfo-scraper-api), [Zoopla](https://github.com/dataguru-cc/zoopla-scraper-api)

## License

The example code is MIT licensed. Use of the DataGuru API is subject to the [terms of service](https://dataguru.cc/terms/).
