# GDELT News Scraper — JavaScript (apify-client) examples

Call the hosted **[GDELT News Scraper](https://apify.com/logiover/gdelt-news-scraper)** from Node.js with the official `apify-client`. These snippets run the Actor on Apify — nothing scrapes locally.

## Install

```bash
npm install apify-client
```

## Run and read results

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_TOKEN' });

const run = await client.actor('logiover/gdelt-news-scraper').call({
  query: 'artificial intelligence',
  mode: 'articles',
  maxResults: 500,
  timespan: '1w',
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(`Fetched ${items.length} articles`);
for (const a of items) {
  console.log(a.seendate, a.sourcecountry, a.domain, '|', a.title);
}
```

## Average tone (sentiment) for a topic

```javascript
const run = await client.actor('logiover/gdelt-news-scraper').call({
  query: '"electric vehicles"',
  mode: 'articles',
  maxResults: 1000,
  timespan: '1m',
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();

const tones = items.map((a) => a.tone).filter((t) => typeof t === 'number');
const avg = tones.reduce((s, t) => s + t, 0) / tones.length;
console.log(`Average tone across ${tones.length} articles: ${avg.toFixed(2)}`);
```

## Timeline mode — coverage volume series

```javascript
const run = await client.actor('logiover/gdelt-news-scraper').call({
  query: 'inflation',
  mode: 'timeline',
  timespan: '3m',
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const p of items) console.log(p.seendate, p.value);
```

## Filter to one language and export domains

```javascript
const run = await client.actor('logiover/gdelt-news-scraper').call({
  query: 'quantum computing',
  mode: 'articles',
  language: 'english',
  maxResults: 800,
  timespan: '3m',
});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
const byDomain = {};
for (const a of items) byDomain[a.domain] = (byDomain[a.domain] || 0) + 1;
console.table(byDomain);
```

> Keep your token in an environment variable (`process.env.APIFY_TOKEN`) rather than hard-coding it.
