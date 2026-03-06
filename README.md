# Reddit Sentiment Agent

A personal, non-commercial tool that monitors investment-focused Reddit communities, extracts stock and ETF ticker mentions, scores sentiment, and correlates social buzz with market performance over a rolling 6-month window.

## Purpose

This project is a personal research tool for analyzing which stocks and ETFs are being discussed across Reddit's investment communities, how frequently they're mentioned, whether the sentiment is bullish or bearish, and how that social activity relates to actual price performance. It is **not** a trading bot, commercial product, or data redistribution service.

## How It Works

1. **Collection** — Fetches recent posts and top-level comments from target subreddits via Reddit's Data API (read-only access)
2. **Extraction** — Identifies stock/ETF ticker symbols using pattern matching, with an LLM pass for ambiguous references
3. **Sentiment Scoring** — Classifies each mention as bullish, bearish, or neutral
4. **Market Data** — Pulls 6-month price history for the most-mentioned tickers via Yahoo Finance
5. **Analysis** — Correlates mention frequency and sentiment trends with price movement, generates a summary report

## Target Subreddits

| Subreddit | Reason |
|-----------|--------|
| r/wallstreetbets | Highest volume investment discussion, strong momentum signal |
| r/stocks | Measured stock discussion, mix of due diligence and news |
| r/investing | Longer-term focus, ETF and index fund coverage |
| r/options | Derivatives-focused, identifies leveraged bets on specific tickers |
| r/stockmarket | General market discussion, broad coverage |

## Reddit API Usage

- **Access type:** Read-only. The agent does not post, comment, vote, or interact with Reddit in any way.
- **Volume:** Approximately 100–200 API calls per run, well within the 100 QPM free-tier limit.
- **Frequency:** On-demand, estimated 2–3 runs per week.
- **Authentication:** OAuth2 via PRAW (script-type application).
- **User-Agent:** Follows Reddit's recommended format: `<platform>:<app_id>:<version> (by /u/<username>)`

## Data Handling & Privacy

This project is designed to be compliant with Reddit's Developer Terms, Data API Terms, and Responsible Builder Policy:

- **No raw content storage.** All raw post text (titles, bodies, comments) is processed in memory only. Raw text is never written to disk or any persistent store. Once ticker extraction and sentiment scoring complete, raw text is discarded.
- **Only structured output is retained.** The only data that persists beyond a single run consists of derived, aggregate records: ticker symbol, sentiment label, timestamp, engagement score, subreddit source, and post ID (for deduplication). No user-generated text is stored.
- **No user profiling.** The agent does not track, profile, or analyze individual Reddit users. No usernames are stored or associated with derived data.
- **No AI/ML model training.** Reddit content is used for real-time inference (ticker extraction and sentiment classification) only. No Reddit data is used to fine-tune, train, or build machine learning models.
- **Deleted content compliance.** Because raw text is never persisted, the system inherently satisfies the requirement that deleted content be removed from third-party systems.
- **No data redistribution.** Collected data and derived analytics are for personal use only and are not sold, licensed, shared, or made available to any third party.
- **No commercial use.** This is a personal research tool. It is not monetized, does not serve ads, and is not part of any business or paid product.

## Technology Stack

| Component | Technology |
|-----------|-----------|
| Language | Python 3.11+ |
| Reddit API | PRAW (Python Reddit API Wrapper) |
| Market Data | yfinance (Yahoo Finance) |
| LLM (extraction/sentiment) | Anthropic Claude API |
| Data Handling | pandas, numpy |
| Visualization | plotly |
| Configuration | python-dotenv, pydantic |

## Project Status

🚧 **In development** — Architecture and technical specification complete. Implementation in progress.

## License

This project is for personal, non-commercial use only.
