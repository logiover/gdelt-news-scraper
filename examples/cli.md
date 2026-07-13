# GDELT News Scraper — Apify CLI examples

Call the hosted **[GDELT News Scraper](https://apify.com/logiover/gdelt-news-scraper)** from your terminal with the Apify CLI. These commands run the Actor on Apify — nothing scrapes locally.

## Install & log in

```bash
npm install -g apify-cli
apify login   # paste your Apify API token (apify.com → Settings → Integrations)
```

## Run with default input (recent AI news)

```bash
apify call logiover/gdelt-news-scraper
```

## Search articles by keyword, last month, English only

```bash
apify call logiover/gdelt-news-scraper \
  --input='{
    "query": "artificial intelligence regulation",
    "mode": "articles",
    "maxResults": 500,
    "timespan": "1m",
    "language": "english",
    "sortBy": "datedesc"
  }'
```

## Advanced GDELT query syntax

```bash
apify call logiover/gdelt-news-scraper \
  --input='{
    "query": "\"climate change\" AND (floods OR wildfire) sourcecountry:AU",
    "mode": "articles",
    "maxResults": 1000,
    "timespan": "3m"
  }'
```

## Timeline mode — coverage volume over time

```bash
apify call logiover/gdelt-news-scraper \
  --input='{ "query": "electric vehicles", "mode": "timeline", "timespan": "1m" }'
```

## Images mode — articles with social preview images

```bash
apify call logiover/gdelt-news-scraper \
  --input='{ "query": "space launch", "mode": "images", "maxResults": 300, "timespan": "2w" }'
```

## Save input to a file and download the dataset

```bash
cat > input.json <<'JSON'
{ "query": "quantum computing", "mode": "articles", "maxResults": 800, "timespan": "3m" }
JSON

apify call logiover/gdelt-news-scraper --input="$(cat input.json)"

# Export the resulting dataset
apify runs ls
apify datasets get-items <DATASET_ID> --format=csv > news.csv
```

> Tip: for `maxResults > 1000`, use a `timespan` of at least `3m` so there are enough date windows to fill the quota.
