# GDELT News Scraper — REST API & cURL examples

Run the hosted **[GDELT News Scraper](https://apify.com/logiover/gdelt-news-scraper)** over HTTP. Replace `YOUR_TOKEN` with your Apify API token (apify.com → Settings → Integrations). The Actor ID is `logiover~gdelt-news-scraper`.

## Run and get dataset items in one request (recommended)

```bash
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~gdelt-news-scraper/run-sync-get-dataset-items?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "artificial intelligence",
    "mode": "articles",
    "maxResults": 500,
    "timespan": "1w"
  }'
```

## Get results as CSV

```bash
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~gdelt-news-scraper/run-sync-get-dataset-items?token=YOUR_TOKEN&format=csv" \
  -H "Content-Type: application/json" \
  -d '{ "query": "electric vehicles", "mode": "articles", "maxResults": 1000, "timespan": "1m" }' \
  -o news.csv
```

## Timeline mode (coverage volume over time)

```bash
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~gdelt-news-scraper/run-sync-get-dataset-items?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "query": "inflation", "mode": "timeline", "timespan": "3m" }'
```

## Advanced query with field filters

```bash
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~gdelt-news-scraper/run-sync-get-dataset-items?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "\"machine learning\" sourcelang:english sourcecountry:US",
    "mode": "articles",
    "maxResults": 800,
    "timespan": "1m",
    "sortBy": "datedesc"
  }'
```

## Start a large run asynchronously and fetch later

```bash
# Start
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~gdelt-news-scraper/runs?token=YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "query": "renewable energy", "mode": "articles", "maxResults": 5000, "timespan": "6m" }'

# Poll status (use data.id from the response)
curl "https://api.apify.com/v2/actor-runs/RUN_ID?token=YOUR_TOKEN"

# Fetch items (use data.defaultDatasetId)
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_TOKEN&format=json&clean=true"
```

## Notes

- `format` = `json` | `csv` | `xlsx` | `xml` | `jsonl`; `clean=true` strips Apify metadata fields.
- All input fields are optional; an empty body `{}` returns recent worldwide AI news.
- For runs above ~1000 articles, pick a wider `timespan` (`3m`+) so enough date windows exist to reach the target.
