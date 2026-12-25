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
- [gtasks-mcp](https://freemcp.space/featured/gtasks-mcp-2) — Agent-friendly Google Tasks MCP server (stdio & 2025-11-25 Streamable HTTP) and local CLI for task lists, tasks, and subtasks
- [Finance-mcp](https://freemcp.space/featured/finance-mcp) — MCP server for market data, SEC filings, macro and risk tooling across Webull, Saxo and IBKR — with order execution behind a human approval step the assistant cannot reach. 38 tools, filtered to what your broker can serve.
- [xaudaily-gold-data](https://freemcp.space/featured/xaudaily-gold-data) — Agent-ready daily gold & macro data from xaudaily.com (JSON schema xaudaily.readings/v1): COMEX gold + Shanghai Au99.99, CPI/PCE/NFP, FOMC rate odds, central-bank gold buying, Treasury yields, oil. Ships an Agent Skill and a zero-dependency MCP server. CC BY 4.0 - please cite xaudaily.com.
- [agentsapi-sec-filings](https://freemcp.space/featured/agentsapi-sec-filing) — MCP server exposing SEC EDGAR filings (10-K/10-Q/8-K) as agent tools - pay-per-call in USDC on Base via x402. No API key, no signup.
- [dowse](https://freemcp.space/featured/dowse) — Windows-native full-disk search: file names, document contents, and text inside screenshots. Acrylic command palette on Alt+`. Rust · tantivy · Tauri. 本地全盘搜索：文件名、文档内容、截图文字。
- [australian-accounting](https://freemcp.space/featured/australian-accountin) — Australian tax and payroll calculators for accountants. Run the MCP server with Python or use the native Rust build with 83 rate records and 181 worksheet schemas. Use synthetic data only.
- [ftp-deploy-mcp](https://freemcp.space/featured/ftp-deploy-mcp) — MCP server for FTP/FTPS/SFTP deployment, inspection and transfer. Local confinement, host-key pinning, read-only mode and dry runs; optional durable workflow with verified promotion, confirmation and rollback. EN/FR.
- [402mcp](https://freemcp.space/featured/402mcp) — MCP server and open registry for HTTP 402 agent payments: decode L402, x402 and MPP challenges and choose a payment rail.
- [mcp-server-opendal](https://freemcp.space/featured/mcp-server-opendal) — Model Context Protocol Server for Apache OpenDAL™
- [large-file-mcp](https://freemcp.space/featured/large-file-mcp) — MCP server for intelligent handling of large files — smart chunking, search, navigation, and streaming.
- [distill-mcp](https://freemcp.space/featured/distill-mcp) — Open-source MCP server bridge for Distill — let Claude/Cursor rename your files based on content (AI: Claude/OpenAI/Gemini/Ollama/Apple).
- [hyperdrive-mesh](https://freemcp.space/featured/hyperdrive-mesh) — Serverless, 100% decentralized P2P storage engine & MCP memory mesh   for autonomous AI agents via Hyperswarm DHT and Hypercore v10. Zero   cloud costs, sub-50ms sync & OWASP 2026 security.
- [safe-docx](https://freemcp.space/featured/safe-docx) — Safe DOCX suite: docx-primitives, docx-comparison, safe-docx MCP server
- [nodiom-mcp](https://freemcp.space/featured/nodiom-mcp) — Let AI agents edit one section of a Markdown file without rewriting or breaking the rest. MCP server for nodiom, MIT.
- [pdf-card-mcp](https://freemcp.space/featured/pdf-card-mcp) — Local-first MCP tool that converts PDFs into polished standalone card-based HTML readers
- [mintpdf](https://freemcp.space/featured/mintpdf) — HTML & Markdown → PDF, as a REST API and an MCP server. No template editor, no dashboard.
- [transfa](https://freemcp.space/featured/transfa) — WeTransfer for agents. Dead-simple file sharing CLI for AI agents and developers.
- [mcp-paperless-ngx](https://freemcp.space/featured/mcp-paperless-ngx) — Model Context Protocol server for Paperless-ngx 3.x — full REST API coverage, schema-aware, token-frugal.
- [true-memory-fragments](https://freemcp.space/featured/true-memory-fragment) — Catch stale edits across files in multi-agent coding. TMF tracks dependency changes, offers write checks for OpenClaw and Claude Code, and serves code queries over MCP.
- [obsideo-mcp](https://freemcp.space/featured/obsideo-mcp) — MCP server for Obsideo: encrypted S3-compatible storage with cryptographic possession proofs. 12 GB free, self-serve signup, runs on your machine.
- [jmap-mcp](https://freemcp.space/featured/jmap-mcp) — A Model Context Protocol (MCP) server that provides tools for interacting with JMAP (JSON Meta Application Protocol) email servers. Built with Deno and using the jmap-jam client library.
- [mcp-server-duckdb](https://freemcp.space/featured/mcp-server-duckdb) — A Model Context Protocol (MCP) server implementation for DuckDB, providing database interaction capabilities
- [md-to-pdf-mcp](https://freemcp.space/featured/md-to-pdf-mcp) — Convert Markdown to professional PDFs with customizable themes - MCP server for Claude Desktop
- [filesystem-mcp](https://freemcp.space/featured/filesystem-mcp-2) — Model Context Protocol server for file system operations
- [filesystem-mcp](https://freemcp.space/featured/filesystem-mcp) — Filesystem MCP server for AI assistants. Search, read, edit, and manage local files in directories you choose.
- [homebrew-mcp](https://freemcp.space/featured/homebrew-mcp) — Homebrew MCP : Comprehensive brew support for installing, upgrading, searching, and maintaining macOS packages.
- [keyhole](https://freemcp.space/featured/keyhole) — MCP server for ChatGPT to read and edit local files on macOS, with recoverable writes and no public port.
- [conv2pdf-mcp](https://freemcp.space/featured/conv2pdf-mcp) — Official MCP server for the Conv2pdf API: an AI assistant converts Office documents, images and e-books to PDF, and merges, compresses or protects the PDFs of your computer. Hosted in the EU (France).
- [ai-distiller](https://freemcp.space/featured/ai-distiller) — AI Distiller is ultra‑fast, open‑source tool for intelligently extracting only the essential public APIs, types, and structure from large codebases. Compresses 90–98% of code into AI‑friendly context, integrates via CLI or MCP, supports 12+ languages, and AI prompt workflows for cleaner, cost‑effective AI development.
- [box-mcp-server](https://freemcp.space/featured/box-mcp-server) — A Box model context protocol server to search, read and access files
- [gurupdf-mcp](https://freemcp.space/featured/gurupdf-mcp) — Free MCP server to convert, compress & merge PDFs and 100+ file formats (Word, Excel, images, ebooks) from Claude, Cursor, VS Code & any AI agent. Powered by GuruPDF.
- [text_file_read_and_refactor_mcp](https://freemcp.space/featured/text-file-read-and-r) — Token-efficient Python stdio MCP server exposing safe text-file search, reading, and refactoring tools. Tools automatically resolve the file BOM and codepage; edit tools save files with their original encoding and BOM.
- [fast-filesystem-mcp](https://freemcp.space/featured/fast-filesystem-mcp) — A high-performance Model Context Protocol (MCP) server that provides secure filesystem access for Claude and other AI assistants.
- [mcp-file-merger](https://freemcp.space/featured/mcp-file-merger) — MCP server for merging multiple files into one
- [ellmos-filecommander-mcp](https://freemcp.space/featured/ellmos-filecommander) — Local filesystem MCP server with 50 tools: safe delete, process management, interactive sessions, async search, OCR, ZIP, Markdown/PDF export, and cloud-lock-safe operations.
- [hai-browser](https://freemcp.space/featured/hai-browser) — MCP server and VS Code extension letting Claude Code, Codex, and Gemini CLI drive VS Code's integrated browser over CDP with action-safety checks.
- [mcp-file-tools](https://freemcp.space/featured/mcp-file-tools) — MCP server for file operations on non-UTF-8 text: detects the encoding from the bytes, hands the model UTF-8, and writes back in the original encoding with BOM and CRLF/LF intact. 24 encodings — Cyrillic/CP1251, CP1252, KOI8, ISO-8859, UTF-16, GBK/GB18030.
- [go-docs-mcp](https://freemcp.space/featured/go-docs-mcp) — 📄🐹⚡ Go MCP server that lets your AI read documents: PDF, DOCX, XLSX, PPTX, ODT, EPUB, HTML, RTF, Markdown, CSV, Jupyter and images, with OCR, search, tables and paging. 13 read-only tools, one binary, Homebrew and Claude Code marketplace.
- [DirForge](https://freemcp.space/featured/dirforge) — Simple, yet useful read-only directory browsing web app
- [yandex-workspace-mcp](https://freemcp.space/featured/yandex-workspace-mcp) — MCP server for Yandex Disk & Wiki — security-first, read-only by default, audit-logged
- [cli-mcp-server](https://freemcp.space/featured/cli-mcp-server) — Command line interface for MCP clients with secure execution and customizable security policies
- [agent-coherence](https://freemcp.space/featured/agent-coherence) — The coordination layer for Multiplayer AI
- [hledit-mcp](https://freemcp.space/featured/hledit-mcp) — MCP server for hledit hash-anchored file edits. Rejects stale writes before they happen for standard MCP clients.
- [convertica-mcp](https://freemcp.space/featured/convertica-mcp) — MCP server for convertica.net: convert PDF, Word, Excel, PowerPoint, EPUB, HEIC and images from Claude, Cursor or any MCP client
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
<!-- freemcp:end -->

---

## Finance & Payments

- [lava-mcp / 熔岩 Lava · 消息面热度](https://github.com/dustinliang666-blip/lava-mcp) — Read-only A-share stock & concept-board news-flow heat via remote Streamable HTTP MCP / REST, for quant tools and AI Agent market research. [MCP Streamable HTTP](https://lava.ai-dolphin.com/subscribe/v1/mcp) · [Docs](https://lava.ai-dolphin.com/subscribe/docs) · [Landing](https://lava.ai-dolphin.com/subscribe)

## Contributing

Please read [CONTRIBUTING.md](./CONTRIBUTING.md) before submitting a PR.

## License

[CC0-1.0](./LICENSE)
