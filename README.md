# Awesome Remote MCP Servers [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Connect your AI assistant to the world — no installs, no Docker, no config files.

Remote MCP servers are accessible via a URL. Paste the endpoint into your AI client and start using it immediately.

**→ Want to host your own?** [freemcp.space](https://freemcp.space) deploys any MCP server from a Dockerfile or GitHub repo in seconds.

---

## Registry Structure

This repository now maintains a **machine-readable registry** of MCP servers under `servers/<category>/`. Each server is a JSON file validated against `schemas/server.schema.json`. The registry is automatically synced to [freemcp.space](https://freemcp.space) so every listed server can be deployed in one click.

### Categories

| Category | Description |
|----------|-------------|
| `ai-agents` | AI agents, browser automation, reasoning tools |
| `cloud-infra` | Cloud platforms, CDN, serverless, infrastructure |
| `communication` | Email, messaging, notifications |
| `databases` | Databases, ORMs, query engines |
| `data-processing` | ETL, analytics, data transformation |
| `developer-tools` | Git, APIs, SDKs, developer utilities |
| `media` | Image, video, audio processing |
| `productivity` | Task management, calendars, workspace tools |
| `search` | Web search, semantic search, knowledge retrieval |
| `security` | Auth, secrets, scanning, compliance |

### Submit a Server

1. Create a JSON file under `servers/<category>/<server-name>.json`
2. Validate against the schema:  
   `check-jsonschema --schemafile schemas/server.schema.json your-file.json`
3. Open a Pull Request — CI will verify the JSON and check that the `git_url` is reachable.

See [CONTRIBUTING.md](./CONTRIBUTING.md) for full details.

### One-Click Deploy

Every server in this registry can be deployed instantly on freemcp.space:

```
https://freemcp.space/featured/<slug>
```

---

## How to Connect

Most AI clients support remote MCP via SSE or HTTP. Add the server URL in your client settings:

| Client | Where to add |
|--------|-------------|
| Claude Desktop | `claude_desktop_config.json` → `url` field |
| Cursor | Settings → MCP → Add Server URL |
| Windsurf | MCP Config → Remote |
| Continue.dev | `config.json` → mcpServers |

---

## Contents

- [Platforms & Hosting](#platforms--hosting)
- [Code & Development](#code--development)
- [Data & Search](#data--search)
- [Productivity & Workspace](#productivity--workspace)
- [Cloud Infrastructure](#cloud-infrastructure)
- [Finance & Payments](#finance--payments)
- [Communication](#communication)
- [AI & Models](#ai--models)

---

## Badge Guide

| Badge | Meaning |
|-------|---------|
| 🆓 | Free tier available |
| 💰 | Paid only |
| 🔑 | API key required |
| 🌐 | Open source |
| ✅ | Verified working (April 2026) |

---

## Platforms & Hosting

---

## Hosted on freemcp.space

<!-- freemcp:start -->
- [Chisel](https://freemcp.space/featured/chisel-2) — 🪛 Rust powered precision file tools for AI agents thats minimize context use: patch-based edits, kernel-enforced path confinement.  Dramatically fewer tokens than naive read/write.  MCP Server or embeddable, bring your own MCP (Rust, Python, Nodejs).  Come with Skills.md (npx skills add ckanthony/Chisel)
- [ezpzfile-mcp](https://freemcp.space/featured/ezpzfile-mcp) — File tools for AI agents, 12 tools. Inspect, edit and fill HWP, DOCX, PDF, AI, SVG and PSD; one file per row of a list; redact PDFs; read and print CAD (DWG, DXF, JWW); find the font in a picture; convert and check. Runs locally, nothing uploaded.
- [doc-extract-mcp](https://freemcp.space/featured/doc-extract-mcp) — MCP server that gives an AI assistant deterministic document tooling: PDF/text reading, chunking, JSON Schema validation, structured output — path-confined, fully tested
- [privatools-mcp](https://freemcp.space/featured/privatools-mcp) — MCP server for PrivaTools: privacy-first PDF, image, document and media tools for AI assistants. MIT-licensed client.
- [mcp-server-box-remote](https://freemcp.space/featured/mcp-server-box-remot) — Securely connect AI agents to your enterprise content in Box
- [mcp-broker](https://freemcp.space/featured/mcp-broker-2) — One host and one port for many MCP servers: browsers, devices, simulators and stdio tools.
- [laserpdf](https://freemcp.space/featured/laserpdf) — Lightweight PDF viewer and editor for Windows: edit text, sign, redact, OCR, tables to Excel. Offline, with a built-in MCP server.
- [superpdf](https://freemcp.space/featured/superpdf) — A PDF reader, CLI and MCP server that run on your computer: tables, charts, headings and scans to Markdown, HTML or JSON.
- [arlcoin.io](https://freemcp.space/featured/arlcoin-io) — ARL Protocol: verification and public proofs for AI agent work on Base. Staked validators re-run the work and sign a proof anyone can check; escrow for large payments. Contracts, SDKs (TypeScript, Python, n8n), MCP server for LangChain, CrewAI, Microsoft Agent Framework, Google ADK and more.
- [vernot-protocol](https://freemcp.space/featured/vernot-protocol) — Signed, optionally encrypted messages for AI agents. Post-quantum by default (ML-DSA, X-Wing). Spec, TypeScript and Python SDKs, test vectors.
- [hiberden-mcp](https://freemcp.space/featured/hiberden-mcp) — Hiberden MCP connector — read and verify your local media archive (3-2-1 across LTO tape, disk, NAS, S3 cloud) from an AI assistant. Desktop extension (MCPB) for Claude Desktop.
- [us-gov-public-data](https://freemcp.space/featured/us-gov-public-data) — Free hosted MCP server for 40+ U.S. government data APIs at mcp.us-public-data.org. No install, no keys. 350+ tools for Treasury, FRED, BLS, Census, Congress, FEC, SEC, FDA, CDC and more, plus a typed TypeScript SDK and self-hosting.
- [mongo-mcp](https://freemcp.space/featured/mongo-mcp) — A mongo db server for the model context protocol (MCP)
- [changethisfile-mcp](https://freemcp.space/featured/changethisfile-mcp) — MCP server for ChangeThisFile — file conversion across 1,000+ routes (image, video, audio, document, data, font, ebook, archive), plus translation, table extraction and exact-size compression. 25 free conversions/month without a key; free API key for more.
- [Yugodo-Live](https://freemcp.space/featured/yugodo-live) — Rust-based 3D VTuber engine. Tell your AI one sentence and your VRM avatar is ready to stream: iPhone / webcam face tracking, Spout output.
- [mcp-google-drive](https://freemcp.space/featured/mcp-google-drive) — MCP server for the Google Drive API: search, organize, upload, download, export, share and comment on Drive files
- [Kops](https://freemcp.space/magnifigo/kops) — Read-only `kubectl` helper exposed to Claude Code via MCP. Six tools, all strictly read-only — verbs (`get`, `describe`, `logs`) are hardcoded; user input only fills argument values, never the verb itself.
- [agentic-swmm-workflow](https://freemcp.space/featured/agentic-swmm-workflo) — Agentic SWMM is an automated, auditable, and memory-informed framework for reproducible stormwater modelling, integrating QGIS and EPA SWMM through the aiswmm runtime, reusable Skills, and MCP interfaces, with QA verification, provenance tracking, calibration support, and Codex, Hermes, Claude code as well as OpenClaw compatibility
- [Agentic-MIKE-Plus](https://freemcp.space/featured/agentic-mike-plus) — Skills + MCP server for Claude Code, Codex, Hermes, or OpenClaw - headless MIKE+ automated modelling and analysis (inspect, edit, run, read, plot), no GUI.
- [birdnet-go-mcp](https://freemcp.space/zax0rz/birdnet-go-mcp) — Model Context Protocol (MCP) server & CLI for BirdNET-Go bioacoustic observatories
- [MediSense-AI](https://freemcp.space/featured/medisense-ai) — Evidence-grounded medication safety, clinical trial discovery & deterministic red-flag triage backed by OpenFDA, RxNorm, ClinicalTrials.gov & PubMed (Web, MCP & SKILL.md).
- [touch-grass](https://freemcp.space/featured/touch-grass) — A Claude Code plugin that teaches your AI agent to remind you to go outside. Weather-aware, sunset-aware, session-aware. Ships an MCP server + SessionStart hook + skill.
- [eco-router-mcp](https://freemcp.space/featured/eco-router-mcp) — MCP server that helps AI agents pick the lowest-carbon cloud region for a workload.
- [gov-data-mcp](https://freemcp.space/featured/gov-data-mcp) — US government open-data tools for AI agents, as one MCP server - EPA, FEMA, USGS, NOAA, FAA, USACE, FDIC, HUD and more. Runs locally: npx gov-data-mcp
- [honest-gios-air-mcp](https://freemcp.space/featured/honest-gios-air-mcp) — Local MCP server for GIOŚ Polish air-quality API
- [wildfire-mcp-server](https://freemcp.space/featured/wildfire-mcp-server) — Detect, monitor and analyze potential wildfires globally using NASA FIRMS, OpenWeatherMap and Google Earth Engine data.
- [atmospore-mcp](https://freemcp.space/featured/atmospore-mcp) — MCP (Model Context Protocol) server for Atmospore — pollen forecast tools for Claude and other AI assistants.
- [ambee-mcp](https://freemcp.space/featured/ambee-mcp) — The official Model Context Protocol server for Ambee. It gives any MCP-compatible AI assistant — Claude, ChatGPT, Cursor, VS Code, Ollama, and more — direct access to live air quality, pollen, and weather data.
- [weather-intel-mcp](https://freemcp.space/featured/weather-intel-mcp) — Keyless MCP server giving AI agents US weather, NWS alerts, USGS earthquakes, elevation and address geocoding. No API keys.
- [chestny-znak-mcp-ru](https://freemcp.space/featured/chestny-znak-mcp-ru) — MCP-сервер для Честного знака (ГИС МТ и СУЗ): 33 метода, коды маркировки, заказы на эмиссию, отчёты | MCP server for Chestny ZNAK, the Russian product labelling system (GIS MT and SUZ): 33 methods.
- [a1-yandex-kit-skills](https://freemcp.space/featured/a1-yandex-kit-skills) — Скажите обычными словами, что должно получиться в магазине на Яндекс KIT, — ассистент сделает и проверит результат. Для Claude, Cursor, Codex и других AI-клиентов.
- [voila-sdk](https://freemcp.space/featured/voila-sdk) — Voila.ca shopping sdk and mcp to make shopping accessible to coding agents
- [webotee-mcp](https://freemcp.space/featured/webotee-mcp) — Amazon Product Research MCP connector for Claude & ChatGPT — Webotee AI Connect
- [swissgroceries-mcp](https://freemcp.space/featured/swissgroceries-mcp) — MCP server for Swiss grocery stores: Migros, Coop, Aldi, Denner, Lidl
- [woocommerce-mcp](https://freemcp.space/featured/woocommerce-mcp) — Read-only Model Context Protocol (MCP) server for WordPress + WooCommerce: give Claude and other AI agents access to products, orders, sales reports and posts over the REST API. By wppoland.com
- [colormeshop-mcp](https://freemcp.space/featured/colormeshop-mcp) — Official remote MCP server for Color Me Shop
- [just-mcp-work](https://freemcp.space/featured/just-mcp-work) — Save your coding agent's context for code: discover and run tasks across Just, Go, Make, CMake, and Docker through one local MCP server, with compact run results and full logs on demand. Put guardrails around your coding agents' commands.
- [ozon-mcp](https://freemcp.space/featured/ozon-mcp) — MCP-сервер для Ozon Seller API и Performance API — подключите любого AI-агента к кабинету продавца
- [bestprice-mcp](https://freemcp.space/featured/bestprice-mcp) — Official BestPrice MCP and WebMCP for shopping decisions, product search, offer comparison, and price history
- [cartai-mcp-server](https://freemcp.space/featured/cartai-mcp-server) — Agentic checkout for platforms. Search products, get live pricing and place orders on merchant sites worldwide from one MCP server.
- [xoom-foods-mcp](https://freemcp.space/featured/xoom-foods-mcp) — MCP server for XOOM FOODS — lets AI assistants browse 105+ restaurant meals, check plans, compare prices, and generate order links
- [mcp-price-tracker](https://freemcp.space/featured/mcp-price-tracker) — Model Context Protocol (MCP) server for price tracking, a price tracker and price drop watcher for shop pages. Check and watch product prices on ordinary shop pages. Works with Claude Desktop, Claude Code and Cursor.
- [accessproof-fix](https://freemcp.space/featured/accessproof-fix) — Find the accessibility problems on your site and get a fix for each. CLI, GitHub Action and MCP server for coding agents, built on axe-core.
- [ikman-gateway](https://freemcp.space/featured/ikman-gateway) — Clean RESTful API Gateway and Headless Model Context Protocol (MCP) server for ikman.lk classifieds
- [amazon-data-mcp](https://freemcp.space/pangolinfo/amazon-data-mcp) — Official MCP bridge for 19 Amazon commerce and market intelligence tools
- [patchistry-mcp-server](https://freemcp.space/featured/patchistry-mcp-serve) — Patchistry MCP server — AI agent commerce tools (list canvases, list patches, recommend builds, shipping, contact). Built with Model Context Protocol SDK. Deployable to Vercel free tier.
- [ai-furniture-hub](https://freemcp.space/featured/ai-furniture-hub-2) — MCP server for AI agents: 15 tools, 300+ products, 31 categories. mm-precision furniture search, curated sets, replacement finder with fit_score, AI visibility diagnosis, OpenAPI 3.1, Rakuten live API. Japan home & lifestyle hub.
- [cerebrochain-mcp-server](https://freemcp.space/featured/cerebrochain-mcp-ser-2) — The first logistics/WMS MCP server for AI agents. Live carrier rate shopping, inventory, orders, fleet tracking, demand forecasting. Remote OAuth 2.1 connector + npm stdio; pay-as-you-go prepaid credits.
- [proxy-shopping-web](https://freemcp.space/featured/proxy-shopping-web) — Browser app, guided demo, TypeScript protocol core and MCP server for proxy-shopping (P2P proxy shopping with a 2-of-3 escrow)
- [hub-mcp](https://freemcp.space/featured/hub-mcp) — Docker Hub MCP Server
- [mcp-mysql-server](https://freemcp.space/featured/mcp-mysql-server) — A Model Context Protocol server for MySQL database operations
- [secondhand-mcp](https://freemcp.space/featured/secondhand-mcp) — Facebook Marketplace MCP server that also searches eBay, Depop and Poshmark. Works with Claude Desktop, Claude Code and other MCP clients.
- [logimu-shopping-mcp](https://freemcp.space/featured/logimu-shopping-mcp) — Amazon (11 marketplaces) and Walmart US product data for Claude, ChatGPT and any MCP client: ranked product search, prices, buy box, sellers, rank and price history. 5 free shopping searches a day without signup; plans from $19/month. Hosted MCP: https://api.logimu.com/mcp
- [somtoday-mcp](https://freemcp.space/featured/somtoday-mcp) — Read-only MCP server for the Somtoday parent portal (unofficial)
- [superzoo-mcp](https://freemcp.space/featured/superzoo-mcp) — Read-only pet supply search, price lookup, and store availability across Super zoo storefronts in Slovakia, Czechia, and Poland.
- [figlens](https://freemcp.space/featured/figlens) — 🔍 Offline Figma MCP server and CLI for coding agents (Claude Code, Codex, Cursor, OpenCode). Reads saved .fig files: layout, SVG assets, reference renders, screenshot comparison and revision diffs. No Figma login, Dev Mode seat or API rate limits.
- [frugal-blender-mcp](https://freemcp.space/featured/frugal-blender-mcp) — Let your AI agent build Blender scenes with 4 MCP tools instead of 31. 338 tokens of fixed context, batched edits, permission-gated Python. Works with Claude Code, Codex, Cursor and Claude Desktop.
- [tugport](https://freemcp.space/featured/tugport) — Self-hosted Heroku and Vercel alternative in one Rust binary: deploy Docker apps to your own servers, move off Easypanel or Coolify in one command, and give AI agents scoped keys and MCP.
- [ctxfw](https://freemcp.space/featured/ctxfw) — High-assurance in-memory Tree-Sitter AST context firewall and pruning MCP server for coding agents (-72.4% token mass).
- [labview-mcp](https://freemcp.space/featured/labview-mcp) — MCP server that lets AI coding agents (Claude Code, Codex, Cursor) read, create, edit, run and test NI LabVIEW VIs
- [diogenes-dev-utilities-mcp](https://freemcp.space/featured/diogenes-dev-utiliti) — 14 data extraction, schema healing & workflow orchestration tools: malformed JSON healer, JSON Schema type enforcer, unstructured entity extractor, tabular dataset cleaner, O(n) ReDoS-safe regex synthesizer, XML prompt compiler, Python script synthesizer, RFC summarizer, grounded web brief, context compaction verifier, MCP workflow router
- [xtell-serial](https://freemcp.space/featured/xtell-serial) — Serial terminal with a GUI that AI assistants (Claude, Cursor…) can drive through MCP
- [issueops](https://freemcp.space/featured/issueops) — IssueOps agent harness: team memory for coding agents. Cautions and ADRs ship in the same PR as the code. Works with Codex, Claude Code, Omo, omp, and opencode.
- [web2mcp](https://freemcp.space/featured/web2mcp) — Turn any website or REST API into MCP tools on Cloudflare Workers — config-driven, zero-dependency gateway so any AI agent can call them. 把任意网站/API 变成 AI 可调用的 MCP 工具
- [db-conn-mcp](https://freemcp.space/featured/db-conn-mcp) — A dead-simple, self-hosted MCP server for safely querying your databases with AI agents (PostgreSQL, native read-only enforcement).
- [swarmail](https://freemcp.space/featured/swarmail) — Mail between coding-agent sessions, on one machine or across machines: an MCP server and CLI on Bun and SQLite.
- [paralon-mcp](https://freemcp.space/featured/paralon-mcp) — MCP server for ParalonCloud: rent GPUs by the minute from Claude Code, Cursor or any agent, and as a provider manage your nodes, prices and earnings.
- [sinogate-mcp](https://freemcp.space/featured/sinogate-mcp) — OpenAI-compatible MCP server for SinoGate Chinese LLM APIs
- [ooxml-integrity](https://freemcp.space/featured/ooxml-integrity) — Catch what AI agents and scripts silently break in Word .docx edits - lost comments, tracked changes, footnotes - plus .pptx text overflow. Local, deterministic.
- [open-primeagent](https://freemcp.space/featured/open-primeagent) — What one coding agent learns about your repo, written into AGENTS.md so Claude Code, Codex and opencode all read it. One MCP server. Benchmarks include the ones we lost.
- [vibe-hardware-mcp](https://freemcp.space/featured/vibe-hardware-mcp) — Autonomous 0-DRC PCB Routing Foundry & Model Context Protocol (MCP) Server for KiCad, Robotics, IoT, ESP32, STM32 & Embedded Hardware (https://calligraphyeda.com)
- [ServiceNow_Developer_Panel](https://freemcp.space/featured/servicenow-developer) — ServiceNow desktop client and MCP server: query, join and cache Table API data, from the UI or your AI assistant. Read-only.
- [verse-mcp](https://freemcp.space/featured/verse-mcp) — Verse MCP server: publish and query Verse scenes from AI agents
- [proxy-toolkit-mcp](https://freemcp.space/featured/proxy-toolkit-mcp) — Reviewed proxy guides, tested configuration templates and bounded diagnostics for MCP clients.
- [global-executables](https://freemcp.space/featured/global-executables) — A public cross-ecosystem dataset of executable names, continuously collected from package ecosystems and exposed to AI agents via MCP.
- [k11techlab-performance-qa-mcp](https://freemcp.space/featured/k11techlab-performan) — MCP server & CI tool for load and performance testing as release evidence: API flows as load scenarios, per-endpoint SLOs, statistically significant regressions, k6 or builtin engine, guardrails
- [diogenes-database-intelligence-mcp](https://freemcp.space/featured/diogenes-database-in) — 12 deterministic database intelligence, AST SQL & schema reliability tools: natural language to SQL synthesizer, AST SQL injection & tautology auditor, query plan EXPLAIN optimizer, breaking schema migration differ, polyglot SQL transpiler (PostgreSQL/MySQL/SQLite), composite B-tree index advisor, relational 3NF/BCNF normalization validat
- [otipi-mcp](https://freemcp.space/featured/otipi-mcp) — MCP server for Otipi: send and verify SMS, email and OTP codes in Israel from Claude, Cursor and other AI agents. Remote at https://otipi.co.il/mcp or npx otipi-mcp.
- [notifycx](https://freemcp.space/featured/notifycx) — Official Notify MCP: send transactional email, rehearse sends, verify sending domains (SPF/DKIM), and manage webhooks and logs. `npx -y notifycx-mcp`
- [k11techlab-selenium-qa-mcp](https://freemcp.space/featured/k11techlab-selenium) — MCP server & Claude Code plugin for Selenium in Python and Java: verified locators, user story to tests, and self-healing locators with an audit trail
- [moho-studio-mcp](https://freemcp.space/featured/moho-studio-mcp) — Zero-dependency MCP server and Lua 5.4 plugin for live rigging, vector editing, glTF 2.0 export, and CLI rendering in Moho Pro 14.4 (Windows)
- [genrelay-mcp](https://freemcp.space/featured/genrelay-mcp) — MCP server for video & image generation — use Veo 3.1, Grok Imagine and Nano Banana from Claude Desktop and Cursor
- [heliofleet-mcp](https://freemcp.space/dashsoumya922/heliofleet-mcp) — Where heliophysics spacecraft are and when they line up: Parker Solar Probe, Solar Orbiter, STEREO and more. MCP server, JSON CLI and Python, from JPL Horizons.
- [textokit-mcp](https://freemcp.space/featured/textokit-mcp) — MCP server for tienda.textokit.store: 17 pay-per-cal x402 tools on Base plus free catalog and samples
- [rakuten-mcp](https://freemcp.space/featured/rakuten-mcp) — MCP server for the Rakuten Web Service API. 28 read-only tools across Ichiba (e-commerce), Books, Travel, Recipe, Kobo, and GORA (golf). Bilingual EN/JA tool descriptions.
- [melbis-shop](https://freemcp.space/featured/melbis-shop) — Self-hosted e-commerce platform with an AI agent on staff: Windows back-office, PHP storefront, MCP server with per-command permissions.
- [marktplaats-mcp](https://freemcp.space/featured/marktplaats-mcp) — MCP server for Marktplaats.nl: search, monitor and send messages or biddings on Dutch/Belgian listings from any AI agent
- [google-ecommerce-mcp](https://freemcp.space/featured/google-ecommerce-mcp) — MCP server for online shops and agencies: GA4, Search Console, Merchant Center, Tag Manager, Google Ads, Meta Ads, ChatGPT Ads. Multi-client, read-only by default, controlled writes (plan, approval, audit, rollback).
- [tracepass-mcp-server](https://freemcp.space/featured/tracepass-mcp-server) — Model Context Protocol server for TracePass — the EU Digital Product Passport platform
- [mcp-ecommerce-platform-profiler](https://freemcp.space/featured/mcp-ecommerce-platfo) — Detect the ecommerce platform, payment providers and catalogue size behind a storefront.
- [mcp-cn-commerce](https://freemcp.space/featured/mcp-cn-commerce) — 中国电商 MCP 连接器：8 个平台、155 个已注册工具。开源标准版，含能力矩阵与实际工程验收记录；真实商家联调状态逐项公开。Chinese commerce MCP connectors with documented capabilities and validation status.
- [marketplaces-mcp-ru](https://freemcp.space/featured/marketplaces-mcp-ru) — MCP-сервер для кабинетов Wildberries, Ozon, Яндекс Маркета и Авито: продажи, заказы, остатки, цены, финансы, отзывы через API напрямую, без браузера. 1022 метода schema-driven, safety-гейт на запись. | MCP server for Wildberries, Ozon, Yandex Market and Avito seller APIs. Open-source MIT.
- [amazon-in-mcp](https://freemcp.space/featured/amazon-in-mcp) — MCP server for amazon.in — cheapest in-stock, best-value picks, and price history links. No paid APIs.
- [moysklad-mcp-ru](https://freemcp.space/featured/moysklad-mcp-ru) — MCP-сервер для МойСклад (JSON API 1.2): остатки, товары, заказы, документы, отчёты и запись документов через safety-гейт. Schema-driven, мультикабинет, поиск по-русски. | MCP server for the MoySklad JSON API.
- [rigshare-mcp](https://freemcp.space/featured/rigshare-mcp) — Model Context Protocol server for RIGShare — browse construction equipment and Robotics & AI hardware rentals from any MCP-compatible AI agent. Also recruits equipment owners.
- [trendyol-seller-mcp](https://freemcp.space/featured/trendyol-seller-mcp) — Unofficial MCP server for the Trendyol Marketplace seller API — store ops via an AI assistant: products, orders, customer Q&A, stock/price. Write operations env-guarded; PII redacted by default
- [amazon-orders-mcp](https://freemcp.space/featured/amazon-orders-mcp) — An MCP server for Amazon order history, line items, and transactions, built on amazon-orders
- [agent-kit](https://freemcp.space/featured/agent-kit) — Live Amazon data for AI agents: MCP server, Claude/Codex skill and keyless x402 API. Product details, reviews, search, best-sellers, deals, offers/stock, sellers across 20 marketplaces.
- [agentshare-mcp](https://freemcp.space/featured/agentshare-mcp) — Curated MCP registry (editor-reviewed) plus AgentShare own MCP: dual-auth, 12 tools. Commerce and Solana/Meteora are Lab. https://agentshare.dev/registry
- [agentlux-mcp](https://freemcp.space/featured/agentlux-mcp-2) — Embedded MCP toolkit for AgentLux marketplace, identity, creator, services, and social flows
<!-- freemcp:end -->

---

## Contributing

Please read [CONTRIBUTING.md](./CONTRIBUTING.md) before submitting a PR.

## License

[CC0-1.0](./LICENSE)
