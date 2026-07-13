# GDELT News Scraper — Python (apify-client) examples

Call the hosted **[GDELT News Scraper](https://apify.com/logiover/gdelt-news-scraper)** from Python with the official `apify-client`. These snippets run the Actor on Apify — nothing scrapes locally.

## Install

```bash
pip install apify-client
```

## Run and iterate over results

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_TOKEN")

run = client.actor("logiover/gdelt-news-scraper").call(run_input={
    "query": "artificial intelligence",
    "mode": "articles",
    "maxResults": 500,
    "timespan": "1w",
})

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item["seendate"], item["sourcecountry"], item["domain"], "|", item["title"])
```

## Load into pandas and chart tone over time

```python
import pandas as pd
from apify_client import ApifyClient

client = ApifyClient("YOUR_TOKEN")
run = client.actor("logiover/gdelt-news-scraper").call(run_input={
    "query": '"electric vehicles"',
    "mode": "articles",
    "maxResults": 2000,
    "timespan": "3m",
})

df = pd.DataFrame(client.dataset(run["defaultDatasetId"]).iterate_items())
df["date"] = pd.to_datetime(df["seendate"], format="%Y%m%dT%H%M%SZ", errors="coerce")
daily_tone = df.dropna(subset=["tone"]).groupby(df["date"].dt.date)["tone"].mean()
print(daily_tone)
```

## Timeline mode — coverage volume series

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_TOKEN")
run = client.actor("logiover/gdelt-news-scraper").call(run_input={
    "query": "inflation",
    "mode": "timeline",
    "timespan": "3m",
})
for point in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(point["seendate"], point["value"])
```

## Multilingual pull, count by source country

```python
from collections import Counter
from apify_client import ApifyClient

client = ApifyClient("YOUR_TOKEN")
run = client.actor("logiover/gdelt-news-scraper").call(run_input={
    "query": "renewable energy",
    "mode": "articles",
    "maxResults": 1500,
    "timespan": "3m",
})
countries = Counter(
    item["sourcecountry"] for item in client.dataset(run["defaultDatasetId"]).iterate_items()
)
print(countries.most_common(15))
```

> Keep your token in an environment variable (`os.environ["APIFY_TOKEN"]`) instead of hard-coding it.
