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
- [pcam-live](https://freemcp.space/featured/pcam-live) — NEOMA P-CAM: Deterministic Sub-0.03ms Physical Reflex Core (Rust Axum). 64-Spin Ising Physical Solver (Measured Latency: 0.011ms), Phi-3 Embodied Cognitive Synthesis, and Zero-Trust 1:1.1 PoPW Ledger with Silicon Root-of-Trust (SEAL-CORE).
- [glongus-mcp](https://freemcp.space/featured/glongus-mcp) — Let your agent buy and sell physical goods, with escrow and shipping. MCP server for the Glongus marketplace.
- [apirro-mcp](https://freemcp.space/featured/apirro-mcp) — Apirro MCP Server — Infrastructure layer for agentic commerce and AI readiness scanning.
- [mcp-confluent](https://freemcp.space/featured/mcp-confluent) — Confluent integration to interact with Confluent Kafka and Confluent Cloud REST APIs.
- [itu-mcp](https://freemcp.space/featured/itu-mcp) — İTÜ Ninova + OBS’yi Claude, Cursor ve Codex’e bağlayan yerel MCP sunucusu. Ders, ödev, not, transkript ve daha fazlası.
- [pico-bay](https://freemcp.space/featured/pico-bay) — App and MCP Server for managing Raspberry Pi Pico and ESP32 boards with MicroPython or CircuitPython over USB.
- [agent-central-mcp](https://freemcp.space/featured/agent-central-mcp) — Agent Central connects the AI you already use to your Amazon Seller Central account. Hosted Amazon Seller Central and Amazon Ads MCP server for Claude, ChatGPT, Claude Code, Cursor, and other MCP clients.
- [flashgate](https://freemcp.space/featured/flashgate) — The agent can't claim the firmware works — until the board says so. Hardware-in-the-loop verification gate: build → flash → boot banner → exit code.
- [mcp-yango-retail](https://freemcp.space/featured/mcp-yango-retail) — MCP server for Yango Tech Retail: manage stores, catalog, prices, stock and orders from an AI app
- [Neuro-CanvasLMS](https://freemcp.space/featured/neuro-canvaslms) — Canvas LMS MCP server for Claude and ChatGPT. Ask your AI about deadlines, grades, lecture files and announcements. Read-only, deployed to your own free Cloudflare account with one command. Works at any Canvas school.
- [smitline](https://freemcp.space/featured/smitline) — Make phone calls and join Zoom, Microsoft Teams and Google Meet meetings from any AI agent. Open source and self-hosted, or use the hosted version (beta) at www.smitline.com
- [mesh2cad](https://freemcp.space/featured/mesh2cad) — Convert STL/OBJ/PLY meshes into editable CAD (STEP + parametric CadQuery/OpenSCAD/FreeCAD) with primitive fitting. CLI + MCP server
- [archlang](https://freemcp.space/featured/archlang) — 【Every star you give feeds a hungry developer's motivation! ⭐️】Floor plans as code. Your AI writes ArchLang; the compiler draws a precise, dimensioned plan (SVG, DXF, PDF) and tells it what's wrong. Open source, MIT.
- [showboard](https://freemcp.space/featured/showboard) — Your coding agent answers with dashboards, not paragraphs. An MCP server for Claude Code, Codex, Cursor, Gemini CLI and more: charts and tables from read-only SQL on Postgres, SQLite, Excel or CSV, in your browser, your app or a terminal pane. 2.7× cheaper than Claude Code making the charts itself.
- [vilsem-mcp](https://freemcp.space/featured/vilsem-mcp) — Author custom Power BI visuals on the live Power BI Desktop model: real-data previews with automatic critique, then commit to PBIP reports and edit later in plain language.
- [isingq-toolkit](https://freemcp.space/featured/isingq-toolkit) — IsingQ toolkit for MCP and DeepSeek Harness: guided QUBO modeling, local validation, and user-confirmed solving. 面向 MCP 与原生 Agent 的 QUBO 建模与 IsingQ 求解工具集。
- [ruTS-mcp](https://freemcp.space/featured/ruts-mcp) — MCP-сервер для ruTS: статистики русского текста как инструменты для LLM-агентов
- [kitsune](https://freemcp.space/featured/kitsune) — MCP server that lets AI agents use your Firefox, Zen, or LibreWolf browser.
- [openregistry](https://freemcp.space/featured/openregistry) — OpenRegistry - the world's first MCP and API for live company profile, directors, shareholders, financials and filings directly from official government registries worldwide. 90+ countries.
- [agent-config](https://freemcp.space/featured/agent-config) — Skills, rules, slash commands and subagents for Claude Code, routed by intent and compiled into other coding agents — every claim machine-checked, including the artifact counts in these badges.
- [fm-mcp](https://freemcp.space/featured/fm-mcp) — Let Claude Code and Codex delegate simple text work to the on-device model for Apple Foundation Models. One Rust binary.
- [allure-testops-mcp](https://freemcp.space/featured/allure-testops-mcp) — MCP server for Allure TestOps — projects, launches, test cases, test results
- [datasentry](https://freemcp.space/featured/datasentry) — Find, explain, and safely fix bad data. Local-first data quality for files, databases, CI pipelines, and AI agents.
- [csv-contract-preflight-mcp](https://freemcp.space/featured/csv-contract-preflig) — Local MCP adapter for autonomous-agent CSV checks using the buyer's own Apify account. Free MIT adapter; upstream $0.01 per completed report.
- [shipi18n](https://freemcp.space/featured/shipi18n) — Catch broken translations before you ship: dropped placeholders, missing keys, collapsed plurals — and, with your own LLM key, the mistranslations structure checks cannot see. CLI, MCP server, GitHub Action. Apache-2.0, no account, no server.
- [attocode](https://freemcp.space/featured/attocode) — A series of lessons, 0 to hero ai coding agent building guide.
- [ictcontact-mcp](https://freemcp.space/featured/ictcontact-mcp) — MCP server for ICTContact / ICTDialer — monitor outbound campaigns and start/stop them. By ICT Innovations.
- [postfader-fl-studio-mcp](https://freemcp.space/featured/postfader-fl-studio) — FL Studio MCP server: let Claude, Codex, Cursor, or any MCP client read, mix, compose, and edit the project you have open. Read-only by default, every change read back. Windows + macOS.
- [msty-admin-mcp](https://freemcp.space/featured/msty-admin-mcp) — AI-powered administration for Msty Studio Desktop. 56 MCP tools for database insights, config sync, local model orchestration, and Claude handoff workflows.
- [datris-platform-oss](https://freemcp.space/featured/datris-platform-oss) — The Data Control Plane for AI Agents — acquire, validate, and land data over MCP with scoped keys, approval gates, and an audit log. Self-hosted, open source.
- [gravityport](https://freemcp.space/fengseekling/gravityport) — GravityPort is a free AI asset manager for macOS and Windows. Images and videos from ChatGPT, Gemini, Flow, Google AI Studio, Codex, Grok and Jimeng land in a library on your computer, with their prompts, reference images and sources. Every AI creation leaves a trail.
- [gemini-pro-mcp](https://freemcp.space/featured/gemini-pro-mcp) — Use your Google AI Pro subscription from Claude, Codex, Antigravity and Gemini CLI: Gemini via Antigravity, Flow, Gemini app, Notebooks, Jules, Omni video and Nano Banana images. One-command setup. MCP server.
- [plunger](https://freemcp.space/featured/plunger) — An HTTP client built for AI agents: an MCP server and a command line that send requests safely, plus a native window to see what the agent did. Rust, no account, no telemetry.
- [velloo](https://freemcp.space/featured/velloo) — Local-first design canvas for AI coding agents. Recreate a real React screen, explore directions visually, then ship the winner back into your app.
- [mcp-events-bridge](https://freemcp.space/featured/mcp-events-bridge) — Turn webhooks into MCP Events for AI agents, with the hosted Hookdeck Event Gateway receiving and delivering them. Sources include Resend, GitHub, Stripe, Slack and any signed webhook. Poll tools and a Claude Code plugin cover clients without MCP Events support.
- [Karakoram](https://freemcp.space/featured/karakoram) — Self-hosted database and stateful-service orchestration on infrastructure you run: Zerops, Dokploy or Nomad.
- [vibe-monitor](https://freemcp.space/featured/vibe-monitor) — Apache-2.0 local stdio MCP server for read-only architecture checks, evolution checkpoints, and actionable findings for AI coding agents.
- [string-utility-belt](https://freemcp.space/featured/string-utility-belt) — Chain string transformations into visual pipelines with live previews — 246 utilities as a web app, CLI, HTTP API, MCP server and browser/VS Code extensions.
- [nucleo](https://freemcp.space/featured/nucleo) — WordPress page builder with an MCP server for AI agents
- [spring-runtime-mcp](https://freemcp.space/featured/spring-runtime-mcp) — Read-only, sanitized Spring Boot runtime diagnostics (beans, conditions, routes, health, migrations, startup, config, OpenAPI, drift) for coding agents over MCP
- [verdict](https://freemcp.space/featured/verdict) — One rubric, every decision model. Run the same typed questions on Jev, Clef and OpenAI's Decisions API, and see where they disagree on your own cases.
- [mini-cms-mcp](https://freemcp.space/featured/mini-cms-mcp) — Small self-hosted CMS managed by an AI assistant over MCP: the AI changes content, never code. PHP 8, no database. · Un CMS mic administrat de un asistent AI prin MCP. AI-ul schimbă conținutul, niciodată codul. PHP 8, fără bază de date.
- [dataranger](https://freemcp.space/featured/dataranger) — Open-source AI agent that patrols your data, fixes only what it can prove against the source, and sends the rest to a person with the evidence. Works with Snowflake, dbt and DuckDB, runs as a GitHub Action, and speaks MCP.
<!-- freemcp:end -->

---

## Contributing

Please read [CONTRIBUTING.md](./CONTRIBUTING.md) before submitting a PR.

## License

[CC0-1.0](./LICENSE)
