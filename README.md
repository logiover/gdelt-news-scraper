# GDELT News Scraper — Global News Articles, Timeline & Images API

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-00A67E?logo=apify&logoColor=white)](https://apify.com/logiover/gdelt-news-scraper)
[![No API key](https://img.shields.io/badge/No%20API%20key-required-2ea44f)](https://apify.com/logiover/gdelt-news-scraper)
[![Pay per result](https://img.shields.io/badge/Pricing-Pay%20per%20result-1C7ED6)](https://apify.com/logiover/gdelt-news-scraper)
[![Export](https://img.shields.io/badge/Export-JSON%20%7C%20CSV%20%7C%20Excel-F59E0B)](https://apify.com/logiover/gdelt-news-scraper)

### ▶️ [Run GDELT News Scraper on Apify »](https://apify.com/logiover/gdelt-news-scraper)

> **This is a documentation & usage guide. The scraper itself runs on the Apify platform — [open it here](https://apify.com/logiover/gdelt-news-scraper) and click _Try for free_.**

Monitor **global news coverage in 100+ languages** in near real time. The **GDELT News Scraper** pulls thousands of news articles, coverage-volume timelines, and image-rich stories from GDELT — the Global Database of Events, Language, and Tone — and returns them as clean, structured JSON, CSV or Excel. Search any topic, brand, person or event; filter by language and source country; sort by date, relevance or social sharing. **No API key, no login, no cost for credentials — thousands of articles per run.**

Use it to build a live worldwide news feed for any keyword, track how a story trends over time, or assemble multilingual news corpora for NLP and media research — without writing pagination code or managing rate limits. Every run returns publisher domain, headline, URL, language, source country, tone (sentiment) score and a social-preview image, ready to analyse, cluster or summarise.

---

## ✨ What you get

Each article record is a flat row with these fields:

| Field | Type | Description |
|---|---|---|
| `title` | string | Article headline as indexed by GDELT |
| `url` | string | Full URL of the source article |
| `domain` | string | Publisher domain (e.g. `bbc.co.uk`, `nytimes.com`) |
| `seendate` | string | When the article was first indexed (UTC, `YYYYMMDDTHHMMSSZ`) |
| `language` | string | Detected article language |
| `sourcecountry` | string | Country the publishing outlet is based in |
| `socialimage` | string | Open Graph / social-preview image URL |
| `tone` | number | Average document tone: negative = more negative coverage |
| `query` | string | The search query that produced this result |
| `mode` | string | Mode used: `articles`, `timeline` or `images` |

In **timeline** mode, records also carry `series` (e.g. `Volume Intensity`) and `value` (numeric intensity score) with `seendate` as the timestamp bucket.

## 💡 Use cases

- **Global media monitoring** — track coverage of a company, executive, product or campaign across dozens of countries and languages in one feed.
- **Brand & reputation intelligence** — watch how a brand is framed worldwide and spot negative-tone spikes before they escalate.
- **Breaking-news detection** — use timeline mode to see coverage-volume spikes and detect when a story is breaking or peaking.
- **NLP & research corpora** — assemble large, multilingual news datasets for topic modelling, sentiment analysis, or model training.
- **Geopolitical & narrative analysis** — follow emerging narratives across regions and languages for intelligence and policy research.
- **Visual/social dashboards** — collect image-rich articles (images mode) for social cards, monitoring walls and content curation.
- **Trend & sentiment tracking** — chart tone over time for any topic (elections, AI regulation, climate events) to quantify shifting coverage.

## 🚀 Quick start (four ways)

### 1. Apify Console (no code)
1. Open the actor: **[apify.com/logiover/gdelt-news-scraper](https://apify.com/logiover/gdelt-news-scraper)**.
2. Click **Try for free**. An **empty input** returns recent worldwide `artificial intelligence` news.
3. Set **Search Query** to any keyword, choose a **Mode** and **Timespan**, optionally filter by **Language** / **Source Country**, then **Start**.
4. Open the **Output** tab and **Export** to JSON, CSV, Excel, XML or JSONL.

### 2. Apify CLI
```bash
npm install -g apify-cli
apify login
apify call logiover/gdelt-news-scraper \
  --input='{"query":"artificial intelligence regulation","mode":"articles","maxResults":500,"timespan":"1m"}'
```
See [`examples/cli.md`](examples/cli.md).

### 3. API / cURL
```bash
curl -X POST "https://api.apify.com/v2/acts/logiover~gdelt-news-scraper/run-sync-get-dataset-items?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"query":"electric vehicles","mode":"articles","maxResults":500,"timespan":"1w"}'
```
Runs the actor and returns dataset items in one call. See [`examples/api-curl.md`](examples/api-curl.md).

### 4. apify-client (JavaScript & Python)
```javascript
import { ApifyClient } from 'apify-client';
const client = new ApifyClient({ token: 'YOUR_TOKEN' });
const run = await client.actor('logiover/gdelt-news-scraper').call({
  query: 'artificial intelligence', mode: 'articles', maxResults: 500, timespan: '1w',
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```
```python
from apify_client import ApifyClient
client = ApifyClient("YOUR_TOKEN")
run = client.actor("logiover/gdelt-news-scraper").call(run_input={
    "query": "artificial intelligence", "mode": "articles", "maxResults": 500, "timespan": "1w",
})
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item["seendate"], item["domain"], item["title"])
```
Full snippets in [`examples/javascript.md`](examples/javascript.md) and [`examples/python.md`](examples/python.md).

## 📥 Input

All fields are **optional** — run with an empty input to get recent worldwide AI news. **Mode**, **Timespan**, **Language**, **Source Country** and **Sort** are dropdowns in the Console.

| Field | Type | Default | Description |
|---|---|---|---|
| `query` | string | `artificial intelligence` | GDELT query. Supports keywords, quoted phrases, `AND`/`OR`/`NOT`, and field filters like `sourcelang:english` or `sourcecountry:US`. |
| `mode` | select | `articles` | `articles` (news list), `timeline` (volume/tone over time), `images` (articles with a social image). |
| `maxResults` | integer | `1000` | Max articles to scrape (1–10000). Ignored in timeline mode. |
| `timespan` | select | `3m` | How far back to search: `1d`, `3d`, `1w`, `2w`, `1m`, `3m`, `6m`, `1y` (or a custom value like `36h`). |
| `language` | select | All | Filter by article language (English, Spanish, French, German, Arabic, Chinese…). |
| `country` | select | All | Filter by the source outlet's country (US, GB, DE, FR, IN, BR, JP, AU…). |
| `sortBy` | select | `datedesc` | `datedesc`, `dateasc`, `rel`, `hybridrel`, `socialsharecount`. |
| `proxyConfiguration` | object | Auto | Apify proxy configuration (automatic recommended). |

**Advanced queries:** combine operators and field filters directly in the query string, e.g. `"climate change" AND (floods OR wildfire) sourcelang:english sourcecountry:AU`.

## 📤 Output

One JSON object per article, streamed to the dataset. Example (articles mode):

```json
{
  "title": "EU Passes Landmark Artificial Intelligence Safety Act",
  "url": "https://www.politico.eu/article/eu-ai-safety-act-2026/",
  "domain": "politico.eu",
  "seendate": "20260708T080000Z",
  "language": "English",
  "sourcecountry": "Belgium",
  "socialimage": "https://www.politico.eu/uploads/2026/07/ai-act.jpg",
  "tone": -2.14,
  "query": "artificial intelligence",
  "mode": "articles"
}
```

A **timeline** row looks like `{ "seendate": "20260701T000000Z", "series": "Volume Intensity", "value": 0.0421, "query": "...", "mode": "timeline" }`.

## 🔌 Integrations & automation

- **Schedules** — run every hour or day to maintain a live news feed for any topic (use overlapping timespans to avoid gaps).
- **Webhooks** — fire an `afterRun` webhook to push fresh articles to your API, database or analytics pipeline.
- **Google Sheets** — auto-populate a sheet tab with the latest articles on every run.
- **Amazon S3 / storage** — archive daily news datasets for longitudinal media analysis.
- **Slack** — post a message when a run completes with new coverage.
- **Zapier / Make / n8n / Pipedream** — create CRM records, send email digests, or trigger social posts on new GDELT data.
- **AI agents (MCP)** — call the actor from Claude, GPT or LangChain agents to fetch and summarise news in natural language.

## 📦 Export formats

Download or stream results as **CSV, JSON, JSONL, Excel (XLSX), or XML** from the Apify Console or via the API.

## ❓ FAQ

### How do I scrape global news without an API key?
Open the **[GDELT News Scraper](https://apify.com/logiover/gdelt-news-scraper)** on Apify, click **Try for free**, enter a query, and run it. GDELT's news index is free and open — no news API key, no account, no credentials required.

### Is the GDELT News Scraper free?
Start on Apify's **free tier**. Pricing is **pay-per-result** — you pay only for the articles scraped. See the **Pricing** tab on the actor page.

### How many news articles can I get per run?
Up to **10,000 articles per run**. The actor paginates across time windows to reach your `maxResults`. Popular topics like "artificial intelligence" or "climate change" easily yield thousands of articles per month.

### How do I export news data to Excel or CSV?
Run the actor, open **Output**, click **Export**, and choose **XLSX**, **CSV**, **JSON**, **JSONL** or **XML**. You can also connect the dataset to Google Sheets, or pull it via the Apify API.

### What does the tone field mean?
`tone` is GDELT's average document sentiment for the article. Negative values (e.g. `-4.2`) indicate negative framing; positive values indicate positive framing; roughly a -10 to +10 scale. Great for tracking sentiment over time.

### How does timeline mode work?
Timeline mode returns coverage-volume intensity for your query over the chosen timespan. Each data point has a `seendate` timestamp and a numeric `value` — ideal for spotting when a story breaks or peaks.

### Is multilingual news search supported?
Yes. GDELT indexes 100+ languages. Search across all languages (default) or set the `language` filter (e.g. `Spanish`, `Arabic`), or target one via `sourcelang:` inside the query string.

### Why did my run return zero results?
Usually the query has no matches in the timespan, an ultra-specific phrase found nothing, or a language/country filter is too restrictive. Broaden the query or extend the timespan first.

### Is this a GDELT API alternative?
Yes — a no-setup **GDELT / news API alternative**: it handles time-window pagination, rate limits, and result flattening, and lets you export in one click with no code and no token to manage.

### How often should I run it for monitoring?
For live monitoring, schedule hourly (with an overlapping timespan like `1d`) or daily. Deduplicate by `url` or `seendate` so you don't reprocess the same article.

## 🔗 Related actors

- **[News Intelligence Scraper](https://apify.com/logiover/news-intelligence-scraper)** — AI-curated multi-source news with summaries.
- **[Google News Scraper](https://apify.com/logiover/google-news-scraper)** — news coverage by keyword and source.

Browse the full suite at **[apify.com/logiover](https://apify.com/logiover)**.

---

📄 **Documentation only** — this repository contains no scraper source code. The Actor runs on the Apify platform.
▶️ **Run it:** https://apify.com/logiover/gdelt-news-scraper

Licensed under the [MIT License](LICENSE) · © 2026 logiover
