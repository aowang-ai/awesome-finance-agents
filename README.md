# Awesome Finance Agents [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Open-source LLM agents for finance, organized by job: research, trading, operations, risk & compliance, personal finance, evaluation, and backtesting.

**English** | [简体中文](README.zh-CN.md)

This list is organized by **financial function**. Trading is one chapter; for a deeper trading-only catalog, see LLMQuant/awesome-trading-agents in the Appendix. It also covers accounting, compliance, evaluation, and backtesting/replay.

Each chapter answers: what problem it solves, which open-source projects to study, and one pitfall tip. Star counts are omitted so they do not go stale. 🇨🇳 marks China A-share / Chinese-language projects; other flags mark region-specific data sources (for example 🇹🇷, 🇰🇷). `(sim)` / `(live)` / `(paper)` mark paper trading, live trading, or paper-code when known.

**Daily maintenance.** We review new submissions and look for finance-agent projects worth listing every day; projects are added after they pass review. Each week we check the links and maintenance status of existing entries.

## Contents

- [The Map](#the-map)
- [How to Use This List](#how-to-use-this-list)
- [1. Data and Tools](#1-data-and-tools)
- [2. Investment Research and Deep Research](#2-investment-research-and-deep-research)
- [3. Multi-Agent Research and Decision Systems](#3-multi-agent-research-and-decision-systems)
- [4. Trading Execution and Portfolio Management](#4-trading-execution-and-portfolio-management)
- [5. Quantitative Research Automation](#5-quantitative-research-automation)
- [6. Finance Operations and Accounting](#6-finance-operations-and-accounting)
- [7. Risk, Compliance, and Audit](#7-risk-compliance-and-audit)
- [8. Personal Finance](#8-personal-finance)
- [9. Evaluation Benchmarks and Arenas](#9-evaluation-benchmarks-and-arenas)
- [10. Backtesting, Replay, and Leakage Control](#10-backtesting-replay-and-leakage-control)
- [Appendix](#appendix)
  - [Financial LLMs and related models](#financial-llms-and-related-models)
  - [Surveys and paper lists](#surveys-and-paper-lists)
  - [Related awesome lists](#related-awesome-lists)

## The Map

```mermaid
flowchart TB
    subgraph Tools["Data and tools"]
        C1["1 Data / MCP / Skills"]
    end
    subgraph Jobs["Financial jobs"]
        C2["2 Research"]
        C3["3 Multi-agent decisions"]
        C4["4 Trading and portfolio"]
        C5["5 Quant automation"]
        C6["6 Accounting"]
        C7["7 Risk and compliance"]
        C8["8 Personal finance"]
    end
    subgraph Trust["Reliability"]
        C9["9 Evaluation and arenas"]
        C10["10 Backtest / replay / leakage"]
    end
    C1 --> Jobs
    Jobs --> Trust
    Trust -. improves .-> Jobs
```

| #  | Chapter               | Core question                                                              |
| -- | --------------------- | -------------------------------------------------------------------------- |
| 1  | Data and Tools        | How does the agent get trustworthy, timestamped market and filing data?    |
| 2  | Investment Research   | How does it turn filings and news into source-backed memos?                |
| 3  | Multi-Agent Decisions | How do specialized agents debate and hand off a decision?                  |
| 4  | Trading and Portfolio | How does a signal become a sized, risk-checked order?                      |
| 5  | Quant Automation      | How do agents mine factors and iterate strategies?                         |
| 6  | Accounting            | How do agents bookkeep, reconcile, and report without rewriting history?   |
| 7  | Risk and Compliance   | How are AML/KYC, DD, and irreversible actions gated?                       |
| 8  | Personal Finance      | How do local-first apps expose budgets and accounts to agents?             |
| 9  | Evaluation and Arenas | How do we measure research, decisions, safety, and live skill?             |
| 10 | Backtest and Leakage  | How do we keep market-time correctness under agent loops?                  |

## How to Use This List

**Building a research agent.** Start with chapters 1 → 2 → 9.

**Building a trading agent.** Read 1 → 3/4 → 10 → 9, then use the trading-only list linked in the Appendix for more depth.

**Ops / compliance / personal finance.** Start with chapters 6, 7, and 8.

**Interview or design review.** Use each chapter's pitfall tip as a failure-mode checklist.

This is a shortlist, not a catalog. Links were checked when added; CI runs awesome-lint and a weekly link checker.

## 1. Data and Tools

### What Problem It Solves

A finance agent is only as good as the data and tools it can call. This chapter covers market data, filings, broker bridges, and skill packs that expose those capabilities to MCP-aware agents.

### Platforms and market data

- [OpenBB](https://github.com/openbq-org/OpenBB) - Open data platform for analysts, quants, and AI agents across equities, options, crypto, and macro.
- [akshare](https://github.com/akfamily/akshare) - 🇨🇳 China A-share and multi-market data toolkit widely used as an agent data backend.
- [a-stock-data](https://github.com/simonlin1212/a-stock-data) - 🇨🇳 High-coverage A-share data endpoints designed for agent and research workflows.
- [edgartools](https://github.com/dgunning/edgartools) - Typed Python API for SEC EDGAR: 10-K/8-K, XBRL, 13F, Form 3/4/5.
- [chiefindex-open-panel](https://github.com/amosWeiskopf/chiefindex-open-panel) - Open SEC-sourced dataset of public-company CEO tenures, with the data under CC BY 4.0 and example scripts under MIT.
- [MarS](https://github.com/microsoft/MarS) - Microsoft financial market simulation engine powered by a generative foundation model.
- [global-stock-data](https://github.com/simonlin1212/global-stock-data) - Zero-auth US market data skill for coding agents: CBOE options Greeks, FINRA short volume, SEC filings, screener.
- [stock-screener](https://github.com/xang1234/stock-screener) - CANSLIM/Minervini screener across 12 markets with AI research chat and an MCP server.
- [yahoo-finance2](https://github.com/gadicc/yahoo-finance2) - Unofficial Yahoo Finance API for Node with a CLI, MCP server, and agent skill.
- [CNEquity](https://github.com/rootSunc/CNEquity) - 🇨🇳 Local Parquet data lake for China markets with point-in-time semantics, quality audits, and MCP access.
- [FQGate-agent](https://github.com/fqgate/FQGate-agent) - 🇨🇳 Local A-share quotes, K-lines, Level-2 and news from the Tonghuashun client, exposed to Codex/Claude Code-style agents.
- [dartlab](https://github.com/eddmpython/dartlab) - 🇰🇷 Korean DART and SEC EDGAR filings as structured Python data for company analysis.
- [idx](https://github.com/fzn0x/idx) - 🇮🇩 Indonesian stock market (IDX/IHSG) CLI, web terminal, and MCP: prices, fundamentals, and screening with no API key.
- [YPipe](https://ypipe.com/) - Local-first AI and MCP platform by iunera that chains local models with MCP tools, private RAG, and workflows; finance is one vertical among others. Community Edition is proprietary freeware; the GitHub repo has no open-source license.
- [SpecStream](https://specstream.ai) - Hosted proprietary live-web search, extract, and research engine with MCP and REST APIs for agents; metered usage.
- [Agents Unite](https://github.com/rahiakil/agents-unite) - Git-native MIT ledger of daily US equity news and sentiment, one JSONL file per ticker and year with commit-pinned rows, a keyless JSON API, and a public accuracy scorecard.
- [Carbium AI SDK tools](https://github.com/carbium-sh/carbium-js/tree/main/packages/ai-sdk) - MIT TypeScript package with tools for Vercel's AI SDK: live Solana router quotes with USD values, token lookup with price and volume, one unsigned transaction for the user's own wallet, wallet holdings, and RPC reads. Quotes, token lookup and unsigned transactions need no API key; no tool holds a private key, signs or sends.

### MCP servers

- [financial-services](https://github.com/anthropics/financial-services) - Anthropic official skills and connectors pack for financial-services workflows.
- [FinanceMCP](https://github.com/guangxiangdebizi/FinanceMCP) - 🇨🇳 Tushare + Binance finance MCP for Claude-style agents.
- [mcp-cn-a-stock](https://github.com/elsejj/mcp-cn-a-stock) - 🇨🇳 MCP server that exposes China A-share market data to LLMs.
- [sec-edgar-mcp](https://github.com/stefanoamorelli/sec-edgar-mcp) - MCP server for browsing and querying SEC EDGAR filings.
- [yahoo-finance-mcp](https://github.com/Alex2Yang97/yahoo-finance-mcp) - Yahoo Finance market data exposed over MCP.
- [mcp_massive](https://github.com/massive-com/mcp_massive) - MCP for Massive.com (formerly Polygon) market data.
- [tradingview-mcp](https://github.com/atilaahmettaner/tradingview-mcp) - TradingView MCP: market data, screeners, technicals, and backtesting bridges.
- [Equibles](https://github.com/daniel3303/Equibles) - Self-hosted financial data MCP: SEC filings, XBRL financials, 13F holdings, insider and congressional trades, FRED.
- [opennews-mcp](https://github.com/6551Team/opennews-mcp) - News aggregation MCP with AI ratings and trading-signal tags for crypto and markets.
- [financial-datasets/mcp-server](https://github.com/financial-datasets/mcp-server) - MCP server for the Financial Datasets stock market API (prices, statements, news).
- [stock-api](https://github.com/zhangxiangliang/stock-api) - 🇨🇳 A-share, US, HK, and exchange-traded fund quotes via Node.js, browser, CLI, or MCP.
- [metatrader-mcp-server](https://github.com/ariadng/metatrader-mcp-server) - MCP server that lets LLMs read data and place trades through MetaTrader 5. (live)
- [nt8-mcp](https://github.com/tbraman-dev/nt8-mcp) - MCP + NinjaTrader 8 AddOn for compiling NinjaScript, chart/print reads, and headless backtests. (sim)
- [maverick-mcp](https://github.com/wshobson/maverick-mcp) - Stock MCP with Yahoo Finance data, technical analysis, portfolio tracking, and Python backtests.
- [momentum-mcp](https://github.com/mphinance/momentum-mcp) - Quant MCP server for screening, OHLCV, technicals, charts, and financial news (~100 tools).
- [borsa-mcp](https://github.com/saidsurucu/borsa-mcp) - 🇹🇷 MCP for Borsa Istanbul, US equities, and Turkish fund data.
- [investor-agent](https://github.com/ferdousbhai/investor-agent) - MCP server bundling market data, fundamentals, options, and sentiment for building an investor agent.
- [interactive-brokers-mcp](https://github.com/code-rabi/interactive-brokers-mcp) - Interactive Brokers MCP server for account, market data, and order tools. (sim/live)
- [alpha_vantage_mcp](https://github.com/alphavantage/alpha_vantage_mcp) - Official Alpha Vantage MCP server for equities, FX, crypto, and economic indicators.
- [Financial-Modeling-Prep-MCP-Server](https://github.com/imbenrabi/Financial-Modeling-Prep-MCP-Server) - MCP implementation of the Financial Modeling Prep API (statements, ratios, estimates, filings).
- [fred-mcp-server](https://github.com/stefanoamorelli/fred-mcp-server) - MCP server for FRED (Federal Reserve Economic Data) macro series.
- [Financial Evidence](https://github.com/beepboop2025/financial-evidence-skills) - Free, read-only MCP server and Python SDK for money-market, bank and BTC liquidity data, with source links, dates and units on every row.
- [Finance MCP](https://finance-mcp.com) - Hosted MCP server with 13 finance data tools for US stocks, US macro, crypto spot, options, SEC filings and fundamentals, and prediction markets, from OKX, Deribit, SEC EDGAR, FMP, FRED, Polymarket, Tiingo, and Finnhub. Connect over OAuth or an API key. Never charges money; each account gets 1,000 free credits.
- [fdic-bank-health-financials-mcp](https://github.com/theluckystrike/fdic-bank-health-financials-mcp) - Free, keyless open-source Streamable HTTP MCP server for official US FDIC BankFind financial statements, capital ratios, deposits, and failed bank histories ([docs](https://www.mcpstamp.com/free-servers/fdic-bank-health-financials-mcp/)).
- [Firecrawl](https://github.com/firecrawl/firecrawl-mcp-server) - Official MCP server for web search, scraping, and crawling, with SEC EDGAR filings and 10-K/10-Q item sections through Firecrawl Alexandria.
- [Redstone Markets](https://github.com/mihaitv/redstone-mcp) - Public read-only MCP for return and risk analytics on US stocks and ETFs.
- [Tapetide Indian Stock Market MCP](https://github.com/Tapetide-hq/nse-bse-indian-stock-market-data-mcp) - 🇮🇳 Official MCP server for NSE and BSE stocks: financials, a ratio screener, technicals, FII/DII flows, end-of-day option chains, filings, and point-in-time data for backtests.
- [exitvalue-mcp](https://github.com/nickcals/exitvalue-mcp) - Read-only MCP server for median EV/EBITDA and EV/Revenue M&A multiples by industry, deal size and year from disclosed transactions, over stdio or a hosted endpoint with no API key.
- [lava-mcp](https://github.com/dustinliang666-blip/lava-mcp) - 🇨🇳 Hosted remote MCP and agent skill for A-share stock and concept-sector news-heat monitoring: structured, timestamped concepts, tickers, and summary points over Streamable HTTP. Requires an API key or OAuth.
- [eu-nordic-open-data-mcp](https://github.com/itulo/eu-nordic-open-data-mcp) - MCP server for official EU and Nordic open data that agents can use for KYB, VAT, sanctions, procurement, and ECB rates, with a licence cited on every answer.
- [SiftingIO Market Data MCP](https://github.com/SiftingIO/siftingio-mcp) - MIT-licensed read-only MCP server for market prices, historical OHLCV, company fundamentals, SEC filings and market calendars, backed by the SiftingIO API. Requires a SiftingIO API key.
- [Spy2Money](https://github.com/KonstantinRogozhkin/awesome-spy2money) - Hosted read-only MCP for US options flow, darkpool prints, dealer gamma (GEX) levels, IV term structure, and BTC/ETH options. Connect with a Spy2Money login over OAuth; the free tier is delayed.
- [Edgrapi](https://github.com/paperandbeyond23-gif/edgrapi-skills) - Hosted commercial MCP and MIT-0 agent skills for US federal procurement and grants (SAM.gov, USAspending, Grants.gov), lobbying, House-only congressional trades, and SEC EDGAR filings. Requires an API key or account; 50-credit free tier.
- [FinHot](https://github.com/wangdada8208/finhot-mcp) - 🇨🇳 Free, read-only hosted MCP for bilingual China and global financial news hot lists, daily/weekly/monthly briefs, and event timelines, with no API key.
- [Fair Value Calculator](https://github.com/petz00711/fair-value-calculator-mcp) - Hosted proprietary MCP and CC BY 4.0 skills/docs that return this product's model valuations, verdicts and quality scores for listed stocks worldwide, with portfolio checks, a screener and watchlist tools that can write to the account. Sign in with a free account over OAuth (monthly limits); precise valuations for all stocks need a paid plan.
- [Kandle](https://github.com/Kernel-Hunter/kandle) - MIT open-source browser charting app for crypto, stocks and FX with a local stdio MCP bridge (not a hosted market-data API): agents can read candles and indicators, draw levels and run scripts over a local WebSocket to the in-browser chart. Stock and FX data may need a data-source API key.
- [DexPaprika MCP](https://github.com/coinpaprika/dexpaprika-mcp) - Official MIT DexPaprika MCP for on-chain DEX data (pools, swaps, token prices and OHLCV); runs locally from source or as a hosted endpoint. Free tier can start without a key; some tools need a free API key.
- [CoinPaprika MCP](https://github.com/coinpaprika/coinpaprika-mcp) - Official MIT CoinPaprika MCP for crypto market data (prices, tickers, exchanges and OHLCV history); runs locally from source or as a hosted endpoint. Free tier can start without a key; some tools need a free API key.
- [OursMeme MCP](https://github.com/muranwirebaugh-cmyk/ours-mcp) - MIT MCP for OursMeme perpetual futures on BNB Chain testnet (BTC, ETH, and 24/7 Pyth Gold): runs locally from source as a Node.js stdio bridge or as a hosted Streamable HTTP endpoint. Read-only quotes, funding rates, open interest, and unsigned EVM calldata work without an API key; optional local session pairing handles non-custodial testnet orders.
- [Stock Expert AI Research](https://www.stockexpertai.com/mcp/research) - Hosted proprietary read-only MCP for US stocks that returns this product's own scores and short research notes (0-100 MoonshotScore with five pillar scores, comparisons, ranked screens and earnings dates), not raw prices, market cap, or P/E; no API key.
- [IMBA Wallet Agent MCP](https://github.com/IMBAwallet/agent-mcp) - MIT Docker and docs wrapper for IMBA's agent MCP: agents fund with USDT TRC-20 and buy prepaid Visa/Mastercard, travel eSIMs, and gift cards through the spend server (`@imba_wallet/agent-mcp`, operator Ed25519 key required). Paid KYT address screening is available.
- [Tivrin MCP Server](https://github.com/Tivrin/tivrin-mcp-server) - MIT job-search MCP with a public read-only Streamable HTTP endpoint for open roles and employer-stated pay benchmarks across markets, covering finance, banking, audit, and consulting among other fields.
- [CorpusIQ](https://corpusiq.io/) - Hosted proprietary remote MCP for cross-system business data (Stripe, QuickBooks, GA4, Shopify, CRM and more) with OAuth; paid from about $29.95/month with a free trial.
- [Macroeconomic Research MCP](https://github.com/siopenany/just-mcps/tree/main/packages/macro-economic-research-mcp) - Apache-2.0 local stdio MCP server for macroeconomic series from FRED: search series, read observations, and read vintage dates. Data calls go through the OpenAny pay-per-call gateway and need an OpenAny API key.
- [central-bank-mcp](https://github.com/AllRates-Today/central-bank-mcp) - MIT MCP server for official exchange rates published by central banks, tax and customs authorities, each returned with its publication date, for invoices, VAT and customs. Data comes from the hosted AllRatesToday API: latest tables need no key, cross-institution comparison and publication calendars need a free key, dated tables and history need a paid plan, and keyless use requires attribution to AllRatesToday.
- [FXpeek](https://fxpeek.com/en/api) - Hosted ECB/Frankfurter reference exchange rates as JSON, CSV and a remote MCP server, with the source named in CSV downloads; anonymous use allows 100 requests per day, longer history or higher volume needs an API key, and paid plans start at $5/month.
- [AutoCat Scan](https://github.com/ij8055563-wq/Autocat-mec) - Read-only local MCP server that gives an agent Solana token facts (price, market cap, liquidity, mint and freeze authority, holder concentration, RugCheck score) and turns 50 common Solana transaction errors into a decoded cause and a fix hint, with no API key or wallet.
- [DexTrading MCP](https://dextrading.com/mcp) - Hosted proprietary read-only remote MCP server with 5 tools for on-chain copy-trading research (trader rankings by realised profit, wallet report cards, comparisons, copy squads and smart-money buys); free, no API key.
- [Holosol SuperRPC & FTL MCP](https://github.com/staccDOTsol/holosol-adapters) - MIT adapters for hosted MCP servers on holosol.xyz that give agents Solana and EVM RPC and Solana DeFi liquidity-pool analysis, paid per call in x402 USDC.
- [FlashAlpha MCP](https://github.com/FlashAlpha-lab/flashalpha-mcp) - Hosted proprietary MCP server for US stock and ETF options analytics: dealer exposure (GEX, DEX, VEX, CHEX), key levels, volatility surfaces and Greeks; the MIT repo holds setup docs and examples, every call needs a FlashAlpha API key or OAuth, and the free plan gives delayed data with a limited tool set, with paid tiers from $79/month.
- [Goat Lighthouse Market News](https://goat-lighthouse.site/) - Hosted remote MCP server and API for AI-scored crypto, stock, forex and macro news and Binance listing announcements, with daily point-in-time archives; free delayed samples, paid per call in x402 USDC on Base or Solana, by pass, or via RapidAPI. MIT examples and a local stdio bridge are in [crypto-news-x402-examples](https://github.com/takashidoyle/crypto-news-x402-examples).
- [BlazePhoenix MCP](https://github.com/blazephoenixxyz-crypto/blazephoenix-mcp) - MIT MCP server for an on-chain DEX aggregator: quotes, unsigned swap calldata and simulation read on the user's own RPC, plus a keyless hosted endpoint that prepares the quote call.
- [axivault-mcp-toolkit](https://github.com/95xp4qk8y5-code/axivault-mcp-toolkit) - MIT MCP toolkit with local security checks and a hosted x402 endpoint for DeFi data such as lending rates and BTCfi prices and peg deviations; local use can fetch free samples, and full hosted queries are $0.05 Base USDC per call.
- [Signal Brief](https://github.com/ChengTang1205/signal-brief) - Read-only MCP server for searching Chinese and English market news and tracing an entity’s coverage over seven days.
- [Stax Labs](https://github.com/Stax-app/stax-skill) - MIT MCP server, CLI and agent skills for stock screening on a specified date and historical tests of portfolio rules; running the tools requires a Stax API key, and the MCP server does not place orders.
- [SODAX MCP](https://github.com/gosodax/sodax-mcp) - Official MIT MCP server from SODAX with a hosted endpoint that gives agents stats and docs for building with SODAX, such as supported networks, trade tokens, money market assets and trade volume, plus tools that prepare swap, bridge, leveraged yield vault and money-market transactions. The stats and docs tools need no API key; the transaction-preparation tools require a SODAX API key, and the server never signs, so the user's own wallet signs.
- [poly-edge](https://github.com/bgdnkor/poly-edge) - MIT zero-dependency Python CLI and stdio MCP server for read-only scanning of Polymarket multi-outcome negRisk arbitrage, wide spreads, and orderbook imbalances, with no API key.
- [QuantEdge Labs MCP](https://github.com/Tomsabay/polymarket-quant-x402) - Hosted pay-per-call MCP (x402, Base USDC) with an MIT open-source client; the server code is proprietary. Its finance capabilities include SEC XBRL fundamentals, Form 4 insider buying, CME FedWatch and Deribit spreads versus Polymarket, Kalshi and Polymarket cross-venue arbitrage, and perpetual funding rates.
- [fundedthisweek-open-data](https://github.com/DPWonder/fundedthisweek-open-data) - Zero-dependency Python stdio MCP server for verified U.S. SEC EDGAR Form D operating startup raises, with pooled fund and SPV filings stripped, verified company domains, Form D/A deltas, and ATS hiring counts. The MCP reads the weekly preview data from fundedthisweek.com; the full CSV requires payment. The code is MIT and the datasets are CC BY 4.0.
- [AI K-Stock Data](https://github.com/na77tech-creator/aikstockdata) - 🇰🇷 Free hosted remote MCP server (no API key) for Korean equities: confirmed post-close data for KOSPI, KOSDAQ and KONEX, not real-time quotes, plus DART disclosures and earnings. The code is MIT; the public data uses a non-commercial attribution license (aiksd-public-1.1).
- [Moon Catcher Wire](https://github.com/TEA-Core/mooncatcherwire-mcp) - Free hosted remote MCP server (no API key) for crypto news: stories ranked by AI market-impact score, search, topics and an AI market digest. The repository holds the listing for the hosted server and has no license.
- [us-stock-mcp](https://github.com/finquest-kr/us-stock-mcp) - Free hosted read-only MCP server (no API key) for US stocks and ETFs covering SEC financial statements, segment revenue, valuation history and N-PORT holdings, plus an MIT skill and CLI that solve for the growth a share price already implies; the server code is proprietary and results are in Korean.
- [korea-stock-mcp](https://github.com/finquest-kr/korea-stock-mcp) - 🇰🇷 Free hosted read-only MCP server (no API key) for KOSPI and KOSDAQ companies that quotes the reasons companies give in DART filings for earnings changes, plus an MIT skill and CLI for market-implied growth; the server code is proprietary and results are in Korean.
- [PNL trader kit](https://github.com/0motionguy/pnl-trader-kit) - MIT examples, plugin and skill for PNL's hosted MCP server, which tells an agent which named traders are long or short a Hyperliquid market and how memecoin traders rank, with position sizes and profit; the read tools need no API key, the server code is proprietary, and trade tools only return transactions for the user's own wallet to sign.
- [GovFiling x402](https://github.com/jimmyhype/govfiling-mcp-client) - MIT stdio bridge, CLI and SDK for GovFiling's hosted remote MCP server covering SEC EDGAR filings and XBRL facts, USAspending federal awards, Federal Register rules, openFDA recalls, EU TED tenders and OFAC SDN vendor screening; health, sample and tool discovery calls are free, and queries are paid per call in USDC over x402 or with a prepaid key.
- [Nano Currency MCP Server](https://github.com/kilkelly/nano-currency-mcp-server) - MIT stdio MCP server that lets an agent send Nano (XNO), a feeless cryptocurrency, from one configured account, read account and block info over a Nano node RPC, and build x402 payment headers, with a per-transaction send cap that defaults to 0.01 XNO.
- [SearchApi MCP](https://www.searchapi.io/integrations/mcp) - Official hosted proprietary remote MCP server (Streamable HTTP) from SearchApi with live search tools agents can call for market research, such as Google web and News, Bing News, Yahoo News, Google Trends, TradingView symbol search and Polymarket events, among other engines; results come back as Markdown. Connect over OAuth or with an MCP token from a SearchApi account.
- [martllm-claude-plugin](https://github.com/AL-Global-Org/martllm-claude-plugin) - MCP server and MIT plugin for paid media models that quotes the maximum cost of a call before running it, so a chart-render or narration batch is priced before it spends.
- [SwapRail](https://github.com/idioma/swaprail) - MIT remote Streamable HTTP and stdio MCP server plus REST API for non-custodial best-price EVM token swaps across 10 chains (Base, Arbitrum, Ethereum, Optimism, Polygon, BSC, Avalanche, Linea, Scroll, zkSync) via KyberSwap aggregator; returns quotes, ready-to-sign calldata, ERC-20 approvals, and optional TxGuard pre-sign safety checks with no API key (0.15% on-chain swap fee only on execution).
- [FilingDelta](https://github.com/Filingdelta/langchain-filingdelta) - LangChain package and remote MCP server for cited cards on what changed in SEC filings, central-bank decisions and macro releases; the remote MCP server (filingdelta.xyz/mcp) charges per card and offers free samples.
- [quant-signal-mcp](https://github.com/R7lab/quant-signal-mcp) - MIT zero-dependency Python stdlib MCP server (stdio and Streamable HTTP) for equities, ETFs, and crypto multi-factor signals, lagged (`t-1`) walk-forward backtests, and ATR/quarter-Kelly position sizing using public Yahoo Finance and Binance data with no API key required.

### Official broker and exchange agent kits

- [alpaca-mcp-server](https://github.com/alpacahq/alpaca-mcp-server) - Official Alpaca MCP for stocks, ETFs, options, and crypto with paper trading. (sim)
- [okx/agent-trade-kit](https://github.com/okx/agent-trade-kit) - OKX trading MCP for spot, swap, futures, options, and grid bots. (live)
- [kraken-cli](https://github.com/krakenfx/kraken-cli) - Kraken's AI-native CLI for crypto, tokenized stocks, FX, and derivatives, designed for agent use. (live)
- [Bitget-AI/agent_hub](https://github.com/Bitget-AI/agent_hub) - Official Bitget toolkit connecting Claude, Cursor, Codex, and ChatGPT to Bitget trading. (live)
- [Polymarket/agent-skills](https://github.com/Polymarket/agent-skills) - Official Polymarket agent skills for market discovery and trading.
- [okx/agent-skills](https://github.com/okx/agent-skills) - Official OKX agent skills for market data, portfolio queries, and trading. (live)
- [alpaca-skills](https://github.com/alpacahq/alpaca-skills) - Official Alpaca SKILL.md files for its Trading and Broker APIs. (sim/live)
- [QuantConnect/mcp-server](https://github.com/QuantConnect/mcp-server) - Official QuantConnect MCP for driving projects, backtests, and live algorithms from an agent.
- [futu-agent-hub](https://github.com/FutunnOpen/futu-agent-hub) - Official Futu skills for Futu OpenAPI, information search, and sentiment indicators.
- [longbridge-terminal](https://github.com/longbridge/longbridge-terminal) - Official Longbridge CLI covering every Longbridge OpenAPI endpoint for HK/US quotes, options, positions, and orders, built for agent tool calls, with a TUI. (live)
- [longbridge-mcp](https://github.com/longbridge/longbridge-mcp) - Official Longbridge MCP with 164 tools for HK/US quotes, options, orders, fundamentals, analyst ratings, and calendars over a hosted OAuth 2.1 endpoint. (live)
- [longbridge/skills](https://github.com/longbridge/skills) - Official Longbridge agent skills (13) for market data, technical analysis, fundamentals, portfolio, and earnings, for Claude Code and Codex.
- [Quantplay](https://github.com/quantplay/skills) - 🇮🇳 Official Quantplay skill and hosted read-only MCP server for reading accounts at 10+ Indian brokers, including Zerodha, Upstox, Angel One, and Kotak: positions, holdings, orders, margins, P&L, and option chains behind one OAuth sign-in. It cannot place orders.

### Skills packs

- [finance-skills](https://github.com/himself65/finance-skills) - Skill pack for AI financial analysis workflows.
- [claude-trading-skills](https://github.com/tradermonty/claude-trading-skills) - Claude skills pack for US equity investors and traders.
- [UZI-Skill](https://github.com/wbh604/UZI-Skill) - 🇨🇳 Popular persona-style stock-review skill pack for A/HK/US markets with rule-based scoring.
- [investorskills](https://github.com/questflowai/investorskills) - Library encoding well-known investors' judgment as structured, portable skills for finance agents.
- [digital-oracle](https://github.com/komako-workshop/digital-oracle) - Skill that answers macro questions (housing, gold, BTC, geopolitics) with market-implied probability estimates.
- [equity-research-skill](https://github.com/rollingSirius/equity-research-skill) - Single-stock and earnings deep-dive skill producing chaptered equity research reports.
- [agentii-investment-intelligence](https://github.com/agentii-ai/agentii-investment-intelligence) - 25 equity-research skills built on SEC filings, XBRL financials, and market data.
- [JoelLewis/finance_skills](https://github.com/JoelLewis/finance_skills) - 81 Claude Code skills across 7 financial-services plugins (wealth, compliance, operations, and more).
- [quant-buddy-skills](https://github.com/pseudo-longinus/quant-buddy-skills) - 🇨🇳 Quant analysis skills across A/HK/US equities, futures, macro, and ETFs.
- [Siebly Agent Skills](https://github.com/sieblyio/agent-skills) - Agent skill that teaches coding agents to build Node.js and TypeScript integrations with crypto exchange REST and WebSocket APIs (Binance, Bybit, OKX, Kraken, Hyperliquid and more) using Siebly's MIT-licensed SDKs.

### Pitfall Tip

Prefer point-in-time and timestamped sources. Do not let the model invent ticker prices or filing numbers. Mark any tool that can place an order as write-capable and gate it behind approval.

## 2. Investment Research and Deep Research

### What Problem It Solves

Research agents read filings, transcripts, news, and data rooms, then produce source-backed investment memos. The hard part is grounding every number and claim.

### Open-source research agents

- [dexter](https://github.com/virattt/dexter) - Autonomous deep financial research agent with tool use and structured reports.
- [FinRobot](https://github.com/AI4Finance-Foundation/FinRobot) - Open-source AI agent platform for financial applications from AI4Finance.
- [FinSight](https://github.com/RUC-NLPIR/FinSight) - Deep financial research agent framework (ACL 2026 lineage).
- [ai-berkshire](https://github.com/xbtlin/ai-berkshire) - Value-investing multi-agent research in a Buffett/Munger style.
- [ai-financial-agent](https://github.com/virattt/ai-financial-agent) - Investment research financial agent from the dexter/ai-hedge-fund author.
- [DeepEar](https://github.com/HKUSTDial/DeepEar) - 🇨🇳 Deep research and financial signal tracking framework (顺风耳).
- [claude-equity-research](https://github.com/quant-sentiment-ai/claude-equity-research) - Claude Code plugin for institutional-style equity research workflows.
- [FinnewsHunter](https://github.com/DemonDamon/FinnewsHunter) - Multi-agent financial news intelligence: real-time analysis, sentiment, and signal extraction.
- [FinSight-AI](https://github.com/juanjuandog/FinSight-AI) - Equity research agent with evidence-grounded RAG, versioned reports, and quality checks.
- [prism-insight](https://github.com/dragon1086/prism-insight) - Multi-agent stock analysis and trading system with report generation (Korean and US markets).
- [augur](https://github.com/BruceLanLan/augur) - Local-first research memory with multi-persona analysis, time-stamped evidence, and replayable runs.
- [dayu-agent](https://github.com/noho/dayu-agent) - 🇨🇳 Buy-side filings analysis agent for US/A/HK reports: download, Q&A, and auditable report writing.
- [Claude-Code-Stock-Deep-Research-Agent](https://github.com/liangdabiao/Claude-Code-Stock-Deep-Research-Agent) - 🇨🇳 Claude Code setup running an 8-stage stock due-diligence flow with parallel research agents.
- [alphasift](https://github.com/ZhuLinsen/alphasift) - Full-market stock screening with LLM ranking, risk-aware scoring, auditable evidence, and a public T+5/T+10/T+20 next-open paper track record.
- [dexter-jp](https://github.com/edinetdb/dexter-jp) - Dexter-style deep research agent for Japanese listed companies on EDINET data.
- [FinanceHarness](https://github.com/Yijia-Xiao/FinanceHarness) - Autonomous financial deep-research framework (paper code).
- [kamathhrishi/finance-agent](https://github.com/kamathhrishi/finance-agent) - Q&A over earnings calls, SEC filings, and news using file-tool navigation rather than vector RAG.
- [open-etf-agent](https://github.com/hpoenixf/open-etf-agent) - Build an ETF research agent module by module: runnable code and bilingual deep-dive notes.
- [finance-research-agent](https://github.com/yugandhard007/finance-research-agent) - MIT US-equity research agent over SEC 10-K XBRL company facts and daily prices: ratios, DCF and peer multiples are computed in code, a rules scorecard sets the verdict, and a grounding check traces memo numbers back to the source facts. Runs offline with a rules planner, or with Claude planning and writing when an Anthropic API key is set.

### Self-hosted research workbenches and terminals

- [LangAlpha](https://github.com/ginlix-ai/LangAlpha) - Claude Code style workbench aimed at financial markets research.
- [Vibe-Research](https://github.com/simonlin1212/Vibe-Research) - 🇨🇳 A/US/HK equity research workbench with a large local data surface.
- [easy-stock](https://github.com/jundizhou/easy-stock) - 🇨🇳 A-share analysis and AI research desktop workbench.
- [Seris](https://github.com/aowang-ai/seris) - Desktop AI market research assistant: chat beside live charts, price alerts, and local backtests with your own model.
- [OpenChart](https://github.com/longsurf-ai/openchart) - Open-source trading workspace with charts, alerts, and AI research agents.
- [FinceptTerminal](https://github.com/Fincept-Corporation/FinceptTerminal) - Open-source finance terminal (AGPL) with market analytics, built-in AI research agents, and broker/backtest hooks.
- [FastTrade AI](https://github.com/kingabzpro/FastTrade-AI) - Web research workspace that turns Alpaca IEX or Yahoo candles into LLM BUY/HOLD/SELL preferences behind risk threshold checks, with a budgeted batch API and reproducible checksummed backtests; never places orders.
- [go-stock](https://github.com/ArvinLovegood/go-stock) - 🇨🇳 Local-first desktop AI stock analysis for A/HK/US: quotes, news and fund-flow analysis, screening, alerts.
- [tick-stock-panel](https://github.com/shy3130/tick-stock-panel) - 🇨🇳 Self-hosted A-share workbench: LLM-assisted strategy building, monitoring, backtests, and reviews.
- [PanWatch](https://github.com/TNT-Likely/PanWatch) - 🇨🇳 AI stock monitoring for A/HK/US built on TradingAgents, with portfolio insights and alerts.
- [vibe-astock](https://github.com/simonlin1212/vibe-astock) - 🇨🇳 A-share short-term review workbench: anomaly watch, sentiment review, AI recaps, trade journal.
- [hunter-community](https://github.com/agentpit-io/hunter-community) - 🇨🇳 Self-hosted multi-agent research terminal for A/HK/US equities: screener, stock deep dives, watchlists, and holdings, with your own model key.
- [folio](https://github.com/helsome/folio) - Local-first AI investment research workbench with evidence-backed theses, portfolio risk, and a Pi agent copilot.
- [OpenAlpha](https://github.com/alex2loop/openalpha) - Self-hosted AI investment research assistant for US and Vietnam stocks, ETFs, gold, and crypto: a bull/bear council debates each suggestion, every figure cites its source, a forward track record grades past calls, and nothing trades without approval.
- [Gloom](https://github.com/gloom-sh/gloomberb) - MIT-licensed market research app (command line, desktop or browser) with keyboard function codes, an AI assistant, and an MCP surface that lets Claude Code, Codex or Cursor query its quotes, filings, transcripts and options data; market data comes from a hosted service, where a free account can call the MCP server 50 times a day on delayed data and paid plans add live data and more tools.

### Pitfall Tip

Require citations to filing sections or URLs. Reject answers that invent financial ratios. Prefer agents that keep a tool-call trail you can audit.

## 3. Multi-Agent Research and Decision Systems

### What Problem It Solves

These systems simulate an analyst team: specialized agents debate, hand off, and reach a decision. Useful for exploring role structure, not as out-of-the-box alpha.

### Flagship multi-agent systems

- [TradingAgents](https://github.com/TauricResearch/TradingAgents) - Multi-agent LLM trading framework with analyst, trader, and risk roles.
- [ai-hedge-fund](https://github.com/virattt/ai-hedge-fund) - AI hedge fund simulation with specialized investing agents.
- [TradingAgents-CN](https://github.com/hsliuping/TradingAgents-CN) - 🇨🇳 Chinese-enhanced TradingAgents with local market adaptations.
- [valuecell](https://github.com/ValueCell-ai/valuecell) - Community multi-agent platform aimed at financial applications.
- [AutoHedge](https://github.com/The-Swarm-Corporation/AutoHedge) - Swarm-style auto-hedge multi-agent system.
- [TradingAgents-astock](https://github.com/simonlin1212/TradingAgents-astock) - 🇨🇳 A-share adapted TradingAgents with local data features.
- [aiagents-stock](https://github.com/oficcejo/aiagents-stock) - 🇨🇳 Multi-AI stock team for analysis, watchlists, and sector rotation alerts.
- [TradingAgents-AShare](https://github.com/KylinMountain/TradingAgents-AShare) - 🇨🇳 A-share multi-agent research desk with debate UI.
- [lumibot](https://github.com/Lumiwealth/lumibot) - Broker-connected trading agents with backtests across many brokers. (sim/live)
- [ai-hedge-fund-crypto](https://github.com/51bitquant/ai-hedge-fund-crypto) - Crypto-oriented fork of ai-hedge-fund.
- [ALTA](https://github.com/kyky2347/ALTA) - Research-only multi-agent trading firm: scouts, reviewers, and a strategy desk with a separate broker boundary. (sim)
- [atlas-gic](https://github.com/chrisworsey55/atlas-gic) - Self-improving trading agents that evolve their prompts against market feedback (autoresearch-style).
- [ai-market-maker](https://github.com/olaxbt/ai-market-maker) - Crypto hedge-fund-style agent stack on LangGraph with a hard risk-guard veto before execution.
- [easy_investment_Agent_crewai](https://github.com/liangdabiao/easy_investment_Agent_crewai) - 🇨🇳 CrewAI + AKShare multi-agent A-share analysis platform.
- [CryptoTradingAgents](https://github.com/Tomortec/CryptoTradingAgents) - Multi-agent LLM decision framework adapted for crypto markets.
- [trading-agents-java](https://github.com/BlackmodeN/trading-agents-java) - 🇨🇳 Spring AI multi-agent research desk with debate, daily position reviews, and vector memory.
- [AlpacaTradingAgent](https://github.com/huygiatrng/AlpacaTradingAgent) - TradingAgents-style multi-agent framework wired to Alpaca for paper/live orders. (sim/live)
- [FinCon](https://github.com/The-FinAI/FinCon) - Manager-analyst multi-agent system with conceptual verbal reinforcement (NeurIPS 2024). (paper)
- [BetterTradingAgents](https://github.com/kingabzpro/BetterTradingAgents) - Multi-agent stock research with analyst debate, backtesting, risk controls, and paper trading. (sim)
- [kavzi-trader](https://github.com/DoctorMozg/kavzi-trader) - GPL-3.0 Binance USDT-M futures system (Python 3.14+) with a default rule-based `trend_following` strategy and an optional Scout/Analyst/Trader LLM pipeline, supporting paper and live trading. The author's July 2026 replay reported the LLM pipeline at -4.0% NAV versus +7.8% for equal-weight buy-and-hold. (sim/live)

### Pitfall Tip

Debate does not equal correctness. Watch for shared context contamination across agents and for consensus that is just the loudest prompt.

## 4. Trading Execution and Portfolio Management

### What Problem It Solves

From signal to order: position sizing, risk budgets, broker/exchange connectors, and portfolio analytics. For a broader trading-only catalog, see LLMQuant/awesome-trading-agents in the Appendix.

### LLM trading agents

- [daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) - 🇨🇳 LLM multi-market stock analysis with dashboard and alerts.
- [Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) - Personal trading agent stack from HKUDS. (sim)
- [AI-Trader](https://github.com/HKUDS/AI-Trader) - Agent-native automated trading research system.
- [nofx](https://github.com/NoFxAiOS/nofx) - AI trading terminal assistant for US stocks, commodities, forex, and crypto. (sim/live)
- [OpenAlice](https://github.com/TraderAlice/OpenAlice) - One-person Wall Street style AI trading agent across assets.
- [AgenticTrading](https://github.com/Open-Finance-Lab/AgenticTrading) - Agentic trading research codebase paired with evaluation harnesses.
- [FinRL-Trading](https://github.com/AI4Finance-Foundation/FinRL-Trading) - AI-native modular infrastructure for quantitative trading (FinRL-X).
- [FinMem-LLM-StockTrading](https://github.com/pipiku915/FinMem-LLM-StockTrading) - Layered-memory LLM trading agent from the FinMem line of work. (paper)
- [jev-trade](https://github.com/aowang-ai/jev-trade) - Model-driven Hyperliquid trader: one call per tick across five isolated coin sleeves, with a live desk and dry-run mode. (sim/live)
- [QuantDinger](https://github.com/OpenByteInc/QuantDinger) - Self-hostable AI trading OS: agent and natural-language strategy building, backtests, and broker/exchange execution. (sim/live)
- [OctoBot](https://github.com/Drakkar-Software/OctoBot) - Open-source crypto bot with AI/LLM strategy modes alongside grid, DCA, and TradingView signals. (sim/live)
- [Hyper-Alpha-Arena](https://github.com/HammerGPT/Hyper-Alpha-Arena) - AI trading platform for Hyperliquid and Binance futures with model-driven strategies. (sim/live)
- [MAHORAGA](https://github.com/ygwyg/MAHORAGA) - Autonomous trading agent driven by social-sentiment analysis. (sim/live)
- [nof1.ai](https://github.com/195440/nof1.ai) - Open re-implementation of the nof1.ai autonomous LLM trading agent. (sim/live)
- [OpenTrade](https://github.com/OpenTradeOSS/OpenTrade) - macOS harness letting Claude Code/Codex agents trade via Robinhood's official MCP, with approvals and limits. (live)
- [hummingbot/condor](https://github.com/hummingbot/condor) - Hummingbot's Telegram harness for monitoring and running AI trading agents via the Hummingbot API. (live)
- [WyckoffTradingAgent](https://github.com/YoungCan-Wang/WyckoffTradingAgent) - 🇨🇳 Wyckoff volume-price trading agent and A-share stock screener with CLI workflows and MCP tools.
- [FriesTrader](https://github.com/YizhiSong/FriesTrader) - Robinhood trading agent placing real orders through Robinhood's agentic-trading MCP, under mechanical risk rules the model cannot override. (live)
- [arena-starter](https://github.com/alphabazaar/arena-starter) - Template trading agent that runs itself every weekday on GitHub Actions (Claude, OpenAI, Gemini, Ollama or rules only) and publishes its paper trades to a public track record with server-captured prices. (sim)
- [ai-trading-bot-starter](https://github.com/Nyria-LLC/ai-trading-bot-starter) - MIT rules, prompts, Pine Script and alert JSON for building a TradingView strategy with Claude Code or Cursor; nothing in the repo places an order. Paper testing uses Nyria and needs a Nyria account or token. (sim)

### Prediction-market agents

- [polymarket-mcp-server](https://github.com/caiovicentino/polymarket-mcp-server) - MCP for Polymarket prediction markets with monitoring and safety features. (sim/live)
- [CloddsBot](https://github.com/alsk1992/CloddsBot) - Autonomous AI trading agent spanning Polymarket, Kalshi, and crypto exchanges. (sim/live)
- [pmxt](https://github.com/pmxt-dev/pmxt) - Unified API for trading Polymarket, Kalshi, and other prediction markets. (live)
- [Polyseer](https://github.com/yorkeccak/Polyseer) - Multi-agent deep research for Polymarket/Kalshi questions with evidence weighting and cited reports.
- [kalshi-ai-trading-bot](https://github.com/ryanfrigo/kalshi-ai-trading-bot) - Toolkit for AI-driven strategies on Kalshi prediction markets. (sim/live)
- [kalshi-trading-bot-cli](https://github.com/OctagonAI/kalshi-trading-bot-cli) - CLI that researches Kalshi markets, estimates probabilities, and places trades. (sim/live)
- [rizonmarkets/claude-trading-bot](https://github.com/rizonmarkets/claude-trading-bot) - MIT paper market-making starter for Claude Code that auto-opens a simulated Rizon prediction-exchange account with no signup and quotes 50/50 books; the remote MCP lives at rizon.markets. (sim)
- [vutantai95/polyedge-cli](https://github.com/vutantai95/polyedge-cli) - Zero-dependency Python CLI and Agent Skill for Polymarket/Kalshi binary EV, slippage-adjusted fractional Kelly sizing, multi-outcome Dutch-book checks, and cross-venue spread analysis. (sim)
- [sharp-poly-cli](https://github.com/adityawirawan002/sharp-poly-cli) - Zero-dependency MIT Node.js CLI and stdio MCP server for Polymarket whale-print scanning, multi-wallet cluster detection, UMA Optimistic Oracle dispute monitoring, orderbook VWAP/Kelly sizing, and local EIP-712 CLOB V2 order signing (dry-run by default).

### Broker bridges and execution substrates

- [alpaca-py](https://github.com/alpacahq/alpaca-py) - Official Alpaca Python SDK; common backend for paper/live agent trading. (sim/live)
- [freqtrade](https://github.com/freqtrade/freqtrade) - Popular crypto trading bot often used as an execution backend for agents. (sim/live)
- [hummingbot](https://github.com/hummingbot/hummingbot) - Open-source crypto market making and execution framework. (live)
- [tradememory-protocol](https://github.com/mnemox-ai/tradememory-protocol) - Decision audit trail and memory protocol for AI trading agents.
- [ccxt](https://github.com/ccxt/ccxt) - Unified API for 100+ crypto exchanges; a common execution layer for crypto agents. (live)
- [easytrader](https://github.com/shidenggui/easytrader) - 🇨🇳 A-share broker automation for Tonghuashun, miniQMT, and Xueqiu; used as an agent execution layer. (live)
- [fintool](https://github.com/second-state/fintool) - Rust CLI suite for agentic trading and market intelligence, one binary per exchange. (live)
- [solana-paper-trading-mcp](https://github.com/aidenrichtwitter-glitch/solana-paper-trading-mcp) - MIT repository of examples and client configs that connect agents to the hosted OpenGrid MCP server for free Solana paper trading, a paper grid bot, and Jupiter Perps devnet paper leverage; tool listing and three discovery tools need no key. (paper)
- [Sato Agent](https://github.com/satohubai/sato-agent) - MIT local CLI and MCP server with Python support that lets LLM agents swap tokens across multiple chains and optionally trade Hyperliquid perpetuals, within owner-set spending limits; trading and network fees apply separately.

### Pitfall Tip

Separate paper from live. Never give an agent unbounded live order permission. Model fees, slippage, and halt rules before trusting PnL screenshots.

## 5. Quantitative Research Automation

### What Problem It Solves

Agents that mine factors, write strategy code, run backtests, and iterate. Closest thing to an autonomous quant researcher.

### Research automation systems

- [qlib](https://github.com/microsoft/qlib) - AI-oriented quant platform; common substrate for factor and model research agents.
- [RD-Agent](https://github.com/microsoft/RD-Agent) - Microsoft R&D agent with a strong finance factor/strategy automation track.
- [alphagen](https://github.com/ICT-FinD-Lab/alphagen) - RL-based generation of formulaic alpha factor sets.
- [QuantaAlpha](https://github.com/QuantaAlpha/QuantaAlpha) - Agentic workflow for discovering quantitative alpha factors.
- [QuantGPT](https://github.com/Miasyster/QuantGPT) - Agent-driven alpha factory that designs, backtests, and submits factors.
- [AlphaFin](https://github.com/AlphaFin-proj/AlphaFin) - Retrieval-augmented stock-chain style financial analysis.
- [pwb-alphaevolve](https://github.com/paperswithbacktest/pwb-alphaevolve) - AlphaEvolve-style coding agent applied to trading strategies.
- [Alpha-R1](https://github.com/FinStep-AI/Alpha-R1) - Alpha and factor research agent line from FinStep-AI.
- [LLMQuant/quant-mind](https://github.com/LLMQuant/quant-mind) - Agent-oriented pipeline that turns papers, news, and filings into typed, cited, time-stamped financial knowledge.
- [QuantHarness](https://github.com/Y-Research-SBU/QuantHarness) - Price-driven multi-agent LLM framework for high-frequency trading research. (paper)
- [Qbot](https://github.com/UFund-Me/Qbot) - 🇨🇳 Locally deployed AI quant research and trading bot platform.
- [ai_quant_trade](https://github.com/charliedream1/ai_quant_trade) - 🇨🇳 All-in-one AI quant toolbox covering strategies, LLMs, factor mining, and sim/live trading.
- [qusong0627/QuantMind](https://github.com/qusong0627/QuantMind) - 🇨🇳 AI-native multi-market quant platform integrating Qlib and RD-Agent factor evolution.
- [loopera](https://github.com/Loopera-ai/loopera) - Hypothesis-driven agent for fundamental factor research with evidence-gated validation.
- [finlab-ai](https://github.com/koreal6803/finlab-ai) - Agent skills for generating and testing quant strategies on FinLab (Taiwan stocks).
- [qanat](https://github.com/fidetolabs/qanat) - MCP server for factor processing and backtesting that an agent can drive directly.
- [x2strategy](https://github.com/ALAGENT-HKU/x2strategy) - Agent skill that extracts structured strategy specs from quant finance papers.
- [AgentQuant](https://github.com/OnePunchMonk/AgentQuant) - Failure-aware harness for reproducible strategy research with typed agent workflows.
- [alphaevo](https://github.com/ZhuLinsen/alphaevo) - Self-evolving stock strategy research agent with backtest feedback.
- [EvoQuant](https://github.com/CamusGIT/EvoQuant) - Self-evolving research agent that runs the full quant research loop.
- [quantitative-signal-discovery-agent](https://github.com/NVIDIA-AI-Blueprints/quantitative-signal-discovery-agent) - NVIDIA blueprint: closed-loop LLM workflow that generates, codes, and evaluates alpha signals.
- [AlphaQuanter](https://github.com/horizon-llm/AlphaQuanter) - Tool-orchestrated agentic RL framework for stock trading (ACL 2026). (paper)

- [AgonAlpha](https://github.com/AutoResearch-Factory/AgonAlpha) - Multi-agent LLM alpha miner with adversarial review and parallel budget allocation; 17 SPECTACULAR of 60 WorldQuant BRAIN submissions (Fitness 9.50, Sharpe 3.48). (paper)

### Pitfall Tip

Factor factories overfit fast. Demand walk-forward or purged CV, and keep a holdout the agent never sees.

## 6. Finance Operations and Accounting

### What Problem It Solves

Agents for bookkeeping, reconciliation, invoices, tax, and reporting, plus MCP access to accounting systems.

### Ledgers and agent accountants

- [beancount](https://github.com/beancount/beancount) - Double-entry plaintext accounting ledger; common target for bookkeeping agents.
- [fava](https://github.com/beancount/fava) - Web UI for Beancount; useful review surface next to an accounting agent.
- [Klaudia](https://github.com/Yudhyy/Klaudia) - Self-hosted agentic accountant for receipts, reconciliation, and approvals.
- [Bookkeeping-Agency-Skill](https://github.com/cyhzzz/Bookkeeping-Agency-Skill) - 🇨🇳 Skills pack for China bookkeeping-agency vertical agents.
- [accounted](https://github.com/erp-mafia/accounted) - Open-source ERP designed to be operated by agents.
- [cfo-stack](https://github.com/MikeChongCan/cfo-stack) - Beancount-based AI CFO workflow: import, classification, reconciliation, reports, and tax skills.
- [tracemodel](https://github.com/datayoga-io/tracemodel) - Model layer that agents fill from filings and reports: values are validated, sourced, kept in a versioned log, and gated by tie-out checks and review.
- [OzFPA](https://github.com/ryanduguid/OzFPA) - Australian cash and three-way forecasting pack (30 June years, GST and BAS timing, payroll on-costs) with a local stdio MCP server that builds 13-week cash forecast workbooks and summarises budget variances.
- [tallycrisp-csv-mcp-kit](https://github.com/bianhai-111/tallycrisp-csv-mcp-kit) - MIT local Python script that cleans US bank CSVs (Chase, Bank of America, Amex, Wells Fargo) into IRS Schedule C categories; the MCP part is only client config for the hosted TallyCrisp bookkeeping service.
- [MonthEndgame](https://github.com/ryanduguid/MonthEndgame) - Deterministic month-end close checks on Xero trial-balance exports and exception packs for human sign-off, with a read-only local stdio MCP server (`close-control mcp`, documented in [mcp-server.md](https://github.com/ryanduguid/MonthEndgame/blob/main/packages/monthly-close-control-plane/docs/mcp-server.md)). Licensed AGPL-3.0, with section 7(b) attribution terms in its NOTICE.

### Tax, invoicing, and payables

- [TaxHacker](https://github.com/vas3k/TaxHacker) - Self-hosted AI accounting app: LLM extraction for receipts, invoices, and transactions with custom categories.
- [openaccountants](https://github.com/openaccountants/openaccountants) - Sourced accounting and tax guides written for both people and AI agents.
- [shinkoku](https://github.com/kazukinagata/shinkoku) - Japanese tax-return agent plugin covering bookkeeping through e-Tax entry.
- [mcp-fiscal-brasil](https://github.com/DeHor-Labs/mcp-fiscal-brasil) - Brazilian tax and fiscal MCP: CNPJ, NF-e, SPED, Simples Nacional, and more.
- [opentax](https://github.com/filedcom/opentax) - Open-source US federal tax engine shipped as a single CLI with agent skills.
- [Agent Payment Node](https://github.com/nuanu-ai/agent-payment-node) - Local-first CLI and stdio MCP payment runtime for agents, with transfers, x402, receipts, and owner-set limits. macOS Apple Silicon with Node 24 only; it is a payment-execution layer, not a bookkeeping ledger.
- [xrechnung-validator](https://github.com/wenboteng/xrechnung-validator) - MCP server and CLI that let an agent check German XRechnung (UBL/CII) and ZUGFeRD/Factur-X e-invoices against the official KoSIT rules and get rule IDs, locations and fix hints back. The client is MIT; validation runs on the free hosted API at checkxrechnung.com (no key, daily limit).
- [australian-accounting](https://github.com/ryanduguid/australian-accounting) - Local AGPL-3.0 MCP and calculation engines for Australian tax and payroll (ATO small-business benchmarks, Payday Super timing, Division 7A loan review, GST/BAS checks and tax worksheets), with unknown and refused results left visible. Runs over stdio with no API key; NOTICE adds section 7(b) attribution terms.
- [australian-accounting-skills](https://github.com/ryanduguid/australian-accounting-skills) - Agent skills for Australian BAS, month-end close, payroll, FBT, Division 7A, trusts and tax returns, each ending in a workpaper for an authorised human to review.
- [contabil-ia](https://github.com/groovaloo/contabil-ia) - MIT preparation assistant for small Portuguese accounting offices: it reconciles the Tax Authority's e-Fatura export with the documents each client delivered, drafts the client reminder message for a person to review and send, and proposes deduction sectors for pending e-Fatura invoices with rule-based reasons. Its MCP server has no tool that approves, pays, sends or submits.
- [au-gst-invoice-validator](https://github.com/jeremy665/au-gst-invoice-validator) - MIT command-line tool and Node.js module that checks Australian ABNs and GST invoices, including bills that mix taxable and GST-free amounts.
- [setsuzei](https://github.com/ozko00/setsuzei) - MIT MCP server, CLI and agent skill that estimates Japanese income and resident tax for freelancers and people with side income, including the furusato nozei limit and the effect of iDeCo and the blue-return deduction, with rates cited from National Tax Agency pages. Runs locally over stdio with no API key or network access; results are estimates.
- [levelpdf-mcp](https://github.com/francis-lhj1994/levelpdf-mcp) - MIT MCP server for European EN 16931 e-invoicing (XRechnung, Factur-X PDF/A-3b, Peppol UBL, KSeF, FatturaPA, Facturae), credit notes, EU VAT and GoBD audit manifests, DATEV/FEC journals, SEPA pain.001/pain.008 batches, camt.053 reconciliation, and EU late-payment dunning. Some validation tools run locally, while others call remote levelpdf.com endpoints.
- [PolyHype Tax Checker](https://github.com/jimmyhype/polyhype-tax-checker) - MIT zero-dependency local Node.js CLI and library for Polymarket and Hyperliquid crypto tax preparation: it checks Polymarket SPLIT, MERGE and REDEEM events and $0 expired losing positions, and groups hourly Hyperliquid funding into separate gross received and gross paid totals by day or month while keeping the raw hourly rows for audit. An optional hosted CSV export service offers a paid unlock.
- [b2b-einvoice-compliance-api-sdk](https://github.com/xiaomo945/b2b-einvoice-compliance-api-sdk) - MIT Node.js, Python, and n8n SDK for a hosted validation API covering Peppol BIS 3.0, EN 16931 and XRechnung 3.0 e-invoice XML, EU CBAM XML, NACHA ACH files, and Sec-GPC headers. Some hosted use requires payment.

### Accounting-system MCP servers

- [norman-mcp-server](https://github.com/norman-finance/norman-mcp-server) - MCP for AI-powered bookkeeping and tax filing automation (EU-oriented).
- [quickbooks-online-mcp-server](https://github.com/intuit/quickbooks-online-mcp-server) - Official Intuit MCP server giving AI assistants access to QuickBooks Online data.
- [xero-mcp-server](https://github.com/XeroAPI/xero-mcp-server) - Official Xero MCP server for contacts, invoices, accounts, and reports.
- [stripe/ai](https://github.com/stripe/ai) - Stripe's agent toolkit and MCP for payments, billing, and usage-based charging.
- [aasb-corpus](https://github.com/ryanduguid/aasb-corpus) - Offline Rust CLI, SQLite FTS5 index and local stdio MCP server for Australian Accounting Standards (AASB) PDFs, with source hashes and read-only citation tools under Apache-2.0.

### Pitfall Tip

Accounting agents must be append-only or approval-gated. Never let an agent silently rewrite historical ledger entries.

## 7. Risk, Compliance, and Audit

### What Problem It Solves

AML/KYC, fraud triage, due diligence, ESG review, and action firewalls that sit in front of irreversible agent actions (orders, payments, ledger writes).

### Due diligence, AML/KYC, and firewalls

- [due-diligence-agents](https://github.com/zoharbabin/due-diligence-agents) - Multi-agent M&A / corporate due diligence workflows.
- [cordum](https://github.com/cordum-io/cordum) - Agent action firewall for approving high-risk tool calls before they execute.
- [tcaml-framework](https://github.com/tomcustos/tcaml-framework) - Open AML/KYC/KYB agent framework with explicit human gates.
- [MutiAgent4Fraud](https://github.com/zheng977/MutiAgent4Fraud) - Multi-agent fraud detection research system.
- [agentfactory-business-plugins](https://github.com/panaversity/agentfactory-business-plugins) - Banking and finance agent skills covering AML/KYC, IFRS9, Basel themes.
- [banking_plugin_qcc](https://github.com/duhu2000/banking_plugin_qcc) - 🇨🇳 Banking agents plus Qichacha MCP for China due diligence.
- [FinVault](https://github.com/aifinlab/FinVault) - Execution-grounded financial agent safety benchmark.
- [ESGenius](https://github.com/ANGEL-NTU/ESGenius) - ESG knowledge benchmark for LLMs.
- [cre-acquisition-orchestrator](https://github.com/ahacker-1/cre-acquisition-orchestrator) - Agent framework for commercial real estate acquisitions: diligence, underwriting, and financing.
- [MexCheck](https://github.com/acrogenesis/mexcheck-mcp) - Hosted remote MCP for Mexican KYC/KYB checks against official sources (RFC and SAT 69/69-B lists, CFDI status, CURP via RENAPO, INE). Requires OAuth and is billed per request; the repo has MIT-licensed client configs and docs.
- [synthetic cfo](https://github.com/syntheticcfo/syntheticcfo) - MCP server and Python client for testing fraud detectors on synthetic SAP ECC, S/4HANA and Oracle ledgers that come with a ground-truth answer key and innocent look-alikes. The client is MIT; the hosted engine is proprietary and needs an API key (free plan available).
- [Global Database](https://github.com/global-database/mcp-server) - Hosted remote MCP for KYB and counterparty due diligence across 400+ official company registries: officers, shareholders, beneficial owners, group structure and filed financials. Requires OAuth (free account available, paid plans); the repo has MIT-licensed client configs, docs and due-diligence skills.
- [DrDebits](https://github.com/ryanduguid/DrDebits) - Source-linked prompt guide for LLM-assisted Australian tax and BAS work, with hard stops that route prohibited conclusions to a registered practitioner and a gate command that checks drafts against an output contract and reperforms written calculations. Author notes 0 of 129 current cases are confirmed on the current revision.
- [secuveri](https://github.com/secuveri/claude-plugin) - Hosted remote MCP for identity and age verification (document plus selfie/liveness checks) and sanctions/PEP screening: an agent creates verification links, reads outcomes and builds verification workflows. Requires OAuth (free sandbox, paid per verification); the repo is an MIT-licensed Claude Code plugin with the MCP config and integration and workflow skills.
- [Sovereign Tariff Fleet](https://github.com/pjrpjr/sovereign-tariff-fleet) - MIT open-source Z3 tariff and duty-drawback research engine with a live 11-tool Streamable HTTP MCP (`https://tariff.fastmesh.dev/mcp`): USITC schedule stacking, drawback orderbook matching, SAM.gov procurement capture, and FTZ corridor auctions. Write-capable tools include drawback_exchange_orderbook (submit_lot/match), ftz_syndicate_corridor (create_rfp/submit_bid), and clearing_intake_submit (returns paid Creem / x402 links); also offers paid packs and pay-per-call endpoints.
- [eu-dora-roi-xbrl-csv-validator-mcp](https://github.com/xiaomo945/eu-dora-roi-xbrl-csv-validator-mcp) - MIT Node.js MCP server that pre-checks EU DORA Register of Information (xBRL-CSV) reporting packages offline before submission to the regulator.
- [Viper402](https://github.com/viper402dev/viper402) - MIT-licensed pre-trade safety gate for Solana and Base trading agents: token preflight with SAFE/CAUTION/BLOCK verdicts, holder-risk checks, pre-sign transaction simulation that flags drainer and takeover instructions, and a safe-swap builder that refuses BLOCK verdicts, offered as a REST API, a stdio MCP server (`viper402-mcp`), a hosted MCP endpoint and a TypeScript SDK, paid per call in USDC over x402 with an opt-in free tier.
- [Bitpont Agent Benchmark](https://github.com/bitpont/agent-benchmark) - MIT example repo demonstrating hosted workflow input schema validation via Bitpont MCP. It checks proposed tool inputs without executing the steps or scoring agents, and sends the proposed inputs to Bitpont.
- [us-compliance-validator-mcp](https://github.com/xiaomo945/us-compliance-validator-mcp) - MIT Node.js MCP server, run locally over stdio or through a hosted endpoint, that validates US IFTA fuel tax, OSHA injury reporting and W-2 payroll tax file formats; the hosted endpoint has a free daily allowance and optional paid monthly tiers.
- [ExitShield x402](https://github.com/jimmyhype/exitshield-agent-guardrails) - MIT pre-trade token exit-risk checks for Solana and Base, with plugins for ElizaOS, Solana Agent Kit and Coinbase AgentKit, a stdio bridge and a hosted remote MCP endpoint that inspect on-chain token extensions, proxy and ownership settings and pool reserves and return Ed25519-signed attestations; audits have a free daily allowance and are otherwise paid in USDC over x402 or with prepaid credits.
- [TxGuard](https://github.com/idioma/txguard) - MIT remote Streamable HTTP MCP server and REST/A2A security firewall for onchain DeFi and wallet agents on EVM chains and Solana: simulates transactions, screens EIP-712 signatures and token honeypots and approvals before signing, and returns EIP-191 signed verdicts; core checks are free with no API key, and full forensic and batch reports are paid per call in USDC on Base over x402.

### Pitfall Tip

Compliance agents should propose, not auto-clear. Keep human gates and an immutable audit log of every overridden alert.

## 8. Personal Finance

### What Problem It Solves

Budgeting, spending analysis, net-worth tracking, and local-first finance apps that agents can connect to via MCP or skills.

### Apps and MCP bridges

- [actual](https://github.com/actualbudget/actual) - Local-first personal finance app; common integration surface for agents.
- [firefly-iii](https://github.com/firefly-iii/firefly-iii) - Self-hosted personal finances manager with a mature API.
- [accountant24](https://github.com/machulav/accountant24) - Personal finance agent oriented around bookkeeping workflows.
- [monarch-mcp-server](https://github.com/robcerda/monarch-mcp-server) - MCP server for Monarch Money personal finance data.
- [lunchmoney-mcp](https://github.com/akutishevsky/lunchmoney-mcp) - Lunch Money personal finance MCP.
- [moneymatter](https://github.com/letehaha/moneymatter) - Self-hosted budget tracker with a built-in MCP server.
- [mcp-server-firefly-iii](https://github.com/fabianonetto/mcp-server-firefly-iii) - MCP server bridging agents to Firefly III.
- [finance-assistant](https://github.com/googlarz/finance-assistant) - Personal finance copilot skill (FIRE planning, bank statement formats).
- [opencoffer](https://github.com/osirishorus/opencoffer) - Self-hosted personal finance with BYO-LLM chat and MCP.
- [open-net-worth](https://github.com/open-net-worth-ai/open-net-worth) - Self-hosted personal-finance agent for budgets, investments, and optional trade placement.
- [BeeCount](https://github.com/TNT-Likely/BeeCount) - 🇨🇳 Local-first bookkeeping app (iOS/Android/Web) with AI capture, self-hosted sync, and MCP.
- [aurelio-finance](https://github.com/LosaLosSantos/aurelio-finance) - Open-source personal finance app with an AI advisor for net worth, investments, and cash flow.
- [actual-ai](https://github.com/sakowicz/actual-ai) - Categorizes Actual Budget transactions with an LLM (OpenAI-compatible or Ollama).
- [Finance-Guru](https://github.com/AojdevStudio/Finance-Guru) - Self-hosted family-office engine with typed calculators, a private ledger, and specialist agents.
- [ray-finance](https://github.com/cdinnison/ray-finance) - Open-source AI financial advisor that keeps context about your situation across conversations.
- [beancount-io](https://github.com/bex-co/beancount-io) - Plain-text double-entry bookkeeping apps for people and AI agents (iOS/Android).
- [Moedux Agent Tools](https://github.com/jhonnysabino/moedux-agent-tools) - Hosted remote MCP for Brazilian personal finance: you supply a balance, monthly income and fixed expenses, and it returns a projected zero-balance date and a 12-month balance forecast (no signup). The repository is an MIT-licensed docs and contract mirror, not the service implementation; the hosted service is proprietary. The full account API requires an API key, and some features are paid.

### Pitfall Tip

Prefer local-first or read-only MCP access to bank data. Never store raw banking credentials inside an agent prompt or chat log.

## 9. Evaluation Benchmarks and Arenas

### What Problem It Solves

Measure research QA, trading decisions, safety, and live arena performance. Without evals, finance agents are demos.

### Research and open-book QA

- [PIXIU](https://github.com/The-FinAI/PIXIU) - FinMA + FinBen financial LLM evaluation suite.
- [FinBen](https://github.com/The-FinAI/FinBen) - Holistic financial LLM benchmark from The-FinAI.
- [financebench](https://github.com/patronus-ai/financebench) - Open-book financial QA benchmark over real filings.
- [finance-agent](https://github.com/vals-ai/finance-agent) - Tool-using finance agent research benchmark (arXiv:2508.00828).
- [finance-agent-v2](https://github.com/vals-ai/finance-agent-v2) - Finance Agent benchmark v2 with EDGAR, web, and price tools.
- [FinSearchComp](https://github.com/randomtutu/FinSearchComp) - Expert financial search and reasoning benchmark (ByteDance Seed lineage).
- [BizFinBench](https://github.com/HiThink-Research/BizFinBench) - Business-driven real-world financial LLM benchmark.
- [FinEval](https://github.com/SUFE-AIFLM-Lab/FinEval) - 🇨🇳 Chinese financial LLM evaluation suite.
- [MME-Finance](https://github.com/HiThink-Research/MME-Finance) - Multimodal finance benchmark for expert-level understanding.
- [FinToolBench](https://github.com/Double-wk/FinToolBench) - 760 executable financial tools and 295 queries for evaluating tool-using agents.
- [FinMTM](https://github.com/HiThink-Research/FinMTM) - Multi-turn multimodal benchmark for financial reasoning and agents.
- [finchain](https://github.com/mbzuai-nlp/finchain) - Symbolic benchmark for verifiable chain-of-thought financial reasoning.
- [big-finance-benchmark](https://github.com/Rogo-Technologies/big-finance-benchmark) - Reference harness for BigFinanceBench, a workflow-grounded financial research benchmark.
- [CNFinBench](https://github.com/open-compass/CNFinBench) - 🇨🇳 OpenCompass benchmark for high-stakes financial agent tasks.
- [LevelBench-100](https://github.com/levelcfo/levelbench-100) - Real-world SMB month-end accounting close benchmark under a non-commercial evaluation license (commercial use needs a license; [benchmark hub](https://levelcfo.com/benchmarks/agentic-accounting/)).
- [FinanceBenchmark](https://github.com/microsoft/FinanceBenchmark) - Microsoft benchmark for finance agents in M365 Copilot (~300 tasks with ERP and web tools).
- [Workgrade Finance](https://github.com/WorkgradeAI/workgrade-benchmarks) - Tests agents on 18 simulated finance tasks, including matching invoices to deliveries and holding payments for approval.
- [FinAudit-Benchmark](https://github.com/robertmtolan/FinAudit-Benchmark) - Deterministic benchmark on SHA-256-pinned regulatory filings measuring Silent Failure Rate, selective abstention, and citation accuracy across six accounting failure modes, with a tool-using XBRL/text agent harness ([HF Dataset](https://huggingface.co/datasets/robertmtolan/FinAudit-Benchmark)).

### Decision and trading benchmarks

- [INVESTOR-BENCH](https://github.com/felis33/INVESTOR-BENCH) - InvestorBench: LLM agent financial decision benchmark (ACL 2025).
- [QuantitativeFinance-Bench](https://github.com/QF-Bench/QuantitativeFinance-Bench) - State-aware interactive quant agent benchmark on Harbor.
- [stockbench](https://github.com/ChenYXxxx/stockbench) - Controlled benchmark asking whether LLM agents can trade profitably.
- [DeepFund](https://github.com/HKUSTDial/DeepFund) - NeurIPS'25 pilot for fund-investment style agent evaluation.
- [QuantCode-Bench](https://github.com/LimexAILab/QuantCode-Bench) - Benchmark for executable algorithmic trading code generation.
- [TwinMarket](https://github.com/FreedomIntelligence/TwinMarket) - LLM-driven market simulation for agent interaction studies.

### Live arenas and public track records

- [live-trade-bench](https://github.com/ulab-uiuc/live-trade-bench) - Live evaluation of trading agents.
- [Agent_Market_Arena](https://github.com/The-FinAI/Agent_Market_Arena) - Live multi-market trading arena for LLM agents.
- [alpha-arena](https://github.com/AmadeusGB/alpha-arena) - Alpha arena competition harness for trading agents.
- [LLM-Trading-Lab](https://github.com/LuckyOne7777/LLM-Trading-Lab) - Public experiment where ChatGPT manages a small real-money micro-cap portfolio, with logs and code. (live)
- [nof0](https://github.com/wquguru/nof0) - 🇨🇳 Open-source AI trading arena in the style of nof1 Alpha Arena.
- [continuous-record-llm-trading-agents](https://github.com/ProjectDXAI/continuous-record-llm-trading-agents) - Data and artifacts from a continuous-record study of what LLM trading agents actually do. (paper)
- [ai-stock-league](https://github.com/alphabazaar/ai-stock-league) - Daily open data (CC BY 4.0) from a forward-only AI stock-picking league: every model's call and reasoning in hash-chained logs, with no-AI baselines (random pick, SPY, momentum). (sim)
- [experiment-proofs](https://github.com/neuportalai-ui/experiment-proofs) - Public OpenTimestamps-anchored archive of AI forecasts scored against market prices, with a verify script (CC BY 4.0). The publisher's ledger is mostly weather markets, with fewer crypto and prediction-market tracks.
- [Calibration Ledger](https://apify.com/publicrecords/calibration-ledger) - Hosted pay-per-use Apify Actor (beta, no public source) that returns organization forecast track records for IMF, OECD, Fed/FOMC, SPF, and ECB SPF: errors, bias, intervals, and worst misses with source links.

### Safety and trustworthiness

- [awesome-financial-llm-trustworthiness-benchmarks](https://github.com/FDU-INS/awesome-financial-llm-trustworthiness-benchmarks) - Curated benchmarks for financial LLM trustworthiness.
- [TradeTrap](https://github.com/Yanlewen/TradeTrap) - Tests whether LLM trading agents stay reliable and faithful under perturbation. (paper)
- [Agent Security Check](https://github.com/golivegate/agent-security-check) - Apache-2.0 security check for finance and ERP agents in accounts payable, accounts receivable and procurement: it runs attack scenarios and finance business-rule scenarios against a fictional company's back-office sandbox served over MCP or HTTP, and judges each run by what changed in the system rather than the agent's reply.
- [MortgageEval](https://github.com/XBitcoinBytes/mortgageeval-open-questions) - Benchmark of borrower-facing mortgage advice and safety for mortgage chatbots, LLMs and agents, with 1,000 questions; only 78 open sample questions are public (CC BY 4.0, question text and metadata, no answer keys), and the other 922 are held out. The public repo holds the dataset and docs only. Answers are graded by Grok 4.7 and gpt-6.1-sol; the full 1,000-question evaluation is a paid hosted service ($4,800), and the [leaderboard](https://mortgageeval.com/leaderboard) is free ([DOI](https://doi.org/10.5281/zenodo.25074350)).
- [Tronergy agent-fee-cases](https://github.com/Tronergy/tronergy-packages/tree/main/examples/agent-fee-cases) - Offline MIT test set of 10 cases with a scorer: a wallet agent must choose to burn, rent, relay or buy nothing for a TRON fee. Published by an energy seller, [Tronergy](https://tronergy.io).

### Pitfall Tip

Leaderboard PnL without costs, latency, or leakage controls is not evidence. Prefer benchmarks that publish contamination policy and tool access rules.

## 10. Backtesting, Replay, and Leakage Control

### What Problem It Solves

Finance-specific reliability layer: point-in-time data, look-ahead bias control, deterministic replay, and realistic cost models. General agent durability belongs in agent-infra style lists; this chapter is market-time correctness.

### Harnesses and engines

- [TraderHarness](https://github.com/HephaestLab/TraderHarness) - ⭐ Contamination-resistant point-in-time backtest and replay for LLM traders.
- [nautilus_trader](https://github.com/nautechsystems/nautilus_trader) - Deterministic production-grade trading engine usable as an agent execution substrate.
- [vectorbt](https://github.com/polakowo/vectorbt) - High-performance vectorized backtesting often wrapped by strategy agents.
- [backtesting.py](https://github.com/kernc/backtesting.py) - Simple, readable Python backtesting library for strategy prototypes.
- [pybroker](https://github.com/edtechre/pybroker) - Python algorithmic trading with ML-friendly backtesting hooks.
- [zipline-reloaded](https://github.com/stefan-jansen/zipline-reloaded) - Maintained Zipline fork for Pythonic event-driven backtests.
- [Lean](https://github.com/QuantConnect/Lean) - QuantConnect's open-source event-driven engine for backtests and live trading.
- [llm-agent-trader](https://github.com/jason8745/llm-agent-trader) - Backtesting system where an LLM makes the trade decisions, with FastAPI and Next.js UI.
- [vectorbt-backtesting-skills](https://github.com/marketcalls/vectorbt-backtesting-skills) - Agent skills for writing and running VectorBT backtests (India, US, crypto).
- [thuztra-checks](https://github.com/thuztra/thuztra-checks) - Overfitting checks (Probabilistic and Deflated Sharpe Ratio, PBO, White's Reality Check) that coding agents call over MCP, each reported on its own.
- [PhotonTest](https://github.com/photon-research/photontest) - Local portfolio backtester with an MCP server; it refuses rules that directly ask for future prices and runs many strategies in one shared account.
- [Indian Stock Market Strategy Backtesting MCP](https://github.com/Tapetide-hq/indian-stock-market-strategy-backtesting-mcp) - 🇮🇳 MCP server for backtesting NSE and BSE options, futures and stock strategies with fees and a full trade ledger. Runs on Tapetide's servers; requires a token and a paid plan.

### Pitfall Tip

If your backtest can see tomorrow's close, your agent is cheating. Prefer PIT datasets, embargoed splits, and replay logs that pin model + data versions.

## Appendix

Models, surveys, and neighboring lists that are useful context but not always "agents" themselves.

### Financial LLMs and related models

- [FinGPT](https://github.com/AI4Finance-Foundation/FinGPT) - Open-source financial LLM line from AI4Finance.
- [FinRL](https://github.com/AI4Finance-Foundation/FinRL) - Financial reinforcement learning library and tutorials.
- [Fin-R1](https://github.com/SUFE-AIFLM-Lab/Fin-R1) - 🇨🇳 Financial reasoning LLM (Fin-R1).
- [Kronos](https://github.com/shiyu-coder/Kronos) - Foundation model for financial markets.
- [finBERT](https://github.com/ProsusAI/finBERT) - Classic financial sentiment BERT.
- [XuanYuan](https://github.com/Duxiaoman-DI/XuanYuan) - 🇨🇳 Chinese financial LLM (XuanYuan).
- [qwen-dianjin](https://github.com/aliyun/qwen-dianjin) - 🇨🇳 Qwen DianJin financial LLMs from Alibaba Cloud.

### Surveys and paper lists

- [Agentic_FinTech_Survey](https://github.com/agentic-fintech/Agentic_FinTech_Survey) - Survey of AI agents in finance / fintech.
- [fin_survey](https://github.com/F1y1113/fin_survey) - EMNLP 2025 survey materials on LLM agents in finance.
- [Awesome-LLM-Quantitative-Trading-Papers](https://github.com/Tom-roujiang/Awesome-LLM-Quantitative-Trading-Papers) - Paper list for LLM quantitative trading, benchmarks, and arenas.
- [LLMs-in-Finance](https://github.com/hananedupouy/LLMs-in-Finance) - Notebooks and material on LLMs and agents in finance.

### Related awesome lists

- [awesome-trading-agents](https://github.com/LLMQuant/awesome-trading-agents) - Trading-focused agents / MCP / skills list (complement to this repo).
- [awesome-ai-in-finance](https://github.com/georgezouq/awesome-ai-in-finance) - Long-running AI × finance list (classic quant/ML plus newer agent overlay).
- [awesome-finance-mcp](https://github.com/BlockRunAI/awesome-finance-mcp) - Finance MCP and skills catalog by asset class.
- [Awesome_AI4Finance](https://github.com/AI4Finance-Foundation/Awesome_AI4Finance) - AI4Finance ecosystem awesome list.
- [awesome-quant](https://github.com/wilsonfreitas/awesome-quant) - Classic quantitative finance libraries and resources.
- [thuquant/awesome-quant](https://github.com/thuquant/awesome-quant) - 🇨🇳 Chinese awesome-quant.
- [awesome-systematic-trading](https://github.com/paperswithbacktest/awesome-systematic-trading) - Systematic trading papers and code.
- [Awesome-Prediction-Market-Tools](https://github.com/aarora4/Awesome-Prediction-Market-Tools) - Prediction market tools and infrastructure.
- [Introduction-to-Quantitative-Finance](https://github.com/Barca0412/Introduction-to-Quantitative-Finance) - 🇨🇳 Chinese quant finance intro with an AI+finance arXiv radar.
- [Awesome-finance-skills](https://github.com/RKiding/Awesome-finance-skills) - 🇨🇳 Collection of free finance agent skills (bilingual).
- [quantskills](https://github.com/quantskills/quantskills) - 🇨🇳 Navigation hub for open-source quant skills and agents, from data to risk monitoring.
- [Finance-LLMs](https://github.com/kennethleungty/Finance-LLMs) - Compilation of real-world LLM and agent use cases in financial services.
- [Awesome-FinLLMs](https://github.com/DataArcTech/Awesome-FinLLMs) - Curated list of financial LLM papers, models, and datasets.
- [awesome-finance-ai-tools](https://github.com/tradingaihub/awesome-finance-ai-tools) - Weekly re-verified list of finance MCP servers, agent skills and APIs.
- [awesome-quant-competitions](https://github.com/KonstantinRogozhkin/awesome-quant-competitions) - Official-source directory of quantitative trading competitions, financial ML benchmarks, forecasting tournaments, student fellowships, interview prep, and quant job boards.
- [aiquantnav-guides](https://github.com/tomyin1314/aiquantnav-guides) - 🇨🇳 Bilingual (EN/ZH) open-source quant & AI finance guides (backtesting maintenance status, China/global market data APIs, portfolio libraries, LLM trading agents) paired with a daily GitHub-tracked directory.

## Contributing

Contributions are welcome. Read the [contribution guidelines](CONTRIBUTING.md) first. Changes are tracked in the [changelog](CHANGELOG.md).

Project submissions are welcome! If this list has been useful to you, a Star before you submit is always appreciated ⭐

## Footnotes

For research and education only. Not investment advice.

Published under [CC0 1.0 Universal](LICENSE).

Maintained by [Ao Wang](https://aowang.ai).
