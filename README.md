[Cryptopanic News Scraper](https://apify.com/trev0n/cryptopanic-news-scraper?fpr=data)

# 📰 CryptoPanic News Scraper

🎯 **Get real-time cryptocurrency news with community sentiment data — headlines, votes, coin tags, and sources — all in one structured dataset.**

Automatically extract the latest crypto news from CryptoPanic, the most popular cryptocurrency news aggregator. Each article comes with bullish/bearish votes, affected coin tickers, publication time, and source domain. Perfect for sentiment analysis, trading signals, and market research.

## 🚀 What Does It Do?

This scraper collects cryptocurrency news articles from CryptoPanic and delivers **structured, ready-to-use data** with community sentiment metrics. No manual browsing needed — just pick your filter and hit Start.

💡 **Flexible filtering:**

- 🔥 **Hot News** — trending articles with the most engagement
- 📈 **Rising** — freshly popular news gaining momentum
- 🐂 **Bullish / Bearish** — community-voted market sentiment
- ⚠️ **Important** — articles flagged as significant by the community
- 🪙 **Coin-specific** — filter by BTC, ETH, SOL, or any other coin

## 👥 Who Is This For?

| 🏢 Use Case | 💬 How It Helps |
| --- | --- |
| 📊 **Crypto Traders** | Monitor real-time sentiment shifts to inform trading decisions |
| 🔬 **Quantitative Analysts** | Feed structured news + vote data into sentiment models and trading bots |
| 📰 **Content Creators** | Track trending stories and discover what the crypto community cares about |
| 🏦 **Investment Funds** | Aggregate news coverage for portfolio coins with community reaction data |
| 🎓 **Researchers** | Build datasets for NLP, sentiment analysis, and crypto market studies |
| 📣 **Marketing Teams** | Monitor brand mentions and competitor coverage in the crypto space |

## ✨ Features

- 📰 **Full News Feed** — Scrape all recent crypto news with titles, sources, and timestamps
- 🗳️ **Community Votes** — Capture bullish, bearish, important, LOL, liked, and disliked vote counts
- 🪙 **Coin Tags** — See which cryptocurrencies each article mentions (BTC, ETH, SOL, etc.)
- 🔗 **Source Tracking** — Know which publication or domain published each piece
- 🎛️ **Smart Filters** — Filter by hot, rising, bullish, bearish, important, LOL, or most commented
- 🔍 **Coin Filtering** — Target specific coins (e.g., only BTC and ETH news)
- 📰 **Content Type** — Choose between news articles, media posts, or both
- 🚫 **No Sponsored Content** — Automatically skips sponsored/promoted posts
- ⚡ **Fast & Scalable** — Scrape hundreds of articles in a single run with pagination support
- 🔄 **Deduplication** — Never get duplicate articles, even across multiple pages
- 📤 **Export Anywhere** — Download results as JSON, CSV, Excel, or push to Google Sheets, Zapier, Make, or your CRM

## 🎛️ Filters & Options

| Option | What It Does |
| --- | --- |
| 📰 **News Filter** | Choose news category: all, hot, rising, bullish, bearish, important, LOL, most commented |
| 📋 **News Kind** | Filter by content type: all, news articles only, or media posts only |
| 🪙 **Coins Filter** | Show only news for specific coins (e.g., BTC,ETH,SOL) |
| 🔢 **Max Items** | Control how many articles to extract per run |
| 📄 **Max Pages** | Limit how many pages of results to load |
| ⚙️ **Max Concurrency** | Adjust parallel processing speed |
| 🌐 **Proxy Configuration** | Use proxies to avoid rate limiting |

## 📦 What You Get (Output Fields)

Every news article includes:

### 📰 Article Info

| Field | Example |
| --- | --- |
| headline | `Bitcoin Surges Past $100K as ETF Inflows Hit Record High` |
| url | `https://cryptopanic.com/news/31335287/Bitcoin-Surges-Past-100K...` |
| source | `coindesk.com` |
| publishedAt | `Thu Apr 09 2026 12:55:24 GMT+0200` |
| publishedRelative | `2h` |

### 🪙 Cryptocurrency Tags

| Field | Example |
| --- | --- |
| coins | `["BTC", "ETH"]` |

### 🗳️ Community Votes

| Field | Example |
| --- | --- |
| votesPositive | `12` |
| votesNegative | `3` |
| votesImportant | `5` |
| votesLol | `1` |
| votesLiked | `8` |
| votesDisliked | `2` |
| votesToxic | `0` |
| votesSaved | `4` |

### 💬 Engagement

| Field | Example |
| --- | --- |
| commentsCount | `7` |
| scrapedAt | `2026-04-09T12:00:00.000Z` |

## 📊 Example Output

```
{
    "headline": "Exclusive: $250M Asset Manager Breaks Down Morgan Stanley's Bitcoin ETF Impact",
    "url": "https://cryptopanic.com/news/31297160/Exclusive-250M-Asset-Manager-Breaks-Down-Morgan-Stanleys-Bitcoin-ETF-Impact",
    "source": "techgaged.com",
    "publishedAt": "Wed Apr 08 2026 10:28:21 GMT+0200 (Central European Summer Time)",
    "publishedRelative": "1d",
    "coins": ["BTC"],
    "votesPositive": 3,
    "votesNegative": 0,
    "votesImportant": 3,
    "votesLol": 2,
    "votesLiked": 3,
    "votesDisliked": 0,
    "votesToxic": 0,
    "votesSaved": 0,
    "commentsCount": 0,
    "scrapedAt": "2026-04-09T11:08:19.221Z"
}
```

## 📋 Dataset Views

The Apify Console gives you **2 ready-made table views** to quickly browse your results:

| View | What It Shows |
| --- | --- |
| 📊 **Overview** | Headline, time, source, coins, positive/negative votes, URL |
| 📋 **Detailed** | Every single field — all vote types, comments, timestamps |

## ❓ FAQ

**🤔 What is CryptoPanic?**
CryptoPanic is the most popular cryptocurrency news aggregator where users vote on articles as bullish, bearish, important, or funny. It's the go-to source for real-time crypto sentiment.

**🤔 How accurate are the sentiment votes?**
Votes reflect the CryptoPanic community's real-time reaction. Articles with more votes generally provide stronger sentiment signals — great for quantitative analysis and trading models.

**🤔 Can I filter news for specific coins?**
Yes — enter coin symbols like BTC,ETH,SOL in the Coins Filter field to only get news mentioning those specific cryptocurrencies.

**🤔 How many articles can I scrape per run?**
Each page loads ~50-60 articles. With pagination (Load More), you can easily collect 500+ articles per run.

**🤔 Can I export the data?**
Yes — JSON, CSV, Excel, XML, HTML, RSS. You can also push data directly to Google Sheets, Zapier, Make, or any webhook/API endpoint.

**🤔 How often should I run this?**
For fresh data, run daily or weekly. You can schedule automatic runs on Apify with just a few clicks.

**🤔 Does it work with proxies?**
Yes — residential proxies are recommended for the best results. The scraper works with Apify's built-in proxy service.

## 🛠️ Need Custom Filters or Features?

**I'm happy to customize this scraper for your specific needs!** 🤝

Whether you need:

- 🎯 Additional filters (specific date ranges, minimum vote thresholds, particular sources)
- 📊 Extra data fields or custom output formats
- 🔄 Integration with your CRM, Google Sheets, or database
- ⏰ Scheduled scraping with automatic deduplication
- 🌐 Scraping from other crypto news platforms alongside CryptoPanic

👉 **Don't hesitate to reach out via private message** — I respond quickly and I'm always open to building exactly what you need. No request is too small or too specific!

## ⚖️ Legal & Ethical Use

This scraper collects **only publicly available information** from CryptoPanic. It does not access private data, bypass authentication, or interact with user accounts. Please use the data responsibly and in compliance with applicable laws and platform terms of service.