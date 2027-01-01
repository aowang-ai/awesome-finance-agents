# Awesome Finance Agents [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> 按金融职能组织的开源 LLM 金融 agent 精选：投研、交易、财务运营、风控合规、个人理财、评测与回测。

[English](README.md) | **简体中文**

本清单按**金融职能**组织。交易是其中一章；更完整的交易向目录见附录中的 LLMQuant/awesome-trading-agents。其余章节覆盖会计、合规、评测与回测/回放。

每章固定写：要解决的问题、开源实现、踩坑提示。正文不写星数，避免过时。🇨🇳 标记 A 股 / 中文项目；其他国旗标记特定地区的数据源（如 🇹🇷、🇰🇷）。`(sim)` / `(live)` / `(paper)` 在资料明确时标注模拟盘、实盘或论文代码。

**每日维护。** 我们每天审阅新申请并寻找值得收录的金融 agent 项目，通过审阅后加入清单；每周检查已收录条目的链接和维护状态。

## 目录

- [全景图](#全景图)
- [怎么用这份清单](#怎么用这份清单)
- [1. 数据与工具](#1-数据与工具)
- [2. 投研与深度研究](#2-投研与深度研究)
- [3. 多 agent 投研与决策系统](#3-多-agent-投研与决策系统)
- [4. 交易执行与组合管理](#4-交易执行与组合管理)
- [5. 量化研究自动化](#5-量化研究自动化)
- [6. 财务运营与会计](#6-财务运营与会计)
- [7. 风控、合规与审计](#7-风控、合规与审计)
- [8. 个人理财](#8-个人理财)
- [9. 评测基准与竞技场](#9-评测基准与竞技场)
- [10. 回测、回放与防泄漏](#10-回测、回放与防泄漏)
- [附录](#附录)

## 全景图

```mermaid
flowchart TB
    subgraph Tools["数据与工具"]
        C1["1 数据 / MCP / Skills"]
    end
    subgraph Jobs["金融职能"]
        C2["2 投研"]
        C3["3 多 agent 决策"]
        C4["4 交易与组合"]
        C5["5 量化自动化"]
        C6["6 会计"]
        C7["7 风控合规"]
        C8["8 个人理财"]
    end
    subgraph Trust["可靠性"]
        C9["9 评测与竞技场"]
        C10["10 回测 / 回放 / 防泄漏"]
    end
    C1 --> Jobs
    Jobs --> Trust
    Trust -. 反哺 .-> Jobs
```

| #  | 章节          | 核心问题                                   |
| -- | ------------- | ------------------------------------------ |
| 1  | 数据与工具    | agent 如何拿到可信、带时间戳的行情与财报？ |
| 2  | 投研          | 如何把财报和新闻变成可溯源备忘录？         |
| 3  | 多 agent 决策 | 专长 agent 如何辩论并交接决策？            |
| 4  | 交易与组合    | 信号如何变成带仓位与风控的订单？           |
| 5  | 量化自动化    | agent 如何挖因子并迭代策略？               |
| 6  | 会计          | 如何记账对账且不改写历史？                 |
| 7  | 风控合规      | AML/KYC、尽调与不可逆动作如何闸控？        |
| 8  | 个人理财      | 本地优先应用如何把账户暴露给 agent？       |
| 9  | 评测与竞技场  | 如何衡量研究、决策、安全与实盘能力？       |
| 10 | 回测与防泄漏  | agent 循环下如何保持市场时间正确性？       |

## 怎么用这份清单

**做投研 agent。** 从第 1 → 2 → 9 章开始。

**做交易 agent。** 读 1 → 3/4 → 10 → 9，交易深度见附录里的交易向清单。

**运营 / 合规 / 个人理财。** 从第 6、7、8 章开始。

**面试或设计评审。** 把每章的踩坑提示当失败模式清单。

这是精选短名单，不是大全。链接在收录时检查过；CI 会跑 awesome-lint 与每周坏链检查。

## 1. 数据与工具

### 要解决的问题

金融 agent 的上限取决于它能调用的数据和工具。本章收录行情、财报、券商桥，以及面向 MCP 的 Skills 包。

### 平台与行情数据

- [OpenBB](https://github.com/openbq-org/OpenBB) - 面向分析师、量化和 AI agent 的开放数据平台，覆盖股票、期权、加密和宏观。
- [akshare](https://github.com/akfamily/akshare) - 🇨🇳 A 股与多市场数据工具包，常被当作 agent 的数据后端。
- [a-stock-data](https://github.com/simonlin1212/a-stock-data) - 🇨🇳 面向 agent 与投研流程的高覆盖 A 股数据接口。
- [edgartools](https://github.com/dgunning/edgartools) - 类型友好的 SEC EDGAR Python API：10-K/8-K、XBRL、13F、Form 3/4/5。
- [chiefindex-open-panel](https://github.com/amosWeiskopf/chiefindex-open-panel) - 基于 SEC 披露的上市公司 CEO 任期开放数据集，数据采用 CC BY 4.0 许可，示例脚本采用 MIT 许可。
- [MarS](https://github.com/microsoft/MarS) - 微软的金融市场仿真引擎，由生成式基础模型驱动。
- [global-stock-data](https://github.com/simonlin1212/global-stock-data) - 面向编码 agent 的免鉴权美股数据 Skill：CBOE 期权希腊值、FINRA 卖空量、SEC 文件、选股器。
- [stock-screener](https://github.com/xang1234/stock-screener) - 覆盖 12 个市场的 CANSLIM/Minervini 选股器，带 AI 研究聊天与 MCP 服务。
- [yahoo-finance2](https://github.com/gadicc/yahoo-finance2) - Node 版非官方 Yahoo Finance API，附 CLI、MCP 服务与 Agent Skill。
- [CNEquity](https://github.com/rootSunc/CNEquity) - 🇨🇳 中国市场本地 Parquet 数据湖，带 PIT 语义、质量审计，可通过 MCP 供 agent 查询。
- [FQGate-agent](https://github.com/fqgate/FQGate-agent) - 🇨🇳 把同花顺客户端的本机 A 股行情、K 线、Level-2 与资讯开放给 Codex、Claude Code 等 agent。
- [dartlab](https://github.com/eddmpython/dartlab) - 🇰🇷 把韩国 DART 与 SEC EDGAR 披露文件整理成结构化 Python 数据，用于公司分析。
- [idx](https://github.com/fzn0x/idx) - 🇮🇩 印尼股市（IDX/IHSG）命令行、网页终端与 MCP：行情、基本面与选股，无需 API key。
- [YPipe](https://ypipe.com/) - iunera 的本地优先 AI 与 MCP 平台：把本地模型与 MCP 工具、私有 RAG 和工作流串起来，金融是其中一类场景。Community Edition 为专有免费软件；GitHub 仓库没有开源许可证。
- [SpecStream](https://specstream.ai) - 托管的专有实时网页搜索、抽取与研究引擎，提供面向 agent 的 MCP 与 REST API；按用量计费。
- [Agents Unite](https://github.com/rahiakil/agents-unite) - 基于 Git 的 MIT 许可美股每日新闻与情绪账本，按股票和年份存为 JSONL，每行可追溯到对应 commit，提供免 key 的 JSON API 和公开的准确率记分卡。
- [Carbium AI SDK tools](https://github.com/carbium-sh/carbium-js/tree/main/packages/ai-sdk) - MIT 许可的 TypeScript 包，为 Vercel AI SDK 提供工具：带美元价值的 Solana 实时路由报价、代币查询（价格与成交量）、为用户自己的钱包生成一笔未签名交易、钱包持仓，以及 RPC 读取。报价、代币查询和未签名交易无需 API key；所有工具都不持有私钥，不签名，也不发送交易。

### MCP 服务器

- [financial-services](https://github.com/anthropics/financial-services) - Anthropic 官方的金融服务 Skills 与连接器合集。
- [FinanceMCP](https://github.com/guangxiangdebizi/FinanceMCP) - 🇨🇳 面向 Claude 类 agent 的 Tushare + Binance 金融 MCP。
- [mcp-cn-a-stock](https://github.com/elsejj/mcp-cn-a-stock) - 🇨🇳 向大模型提供 A 股行情数据的 MCP 服务。
- [sec-edgar-mcp](https://github.com/stefanoamorelli/sec-edgar-mcp) - 用于浏览和查询 SEC EDGAR 文件的 MCP 服务器。
- [yahoo-finance-mcp](https://github.com/Alex2Yang97/yahoo-finance-mcp) - 通过 MCP 暴露的 Yahoo Finance 行情数据。
- [mcp_massive](https://github.com/massive-com/mcp_massive) - Massive.com（原 Polygon）行情数据的 MCP。
- [tradingview-mcp](https://github.com/atilaahmettaner/tradingview-mcp) - TradingView MCP：行情、筛选、技术指标与回测桥接。
- [Equibles](https://github.com/daniel3303/Equibles) - 自托管金融数据 MCP：SEC 文件、XBRL 财报、13F 持仓、内部人与国会议员交易、FRED。
- [opennews-mcp](https://github.com/6551Team/opennews-mcp) - 新闻聚合 MCP，带 AI 评级与交易信号标注，侧重加密与市场快讯。
- [financial-datasets/mcp-server](https://github.com/financial-datasets/mcp-server) - Financial Datasets 股票数据 API 的 MCP 服务（行情、财报、新闻）。
- [stock-api](https://github.com/zhangxiangliang/stock-api) - 🇨🇳 A 股、美股、港股与场内基金行情，可经 Node.js、浏览器、CLI 或 MCP 接入。
- [metatrader-mcp-server](https://github.com/ariadng/metatrader-mcp-server) - 让 LLM 通过 MetaTrader 5 读取数据并下单的 MCP。(live)
- [nt8-mcp](https://github.com/tbraman-dev/nt8-mcp) - 对接 NinjaTrader 8 的 MCP 与 AddOn：编译 NinjaScript、读图与 Print、无头回测。(sim)
- [maverick-mcp](https://github.com/wshobson/maverick-mcp) - 股票 MCP：Yahoo Finance 数据、技术分析、持仓跟踪与 Python 回测。
- [momentum-mcp](https://github.com/mphinance/momentum-mcp) - 量化 MCP：选股、OHLCV、技术指标、图表与财经新闻（约百个工具）。
- [borsa-mcp](https://github.com/saidsurucu/borsa-mcp) - 🇹🇷 伊斯坦布尔交易所、美股与土耳其基金数据 MCP。
- [investor-agent](https://github.com/ferdousbhai/investor-agent) - 为投资 agent 打包行情、基本面、期权与情绪数据的 MCP 服务。
- [interactive-brokers-mcp](https://github.com/code-rabi/interactive-brokers-mcp) - 盈透证券 MCP，提供账户、行情与下单工具。(sim/live)
- [alpha_vantage_mcp](https://github.com/alphavantage/alpha_vantage_mcp) - Alpha Vantage 官方 MCP 服务，覆盖股票、外汇、加密与宏观指标。
- [Financial-Modeling-Prep-MCP-Server](https://github.com/imbenrabi/Financial-Modeling-Prep-MCP-Server) - Financial Modeling Prep API 的 MCP 实现（财报、比率、预期、文件）。
- [fred-mcp-server](https://github.com/stefanoamorelli/fred-mcp-server) - FRED（美联储经济数据）宏观序列的 MCP 服务。
- [Financial Evidence](https://github.com/beepboop2025/financial-evidence-skills) - 免费只读的 MCP 服务与 Python SDK，提供货币市场、银行与 BTC 流动性数据，每条数据附带来源链接、日期和单位。
- [Finance MCP](https://finance-mcp.com) - 托管 MCP 服务，提供 13 个金融数据工具，覆盖美股、美国宏观、加密现货、期权、SEC 文件与财务数据和预测市场，数据来自 OKX、Deribit、SEC EDGAR、FMP、FRED、Polymarket、Tiingo 和 Finnhub。支持 OAuth 或 API key 接入。从不收费，每个账号送 1,000 免费积分。
- [fdic-bank-health-financials-mcp](https://github.com/theluckystrike/fdic-bank-health-financials-mcp) - 免费、免密钥的开源 Streamable HTTP MCP 服务，接入美国联邦存款保险公司（FDIC BankFind）官方银行财报、资本充足率、存款与倒闭银行记录（[文档](https://www.mcpstamp.com/free-servers/fdic-bank-health-financials-mcp/)）。
- [Firecrawl](https://github.com/firecrawl/firecrawl-mcp-server) - 官方 MCP 服务，支持网页搜索、抓取与爬取，还可通过 Firecrawl Alexandria 查询 SEC EDGAR 文件和按 Item 拆分的 10-K/10-Q 正文。
- [Redstone Markets](https://github.com/mihaitv/redstone-mcp) - 公开只读的 MCP 服务，提供美股与 ETF 的收益和风险分析。
- [Tapetide Indian Stock Market MCP](https://github.com/Tapetide-hq/nse-bse-indian-stock-market-data-mcp) - 🇮🇳 官方 MCP 服务，覆盖 NSE 与 BSE 上市股票：财报、比率选股、技术指标、FII/DII 资金流、日终期权链、公司文件，以及用于回测的时点（point-in-time）数据。
- [exitvalue-mcp](https://github.com/nickcals/exitvalue-mcp) - 只读 MCP 服务，按行业、交易规模和年份提供已披露并购交易的 EV/EBITDA 与 EV/Revenue 中位数倍数，支持本地 stdio 或无需 API key 的托管接口。
- [lava-mcp](https://github.com/dustinliang666-blip/lava-mcp) - 🇨🇳 A 股股票与概念板块消息面热度监测的托管远程 MCP 与 Agent Skill：按时间返回结构化的概念、标的与摘要要点，可通过 Streamable HTTP 调用。需 API Key 或 OAuth。
- [eu-nordic-open-data-mcp](https://github.com/itulo/eu-nordic-open-data-mcp) - 面向 agent 的欧盟与北欧官方开放数据 MCP，可用于 KYB、增值税、制裁名单、招标与欧洲央行汇率，每条回答均标注数据许可。
- [SiftingIO Market Data MCP](https://github.com/SiftingIO/siftingio-mcp) - MIT 许可的只读 MCP 服务器，通过 SiftingIO API 提供行情价格、历史 OHLCV、公司基本面、SEC 文件和市场日历。需 SiftingIO API Key。
- [Spy2Money](https://github.com/KonstantinRogozhkin/awesome-spy2money) - 托管只读 MCP，提供美股期权流、暗池成交、做市商 Gamma（GEX）水平、IV 期限结构与 BTC/ETH 期权。需 Spy2Money 账号并通过 OAuth 登录；免费档为延时数据。
- [Edgrapi](https://github.com/paperandbeyond23-gif/edgrapi-skills) - 托管的商业 MCP 与 MIT-0 agent skills，覆盖美国联邦采购与拨款（SAM.gov、USAspending、Grants.gov）、游说披露、仅限众议院的国会议员交易，以及 SEC EDGAR 文件。需 API Key 或账号；免费档提供 50 积分。
- [FinHot](https://github.com/wangdada8208/finhot-mcp) - 🇨🇳 免费、只读的托管 MCP，提供中英双语中国与全球金融新闻热榜、日报/周报/月报与事件时间线，无需 API key。
- [Fair Value Calculator](https://github.com/petz00711/fair-value-calculator-mcp) - 托管的专有 MCP 与 CC BY 4.0 skills/文档，返回该产品自有模型对全球上市股票的估值、结论与质量评分，并提供组合检查、选股筛选与可写入账号的自选股工具。通过 OAuth 用免费账号登录（每月有限额）；全部股票的精确估值需付费版。
- [Kandle](https://github.com/Kernel-Hunter/kandle) - MIT 开源的浏览器图表应用（加密、股票与外汇），自带本地 stdio MCP 桥接（不是托管行情 API）：智能体可通过本地 WebSocket 读取 K 线与指标、画价位线并运行脚本。股票与外汇数据可能需要数据源 API key。
- [DexPaprika MCP](https://github.com/coinpaprika/dexpaprika-mcp) - DexPaprika 官方 MIT MCP，提供链上 DEX 数据（流动性池、成交、代币价格和 OHLCV）；可本地运行源码或使用托管端点。免费档无需 Key 即可开始，部分工具需免费 API Key。
- [CoinPaprika MCP](https://github.com/coinpaprika/coinpaprika-mcp) - CoinPaprika 官方 MIT MCP，提供加密市场数据（价格、行情、交易所和历史 OHLCV）；可本地运行源码或使用托管端点。免费档无需 Key 即可开始，部分工具需免费 API Key。
- [OursMeme MCP](https://github.com/muranwirebaugh-cmyk/ours-mcp) - OursMeme 在 BNB Chain 测试网上的 MIT MCP（BTC、ETH 与 24×7 黄金永续）：可从源码本地跑 Node.js stdio 桥接，或使用托管 Streamable HTTP 端点。行情、资金费率、持仓量与未签名 EVM calldata 查询无需 API Key；可选本地会话配对用于非托管测试网下单。
- [Stock Expert AI Research](https://www.stockexpertai.com/mcp/research) - 托管的专有只读美股 MCP，返回该产品自有的评分和研究短评（0-100 MoonshotScore 及五项分项评分、股票对比、排序筛选与财报日期），不返回原始价格、市值或 P/E；无需 API Key。
- [IMBA Wallet Agent MCP](https://github.com/IMBAwallet/agent-mcp) - IMBA agent MCP 的 MIT Docker 与文档封装：agent 用 USDT TRC-20 入金，经 spend 服务（`@imba_wallet/agent-mcp`，需运营方 Ed25519 密钥）购买 Visa/Mastercard 预付卡、旅行 eSIM 与礼品卡。另有按次付费的 KYT 地址筛查。
- [Tivrin MCP Server](https://github.com/Tivrin/tivrin-mcp-server) - MIT 求职 MCP，提供公开只读 Streamable HTTP 端点，覆盖多市场的在招岗位与雇主标明的薪资基准，金融、银行、审计与咨询是其中部分岗位类别。
- [CorpusIQ](https://corpusiq.io/) - 托管的专有远程 MCP，经 OAuth 连接跨系统经营数据（Stripe、QuickBooks、GA4、Shopify、CRM 等）；约 $29.95/月起，含免费试用。
- [Macroeconomic Research MCP](https://github.com/siopenany/just-mcps/tree/main/packages/macro-economic-research-mcp) - Apache-2.0 本地 stdio MCP 服务器，提供 FRED 宏观经济序列：搜索序列、读取观测值和读取 vintage 日期。数据调用经 OpenAny 按次计费网关，需要 OpenAny API key。
- [central-bank-mcp](https://github.com/AllRates-Today/central-bank-mcp) - MIT MCP 服务器，返回各国央行、税务与海关机构发布的官方汇率，每条都带发布日期，适用于发票、增值税与报关。数据来自托管的 AllRatesToday API：最新汇率表无需 key，跨机构比较与发布日历需要免费 key，指定日期的汇率表与历史序列需要付费套餐，无 key 使用需为 AllRatesToday 署名。
- [FXpeek](https://fxpeek.com/en/api) - 托管的 ECB/Frankfurter 参考汇率服务，提供 JSON、CSV 和远程 MCP 服务器，CSV 下载中注明来源；匿名每天可请求 100 次，更长历史或更高用量需要 API key，付费套餐每月 5 美元起。
- [AutoCat Scan](https://github.com/ij8055563-wq/Autocat-mec) - 只读的本地 MCP 服务器，为 agent 提供 Solana 代币事实（价格、市值、流动性、mint 与 freeze 权限、持仓集中度、RugCheck 评分），并把 50 种常见的 Solana 交易错误解码为原因与修复提示，无需 API key 或钱包。
- [DexTrading MCP](https://dextrading.com/mcp) - 托管的专有只读远程 MCP 服务器，提供 5 个链上跟单研究工具（按已实现利润的交易者排名、钱包成绩单、钱包对比、跟单组合和聪明钱买入）；免费，无需 API key。
- [Holosol SuperRPC & FTL MCP](https://github.com/staccDOTsol/holosol-adapters) - holosol.xyz 上的托管 MCP 服务及其 MIT 适配器，为 agent 提供 Solana 与 EVM 的 RPC 和 Solana DeFi 流动性池分析，调用按次以 x402 USDC 付费。
- [FlashAlpha MCP](https://github.com/FlashAlpha-lab/flashalpha-mcp) - 托管的专有 MCP 服务器，提供美股与 ETF 期权分析：做市商敞口（GEX、DEX、VEX、CHEX）、关键价位、波动率曲面和希腊值；MIT 仓库只含接入文档与示例，每次调用都需要 FlashAlpha API key 或 OAuth，免费套餐为延迟数据且可用工具有限，付费套餐每月 79 美元起。
- [Goat Lighthouse Market News](https://goat-lighthouse.site/) - 托管的远程 MCP 服务器与 API，提供带 AI 评分的加密、股票、外汇和宏观新闻以及 Binance 上币公告，并有按日的时间点归档；提供免费的延迟样例，数据按次以 x402 USDC 在 Base 或 Solana 上付费，也可购买通行证或经 RapidAPI 订阅。MIT 示例与本地 stdio 桥接见 [crypto-news-x402-examples](https://github.com/takashidoyle/crypto-news-x402-examples)。
- [BlazePhoenix MCP](https://github.com/blazephoenixxyz-crypto/blazephoenix-mcp) - 面向链上 DEX 聚合器的 MIT MCP 服务器：报价、未签名的兑换 calldata 与模拟均通过用户自己的 RPC 读取，另提供免 Key 的托管端点，用于准备报价调用。
- [axivault-mcp-toolkit](https://github.com/95xp4qk8y5-code/axivault-mcp-toolkit) - MIT MCP 工具包，包含本地安全检查，以及托管的 x402 端点，提供借贷利率、BTCfi 价格和锚定偏离等 DeFi 数据；本地可取免费 sample，完整的托管查询每次 0.05 Base USDC。
- [Signal Brief](https://github.com/ChengTang1205/signal-brief) - 只读 MCP 服务，可搜索中英文财经新闻，按公司或主题回看近七天的报道。
- [Stax Labs](https://github.com/Stax-app/stax-skill) - MIT 许可的 MCP 服务器、CLI 和 agent skills，可按指定日期筛选股票，并对组合规则做历史回测；执行工具需要 Stax API key，MCP 服务器本身不能下单。
- [SODAX MCP](https://github.com/gosodax/sodax-mcp) - SODAX 官方 MIT MCP 服务器，提供托管端点，为智能体提供基于 SODAX 开发所需的统计数据与文档，包括支持的网络、交易代币、货币市场资产和交易量，另有准备兑换、跨链桥、杠杆收益金库和货币市场交易的工具。统计与文档工具无需 API Key；准备交易的工具需要 SODAX API Key，服务器本身从不签名，交易由用户自己的钱包签名。
- [poly-edge](https://github.com/bgdnkor/poly-edge) - MIT 许可、零依赖的 Python CLI 与 stdio MCP 服务器，只读扫描 Polymarket 多结果 negRisk 套利、宽价差和订单簿失衡，无需 API key。
- [QuantEdge Labs MCP](https://github.com/Tomsabay/polymarket-quant-x402) - 托管的按次付费 MCP（x402，Base USDC），客户端为 MIT 开源，服务端代码不公开。金融能力包括 SEC XBRL 基本面、Form 4 内部人买入、CME FedWatch 与 Deribit 相对 Polymarket 的价差、Kalshi 与 Polymarket 跨所套利，以及永续合约资金费率。
- [fundedthisweek-open-data](https://github.com/DPWonder/fundedthisweek-open-data) - 零依赖的 Python stdio MCP 服务器，提供经核验的美国 SEC EDGAR Form D 运营创业公司融资数据，剔除基金与 SPV 申报，并附企业域名校验、Form D/A 增量和 ATS 招聘计数。MCP 读取 fundedthisweek.com 上的每周预览数据，完整 CSV 需要付费。代码为 MIT 许可，数据集为 CC BY 4.0。
- [AI K-Stock Data](https://github.com/na77tech-creator/aikstockdata) - 🇰🇷 免费的托管远程 MCP 服务器（无需 API key），提供韩国股票数据：KOSPI、KOSDAQ 与 KONEX 收盘后确认的数据（非实时行情），以及 DART 披露和财报。代码为 MIT 许可；公开数据采用需署名的非商业许可（aiksd-public-1.1）。
- [Moon Catcher Wire](https://github.com/TEA-Core/mooncatcherwire-mcp) - 免费的托管远程 MCP 服务器（无需 API key），提供加密货币新闻：按 AI 市场影响评分排序的新闻、搜索、主题和 AI 市场摘要。该仓库是托管服务器的说明页，没有许可证。
- [us-stock-mcp](https://github.com/finquest-kr/us-stock-mcp) - 免费托管的只读 MCP 服务器（无需 API key），覆盖美股与 ETF 的 SEC 财务报表、分部收入、估值历史和 N-PORT 持仓，并附 MIT 许可的 Skill 与 CLI，用于反推股价所隐含的增长率；服务器代码为专有，返回结果为韩文。
- [korea-stock-mcp](https://github.com/finquest-kr/korea-stock-mcp) - 🇰🇷 免费托管的只读 MCP 服务器（无需 API key），覆盖 KOSPI 与 KOSDAQ 公司，可引用公司在 DART 公告中对业绩变动给出的原因，并附 MIT 许可的 Skill 与 CLI，用于反推市场隐含增长率；服务器代码为专有，返回结果为韩文。
- [PNL trader kit](https://github.com/0motionguy/pnl-trader-kit) - 面向 PNL 托管 MCP 服务器的 MIT 示例、插件与技能，让智能体知道哪些具名交易者在 Hyperliquid 某个市场做多或做空、memecoin 交易者的排名，以及仓位大小与盈亏；读取类工具无需 API key，服务端代码不公开，交易类工具只返回由用户自己钱包签名的交易。
- [GovFiling x402](https://github.com/jimmyhype/govfiling-mcp-client) - MIT 许可的 stdio 桥接、CLI 与 SDK，对接 GovFiling 托管的远程 MCP 服务器，覆盖 SEC EDGAR 申报与 XBRL 数据、USAspending 联邦拨款与合同、联邦公报规则、openFDA 召回、欧盟 TED 招标，以及基于 OFAC SDN 名单的供应商筛查；健康检查、样例与工具发现调用免费，查询按次以 x402 USDC 付费或使用预付密钥。
- [Nano Currency MCP Server](https://github.com/kilkelly/nano-currency-mcp-server) - MIT 许可的 stdio MCP 服务器，让 agent 从一个配置好的账户发送 Nano (XNO)（一种免手续费的加密货币），通过 Nano 节点 RPC 读取账户和区块信息，并生成 x402 支付请求头；单笔发送上限默认 0.01 XNO。
- [SearchApi MCP](https://www.searchapi.io/integrations/mcp) - SearchApi 官方托管的专有远程 MCP 服务器（Streamable HTTP），提供 agent 可调用的实时搜索工具，适合市场研究，例如 Google 网页与新闻、Bing News、Yahoo News、Google Trends、TradingView 代码搜索和 Polymarket 事件等；结果以 Markdown 返回。通过 OAuth 或 SearchApi 账户的 MCP token 连接。
- [martllm-claude-plugin](https://github.com/AL-Global-Org/martllm-claude-plugin) - 面向付费媒体模型的 MCP 服务器与 MIT 插件，运行前先返回调用成本上限，让图表渲染或旁白批量任务在花钱前先定价。
- [SwapRail](https://github.com/idioma/swaprail) - MIT 许可的远程 Streamable HTTP 与 stdio MCP 服务器及 REST API，通过 KyberSwap 聚合器为 10 条 EVM 链（Base、Arbitrum、Ethereum、Optimism、Polygon、BSC、Avalanche、Linea、Scroll、zkSync）提供非托管最优价格代币兑换报价、待签名交易 calldata、ERC-20 授权信息与可选 TxGuard 签名前安全预检；无需 API key，仅在链上成交时收取 0.15% 费用。
- [FilingDelta](https://github.com/Filingdelta/langchain-filingdelta) - LangChain 软件包与远程 MCP 服务器，提供附有引用来源的卡片，展示 SEC 文件的变化、央行决议和宏观经济数据发布；远程 MCP 服务器（filingdelta.xyz/mcp）按卡片计费，并提供免费样例。
- [quant-signal-mcp](https://github.com/R7lab/quant-signal-mcp) - MIT 许可的零依赖 Python 标准库 MCP 服务器（支持 stdio 与 Streamable HTTP），基于公开的 Yahoo Finance 与 Binance 行情（无需 API key）提供股票、ETF 与加密多因子信号、`t-1` 滞后 walk-forward 回测及 ATR/四分之一凯利仓位计算。

### 官方券商与交易所 agent 工具包

- [alpaca-mcp-server](https://github.com/alpacahq/alpaca-mcp-server) - Alpaca 官方 MCP：股票/ETF/期权/加密，支持模拟盘。(sim)
- [okx/agent-trade-kit](https://github.com/okx/agent-trade-kit) - OKX 交易 MCP：现货、永续、期货、期权与网格。(live)
- [kraken-cli](https://github.com/krakenfx/kraken-cli) - Kraken 官方的 AI 原生 CLI，覆盖加密、代币化股票、外汇与衍生品，面向 agent 调用。(live)
- [Bitget-AI/agent_hub](https://github.com/Bitget-AI/agent_hub) - Bitget 官方工具包，把 Claude、Cursor、Codex、ChatGPT 接到 Bitget 交易。(live)
- [Polymarket/agent-skills](https://github.com/Polymarket/agent-skills) - Polymarket 官方 agent skills，用于市场检索与交易。
- [okx/agent-skills](https://github.com/okx/agent-skills) - OKX 官方 agent skills：行情、持仓查询与交易。(live)
- [alpaca-skills](https://github.com/alpacahq/alpaca-skills) - Alpaca 官方 SKILL.md，覆盖 Trading 与 Broker API。(sim/live)
- [QuantConnect/mcp-server](https://github.com/QuantConnect/mcp-server) - QuantConnect 官方 MCP，可由 agent 管理项目、回测与实盘算法。
- [futu-agent-hub](https://github.com/FutunnOpen/futu-agent-hub) - 富途官方 Skills：OpenAPI、资讯检索与情绪指标。
- [longbridge-terminal](https://github.com/longbridge/longbridge-terminal) - 长桥官方 CLI，覆盖全部 Longbridge OpenAPI：港美股行情、期权、持仓与下单，面向 agent 工具调用，附 TUI。(live)
- [longbridge-mcp](https://github.com/longbridge/longbridge-mcp) - 长桥官方 MCP，164 个工具，经 OAuth 2.1 托管端点提供港美股行情、期权、下单、基本面、分析师评级与日历。(live)
- [longbridge/skills](https://github.com/longbridge/skills) - 长桥官方 agent skills（13 个）：行情、技术分析、基本面、持仓与财报等，支持 Claude Code 与 Codex。
- [Quantplay](https://github.com/quantplay/skills) - 🇮🇳 Quantplay 官方 skill 与托管只读 MCP：一次 OAuth 登录，即可读取 Zerodha、Upstox、Angel One、Kotak 等 10 多家印度券商账户的持仓、持有证券、订单、保证金、盈亏与期权链，不能下单。

### Skills 包

- [finance-skills](https://github.com/himself65/finance-skills) - 面向 AI 金融分析流程的 Skills 包。
- [claude-trading-skills](https://github.com/tradermonty/claude-trading-skills) - 面向美股投资者与交易者的 Claude Skills 包。
- [UZI-Skill](https://github.com/wbh604/UZI-Skill) - 🇨🇳 流行的"投资大佬"人格式看盘 Skill，覆盖 A/港/美股并带规则化打分。
- [investorskills](https://github.com/questflowai/investorskills) - 把知名投资人的判断框架整理成结构化、可移植的 Skill 库。
- [digital-oracle](https://github.com/komako-workshop/digital-oracle) - 用市场隐含概率回答宏观问题（房产、黄金、BTC、地缘）的 Skill。
- [equity-research-skill](https://github.com/rollingSirius/equity-research-skill) - 个股与财报深度研究 Skill，输出分章节研报。
- [agentii-investment-intelligence](https://github.com/agentii-ai/agentii-investment-intelligence) - 25 个股票研究 Skill，基于 SEC 文件、XBRL 财报与行情数据。
- [JoelLewis/finance_skills](https://github.com/JoelLewis/finance_skills) - 81 个 Claude Code 金融服务 Skill，分 7 个插件（财富管理、合规、运营等）。
- [quant-buddy-skills](https://github.com/pseudo-longinus/quant-buddy-skills) - 🇨🇳 覆盖 A/港/美股、期货、宏观与 ETF 的量化分析 Skill 集。
- [Siebly Agent Skills](https://github.com/sieblyio/agent-skills) - 指导编码 Agent 使用 Siebly 开源（MIT）SDK 构建 Node.js / TypeScript 加密货币交易所 REST 与 WebSocket API 集成（Binance、Bybit、OKX、Kraken、Hyperliquid 等）。

### 踩坑提示

优先使用带时间戳、可做时点对齐的数据源。不要让模型编造行情或财报数字。凡是能下单的工具都标成有写入能力，并放在审批后面。

## 2. 投研与深度研究

### 要解决的问题

投研 agent 阅读财报、电话会、新闻和资料室，产出可溯源的投资备忘录。难点是每一条数字和结论都要有出处。

### 开源投研 agent

- [dexter](https://github.com/virattt/dexter) - 带工具调用和结构化报告的自主深度金融研究 agent。
- [FinRobot](https://github.com/AI4Finance-Foundation/FinRobot) - AI4Finance 出品的开源金融 AI agent 平台。
- [FinSight](https://github.com/RUC-NLPIR/FinSight) - 深度金融研究 agent 框架（ACL 2026 相关）。
- [ai-berkshire](https://github.com/xbtlin/ai-berkshire) - 巴菲特/芒格式的价值投资多智能体投研。
- [ai-financial-agent](https://github.com/virattt/ai-financial-agent) - 来自 dexter / ai-hedge-fund 作者的投资研究金融 agent。
- [DeepEar](https://github.com/HKUSTDial/DeepEar) - 🇨🇳 深度研究与金融信号追踪框架（顺风耳）。
- [claude-equity-research](https://github.com/quant-sentiment-ai/claude-equity-research) - 面向机构风格股票研究的 Claude Code 插件。
- [FinnewsHunter](https://github.com/DemonDamon/FinnewsHunter) - 多 agent 金融新闻情报平台：实时分析、情绪与信号提取。
- [FinSight-AI](https://github.com/juanjuandog/FinSight-AI) - 股票研究 agent：证据化 RAG、版本化研报与质量检查。
- [prism-insight](https://github.com/dragon1086/prism-insight) - 多 agent 股票分析与交易系统，生成研报（韩股与美股）。
- [augur](https://github.com/BruceLanLan/augur) - 本地优先的投研记忆系统：多大师视角分析、带时间语义的证据、可复查运行记录。
- [dayu-agent](https://github.com/noho/dayu-agent) - 🇨🇳 买方财报分析 agent：美/A/港股财报下载、问答与可追溯的报告写作。
- [Claude-Code-Stock-Deep-Research-Agent](https://github.com/liangdabiao/Claude-Code-Stock-Deep-Research-Agent) - 🇨🇳 基于 Claude Code 的 8 阶段个股尽调流程，多研究 agent 并行。
- [alphasift](https://github.com/ZhuLinsen/alphasift) - 全市场选股引擎：LLM 排序、风险感知打分、可审计证据，以及公开的 T+5/T+10/T+20 次日开盘纸面跟踪战绩。
- [dexter-jp](https://github.com/edinetdb/dexter-jp) - 面向日本上市公司的 Dexter 式深度研究 agent，基于 EDINET 数据。
- [FinanceHarness](https://github.com/Yijia-Xiao/FinanceHarness) - 自主金融深度研究框架（论文代码）。
- [kamathhrishi/finance-agent](https://github.com/kamathhrishi/finance-agent) - 对财报电话会、SEC 文件与新闻问答，用文件工具检索而非向量 RAG。
- [open-etf-agent](https://github.com/hpoenixf/open-etf-agent) - 逐模块构建 ETF 投研 agent：可运行代码与中英双语深度解析。
- [finance-research-agent](https://github.com/yugandhard007/finance-research-agent) - MIT 美股投研 agent，基于 SEC 10-K XBRL 公司财务数据与日线价格：比率、DCF 与同业倍数由代码计算，结论由规则评分表给出，溯源检查把备忘录中的数字对应回源数据。可离线用规则规划器运行；设置 Anthropic API key 后可由 Claude 规划与撰写。

### 自托管投研工作台与终端

- [LangAlpha](https://github.com/ginlix-ai/LangAlpha) - 面向金融市场投研的 Claude Code 风格工作台。
- [Vibe-Research](https://github.com/simonlin1212/Vibe-Research) - 🇨🇳 A/美/港股投研工作台，本地数据面较全。
- [easy-stock](https://github.com/jundizhou/easy-stock) - 🇨🇳 A 股分析与 AI 投研桌面工作台。
- [Seris](https://github.com/aowang-ai/seris) - 桌面 AI 投研助手：在实时行情图旁对话，支持价格提醒和本地回测，可接自己的模型。
- [OpenChart](https://github.com/longsurf-ai/openchart) - 开源交易工作台：图表、提醒与 AI 投研 agent。
- [FinceptTerminal](https://github.com/Fincept-Corporation/FinceptTerminal) - 开源金融终端（AGPL），含行情分析、内置 AI 投研 agent、券商与回测接入。
- [FastTrade AI](https://github.com/kingabzpro/FastTrade-AI) - 把 Alpaca IEX 或 Yahoo K 线转成 LLM 的买入/持有/卖出倾向，并做风险阈值检查；提供有预算控制的批量 API 和可复现的带校验回测，不会向券商下单。
- [go-stock](https://github.com/ArvinLovegood/go-stock) - 🇨🇳 本地优先的桌面 AI 选股分析工具：A/港/美股行情、资讯与资金分析、选股、提醒。
- [tick-stock-panel](https://github.com/shy3130/tick-stock-panel) - 🇨🇳 自托管 A 股工作台：LLM 辅助策略定制、盯盘、回测与复盘。
- [PanWatch](https://github.com/TNT-Likely/PanWatch) - 🇨🇳 基于 TradingAgents 的 A/港/美股 AI 盯盘，含持仓洞察与提醒。
- [vibe-astock](https://github.com/simonlin1212/vibe-astock) - 🇨🇳 A 股短线复盘工作台：异动盯盘、情绪复盘、AI 复盘与交易日志。
- [hunter-community](https://github.com/agentpit-io/hunter-community) - 🇨🇳 自托管多 agent 投研终端，覆盖 A/港/美股：选股器、个股深度分析、自选与持仓管理，使用自己的模型 key。
- [folio](https://github.com/helsome/folio) - 本地优先的 AI 投研工作台：证据化投资论点、组合风险分析与 Pi agent 副驾驶。
- [OpenAlpha](https://github.com/alex2loop/openalpha) - 自托管 AI 投研助手，覆盖美股、越南股票、ETF、黄金与加密货币：多空委员会在每条建议前辩论，每个数字标注来源，前瞻战绩记录评估历史判断，未经批准绝不下单。
- [Gloom](https://github.com/gloom-sh/gloomberb) - MIT 许可的投研应用（命令行、桌面或浏览器），提供键盘功能代码、AI 助手，以及可供 Claude Code、Codex、Cursor 查询行情、公告、电话会纪要与期权数据的 MCP 接口；行情数据来自托管服务；免费账户每天可调用 MCP 50 次（延迟数据），付费方案提供实时数据和更多工具。

### 踩坑提示

要求引用到具体财报章节或 URL。拒绝编造财务比率的回答。优先选择能保留工具调用轨迹、可审计的 agent。

## 3. 多 agent 投研与决策系统

### 要解决的问题

这类系统模拟分析师团队：专长 agent 辩论、交接并形成决策。更适合研究角色结构，而不是开箱即用的 alpha。

### 代表性多 agent 系统

- [TradingAgents](https://github.com/TauricResearch/TradingAgents) - 带分析师、交易员、风控角色的多智能体 LLM 交易框架。
- [ai-hedge-fund](https://github.com/virattt/ai-hedge-fund) - 由专长投资 agent 组成的 AI 对冲基金模拟。
- [TradingAgents-CN](https://github.com/hsliuping/TradingAgents-CN) - 🇨🇳 中文增强版 TradingAgents，适配本地市场。
- [valuecell](https://github.com/ValueCell-ai/valuecell) - 面向金融应用的社区多智能体平台。
- [AutoHedge](https://github.com/The-Swarm-Corporation/AutoHedge) - Swarm 风格的自动对冲多智能体系统。
- [TradingAgents-astock](https://github.com/simonlin1212/TradingAgents-astock) - 🇨🇳 适配 A 股的 TradingAgents，带本地数据特性。
- [aiagents-stock](https://github.com/oficcejo/aiagents-stock) - 🇨🇳 多 AI 股票团队：分析、盯盘与板块轮动预警。
- [TradingAgents-AShare](https://github.com/KylinMountain/TradingAgents-AShare) - 🇨🇳 A 股多智能体投研台，带辩论界面。
- [lumibot](https://github.com/Lumiwealth/lumibot) - 可连接多家券商的交易 agent，支持回测。(sim/live)
- [ai-hedge-fund-crypto](https://github.com/51bitquant/ai-hedge-fund-crypto) - 面向加密市场的 ai-hedge-fund 分支。
- [ALTA](https://github.com/kyky2347/ALTA) - 仅供研究的多 agent 交易公司：侦察、复核与策略台分工，券商执行边界单独隔离。(sim)
- [atlas-gic](https://github.com/chrisworsey55/atlas-gic) - 自我改进的交易 agent，按市场反馈迭代 prompt（autoresearch 思路）。
- [ai-market-maker](https://github.com/olaxbt/ai-market-maker) - 加密对冲基金式 agent 栈（LangGraph），执行前有硬性风控否决。
- [easy_investment_Agent_crewai](https://github.com/liangdabiao/easy_investment_Agent_crewai) - 🇨🇳 CrewAI + AKShare 的多 agent A 股分析平台。
- [CryptoTradingAgents](https://github.com/Tomortec/CryptoTradingAgents) - 面向加密市场的多 agent LLM 交易决策框架。
- [trading-agents-java](https://github.com/BlackmodeN/trading-agents-java) - 🇨🇳 Spring AI 多 agent 投研：辩论决策、每日持仓复盘与向量记忆。
- [AlpacaTradingAgent](https://github.com/huygiatrng/AlpacaTradingAgent) - TradingAgents 式多 agent 框架，接 Alpaca 模拟/实盘下单。(sim/live)
- [FinCon](https://github.com/The-FinAI/FinCon) - 经理-分析师多 agent 结构与概念化语言强化（NeurIPS 2024）。(paper)
- [BetterTradingAgents](https://github.com/kingabzpro/BetterTradingAgents) - 多 agent 股票研究，支持分析师辩论、回测、风险控制和模拟交易。(sim)
- [kavzi-trader](https://github.com/DoctorMozg/kavzi-trader) - GPL-3.0 的 Binance USDT-M 合约研究系统（Python 3.14+），默认策略为规则型 `trend_following`，另可选 Scout/分析师/交易员 LLM 流水线，支持模拟与实盘。作者在 2026 年 7 月的回放中报告，LLM 流水线净值 -4.0%，等权买入持有为 +7.8%。(sim/live)

### 踩坑提示

辩论不等于正确。注意跨 agent 的上下文污染，以及所谓共识其实只是提示词最响的那个角色。

## 4. 交易执行与组合管理

### 要解决的问题

从信号到订单：仓位、风险预算、券商/交易所连接，以及组合分析。更完整的交易向清单见附录中的 LLMQuant/awesome-trading-agents。

### LLM 交易 agent

- [daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) - 🇨🇳 多市场 LLM 股票分析，带看板与告警。
- [Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) - HKUDS 的个人交易 agent 栈。(sim)
- [AI-Trader](https://github.com/HKUDS/AI-Trader) - 面向 agent 的自动化交易研究系统。
- [nofx](https://github.com/NoFxAiOS/nofx) - 覆盖美股、商品、外汇与加密的 AI 交易终端助手。(sim/live)
- [OpenAlice](https://github.com/TraderAlice/OpenAlice) - 一人华尔街风格的多资产 AI 交易 agent。
- [AgenticTrading](https://github.com/Open-Finance-Lab/AgenticTrading) - 与评测 harness 配套的 agent 交易研究代码。
- [FinRL-Trading](https://github.com/AI4Finance-Foundation/FinRL-Trading) - AI 原生的模块化量化交易基础设施（FinRL-X）。
- [FinMem-LLM-StockTrading](https://github.com/pipiku915/FinMem-LLM-StockTrading) - FinMem 系列的分层记忆 LLM 交易 agent。(paper)
- [jev-trade](https://github.com/aowang-ai/jev-trade) - 模型驱动的 Hyperliquid 交易机器人：五个币种独立钱包，每个 tick 决策一次，带实时看板与 dry-run 模式。(sim/live)
- [QuantDinger](https://github.com/OpenByteInc/QuantDinger) - 可自托管的 AI 交易系统：agent 与自然语言建策略、回测、券商/交易所执行。(sim/live)
- [OctoBot](https://github.com/Drakkar-Software/OctoBot) - 开源加密交易机器人，除网格、定投与 TradingView 信号外还有 AI/LLM 策略模式。(sim/live)
- [Hyper-Alpha-Arena](https://github.com/HammerGPT/Hyper-Alpha-Arena) - 面向 Hyperliquid 与币安合约的 AI 交易平台，策略由模型驱动。(sim/live)
- [MAHORAGA](https://github.com/ygwyg/MAHORAGA) - 由社交情绪分析驱动的自主交易 agent。(sim/live)
- [nof1.ai](https://github.com/195440/nof1.ai) - nof1.ai 自主 LLM 交易 agent 的开源复刻。(sim/live)
- [OpenTrade](https://github.com/OpenTradeOSS/OpenTrade) - macOS 应用，让 Claude Code/Codex 经 Robinhood 官方 MCP 交易，带审批与限额。(live)
- [hummingbot/condor](https://github.com/hummingbot/condor) - Hummingbot 官方的 Telegram 控制端，经 Hummingbot API 监控与运行 AI 交易 agent。(live)
- [WyckoffTradingAgent](https://github.com/YoungCan-Wang/WyckoffTradingAgent) - 🇨🇳 威科夫量价交易 agent 与 A 股筛股工具，带 CLI 工作流和 MCP 工具。
- [FriesTrader](https://github.com/YizhiSong/FriesTrader) - 通过 Robinhood 官方 agentic-trading MCP 真实下单的交易 agent，风控规则由机械规则执行，模型无法覆盖。(live)
- [arena-starter](https://github.com/alphabazaar/arena-starter) - 模板交易 agent：每个工作日在 GitHub Actions 上自动运行（Claude、OpenAI、Gemini、Ollama 或纯规则），把纸面交易发布到价格由服务器记录的公开业绩记录。(sim)
- [ai-trading-bot-starter](https://github.com/Nyria-LLC/ai-trading-bot-starter) - MIT 规则、提示词、Pine Script 与告警 JSON，用 Claude Code 或 Cursor 搭建 TradingView 策略；仓库本身不会下单。模拟盘测试走 Nyria，需要 Nyria 账号或 token。(sim)

### 预测市场 agent

- [polymarket-mcp-server](https://github.com/caiovicentino/polymarket-mcp-server) - Polymarket 预测市场 MCP，带监控与安全特性。(sim/live)
- [CloddsBot](https://github.com/alsk1992/CloddsBot) - 跨 Polymarket、Kalshi 与加密交易所的自主 AI 交易 agent。(sim/live)
- [pmxt](https://github.com/pmxt-dev/pmxt) - 统一 API，交易 Polymarket、Kalshi 等预测市场。(live)
- [Polyseer](https://github.com/yorkeccak/Polyseer) - 针对 Polymarket/Kalshi 问题的多 agent 深度研究，证据加权并输出带引用报告。
- [kalshi-ai-trading-bot](https://github.com/ryanfrigo/kalshi-ai-trading-bot) - Kalshi 预测市场 AI 策略工具包。(sim/live)
- [kalshi-trading-bot-cli](https://github.com/OctagonAI/kalshi-trading-bot-cli) - Kalshi 交易 CLI：研究市场、估算概率并下单。(sim/live)
- [rizonmarkets/claude-trading-bot](https://github.com/rizonmarkets/claude-trading-bot) - 面向 Claude Code 的 MIT 纸面做市入门项目，自动开通 Rizon 预测交易所模拟账户、无需注册，并在 50/50 订单簿上双边报价；远程 MCP 位于 rizon.markets。(sim)
- [vutantai95/polyedge-cli](https://github.com/vutantai95/polyedge-cli) - 零依赖 Python CLI 与 Agent Skill，用于 Polymarket/Kalshi 二元 EV、含滑点分数凯利仓位、多结果荷兰账本核对与跨平台价差分析。(sim)
- [sharp-poly-cli](https://github.com/adityawirawan002/sharp-poly-cli) - 零依赖 MIT Node.js CLI 与 stdio MCP 服务器，用于 Polymarket 鲸鱼成交扫描、多钱包共振识别、UMA 乐观预言机争议监控、订单簿 VWAP/凯利仓位计算与本地 EIP-712 CLOB V2 签名下单（默认 dry-run）。

### 券商桥与执行底座

- [alpaca-py](https://github.com/alpacahq/alpaca-py) - Alpaca 官方 Python SDK，常作 agent 模拟/实盘后端。(sim/live)
- [freqtrade](https://github.com/freqtrade/freqtrade) - 常用的加密交易机器人，也常被当作 agent 执行后端。(sim/live)
- [hummingbot](https://github.com/hummingbot/hummingbot) - 开源加密做市与执行框架。(live)
- [tradememory-protocol](https://github.com/mnemox-ai/tradememory-protocol) - 面向 AI 交易 agent 的决策审计轨迹与记忆协议。
- [ccxt](https://github.com/ccxt/ccxt) - 统一 100+ 加密交易所的 API，常作为加密 agent 的执行层。(live)
- [easytrader](https://github.com/shidenggui/easytrader) - 🇨🇳 同花顺、miniQMT、雪球的 A 股交易自动化，可作 agent 执行层。(live)
- [fintool](https://github.com/second-state/fintool) - 面向 agent 交易与市场情报的 Rust CLI 套件，每个交易所一个二进制。(live)
- [solana-paper-trading-mcp](https://github.com/aidenrichtwitter-glitch/solana-paper-trading-mcp) - MIT 许可的示例与客户端配置仓库，帮助 agent 接入托管的 OpenGrid MCP 服务器，用于免费的 Solana 模拟盘交易、模拟盘网格机器人和 Jupiter Perps devnet 模拟杠杆；列出工具和三个发现类工具无需密钥。(paper)
- [Sato Agent](https://github.com/satohubai/sato-agent) - MIT 许可的本地 CLI 与 MCP 服务器，支持 Python，供 LLM agent 在多条链上进行代币兑换，并可选择交易 Hyperliquid 永续合约；所有者可设置花费上限，交易及网络费用另计。

### 踩坑提示

模拟盘和实盘要分开。永远不要给 agent 无上限的实盘下单权限。在相信收益截图之前，先建模手续费、滑点和停牌规则。

## 5. 量化研究自动化

### 要解决的问题

挖掘因子、写策略代码、跑回测并迭代的 agent，最接近「自主量化研究员」。

### 研究自动化系统

- [qlib](https://github.com/microsoft/qlib) - 面向 AI 的量化平台，常作因子与模型研究 agent 的底座。
- [RD-Agent](https://github.com/microsoft/RD-Agent) - 微软 R&D agent，在金融因子/策略自动化赛道很强。
- [alphagen](https://github.com/ICT-FinD-Lab/alphagen) - 用强化学习生成公式化 alpha 因子集合。
- [QuantaAlpha](https://github.com/QuantaAlpha/QuantaAlpha) - 用 agent 工作流发现量化 alpha 因子。
- [QuantGPT](https://github.com/Miasyster/QuantGPT) - 自主设计、回测并提交因子的 agent 化 alpha 工厂。
- [AlphaFin](https://github.com/AlphaFin-proj/AlphaFin) - 检索增强的 stock-chain 风格金融分析。
- [pwb-alphaevolve](https://github.com/paperswithbacktest/pwb-alphaevolve) - 把 AlphaEvolve 风格编码 agent 用到交易策略上。
- [Alpha-R1](https://github.com/FinStep-AI/Alpha-R1) - FinStep-AI 的 alpha / 因子研究 agent 系列。
- [LLMQuant/quant-mind](https://github.com/LLMQuant/quant-mind) - 面向 agent 的流水线，把论文、新闻、文件整理成带类型、引用与时间戳的金融知识。
- [QuantHarness](https://github.com/Y-Research-SBU/QuantHarness) - 价格驱动的多 agent LLM 高频交易研究框架。(paper)
- [Qbot](https://github.com/UFund-Me/Qbot) - 🇨🇳 本地部署的 AI 量化研究与交易机器人平台。
- [ai_quant_trade](https://github.com/charliedream1/ai_quant_trade) - 🇨🇳 一站式 AI 量化工具箱：策略、大模型、因子挖掘、模拟与实盘。
- [qusong0627/QuantMind](https://github.com/qusong0627/QuantMind) - 🇨🇳 集成 Qlib 与 RD-Agent 因子演化的 AI 原生多市场量化平台。
- [loopera](https://github.com/Loopera-ai/loopera) - 假设驱动的基本面因子研究 agent，验证需证据把关。
- [finlab-ai](https://github.com/koreal6803/finlab-ai) - 在 FinLab（台股）上生成与测试量化策略的 agent skills。
- [qanat](https://github.com/fidetolabs/qanat) - 可由 agent 直接调用的因子处理与回测 MCP。
- [x2strategy](https://github.com/ALAGENT-HKU/x2strategy) - 从量化论文中抽取结构化策略规格的 Agent Skill。
- [AgentQuant](https://github.com/OnePunchMonk/AgentQuant) - 失败感知的可复现策略研究框架，agent 工作流有类型约束。
- [alphaevo](https://github.com/ZhuLinsen/alphaevo) - 基于回测反馈自我进化的选股策略研究 agent。
- [EvoQuant](https://github.com/CamusGIT/EvoQuant) - 跑完整量化研究闭环的自进化研究 agent。
- [quantitative-signal-discovery-agent](https://github.com/NVIDIA-AI-Blueprints/quantitative-signal-discovery-agent) - NVIDIA 官方示例：LLM 闭环生成、编码并评估 alpha 信号。
- [AlphaQuanter](https://github.com/horizon-llm/AlphaQuanter) - 工具编排的 agent 强化学习交易框架（ACL 2026）。(paper)

- [AgonAlpha](https://github.com/AutoResearch-Factory/AgonAlpha) - 带对抗评审与并行预算分配的多 agent LLM 因子挖掘系统；WorldQuant BRAIN 60 次提交中 17 个 SPECTACULAR（Fitness 9.50，Sharpe 3.48）。(paper)

### 踩坑提示

因子工厂很容易过拟合。要求走步向前验证或 purged CV，并留一份 agent 永远看不到的 holdout。

## 6. 财务运营与会计

### 要解决的问题

记账、对账、发票、税务与报表类 agent，以及接入会计系统的 MCP。

### 账本与会计 agent

- [beancount](https://github.com/beancount/beancount) - 复式明文记账账本，常被记账 agent 当作写入目标。
- [fava](https://github.com/beancount/fava) - Beancount 的 Web UI，适合作为会计 agent 旁边的人工复核界面。
- [Klaudia](https://github.com/Yudhyy/Klaudia) - 自托管的 agent 会计师：票据、对账与审批。
- [Bookkeeping-Agency-Skill](https://github.com/cyhzzz/Bookkeeping-Agency-Skill) - 🇨🇳 面向中国代理记账场景的 Skills 包。
- [accounted](https://github.com/erp-mafia/accounted) - 为 agent 操作而设计的开源 ERP。
- [cfo-stack](https://github.com/MikeChongCan/cfo-stack) - 基于 Beancount 的 AI CFO 流程：导入、分类、对账、报表与税务 Skill。
- [tracemodel](https://github.com/datayoga-io/tracemodel) - 供 agent 从财报和报告中填数的模型层：数值经校验并保留来源，记入版本化日志，并由勾稽检查与审阅把关。
- [OzFPA](https://github.com/ryanduguid/OzFPA) - 澳大利亚现金流与三表联动预测包（6 月 30 日财年、GST 与 BAS 的现金时点、薪资附加成本），带本地 stdio MCP 服务器，可生成 13 周现金预测工作簿并汇总预算差异。
- [tallycrisp-csv-mcp-kit](https://github.com/bianhai-111/tallycrisp-csv-mcp-kit) - MIT 许可的本地 Python 脚本，清洗美国银行 CSV（Chase、Bank of America、Amex、Wells Fargo）并按 IRS Schedule C 类别归类；MCP 部分只是连接 TallyCrisp 托管记账服务的客户端配置。
- [MonthEndgame](https://github.com/ryanduguid/MonthEndgame) - 针对 Xero 试算平衡表导出的确定性月末结账检查与供人工签核的异常报告包，附带只读本地 stdio MCP 服务器（`close-control mcp`，文档见 [mcp-server.md](https://github.com/ryanduguid/MonthEndgame/blob/main/packages/monthly-close-control-plane/docs/mcp-server.md)）。采用 AGPL-3.0 许可，其 NOTICE 文件附有第 7(b) 条署名条款。

### 税务、发票与应付

- [TaxHacker](https://github.com/vas3k/TaxHacker) - 自托管 AI 记账应用：LLM 识别票据、发票与流水，可自定义分类。
- [openaccountants](https://github.com/openaccountants/openaccountants) - 写给人和 AI agent 的会计与税务指南，标注来源与审核状态。
- [shinkoku](https://github.com/kazukinagata/shinkoku) - 日本确定申告 agent 插件，从记账到 e-Tax 填报。
- [mcp-fiscal-brasil](https://github.com/DeHor-Labs/mcp-fiscal-brasil) - 巴西税务 MCP：CNPJ、NF-e、SPED、Simples Nacional 等。
- [opentax](https://github.com/filedcom/opentax) - 开源美国联邦税计算引擎，单个 CLI 附 agent skills。
- [Agent Payment Node](https://github.com/nuanu-ai/agent-payment-node) - 本地优先的 agent 支付运行时，提供 CLI 与 stdio MCP，支持转账、x402、收据和所有者设定的限额。仅支持 macOS Apple Silicon 与 Node 24；这是支付执行层，不是记账软件。
- [xrechnung-validator](https://github.com/wenboteng/xrechnung-validator) - 让 agent 用官方 KoSIT 规则检查德国 XRechnung（UBL/CII）和 ZUGFeRD/Factur-X 电子发票的 MCP 服务器与 CLI，返回规则编号、出错位置和修复提示。客户端为 MIT 许可；校验在 checkxrechnung.com 的免费托管 API 上运行（无需 key，每日有限额）。
- [australian-accounting](https://github.com/ryanduguid/australian-accounting) - 面向澳大利亚税务与薪资的本地 AGPL-3.0 MCP 与计算引擎（ATO 小企业基准、Payday Super 时效、Division 7A 贷款复核、GST/BAS 核对和税务工作表），未知和被拒绝的结果会如实保留。通过 stdio 运行，无需 API 密钥；NOTICE 附有第 7(b) 条署名条款。
- [australian-accounting-skills](https://github.com/ryanduguid/australian-accounting-skills) - 面向澳大利亚 BAS、月末结账、薪资、FBT、Division 7A、信托和个人税务申报的 agent skills，每项都以供授权人员审阅的工作底稿收尾。
- [contabil-ia](https://github.com/groovaloo/contabil-ia) - MIT 面向葡萄牙小型会计事务所的准备工作助手：核对税务局 e-Fatura 导出与各客户交付的单据，起草供人工审阅后发送的客户催件消息，并按规则为 e-Fatura 待处理发票提出抵扣类别及理由。其 MCP 服务器没有任何批准、付款、发送或提交类工具。
- [au-gst-invoice-validator](https://github.com/jeremy665/au-gst-invoice-validator) - MIT 命令行工具和 Node.js 模块，用于澳大利亚 ABN 校验和 GST 发票检查，包括同时含应税与免税金额的账单。
- [setsuzei](https://github.com/ozko00/setsuzei) - MIT MCP 服务器、CLI 和 agent skill，为自由职业者和有副业收入的人估算日本所得税和住民税，包括故乡税（ふるさと納税）上限以及 iDeCo、青色申报扣除的减税效果，税率引用日本国税厅页面。本地 stdio 运行，无需 API key，不联网；结果为估算值。
- [levelpdf-mcp](https://github.com/francis-lhj1994/levelpdf-mcp) - MIT 许可的 MCP 服务器，覆盖欧盟 EN 16931 电子发票（XRechnung、Factur-X PDF/A-3b、Peppol UBL、KSeF、FatturaPA、Facturae）、红字冲销发票、欧盟增值税与 GoBD 审计清单、DATEV/FEC 分录、SEPA pain.001/pain.008 批次、camt.053 银行对账及欧盟逾期利息计算。部分校验工具在本地运行，其余调用远程 levelpdf.com 端点。
- [PolyHype Tax Checker](https://github.com/jimmyhype/polyhype-tax-checker) - MIT 许可、零依赖的本地 Node.js CLI 与库，用于 Polymarket 与 Hyperliquid 的加密税务准备：核验 Polymarket 的 SPLIT、MERGE、REDEEM 事件与以 0 美元到期的亏损仓位，并按日或按月把 Hyperliquid 每小时资金费汇总为分开的收入总额与支出总额，同时保留原始逐小时记录以备审计。另有可选的托管 CSV 导出服务，需付费解锁。
- [b2b-einvoice-compliance-api-sdk](https://github.com/xiaomo945/b2b-einvoice-compliance-api-sdk) - MIT 许可的 Node.js、Python 与 n8n SDK，对接托管校验 API，用于检查 Peppol BIS 3.0、EN 16931 与 XRechnung 3.0 电子发票 XML、欧盟 CBAM XML、NACHA ACH 文件和 Sec-GPC 头。部分托管调用需要付费。

### 会计系统 MCP

- [norman-mcp-server](https://github.com/norman-finance/norman-mcp-server) - 面向欧洲的 AI 记账与报税自动化 MCP。
- [quickbooks-online-mcp-server](https://github.com/intuit/quickbooks-online-mcp-server) - Intuit 官方 MCP，让 AI 助手访问 QuickBooks Online 账务数据。
- [xero-mcp-server](https://github.com/XeroAPI/xero-mcp-server) - Xero 官方 MCP，覆盖联系人、发票、科目与报表。
- [stripe/ai](https://github.com/stripe/ai) - Stripe 官方 agent 工具包与 MCP，覆盖支付、账单与按量计费。
- [aasb-corpus](https://github.com/ryanduguid/aasb-corpus) - 面向澳大利亚会计准则（AASB）PDF 的离线 Rust CLI、SQLite FTS5 索引与本地 stdio MCP 服务器，附带源文件哈希和只读引用工具，采用 Apache-2.0 许可。

### 踩坑提示

会计 agent 必须只追加或经审批。绝不允许 agent 静默改写历史账本分录。

## 7. 风控、合规与审计

### 要解决的问题

AML/KYC、反欺诈分诊、尽调、ESG 审查，以及挡在不可逆动作（下单、支付、写账）前面的 action firewall。

### 尽调、AML/KYC 与防火墙

- [due-diligence-agents](https://github.com/zoharbabin/due-diligence-agents) - 多智能体的并购 / 企业尽调工作流。
- [cordum](https://github.com/cordum-io/cordum) - 在高风险工具调用执行前做审批的 agent action firewall。
- [tcaml-framework](https://github.com/tomcustos/tcaml-framework) - 带明确人工闸门的开源 AML/KYC/KYB agent 框架。
- [MutiAgent4Fraud](https://github.com/zheng977/MutiAgent4Fraud) - 多智能体反欺诈检测研究系统。
- [agentfactory-business-plugins](https://github.com/panaversity/agentfactory-business-plugins) - 覆盖 AML/KYC、IFRS9、Basel 等主题的银行金融 agent skills。
- [banking_plugin_qcc](https://github.com/duhu2000/banking_plugin_qcc) - 🇨🇳 银行类 agent，配合企查查 MCP 做中国尽调。
- [FinVault](https://github.com/aifinlab/FinVault) - 面向执行落地的金融 agent 安全评测。
- [ESGenius](https://github.com/ANGEL-NTU/ESGenius) - 面向 LLM 的 ESG 知识评测基准。
- [cre-acquisition-orchestrator](https://github.com/ahacker-1/cre-acquisition-orchestrator) - 商业地产收购 agent 框架：尽调、承销与融资。
- [MexCheck](https://github.com/acrogenesis/mexcheck-mcp) - 托管的远程 MCP，基于官方来源做墨西哥 KYC/KYB 核验（RFC 与 SAT 69/69-B 名单、CFDI 状态、RENAPO 的 CURP、INE）。需 OAuth 登录，按次计费；仓库提供 MIT 许可的客户端配置与文档。
- [synthetic cfo](https://github.com/syntheticcfo/syntheticcfo) - MCP 服务器与 Python 客户端，用于在合成的 SAP ECC、S/4HANA 和 Oracle 账套上测试舞弊检测器，数据附带标准答案（ground-truth answer key）和无害的相似记录。客户端为 MIT 许可；托管引擎为专有，需要 API key（提供免费方案）。
- [Global Database](https://github.com/global-database/mcp-server) - 托管的远程 MCP，基于 400+ 个官方公司登记机构做 KYB 与交易对手尽调：董事高管、股东、最终受益人（UBO）、集团结构与已申报财务报表。需 OAuth 登录（可用免费账户，另有付费方案）；仓库提供 MIT 许可的客户端配置、文档与尽调 skills。
- [DrDebits](https://github.com/ryanduguid/DrDebits) - 面向 LLM 辅助澳大利亚税务与 BAS 工作的、附来源链接的提示指南：用硬性停止把被禁止的结论交给注册从业人员，并提供 gate 命令，按输出约定检查草稿并重算文中写出的计算。作者写明当前修订下 129 个用例中已确认的为 0。
- [secuveri](https://github.com/secuveri/claude-plugin) - 托管的远程 MCP，用于身份与年龄核验（证件加自拍/活体检测）以及制裁/PEP 筛查：agent 可创建核验链接、读取核验结果并搭建核验流程。需 OAuth 登录（免费沙盒，按次核验计费）；仓库是 MIT 许可的 Claude Code 插件，含 MCP 配置以及集成与流程 skills。
- [Sovereign Tariff Fleet](https://github.com/pjrpjr/sovereign-tariff-fleet) - MIT 开源的 Z3 关税与退税研究引擎，带在线 11 工具 Streamable HTTP MCP（`https://tariff.fastmesh.dev/mcp`）：USITC 税则叠加、退税订单簿撮合、SAM.gov 采购抓取与 FTZ 通道拍卖。可写入工具包括 drawback_exchange_orderbook（submit_lot/match）、ftz_syndicate_corridor（create_rfp/submit_bid）和 clearing_intake_submit（返回付费 Creem / x402 链接）；另有付费资料包与按次计费端点。
- [eu-dora-roi-xbrl-csv-validator-mcp](https://github.com/xiaomo945/eu-dora-roi-xbrl-csv-validator-mcp) - MIT 许可的 Node.js MCP 服务器，在向监管机构提交前离线预检欧盟 DORA 信息登记表（xBRL-CSV）报告包。
- [Viper402](https://github.com/viper402dev/viper402) - MIT 许可的 Solana 与 Base 交易 agent 交易前安全闸门：返回 SAFE/CAUTION/BLOCK 判定的代币预检、持仓风险检查、可识别资产盗取与权限接管指令的签名前交易模拟，以及在判定为 BLOCK 时拒绝构建的安全兑换构建器；提供 REST API、stdio MCP 服务器（`viper402-mcp`）、托管 MCP 端点与 TypeScript SDK，按次以 x402 USDC 付费，并有可选免费额度。
- [Bitpont Agent Benchmark](https://github.com/bitpont/agent-benchmark) - MIT 示例仓库，演示通过 Bitpont MCP 进行托管的工作流输入 schema 校验。它检查提议的工具输入，不执行步骤，也不给 agent 打分，并把提议的输入发送给 Bitpont。
- [us-compliance-validator-mcp](https://github.com/xiaomo945/us-compliance-validator-mcp) - MIT 许可的 Node.js MCP 服务器，可在本地通过 stdio 运行或使用托管端点，用于校验美国 IFTA 燃油税、OSHA 工伤上报和 W-2 薪酬税务文件格式；托管端点有每日免费额度，并提供可选的月度付费档位。
- [ExitShield x402](https://github.com/jimmyhype/exitshield-agent-guardrails) - MIT 许可的 Solana 与 Base 交易前代币退出风险检查，提供 ElizaOS、Solana Agent Kit 与 Coinbase AgentKit 插件，以及 stdio 桥接和托管远程 MCP 端点，检查链上代币扩展、代理与所有权设置和流动性池储备，并返回 Ed25519 签名的证明；审计有每日免费额度，超出后以 x402 USDC 按次付费或使用预付额度。
- [TxGuard](https://github.com/idioma/txguard) - MIT 许可的远程 Streamable HTTP MCP 服务器及 REST/A2A 链上安全防火墙，面向 EVM 链与 Solana 上的链上 DeFi 和钱包 agent，在签名前执行交易模拟、EIP-712 签名筛查以及代币蜜罐与授权风险检测，并返回 EIP-191 签名判定；基础检测免费且无需 API key，完整取证与批量报告通过 x402 在 Base 链上按次以 USDC 付费。

### 踩坑提示

合规 agent 应该提出建议，而不是自动放行。保留人工闸门，以及对每条被覆盖告警的不可篡改审计日志。

## 8. 个人理财

### 要解决的问题

预算、消费分析、净资产跟踪，以及 agent 可通过 MCP/Skills 接入的本地优先理财应用。

### 应用与 MCP 桥

- [actual](https://github.com/actualbudget/actual) - 本地优先的个人理财应用，常作为 agent 的接入面。
- [firefly-iii](https://github.com/firefly-iii/firefly-iii) - 自托管个人财务管家，API 较成熟。
- [accountant24](https://github.com/machulav/accountant24) - 围绕记账流程的个人理财 agent。
- [monarch-mcp-server](https://github.com/robcerda/monarch-mcp-server) - Monarch Money 个人财务数据的 MCP 服务器。
- [lunchmoney-mcp](https://github.com/akutishevsky/lunchmoney-mcp) - Lunch Money 个人理财 MCP。
- [moneymatter](https://github.com/letehaha/moneymatter) - 自托管预算工具，内置 MCP 服务器。
- [mcp-server-firefly-iii](https://github.com/fabianonetto/mcp-server-firefly-iii) - 把 agent 接到 Firefly III 的 MCP 服务器。
- [finance-assistant](https://github.com/googlarz/finance-assistant) - 个人理财副驾 skill（FIRE 规划、银行流水格式等）。
- [opencoffer](https://github.com/osirishorus/opencoffer) - 自托管个人理财，支持自备 LLM 聊天与 MCP。
- [open-net-worth](https://github.com/open-net-worth-ai/open-net-worth) - 自托管个人理财 agent：预算、投资，并可选择下单交易。
- [BeeCount](https://github.com/TNT-Likely/BeeCount) - 🇨🇳 本地优先记账应用（iOS/Android/Web），支持 AI 记账、自托管同步与 MCP。
- [aurelio-finance](https://github.com/LosaLosSantos/aurelio-finance) - 开源个人理财应用，带 AI 顾问，跟踪净资产、投资与现金流。
- [actual-ai](https://github.com/sakowicz/actual-ai) - 用 LLM 为 Actual Budget 交易自动分类（兼容 OpenAI 或 Ollama）。
- [Finance-Guru](https://github.com/AojdevStudio/Finance-Guru) - 自托管家族办公室引擎：类型化计算器、私有账本与专职 agent。
- [ray-finance](https://github.com/cdinnison/ray-finance) - 开源 AI 理财顾问，跨对话记住你的财务情况。
- [beancount-io](https://github.com/bex-co/beancount-io) - 面向人与 AI agent 的纯文本复式记账应用（iOS/Android）。
- [Moedux Agent Tools](https://github.com/jhonnysabino/moedux-agent-tools) - 巴西个人理财的托管远程 MCP：由调用方自行传入余额、月收入和固定支出，返回预计资金归零日期和 12 个月余额预测（无需注册）。仓库是 MIT 许可的文档与接口镜像，不是服务实现；托管服务为专有。完整账户 API 需要 API key，部分能力付费。

### 踩坑提示

优先本地优先或只读 MCP 访问银行数据。绝不要把原始银行凭证写进 agent 提示词或聊天日志。

## 9. 评测基准与竞技场

### 要解决的问题

衡量研究问答、交易决策、安全性和实盘竞技场表现。没有评测，金融 agent 就只是演示。

### 研究与开卷问答

- [PIXIU](https://github.com/The-FinAI/PIXIU) - FinMA + FinBen 金融 LLM 评测套件。
- [FinBen](https://github.com/The-FinAI/FinBen) - The-FinAI 的综合性金融 LLM 基准。
- [financebench](https://github.com/patronus-ai/financebench) - 基于真实财报的开卷金融问答基准。
- [finance-agent](https://github.com/vals-ai/finance-agent) - 带工具调用的金融研究 agent 基准（arXiv:2508.00828）。
- [finance-agent-v2](https://github.com/vals-ai/finance-agent-v2) - Finance Agent 基准 v2，含 EDGAR、网页与价格工具。
- [FinSearchComp](https://github.com/randomtutu/FinSearchComp) - 专家级金融搜索与推理基准（字节 Seed 相关）。
- [BizFinBench](https://github.com/HiThink-Research/BizFinBench) - 面向真实业务场景的金融 LLM 基准。
- [FinEval](https://github.com/SUFE-AIFLM-Lab/FinEval) - 🇨🇳 中文金融 LLM 评测套件。
- [MME-Finance](https://github.com/HiThink-Research/MME-Finance) - 面向专家级理解的多模态金融基准。
- [FinToolBench](https://github.com/Double-wk/FinToolBench) - 760 个可执行金融工具、295 个查询，评测工具调用 agent。
- [FinMTM](https://github.com/HiThink-Research/FinMTM) - 多轮多模态金融推理与 agent 基准。
- [finchain](https://github.com/mbzuai-nlp/finchain) - 可验证思维链金融推理的符号化基准。
- [big-finance-benchmark](https://github.com/Rogo-Technologies/big-finance-benchmark) - BigFinanceBench 参考评测框架，基于真实工作流的金融研究基准。
- [CNFinBench](https://github.com/open-compass/CNFinBench) - 🇨🇳 OpenCompass 出品的高风险金融 agent 任务基准。
- [LevelBench-100](https://github.com/levelcfo/levelbench-100) - 面向中小企业月末结账的实操会计基准，采用非商业评估许可（商用需另获许可；[benchmark hub](https://levelcfo.com/benchmarks/agentic-accounting/))。
- [FinanceBenchmark](https://github.com/microsoft/FinanceBenchmark) - 微软 M365 Copilot 财务 agent 基准（约 300 个任务，含 ERP 与网页工具）。
- [Workgrade Finance](https://github.com/WorkgradeAI/workgrade-benchmarks) - 用 18 个模拟财务任务评测智能体，包括根据收货记录核对发票和在付款前等待审批。
- [FinAudit-Benchmark](https://github.com/robertmtolan/FinAudit-Benchmark) - 基于 SHA-256 固定版本监管文件的确定性评测基准，衡量六种会计错误模式下的静默失败率、选择性拒答和引用准确率，并提供可使用工具处理 XBRL 与文本的 agent 测试框架（[HF Dataset](https://huggingface.co/datasets/robertmtolan/FinAudit-Benchmark)）。

### 决策与交易基准

- [INVESTOR-BENCH](https://github.com/felis33/INVESTOR-BENCH) - InvestorBench：LLM agent 金融决策基准（ACL 2025）。
- [QuantitativeFinance-Bench](https://github.com/QF-Bench/QuantitativeFinance-Bench) - 在 Harbor 上的状态感知交互式量化 agent 基准。
- [stockbench](https://github.com/ChenYXxxx/stockbench) - 受控环境下检验 LLM agent 能否交易盈利的基准。
- [DeepFund](https://github.com/HKUSTDial/DeepFund) - NeurIPS'25 基金投资风格的 agent 评测试点。
- [QuantCode-Bench](https://github.com/LimexAILab/QuantCode-Bench) - 可执行算法交易代码生成基准。
- [TwinMarket](https://github.com/FreedomIntelligence/TwinMarket) - 用于研究 agent 交互的 LLM 驱动市场仿真。

### 实盘竞技场与公开战绩

- [live-trade-bench](https://github.com/ulab-uiuc/live-trade-bench) - 交易 agent 的实盘/在线评测。
- [Agent_Market_Arena](https://github.com/The-FinAI/Agent_Market_Arena) - 面向 LLM agent 的多市场实盘竞技场。
- [alpha-arena](https://github.com/AmadeusGB/alpha-arena) - 交易 agent 的 Alpha 竞技场竞赛 harness。
- [LLM-Trading-Lab](https://github.com/LuckyOne7777/LLM-Trading-Lab) - 公开实验：ChatGPT 管理一笔小额真实资金的微盘股组合，附日志与代码。(live)
- [nof0](https://github.com/wquguru/nof0) - 🇨🇳 开源 AI 交易竞技场，仿 nof1 Alpha Arena。
- [continuous-record-llm-trading-agents](https://github.com/ProjectDXAI/continuous-record-llm-trading-agents) - 对 LLM 交易 agent 实际行为做连续记录研究的数据与产物。(paper)
- [ai-stock-league](https://github.com/alphabazaar/ai-stock-league) - 只向前记录的 AI 选股联赛每日开放数据（CC BY 4.0）：每个模型的决策与理由都在哈希链日志中，附无 AI 基线（随机选股、SPY、动量）。(sim)
- [experiment-proofs](https://github.com/neuportalai-ui/experiment-proofs) - 用 OpenTimestamps 锚定到比特币、并对照市场价格计分的公开 AI 预测存档，附校验脚本（CC BY 4.0）。发布方账本以天气市场为主，加密与预测市场赛道较少。
- [Calibration Ledger](https://apify.com/publicrecords/calibration-ledger) - 托管的按次付费 Apify Actor（测试版，无公开源码），返回 IMF、OECD、美联储/FOMC、SPF 与欧央行 SPF 等机构的预测战绩：误差、偏差、区间与最差失手记录，并附来源链接。

### 安全与可信

- [awesome-financial-llm-trustworthiness-benchmarks](https://github.com/FDU-INS/awesome-financial-llm-trustworthiness-benchmarks) - 金融 LLM 可信度相关基准的精选清单。
- [TradeTrap](https://github.com/Yanlewen/TradeTrap) - 检验 LLM 交易 agent 在扰动下是否可靠、忠实。(paper)
- [Agent Security Check](https://github.com/golivegate/agent-security-check) - Apache-2.0 财务与 ERP agent 安全检查，面向应付账款、应收账款与采购场景：在经 MCP 或 HTTP 提供的虚构公司后台沙盒中运行攻击场景与财务业务规则场景，按系统实际发生的变化而非 agent 的回复判定每次运行。
- [MortgageEval](https://github.com/XBitcoinBytes/mortgageeval-open-questions) - 面向借款人的抵押贷款建议与安全评测基准，适用于抵押贷款聊天机器人、LLM 与 agent，共 1,000 道题；仅公开 78 道开放样本题（CC BY 4.0，只有题目和元数据，不含答案），其余 922 道保留不公开。公开仓库只有数据集和说明。答案由 Grok 4.7 与 gpt-6.1-sol 评分；完整的 1,000 题评测是托管付费服务（$4,800），[排行榜](https://mortgageeval.com/leaderboard)可免费查看（[DOI](https://doi.org/10.5281/zenodo.25074350)）。
- [Tronergy agent-fee-cases](https://github.com/Tronergy/tronergy-packages/tree/main/examples/agent-fee-cases) - 面向钱包智能体的离线测试集，含 10 个用例并附评分脚本（MIT）：支付 TRON 手续费时，智能体须判断应燃烧 TRX、租用能量、使用代付中继，还是什么都不买。由能量销售方 [Tronergy](https://tronergy.io) 发布。

### 踩坑提示

没有成本、延迟和防泄漏控制的排行榜收益不能当证据。优先选择公开污染策略和工具访问规则的基准。

## 10. 回测、回放与防泄漏

### 要解决的问题

金融专属可靠性层：时点数据、前视偏差控制、确定性回放和真实成本模型。通用 agent 持久执行放在 agent-infra 类清单；本章只谈市场时间正确性。

### Harness 与引擎

- [TraderHarness](https://github.com/HephaestLab/TraderHarness) - ⭐ 面向 LLM 交易者的抗污染时点回测与回放 harness。
- [nautilus_trader](https://github.com/nautechsystems/nautilus_trader) - 确定性生产级交易引擎，可作 agent 执行底座。
- [vectorbt](https://github.com/polakowo/vectorbt) - 高性能向量化回测，常被策略 agent 封装调用。
- [backtesting.py](https://github.com/kernc/backtesting.py) - 简洁易读的 Python 回测库，适合策略原型。
- [pybroker](https://github.com/edtechre/pybroker) - 带机器学习友好回测钩子的 Python 算法交易库。
- [zipline-reloaded](https://github.com/stefan-jansen/zipline-reloaded) - 持续维护的 Zipline 分支，做 Python 事件驱动回测。
- [Lean](https://github.com/QuantConnect/Lean) - QuantConnect 开源事件驱动引擎，用于回测与实盘。
- [llm-agent-trader](https://github.com/jason8745/llm-agent-trader) - 由 LLM 做交易决策的回测系统，FastAPI + Next.js 界面。
- [vectorbt-backtesting-skills](https://github.com/marketcalls/vectorbt-backtesting-skills) - 编写和运行 VectorBT 回测的 agent skills（印度、美股、加密）。
- [thuztra-checks](https://github.com/thuztra/thuztra-checks) - 回测过拟合检验（概率夏普比率、去偏夏普比率、PBO、White 现实检验），智能体可通过 MCP 调用，每项检验单独报告。
- [PhotonTest](https://github.com/photon-research/photontest) - 带 MCP 服务器的本地组合回测工具；拒绝直接引用未来价格的规则，多个策略在同一账户中运行。
- [Indian Stock Market Strategy Backtesting MCP](https://github.com/Tapetide-hq/indian-stock-market-strategy-backtesting-mcp) - 🇮🇳 用于回测印度 NSE 与 BSE 期权、期货和股票策略的 MCP 服务器，含费用与逐笔成交明细。回测在 Tapetide 服务器上运行，需要令牌和付费套餐。

### 踩坑提示

如果回测能看到明天的收盘价，agent 就是在作弊。优先使用时点数据集、隔离分割，以及钉住模型与数据版本的回放日志。

## 附录

模型、综述和相邻清单：有用的上下文，但本身不都是 agent。

### 金融大模型与相关模型

- [FinGPT](https://github.com/AI4Finance-Foundation/FinGPT) - AI4Finance 的开源金融大模型系列。
- [FinRL](https://github.com/AI4Finance-Foundation/FinRL) - 金融强化学习库与教程。
- [Fin-R1](https://github.com/SUFE-AIFLM-Lab/Fin-R1) - 🇨🇳 金融推理大模型 Fin-R1。
- [Kronos](https://github.com/shiyu-coder/Kronos) - 面向金融市场的基础模型。
- [finBERT](https://github.com/ProsusAI/finBERT) - 经典的金融情感分析 BERT。
- [XuanYuan](https://github.com/Duxiaoman-DI/XuanYuan) - 🇨🇳 中文金融大模型「轩辕」。
- [qwen-dianjin](https://github.com/aliyun/qwen-dianjin) - 🇨🇳 阿里云通义点金金融大模型。

### 综述与论文清单

- [Agentic_FinTech_Survey](https://github.com/agentic-fintech/Agentic_FinTech_Survey) - 金融 / 金融科技中的 AI agent 综述。
- [fin_survey](https://github.com/F1y1113/fin_survey) - EMNLP 2025：金融领域 LLM agent 综述材料。
- [Awesome-LLM-Quantitative-Trading-Papers](https://github.com/Tom-roujiang/Awesome-LLM-Quantitative-Trading-Papers) - LLM 量化交易、基准与竞技场相关论文清单。
- [LLMs-in-Finance](https://github.com/hananedupouy/LLMs-in-Finance) - 金融领域 LLM 与 agent 的 notebook 与资料。

### 相关 awesome 清单

- [awesome-trading-agents](https://github.com/LLMQuant/awesome-trading-agents) - 交易向 agents / MCP / skills 清单（与本仓库互补）。
- [awesome-ai-in-finance](https://github.com/georgezouq/awesome-ai-in-finance) - 长期维护的 AI × 金融清单（经典量化/ML + 较新的 agent 层）。
- [awesome-finance-mcp](https://github.com/BlockRunAI/awesome-finance-mcp) - 按资产类别整理的金融 MCP 与 Skills 目录。
- [Awesome_AI4Finance](https://github.com/AI4Finance-Foundation/Awesome_AI4Finance) - AI4Finance 生态 awesome 清单。
- [awesome-quant](https://github.com/wilsonfreitas/awesome-quant) - 经典量化金融库与资源清单。
- [thuquant/awesome-quant](https://github.com/thuquant/awesome-quant) - 🇨🇳 中文 awesome-quant。
- [awesome-systematic-trading](https://github.com/paperswithbacktest/awesome-systematic-trading) - 系统化交易论文与代码。
- [Awesome-Prediction-Market-Tools](https://github.com/aarora4/Awesome-Prediction-Market-Tools) - 预测市场工具与基础设施。
- [Introduction-to-Quantitative-Finance](https://github.com/Barca0412/Introduction-to-Quantitative-Finance) - 🇨🇳 中文量化入门，带 AI+金融 arXiv Radar。
- [Awesome-finance-skills](https://github.com/RKiding/Awesome-finance-skills) - 🇨🇳 免费金融 Agent Skills 合集（中英）。
- [quantskills](https://github.com/quantskills/quantskills) - 🇨🇳 开源量化 Skill 与 Agent 的全景导航，从数据到风控监控。
- [Finance-LLMs](https://github.com/kennethleungty/Finance-LLMs) - 金融服务中真实 LLM 与 agent 用例汇编。
- [Awesome-FinLLMs](https://github.com/DataArcTech/Awesome-FinLLMs) - 金融大模型论文、模型与数据集清单。
- [awesome-finance-ai-tools](https://github.com/tradingaihub/awesome-finance-ai-tools) - 每周复核的金融 MCP 服务器、agent skills 与 API 清单。
- [awesome-quant-competitions](https://github.com/KonstantinRogozhkin/awesome-quant-competitions) - 官方来源的量化交易竞赛、金融机器学习基准、预测锦标赛、学生 Fellowship、面试备考与量化岗位目录。
- [aiquantnav-guides](https://github.com/tomyin1314/aiquantnav-guides) - 🇨🇳 中英双语开源量化与 AI 金融指南（回测框架维护状态、A 股与全球行情接口、组合优化与金融 LLM Agent 对比），配套每日跟踪 GitHub 活跃度的开源量化目录。

## 贡献

欢迎贡献。请先阅读 [贡献指南](CONTRIBUTING.md)。变更记录见 [changelog](CHANGELOG.md)。

欢迎提交项目！如果这份清单对你有帮助，提交前也欢迎点个 Star 支持一下 ⭐

## 备注

仅供学习研究，不构成投资建议。

以 [CC0 1.0 Universal](LICENSE) 发布。

由 [Ao Wang](https://aowang.ai)（王奥）维护。
