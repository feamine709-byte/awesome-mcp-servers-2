# Awesome MCP Servers ![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)

[![Website](https://img.shields.io/badge/Website-tensorblock.co-blue?logo=google-chrome&logoColor=white)](https://tensorblock.co)
[![Twitter](https://img.shields.io/twitter/follow/tensorblock_aoi?style=social)](https://twitter.com/tensorblock_aoi)
[![Discord](https://img.shields.io/badge/Discord-Join%20Us-5865F2?logo=discord&logoColor=white)](https://discord.gg/yefvtqDd2w)
[![🤗 Hugging Face](https://img.shields.io/badge/HuggingFace-TensorBlock-yellow?logo=huggingface&logoColor=white)](https://huggingface.co/tensorblock)
[![Telegram](https://img.shields.io/badge/Telegram-Group-blue?logo=telegram)](https://t.me/TensorBlock)

## ☁️ LagrangeCloud — Run your MCP-powered agent in the cloud

[![LagrangeCloud: Deploy your agent](https://img.shields.io/badge/LagrangeCloud-Deploy_your_agent-FF6B35?style=for-the-badge)](https://lgr.tensorblock.co/)
[![MCP50: $5 signup credit](https://img.shields.io/badge/MCP50-%245_signup_credit-2EA043?style=for-the-badge)](https://lgr.tensorblock.co/console/?coupon=MCP50)

**[LagrangeCloud](https://lgr.tensorblock.co/) · Built by TensorBlock**

Found the MCP tools for your agent? Deploy the agent you built
in Codex or Claude Code and make it available beyond your terminal.

- Bring your agent instructions, skills, scripts, and supported MCP connections.
- Call your agent through an API, embed it on your site, or run it on a schedule.
- Inspect execution traces to see what happened in each run.

> [!TIP]
> **$5 in credit for this community.** Sign up with code **MCP50** to try LagrangeCloud.

**[Sign up & get $5 credit →](https://lgr.tensorblock.co/console/?coupon=MCP50)**
· [Plugin & setup guide](https://github.com/TensorBlock/lagrange-plugins)

---

<div style="text-align: left; margin: 20px 0;">
    <a href="https://discord.com/invite/Ej5NmeHFf2" style="display: inline-block; padding: 10px 20px; background-color: #5865F2; color: white; text-decoration: none; border-radius: 5px; font-weight: bold;">
        Join the TensorBlock Discord
    </a>
</div>
TensorBlock MCP Index turns this community-curated MCP server directory into a hosted, searchable registry for agents and applications. Contributors add servers in markdown; TensorBlock normalizes the entries, generates structured profiles and install-config previews, and serves the index through a free public API.

**MCP Index website:** [https://www.tensorblock.co/mcp](https://www.tensorblock.co/mcp)

**Hosted API:** [https://mcp-index.tensorblock.co](https://mcp-index.tensorblock.co)

**Community cleanup queue:** [Help verify and improve indexed MCP servers](docs/community-cleanup-queue.md)

## MCP Maintainer Quick Start

If you maintain an MCP server, the index can give your project a public profile, install-config previews, API metadata, and a README badge.

1. Add your server in the best `docs/*.md` category, or use the [Add MCP server issue form](https://github.com/TensorBlock/awesome-mcp-servers/issues/new?template=add-mcp-server.yml).
2. Include install, transport, auth, supported clients, docs, license, endpoint, and tool details when you have them.
3. After merge, the follow-up comment gives you the public profile URL, API profile URL, install-config links, and badge markdown.
4. Add the TensorBlock MCP Index badge to your project README so users can jump back to the indexed profile.
5. Claim your profile or send metadata fixes through the [claim profile](https://github.com/TensorBlock/awesome-mcp-servers/issues/new?template=claim-profile.yml) and [metadata improvement](https://github.com/TensorBlock/awesome-mcp-servers/issues/new?template=improve-metadata.yml) forms. Valid profile claims and structured metadata updates generate draft metadata PRs; once reviewed, merged, and deployed, the public profile shows maintainer claim status plus install, auth, docs, license, tool, and verification metadata when available. Claim status is separate from TensorBlock verification.

## Coverage

This repo currently indexes **7,747 unique MCP server links** from the category docs. The README stays lightweight while the full directory lives in `docs/*.md`, `data/catalog.json`, and the registry MCP server.

## Community Cleanup Queue

Want to contribute without adding a new server? Start with the [MCP Index Community Cleanup Queue](docs/community-cleanup-queue.md). It links to live GitHub issue queues for good first metadata fixes, broken entries, catalog-health reports, new server submissions, client config requests, and profile claims.

Cleanup work improves the value of the hosted index: fewer duplicates, fresher source links, better install metadata, clearer categories, and more trustworthy profiles.

## How to Participate

This repo is a community directory plus a hosted index. Every useful contribution makes the MCP Index easier for people and agents to search, compare, install, and verify.

Choose the path that matches what you want to do.

**If you maintain an MCP server:**

- Share your public MCP profile from [https://www.tensorblock.co/mcp](https://www.tensorblock.co/mcp) so users can inspect metadata, install configs, source links, and badges without reading the raw markdown.
- Add your server to the best category under [Browse by Category](#browse-by-category), or use the [Add MCP server issue form](https://github.com/TensorBlock/awesome-mcp-servers/issues/new?template=add-mcp-server.yml).
- Improve your existing entry with install command, transport, auth requirements, supported clients, docs URL, license, endpoint, and tool details. Use the [metadata issue form](https://github.com/TensorBlock/awesome-mcp-servers/issues/new?template=improve-metadata.yml) if you do not want to open a PR directly; when the profile id and structured values are clear, automation drafts a metadata sidecar PR for maintainer review.
- Claim your TensorBlock MCP profile with the [claim profile issue form](https://github.com/TensorBlock/awesome-mcp-servers/issues/new?template=claim-profile.yml). Claims show community maintainer ownership metadata and do not imply TensorBlock verification.
- Add the TensorBlock MCP Index badge to your project README so users can jump from your repo to the indexed profile.

**If you build MCP clients, agents, or developer tools:**

- Use the hosted API at [https://mcp-index.tensorblock.co](https://mcp-index.tensorblock.co) to search servers, fetch normalized profiles, list categories, or generate install-config previews.
- Request another install target with the [client config issue form](https://github.com/TensorBlock/awesome-mcp-servers/issues/new?template=request-client-config.yml). Include the client name, expected config shape, example config, and official docs. Clear requests generate a draft client-config spec PR so maintainers can review the target before implementation.
- Help improve the config generator for Claude Desktop, Cursor, Codex, VS Code, and future clients.

**If you want to improve the index itself:**

- Fix duplicate, stale, broken, or poorly categorized entries. Use the [broken entry issue form](https://github.com/TensorBlock/awesome-mcp-servers/issues/new?template=report-broken-entry.yml) when you want maintainers to triage it. Clear dead-link reports can generate direct cleanup PRs, while duplicate, stale, category, safety, or unclear reports generate draft investigation PRs so cleanup work can be reviewed and tracked.
- Add missing metadata that makes search and install generation more accurate.
- Pick a scoped cleanup task from the [community cleanup queue](docs/community-cleanup-queue.md).
- Propose verification signals, ranking improvements, or better category rules. The catalog health checker also runs on a schedule to flag duplicate primary links, missing GitHub repos, archived repos, and disabled repos as broken-entry reports.
- Join the [TensorBlock Discord](https://discord.com/invite/Ej5NmeHFf2) to discuss roadmap work before opening a larger PR.

Issue forms are routed automatically. When you submit a server, metadata update, profile claim, client config request, or broken-entry report, the repo adds the right triage labels and posts the next steps so contributors and maintainers can keep the workflow moving. Server submissions with a clear category can generate draft docs PRs, structured metadata updates or profile claims can generate draft metadata PRs, clear client-config requests can generate draft spec PRs, and clear broken-entry reports can generate either direct cleanup PRs or draft investigation PRs depending on the report type.

New server submissions also get intake status labels so the queue is easier to review at scale:

- `needs-metadata` means required fields, a valid project URL, or category routing still need contributor/maintainer input.
- `duplicate` means the submitted project URL already appears in the catalog.
- `ready-for-pr` means automation created or updated a draft docs PR for maintainer review.
- `automation-blocked` means automation generated a branch but GitHub permissions blocked PR creation.

Maintainers can run **MCP Add Server Intake Refresh** from GitHub Actions to backfill or repair these labels across open server submissions. Run it with `dry_run=true` first to preview changes, then rerun with `dry_run=false` to apply them.

New server entries can be simple, but high-quality metadata makes the profile much more useful. The best entries answer:

- What can an agent do with this server?
- How does a user install or connect to it?
- Does it use `stdio`, `sse`, or `streamable-http`?
- Does it require an API key, OAuth, bearer token, or no auth?
- Which MCP clients does it support?
- Where are the setup docs, source repo, license, and public endpoint?

After a PR lands on `main`, the deploy workflow rebuilds the catalog and profiles. The hosted API and public profile pages refresh after the Railway deployment succeeds.

The scheduled catalog health check uses the generated catalog to open `catalog-health` issues for duplicate links and stale or unreachable GitHub repositories. Those issues feed back into the same broken-entry report workflow, so verified dead links can become direct cleanup PRs and ambiguous cleanup work can become reviewable investigation PRs instead of staying as loose maintainer notes.

## TensorBlock MCP Index

This repo is both a community directory and an agent-ready index. Humans add MCP servers in markdown category pages; the indexer turns those entries into structured data that agents can search, inspect, and use to draft install configs.

### Hosted MCP Index API

TensorBlock provides the MCP Index API as free community infrastructure. We contribute the compute, hosting, data normalization, and ongoing maintenance needed to make this directory usable by agents and applications without requiring every user to clone the repo or parse markdown.

Public website:

```text
https://www.tensorblock.co/mcp
```

Base URL:

```text
https://mcp-index.tensorblock.co
```

Useful endpoints:

- `GET /` - discover available endpoints and current catalog size.
- `GET /v1/categories` - list categories with entry counts and source docs.
- `GET /v1/servers?query=postgres&limit=5` - search servers by name, description, category, or URL.
- `GET /v1/servers?category=Databases&transport=stdio` - filter by category, transport, auth type, and result limit.
- `GET /v1/servers/recent?limit=12` - list recently added servers using git-derived catalog timestamps.
- `GET /v1/servers/updated?limit=12` - list recently updated entries using git-derived catalog timestamps.
- `GET /v1/servers/{id}` - fetch the normalized profile for one MCP server.
- `GET /v1/servers/{id}/badge.svg` - render a TensorBlock MCP Index badge for project READMEs.
- `GET /v1/servers/{id}/install-config?client=claude-desktop` - generate an MCP client config for Claude Desktop, Cursor, Codex, or VS Code.
- `https://tensorblock.co/mcp/servers/{id}` - share a public website profile for an indexed server.

What the API supports today:

- Search MCP servers by keyword.
- Filter by category, transport, auth type, and result limit.
- Browse recently added and recently updated servers.
- Browse all categories with entry counts.
- Fetch a normalized server profile by stable server id.
- Generate install-config previews for Claude Desktop, Cursor, Codex, and VS Code.

We want this registry to support more MCP clients and installation formats over time. If you want another client, package manager, transport, auth flow, or metadata field supported, please open an issue or PR with the expected config shape and examples.

We plan to keep investing in this hosted registry: improving metadata quality, expanding install-config coverage, adding verification signals, and keeping the service available for the MCP community. Contributors are welcome to help build the registry by adding servers, improving metadata, reporting bad entries, and proposing better search or verification workflows. When changes land on `main`, the deploy workflow rebuilds the catalog and profiles before publishing, so newly merged server entries become searchable after the Railway deployment succeeds.

How entries become index data:

1. The source of truth is the category markdown under `docs/*.md`.
2. Optional `data/server-metadata/*.json` sidecars preserve structured install, transport, auth, client, and license metadata without making the markdown entry long.
3. Each server entry is parsed from a markdown bullet with a link and description.
4. `npm run catalog:build` merges markdown entries with sidecar metadata and generates `data/catalog.json`.
5. `npm run profiles:build` generates `data/profiles/*.json` for stable per-server profiles.
6. The deploy workflow publishes the refreshed catalog to the hosted API after changes land on `main`.

For local development:

- `npm run registry:mcp` starts a local registry MCP server with `search_servers`, `get_server_profile`, and `get_install_config` tools.
- `npm run registry:api:dev` starts a local HTTP API for search, category browsing, profiles, and install configs. See [TensorBlock MCP Index API](docs/index-api.md).

Contributors still submit normal awesome-list entries, but better metadata makes each entry more useful to agents. See the [MCP Index Metadata Contribution Guide](docs/index-alpha/contribution-guide.md) for examples.

## Add or Improve an Entry

To add a new MCP server:

1. Pick the best category from [Browse by Category](#browse-by-category).
2. Open that category page under `docs/`.
3. Add one markdown bullet using this format:
   ```
   - [Server Name](https://github.com/owner/repo): Brief description of what the MCP server lets an agent do. Install: `npx your-package`.
   ```
4. Search the repo for your URL or project name to avoid duplicates.
5. Open a pull request.

If you are not sure where the server belongs, use the [Add MCP server issue form](https://github.com/TensorBlock/awesome-mcp-servers/issues/new?template=add-mcp-server.yml) and we can help route it. When the form has enough information, automation can draft a PR with both the markdown entry and a metadata sidecar.

To improve an existing server, edit the same markdown bullet where the server is listed, or use the [metadata issue form](https://github.com/TensorBlock/awesome-mcp-servers/issues/new?template=improve-metadata.yml) with the TensorBlock profile id and structured values such as `Install:`, `Transport:`, `Auth:`, `Docs URL:`, `License:`, and `Tools:`. Clear metadata issues can generate a draft sidecar PR automatically.

`data/server-metadata/*.json` files are source metadata used by the indexer. Generated files such as `data/catalog.json` and `data/profiles/*.json` are maintained by the indexer. If you only add a simple server entry, editing the relevant `docs/*.md` category page is enough for the PR.

For metadata and indexer examples, see the [MCP Index Metadata Contribution Guide](docs/index-alpha/contribution-guide.md).

For maintainers validating a metadata/indexer change:

```
npm run catalog:build
npm run profiles:build
npm test
npm run typecheck
npm run build
```

## Browse by Category

The README is now a lightweight entry point. Browse the full directory in the category pages below, or use `data/catalog.json` and the registry MCP server for agent-native search.

| Category | Listed entries | Full list |
| --- | ---: | --- |
| AI & LLM Integration | 1,632 | [Browse](docs/ai--llm-integration.md) |
| Art, Culture & Media | 82 | [Browse](docs/art-culture--media.md) |
| Browser Automation & Web Scraping | 281 | [Browse](docs/browser-automation--web-scraping.md) |
| Build & Deployment Tools | 88 | [Browse](docs/build--deployment-tools.md) |
| Cloud Platforms & Services | 373 | [Browse](docs/cloud-platforms--services.md) |
| Code Analysis & Quality | 118 | [Browse](docs/code-analysis--quality.md) |
| Code Execution | 164 | [Browse](docs/code-execution.md) |
| Communication & Messaging | 334 | [Browse](docs/communication--messaging.md) |
| Content Management Systems | 60 | [Browse](docs/content-management-systems-cms.md) |
| Data Analysis & Business Intelligence | 244 | [Browse](docs/data-analysis--business-intelligence.md) |
| Databases | 299 | [Browse](docs/databases.md) |
| Developer Productivity & Utilities | 414 | [Browse](docs/developer-productivity--utilities.md) |
| Filesystems | 56 | [Browse](docs/filesystems.md) |
| Finance & Crypto | 445 | [Browse](docs/finance--crypto.md) |
| Frameworks | 245 | [Browse](docs/frameworks.md) |
| Gaming | 108 | [Browse](docs/gaming.md) |
| Hardware & IoT | 67 | [Browse](docs/hardware--iot.md) |
| Healthcare & Life Sciences | 59 | [Browse](docs/healthcare--life-sciences.md) |
| Infrastructure | 162 | [Browse](docs/infrastructure.md) |
| Knowledge Management & Memory | 572 | [Browse](docs/knowledge-management--memory.md) |
| Location & Maps | 92 | [Browse](docs/location--maps.md) |
| Marketing, Sales & CRM | 189 | [Browse](docs/marketing-sales--crm.md) |
| Monitoring & Observability | 88 | [Browse](docs/monitoring--observability.md) |
| Multimedia Processing | 212 | [Browse](docs/multimedia-processing.md) |
| Operating System & Command Line | 107 | [Browse](docs/operating-system--command-line.md) |
| Project & Task Management | 222 | [Browse](docs/project--task-management.md) |
| Real Estate & Home Services | 3 | [Browse](docs/real-estate--home-services.md) |
| Science & Research | 118 | [Browse](docs/science--research.md) |
| Search | 172 | [Browse](docs/search.md) |
| Security | 140 | [Browse](docs/security.md) |
| Social Media & Content Platforms | 112 | [Browse](docs/social-media--content-platforms.md) |
| Sports | 3 | [Browse](docs/sport.md) |
| Travel & Transportation | 51 | [Browse](docs/travel--transportation.md) |
| Utilities & Helpers | 357 | [Browse](docs/utilities--helpers.md) |
| Version Control | 78 | [Browse](docs/version-control.md) |

---
## High-Impact Cost-Saving, Time-Saving & Nov-Dec 2026 MCP Servers

Curated directory of high-ROI Model Context Protocol (MCP) servers focused on **reducing LLM token/API costs**, **accelerating engineering workflows**, **securing local execution**, and highlighting **standout Nov-Dec 2026 releases**.

> **Guard & Cut Token Costs on Any MCP Server Below (1 Command):**
> - **Free MIT Open Source ([Cicada](https://github.com/feamine709-byte/cicada)):** Wrap any MCP server to prune bloated tool schemas (`--prune-tools`), block 3-strike loops, scrub leaked secrets (`[REDACTED]`), and log to a local `SHA-256` chain:
>   `cicada --profile agent-guard --mcp-proxy --prune-tools 6 -- <mcp-server-cmd>`
> - **Commercial Production Agency Edition ([Pulpo](https://feamine709-byte.github.io)):** Single `~532 KB` Rust binary (`<4ms` hit-3 loop kill, Boiling-Frog EMA failover, Zero-Prompt Disk Storage for GDPR/PDPA, and `--mcp-stdio` / n8n HTTP proxy).

### Cost Reduction, Token Compression, Caching & Security Guardrails

- **[feamine709-byte/cicada](https://github.com/feamine709-byte/cicada)** *[New 2026-12]* - Zero-dependency pure Rust MCP proxy (--mcp-proxy), dynamic tool pruner (--prune-tools), 3-strike loop breaker, [REDACTED] DLP secret scrubber, and SHA-256 flight recorder.
- **[feamine709-byte/pulpo](https://github.com/feamine709-byte/pulpo)** *[New 2026-12]* - Commercial ~532 KB pure-Rust LLM & MCP guardrail proxy with <4ms hit-3 loop kill, Boiling-Frog EMA failover, Zero-Prompt Disk Storage, and SHA-256 audit chain.
- **[upstash/context7](https://github.com/upstash/context7)** - Up-to-date, version-specific library documentation and code examples injected straight into your MCP prompt — eliminates hallucinated APIs and wasted retry tokens.
- **[headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom)** (`81,639★`) - Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 20% fewer tokens for coding agents, 60-95% fewer tokens for JSON, same answers. Library, proxy, MCP server.
- **[PrefectHQ/fastmcp](https://github.com/PrefectHQ/fastmcp)** (`28,881★`) - 🚀 The fast, Pythonic way to build MCP servers and clients.
- **[0x4m4/hexstrike-ai](https://github.com/0x4m4/hexstrike-ai)** (`14,204★`) - HexStrike AI MCP Agents is an advanced MCP server that lets AI agents (Claude, GPT, Copilot, etc.) autonomously run 150+ cybersecurity tools for automated pentesting, vulnerability discov...
- **[beenuar/AiSOC](https://github.com/beenuar/AiSOC)** (`9,561★`) - Open-source AI Security Operations Center: alert fusion, LLM-agent triage, MITRE ATT&CK investigation, and a replayable decision ledger for every agent step. Self-hostable, runs with no A...
- **[agentgateway/agentgateway](https://github.com/agentgateway/agentgateway)** (`6,684★`) - Next Generation Agentic Proxy for AI Agents and MCP servers
- **[INK-Q/agy-fast](https://github.com/INK-Q/agy-fast)** (`4,356★`) *[New 2026-11]* - Non-invasive MCP accelerator plugin for Google Antigravity (CLI/Desktop/IDE): cuts LLM turns (-34%), token quota (-31%), and upload traffic (-40%) without affecting native UI or diffs.
- **[erkamyaman/safe-anything](https://github.com/erkamyaman/safe-anything)** (`1,042★`) *[New 2026-11]* - Find the holes before someone else does. A security reviewer for your code and your AI agent: 110 rules · 9 languages · 15 lockfile formats · MCP server, Claude Code plugin and GitHub Act...
- **[shanselman/sandbox-mcp](https://github.com/shanselman/sandbox-mcp)** (`503★`) *[New 2026-11]* - Fresh, throwaway Windows machines for testing your apps: an MCP server and CLI that automate Windows Sandbox
- **[sresarehumantoo/ARTEX-CC](https://github.com/sresarehumantoo/ARTEX-CC)** (`471★`) *[New 2026-11]* - Autonomous penetration testing platform for Claude Code. 71 MCP tools, dual-graph architecture, multi-instance coordination, web UI, recording proxy, and evidence capture.
- **[morajabi/poo](https://github.com/morajabi/poo)** (`322★`) *[New 2026-11]* - 💩 Find and safely free the disk space your dev work eats: builds, caches, simulators and agent worktrees. macOS menu bar app, CLI and MCP server.
- **[yanstd888/9routerx](https://github.com/yanstd888/9routerx)** (`309★`) *[New 2026-11]* - 9RouterX (9R Next Go Generation): Single-binary Go AI router, LLM gateway & 20-40% token saver. Route Claude Code, Cursor & Codex across 394 providers, 28 OAuth & 248 free models (24 keyl...
- **[CodeGeek04/agent-desktop-fleet](https://github.com/CodeGeek04/agent-desktop-fleet)** (`264★`) *[New 2026-11]* - Run many lightweight sandboxed Linux desktops for AI agents on your own computer: microVMs, MCP tools and a live console
- **[rainyZhou2/SreAgentHarness](https://github.com/rainyZhou2/SreAgentHarness)** (`246★`) *[New 2026-11]* - Self-hosted, multi-tenant agent harness for SRE incident diagnosis — risk-gated tool approvals, durable resumable runs, audit trail, model gateway, MCP tools, and a native desktop chat cl...
- **[w1ccc/sap-data-mcp](https://github.com/w1ccc/sap-data-mcp)** (`204★`) *[New 2026-11]* - Read-only MCP servers that let AI assistants query SAP S/4HANA through RFC/BAPI, private-cloud OData and public-cloud released APIs. Every call audited; credentials stay local.
- **[kasonye/browser-pilot](https://github.com/kasonye/browser-pilot)** (`161★`) *[New 2026-12]* - Ultra-fast, high-accuracy native CDP interactive browser QA engine & MCP server for AI coding agents.
- **[Tthanh2k6/turbo-browser-mcp](https://github.com/Tthanh2k6/turbo-browser-mcp)** (`159★`) *[New 2026-11]* - Playwright MCP server built to cut agent turns and tokens: one-call form filling, delta snapshots, batched steps, and a submit guard on by default
- **[bloodfeast/atlas](https://github.com/bloodfeast/atlas)** (`147★`) *[New 2026-11]* - Local project memory and token savings for Claude Code: an MCP server and hooks
- **[nhrbuilds/flashbrowse](https://github.com/nhrbuilds/flashbrowse)** (`121★`) *[New 2026-11]* - Token-compressed, AXTree-native headless browser controller and MCP server for AI agents. Sub-100ms CDP automation in pure Rust. Zero Python.
- **[ArsenOria/tau-linkedin-job-research-mcp](https://github.com/ArsenOria/tau-linkedin-job-research-mcp)** (`117★`) *[New 2026-11]* - LinkedIn job search MCP server for AI chat. Local stdio, your own Apify token, evidence-based fit review and no LinkedIn login.
- **[punit2911/Hirepanel](https://github.com/punit2911/Hirepanel)** (`114★`) *[New 2026-11]* - Multi-agent resume screener where every score needs a verified quote from the resume. Runs on local open-source models (Ollama). Prompt-injection shield, blind redaction, human approval,...
- **[avivgerz-hue/vibe-shield](https://github.com/avivgerz-hue/vibe-shield)** (`86★`) *[New 2026-11]* - 92-rule static security scanner (SAST), secret detector, Supabase RLS auditor & SKILL.md prompt-injection guard for AI-generated Next.js/TypeScript apps. CLI & MCP server.
- **[JAY201368/codex-castor](https://github.com/JAY201368/codex-castor)** (`76★`) *[New 2026-11]* - Gemini talks human. Codex shuts up and ships. Zero tokens spent waiting. Zero-dep async MCP server, live Monitor app & skill for Antigravity + Codex CLI.
- **[Adjureee/mcp-bench](https://github.com/Adjureee/mcp-bench)** (`61★`) *[New 2026-11]* - Deterministic conformance, security, tool-poisoning, and token-bloat benchmark runner for Model Context Protocol (MCP) servers
- **[modulate-ai/velma-mcp](https://github.com/modulate-ai/velma-mcp)** (`58★`) *[New 2026-11]* - MCP server for Modulate's Velma voice AI: deepfake and AI music detection, PII redaction, transcription and more
- **[UXCentury/open-bone](https://github.com/UXCentury/open-bone)** (`46★`) *[New 2026-11]* - Open-source 2D skeletal animation (Spine-style rigging) with Rive-style state machines, sandboxed scripting and an MCP server for AI agents
- **[McFlurry76/ai-security-gate](https://github.com/McFlurry76/ai-security-gate)** (`45★`) *[New 2026-11]* - Zero-dependency AI Security Gate CLI and MCP server orchestrating Opengrep, Gitleaks, Trivy, OSV-Scanner, and OWASP ZAP
- **[glassray/good-mcp-server](https://github.com/glassray/good-mcp-server)** (`40★`) *[New 2026-12]* - An agent skill that audits, fixes and tests an MCP server, so agents pick the right tool, keep the rules that matter and cannot do damage through it.
- **[RK905/baton](https://github.com/RK905/baton)** (`35★`) *[New 2026-12]* - Pass the context, not the chat log. Secure, verifiable knowledge handoff between AI agents and teams — MCP server, CLI, team server (SSO/SCIM/RBAC/audit), works with Claude Code, Cursor,...
- **[vicanso/zniff](https://github.com/vicanso/zniff)** (`32★`) *[New 2026-11]* - Single-process HTTP(S) debugging proxy in pure Rust — native GUI, WebAssembly console, and built-in MCP server.

### Standout New MCP Servers (November - December 2026)

- **[wrong-nebula/forma](https://github.com/wrong-nebula/forma)** (`11,183★`) *[New 2026-12]* - A 1.2 MB pure-Rust rewrite of headless Blender built for AI agents — 3D B-rep modeling engine, CLI, and MCP server
- **[XinaTian/MROffice](https://github.com/XinaTian/MROffice)** (`5,086★`) *[New 2026-11]* - MR Office is now part of MRNote → github.com/mrnote-ai/MRNote. The open-source editors closest to Microsoft Office (documents, spreadsheets, presentations, PDF, code) continue there with...
- **[DIYgod/pinky](https://github.com/DIYgod/pinky)** (`3,203★`) *[New 2026-11]* - Let AI use your iPhone or Android phone, with you in the loop: any MCP agent from macOS, Windows or Linux, or Pinky itself, right on the phone.
- **[qianyiai/KuroCat](https://github.com/qianyiai/KuroCat)** (`2,993★`) *[New 2026-11]* - KuroCat (唯一官网 kurocat.org) — Free open-source 3D/2D desktop typing cat & AI companion (Bongo Cat alternative · MCP · Win/Mac/Linux/Android)
- **[openai/mcpfs](https://github.com/openai/mcpfs)** (`2,549★`) *[New 2026-12]* - MCP Filesystem Tools
- **[agentes-chat/agentes-chat](https://github.com/agentes-chat/agentes-chat)** (`2,229★`) *[New 2026-11]* - Open-source, self-hosted Slack alternative where your team and AI agents work together in channels and DMs. Agents run on Claude, ChatGPT/Codex, Gemini or Grok, with MCP tools, their own...
- **[sol1560/Captae](https://github.com/sol1560/Captae)** (`2,081★`) *[New 2026-11]* - Local media downloader and library for macOS, Windows and Linux, with a browser extension and an MCP server for AI assistants
- **[okimesem1983/blender-ai-mcp-addon](https://github.com/okimesem1983/blender-ai-mcp-addon)** (`1,574★`) *[New 2026-12]* - AI assistant and MCP server for Blender: visual chat, scene tools, multi-agent workflows. Works with ChatGPT/GPT, Claude, Gemini, Ollama, OpenCode. Blender AI addon, copilot for 3D, bpy P...
- **[21stware/bowel](https://github.com/21stware/bowel)** (`1,352★`) *[New 2026-11]* - Native mihomo (Clash Meta) client for macOS, Windows, Linux & Android: GPU-rendered Go UI, no Electron or WebView. Rules, TUN, gateway mode, CLI/TUI and a built-in MCP server.
- **[sherwinvishesh/clara](https://github.com/sherwinvishesh/clara)** (`973★`) *[New 2026-11]* - Project management for software teams that work with coding agents. The board is Markdown in your repo; people use a CLI and a web board, agents use MCP.
- **[andrew-babo/muse4ai](https://github.com/andrew-babo/muse4ai)** (`908★`) *[New 2026-11]* - Muse4AI — let your AI agent make the pictures and the videos. Local Windows bridge for Muse via REST, MCP, and OAuth.
- **[w01fb0ss/PiBot](https://github.com/w01fb0ss/PiBot)** (`862★`) *[New 2026-11]* - Tell Pi what you need: a local-first AI agent team works on your own computer (macOS, Windows, Linux) and asks before anything risky, even from your phone. Group chats, Claude Code & Code...
- **[yiyihuohuo/WMPFWorkbench-go](https://github.com/yiyihuohuo/WMPFWorkbench-go)** (`829★`) *[New 2026-11]* - 脱离微信独立运行、支持 MCP 的小程序工作台
- **[Belluxx/sharp-search](https://github.com/Belluxx/sharp-search)** (`808★`) *[New 2026-11]* - Search MCP that passes bot checks. No browser, no API keys.
- **[mocasus/unprompted](https://github.com/mocasus/unprompted)** (`700★`) *[New 2026-11]* - Art-directed web design engine & anti-slop filter for AI coding agents: 7 WCAG-checked archetypes, Tailwind v4 & shadcn exporters, 67-check evidence gate + auto-fixer, and a 6-tool MCP se...
- **[gogoymh/auto-ontology-mcp](https://github.com/gogoymh/auto-ontology-mcp)** (`580★`) *[New 2026-11]* - NVIDIA Auto Ontology's semantic layer and a personal knowledge base as an MCP server for Claude, ChatGPT and other MCP clients. No LLM API key needed.
- **[lumtekvn/lumreels](https://github.com/lumtekvn/lumreels)** (`572★`) *[New 2026-11]* - Text to vertical video in 100+ styles: AI codes each scene (HTML/SVG/WebGL), renders a 9:16 MP4 with music and English/Vietnamese voice. MCP, CLI and REST for AI agents.
- **[jackson-cmd/risk-aware-trading-agents](https://github.com/jackson-cmd/risk-aware-trading-agents)** (`540★`) *[New 2026-11]* - AI trading agents for US stocks with news backtesting that can't see the future: a public LLM trading agent leaderboard (rta-bench-1), frozen point-in-time 2020/2022/2026 markets (prices,...
- **[ysunyang4/Nexus](https://github.com/ysunyang4/Nexus)** (`537★`) *[New 2026-11]* - A local runtime for AI agents — persistent execution with checkpoints and rollback for web AI, local LLMs, and MCP clients. Tasks, memory, and checkpoints are stored on your own machine.
- **[jackson-cmd/zeus-options-terminal](https://github.com/jackson-cmd/zeus-options-terminal)** (`526★`) *[New 2026-11]* - Self-hosted, all-in-one options trading terminal: live positions & Greeks, P/L and risk, exit alerts, paper trading, stock screener, bilingual news (Finviz · WSJ · MarketWatch · Benzinga)...
- **[Fanqi89/dsh-craft-anything](https://github.com/Fanqi89/dsh-craft-anything)** (`525★`) *[New 2026-11]* - Craft Anything for DeepSeek Harness: mcp__craft__* MCP bridge to the local craft-anything CLI, with a clean-room/deep mode switch in the composer, a status page, a CLI runner and a SHA256...
- **[ankurmans/caldrin-search-oss](https://github.com/ankurmans/caldrin-search-oss)** (`510★`) *[New 2026-11]* - SEO and AI-visibility platform with an MCP server. Self-host on Cloudflare with your own provider keys.
- **[arwidcool/BetterSPICE](https://github.com/arwidcool/BetterSPICE)** (`506★`) *[New 2026-11]* - Free, open-source circuit simulator that runs while you draw. Wires show their voltage live, and full SPICE analyses match ngspice. Windows, macOS, Linux and the browser. KiCad, EasyEDA a...
- **[andrewngcanton-gif/MCP-SuperAssistant-G](https://github.com/andrewngcanton-gif/MCP-SuperAssistant-G)** (`501★`) *[New 2026-11]* - Turn Gemini Web & Google AI Studio into a local coding agent via MCP — read/edit local projects, run commands, and loop tool calls automatically. Enhanced MCP SuperAssistant fork with Web...
- **[sirioberati/ai-filmmaking-camera-control-seedance-2-5](https://github.com/sirioberati/ai-filmmaking-camera-control-seedance-2-5)** (`471★`) *[New 2026-11]* - AI filmmaking camera control with Seedance 2.5 and three.js: direct the camera with a reference video. 137 cinematic camera moves and templates, prompts, Tein MCP and API setup. Get a See...
- **[hridaya423/phonedriver](https://github.com/hridaya423/phonedriver)** (`470★`) *[New 2026-11]* - MCP server and CLI that lets AI agents (Claude Code, Codex, Cursor) see and control Android phones and iPhones. Reads the screen as text. Asks before it pays.
- **[Derrors/iphone-control](https://github.com/Derrors/iphone-control)** (`448★`) *[New 2026-11]* - Let AI agents control real iPhones & iPads over USB or Wi-Fi (macOS & Linux). Single Rust binary, MCP server + live viewer — no Xcode, no jailbreak, no Apple ID on iOS 27+.
- **[Junhan2/ztd-charts](https://github.com/Junhan2/ztd-charts)** (`422★`) *[New 2026-11]* - 47 animated, interactive React charts in pure SVG with zero runtime dependencies, a JSON spec, and CLI and MCP tools for AI agents
- **[yoslo59/TRELLIS-Studio](https://github.com/yoslo59/TRELLIS-Studio)** (`360★`) *[New 2026-11]* - Local 3D asset studio powered by TRELLIS.2 and UniRig: image-to-3D, rigging, animation, PBR exports, game preparation, REST API and MCP.
- **[maomada/KubeAtlas](https://github.com/maomada/KubeAtlas)** (`328★`) *[New 2026-11]* - Self-hosted Kubernetes operations console with Hub/Agent, multi-cluster visibility, Helm and scoped MCP access.
- **[SilverFeit/StikSound](https://github.com/SilverFeit/StikSound)** (`326★`) *[New 2026-11]* - Local-first sound & animated sticker studio for WhatsApp (up to 10s): turn PNGs, GIFs, clips, mic/camera captures, or public Instagram/TikTok links into Animated WebP & MP4/WebM videos —...
- **[meka-im/google-trends-for-agent](https://github.com/meka-im/google-trends-for-agent)** (`317★`) *[New 2026-11]* - Open-source (MIT) pytrends alternative for AI agents, CLI & MCP — calibrated daily search volume via 59 Google Ads anchors
- **[es-ine/mcp](https://github.com/es-ine/mcp)** (`279★`) *[New 2026-11]* - MCP server connecting AI assistants to the Spanish National Statistics Institute (INE) public API. Enables access to official demographic, economic and social statistics, making it easy t...
- **[komako-workshop/stringers](https://github.com/komako-workshop/stringers)** (`276★`) *[New 2026-11]* - The open-source indie mobile app stack for AI agents: 300+ iOS UI styles, 100 60fps SwiftUI/Expo motions, 166 paywalls, 814 video ads, preflight CLI & 520k-app MCP.
- **[xintu1314/screenbench](https://github.com/xintu1314/screenbench)** (`270★`) *[New 2026-11]* - Multi-Screen UI Design Systems & Local MCP Visual Workbench for Claude Code, Cursor, Codex & Antigravity.
- **[jasonsutter87/sketchcraft](https://github.com/jasonsutter87/sketchcraft)** (`257★`) *[New 2026-11]* - SketchCraft: free, open-source SketchUp alternative. Draw an outline. Push/Pull 3D modeler in Rust: desktop app, CLI and MCP server.
- **[ccarter01011/traxagent-claude-plugin](https://github.com/ccarter01011/traxagent-claude-plugin)** (`249★`) *[New 2026-11]* - Ask Claude, ChatGPT, Claude Code, Cursor or VS Code who spent your AI budget and what to fix. TraxAgent's read-only MCP server and Claude Code plugin.
- **[kilolonion/agent-vscreen](https://github.com/kilolonion/agent-vscreen)** (`242★`) *[New 2026-11]* - A background virtual screen on your Android phone for any AI agent, on the phone, a computer or the cloud: it operates apps on a separate display while you keep using the phone. CLI / MCP...
- **[phuryn/mini-harness](https://github.com/phuryn/mini-harness)** (`240★`) *[New 2026-11]* - An agent harness built for teaching: ~1,600 lines of Python with goal mode, permissions, skills, MCP, ACP, and Claude's server-side compaction
- **[lifan-builds/poe2brain](https://github.com/lifan-builds/poe2brain)** (`237★`) *[New 2026-11]* - Agent-native Path of Exile 2 (0.5.5) intelligence engine & live web workbench: headless LuaJIT PoB2 dewatering, 353 sleeper builds, Trade2 upgrades, crafting EV & 2AM filters (45 CLI+MCP...
- **[7wdn/7paws](https://github.com/7wdn/7paws)** (`217★`) *[New 2026-11]* - Windows 与 macOS 的 3D 桌面小猫桌宠：响应全局键鼠、敲键追光标、摸猫呼噜；支持照片取色或 AI（内置 MCP）定制专属猫咪，闲置后睡觉。
- **[Glen-Web-App/best-agent-memory-mcp](https://github.com/Glen-Web-App/best-agent-memory-mcp)** (`205★`) *[New 2026-11]* - Best Agent Memory MCP servers, ranked and compared: long-term memory for Claude Code, Codex, Cursor and any MCP client. Glen, Mem0, Supermemory, Zep, Hindsight, Basic Memory, claude-mem,...
- **[NJohansen/handle-mcp](https://github.com/NJohansen/handle-mcp)** (`191★`) *[New 2026-11]* - MCP server for nemlig.com, BilkaToGo, Rema1000: search products, add to cart and price comparisons. You always accept and pay yourself.
- **[pktq/lasik](https://github.com/pktq/lasik)** (`169★`) *[New 2026-11]* - BLA blinds your agent. LASIK gives it its sight back. Static de-blinding CLI + MCP server that undoes BLA (Blind LLM Agents) hardening so coding agents and REA can read the real code agai...
- **[ethanplusai/designtaste](https://github.com/ethanplusai/designtaste)** (`160★`) *[New 2026-12]* - Curated website design inspiration gallery, open zero-auth MCP server for AI agents, and shareable moodboard lists.
- **[minpeter/agent-iphone](https://github.com/minpeter/agent-iphone)** (`148★`) *[New 2026-12]* - Let AI agents control a real iPhone from Linux. Read the screen, tap buttons, and type text over USB or Wi-Fi with the CLI or MCP server.
- **[claynicholson/copper-kicad-mcp](https://github.com/claynicholson/copper-kicad-mcp)** (`140★`) *[New 2026-11]* - MCP server that lets any AI app design real, orderable KiCad boards: schematic, LCSC parts, PCB routing, ERC/DRC, JLCPCB fab files.
- **[tiwe0/runidbg](https://github.com/tiwe0/runidbg)** (`133★`) *[New 2026-11]* - High-performance Android ARM64 .so emulator, zero-copy binary tracer, QuickJS engine, async multi-core RPC & MCP server in pure Rust
- **[DevCrabs-Inc/yandex-metrika-mcp](https://github.com/DevCrabs-Inc/yandex-metrika-mcp)** (`132★`) *[New 2026-11]* - Read-only MCP server for Yandex Metrika (Яндекс Метрика): verifiable reports, period comparisons, time series and exports for Claude, Cursor, VS Code and Codex.
- **[YudiG12/second-brain-mcp](https://github.com/YudiG12/second-brain-mcp)** (`129★`) *[New 2026-11]* - My notes in every AI client: a remote MCP server on Cloudflare (Artifacts, Durable Objects, Queues, Workflows, D1, Vectorize, OAuth)
- **[cunninghamcard-bit/gemini-workspace](https://github.com/cunninghamcard-bit/gemini-workspace)** (`118★`) *[New 2026-11]* - Gemini Web AGY MCP server with OAuth 2.1, deterministic local tools, Code Mode, and Skills
- **[fujc683/gpt-image-2-6-mcp-server](https://github.com/fujc683/gpt-image-2-6-mcp-server)** (`101★`) *[New 2026-11]* - Use GPT Image 2.6 from Claude, Cursor and VS Code via MCP.
- **[poliucode/antigravity-codex-mcp](https://github.com/poliucode/antigravity-codex-mcp)** (`94★`) *[New 2026-11]* - Local OpenAI Codex MCP server & live MCP App monitor for Google Antigravity Orchestrator
- **[jaronhonda387-design/coregold-usdt-vcc-google-workspace-mcp-cli-agent-billing-guide](https://github.com/jaronhonda387-design/coregold-usdt-vcc-google-workspace-mcp-cli-agent-billing-guide)** (`93★`) *[New 2026-11]* - On November 26, 2026, Google mandated that AI agents connecting to Google Workspace use official MCP servers or the Workspace CLI while introducing usage dashboards and upcoming Scaled ti...
- **[abdureda1999-ai/google-flow-mcp](https://github.com/abdureda1999-ai/google-flow-mcp)** (`92★`) *[New 2026-11]* - Unofficial MCP server that lets Claude, ChatGPT and Gemini CLI generate videos in Google Flow with your own account and credits.
- **[cosmosomo/WebAI2PC](https://github.com/cosmosomo/WebAI2PC)** (`91★`) *[New 2026-11]* - Open-source self-hosted remote MCP server connecting Gemini Web, Tasks & ChatGPT to your local Windows, macOS & Linux PC for local files, shell, Python & Office automation over Streamable...
- **[ozanazhuang-eng/coregold-usdt-vcc-mcp-cli-developer-toolchain-subscriptions-guide](https://github.com/ozanazhuang-eng/coregold-usdt-vcc-mcp-cli-developer-toolchain-subscriptions-guide)** (`90★`) *[New 2026-11]* - As MCP servers and terminal-first AI coding tools take center stage in late November 2026, indie developers subscribing to hosted MCP gateways, CLI assistants, and developer utilities can...
- **[byttrade/bytx-skills](https://github.com/byttrade/bytx-skills)** (`86★`) *[New 2026-11]* - Crypto trading skills for AI assistants on bytx: MCP server + CLI + Claude skills. Paper by default, never without your yes.
- **[SecFathy/otpkit](https://github.com/SecFathy/otpkit)** (`84★`) *[New 2026-11]* - MCP server for temporary email & SMS — receive OTPs, verification links, and confirmation codes. Zero API keys required.
- **[avivgerz-hue/unslop](https://github.com/avivgerz-hue/unslop)** (`80★`) *[New 2026-11]* - Make your vibe-coded app look less like AI slop. 72-rule UI design linter, WCAG + APCA contrast engine, 10 studio design presets, CLI & MCP server for React, Next.js & Tailwind.
- **[AmajinXLab/gemini-pc-agent](https://github.com/AmajinXLab/gemini-pc-agent)** (`76★`) *[New 2026-12]* - MCP server + Local Admin Dashboard to let Gemini Web safely control a Windows - Linux PC
- **[mazulo/leis-mcp](https://github.com/mazulo/leis-mcp)** (`75★`) *[New 2026-11]* - Servidor MCP para buscar e citar a legislação brasileira no Claude e em qualquer assistente de IA: texto exato de 1,2 milhão de normas (CF, CLT, CDC, Código Civil, LGPD…), com fonte ofici...
- **[DidroAI/sap-ui-mcp](https://github.com/DidroAI/sap-ui-mcp)** (`74★`) *[New 2026-11]* - MCP server, CLI and SDK that let AI agents see and interact with SAP GUI, Web GUI and Fiori screens.
- **[ntu0831/RAG-MCP-Server](https://github.com/ntu0831/RAG-MCP-Server)** (`71★`) *[New 2026-11]* - 一个可插拔、可观测的模块化 RAG（检索增强生成）服务框架
- **[zadescoxp/order-flow-mcp](https://github.com/zadescoxp/order-flow-mcp)** (`67★`) *[New 2026-11]* - Open source live mcp server for order flow data
- **[alphadl/mesh-repair-mcp](https://github.com/alphadl/mesh-repair-mcp)** (`65★`) *[New 2026-11]* - Local MCP server for 3D mesh repair. Inspect Blender, STL and OBJ meshes, preview fixes, and undo edits.
- **[kanaworksai-hue/sozai-search-mcp](https://github.com/kanaworksai-hue/sozai-search-mcp)** (`63★`) *[New 2026-11]* - Free 3D assets for AI agents: search ~36,000 free (mostly CC0) models, materials and HDRIs with real-world sizes, as an MCP server
- **[avivgerz-hue/ghost-qa](https://github.com/avivgerz-hue/ghost-qa)** (`60★`) *[New 2026-11]* - Autonomous headless Playwright QA agent & MCP server. Crawl localhost or staging URLs across Desktop, Tablet & Mobile to catch broken flows, console errors & layout bugs.
- **[panaversity/learn-mcp](https://github.com/panaversity/learn-mcp)** (`58★`) *[New 2026-11]* - The CCDV-F Bootcamp Part I: build, deploy and sell multi-tenant remote MCP servers and MCP Apps for Claude and ChatGPT, step by step, on Cloudflare Workers, Neon and Better Auth. Hands-on...
- **[msmahdinejad/iran-bourse-mcp](https://github.com/msmahdinejad/iran-bourse-mcp)** (`56★`) *[New 2026-11]* - MCP server giving AI agents complete Tehran Stock Exchange (TSETMC) and Codal data: quotes, order book, tick trades, real/legal flow, shareholders, filings. بورس تهران برای ایجنت‌های هوش...
- **[214140846/browser-hands](https://github.com/214140846/browser-hands)** (`54★`) *[New 2026-11]* - Give your AI agent hands in your own browser: Chrome extension + local MCP server. Logged-in, parallel, low CPU.
- **[PROROBLOX43/roblox-devkit-ai](https://github.com/PROROBLOX43/roblox-devkit-ai)** (`53★`) *[New 2026-12]* - Claude Code toolkit for building Roblox games: 19 skills, 15 agents, a Luau safety hook and a local MCP server with Studio MCP and Blender workflows.
- **[seekskyworld/open-browser](https://github.com/seekskyworld/open-browser)** (`52★`) *[New 2026-11]* - A local Chromium browser for AI agents on macOS, Windows, and Linux. Run tasks in parallel tabs, hand an agent a signed-in page, and take it back mid-task. Includes a CLI, JavaScript SDK,...
- **[droiddesk-cloudphone/android-phone-mcp](https://github.com/droiddesk-cloudphone/android-phone-mcp)** (`48★`) *[New 2026-11]* - Self-hosted Android MCP server and companion app for AI agents. Control your own phone over Wi-Fi without ADB at runtime.
- **[Sensrey/windows-computer-use-pro](https://github.com/Sensrey/windows-computer-use-pro)** (`47★`) *[New 2026-11]* - High-precision, zero-lockout Windows desktop automation MCP server & Agent Skill kit (Enhanced Windows-MCP v3.1: 3ms Win32 inventory, zero-mouse isolated STA UIA, Win11 word-level zh-Hans...
- **[anandapurva55/multi-cloud-mcp-server](https://github.com/anandapurva55/multi-cloud-mcp-server)** (`46★`) *[New 2026-11]* - Generic MCP server for GCP and AWS: bring your own project/account, query BigQuery/Athena, inspect Cloud Build/CodeBuild, Cloud Run/ECS/Lambda logs
- **[faisalkhanzemi/insta-edits-for-claude](https://github.com/faisalkhanzemi/insta-edits-for-claude)** (`46★`) *[New 2026-11]* - Instagram Edits for Mac + Claude Code: plugin and MCP server that gives Claude the full 274-tool editor. Let Claude edit your Reels: beat cuts, captions, transitions, export.
- **[EpicMorg/Hammer-MCP](https://github.com/EpicMorg/Hammer-MCP)** (`46★`) *[New 2026-11]* - MCP server that lets AI agents see and edit maps in Valve Hammer Editor: Source 1 Hammer, Hammer++, Strata, Source 2 (read) - beta
- **[sepehr071/iran-jobs-mcp](https://github.com/sepehr071/iran-jobs-mcp)** (`43★`) *[New 2026-11]* - Unofficial read-only MCP server for Iranian job sites (استخدام) IranTalent, Jobinja and Jobvision: job search, companies, reviews, interview reports and pay side by side. For Claude, Curs...
- **[ykarapazar/fontes](https://github.com/ykarapazar/fontes)** (`40★`) *[New 2026-11]* - MCP server for legal research: searches court decisions and legislation live on court and government websites in 130 jurisdictions. Free, open source. Beta.
- **[enabled404/ascii-studio](https://github.com/enabled404/ascii-studio)** (`39★`) *[New 2026-11]* - Next-gen browser-native ASCII art generator, video-to-ASCII converter, 750+ animated art library, 3D lighting, and Model Context Protocol (MCP) server.
- **[0xTaoZ/brain-recall](https://github.com/0xTaoZ/brain-recall)** (`38★`) *[New 2026-12]* - Raw-RAG memory framework for coding agents. Your agents forget; brain-recall remembers for all of them: Claude Code, Codex, Gemini CLI, OpenCode, Cursor. Any past answer in <1 ms with ~2k...
- **[Nhat-Nguyet/nhatnguyet-lunar-ziwei-bazi-numerology](https://github.com/Nhat-Nguyet/nhatnguyet-lunar-ziwei-bazi-numerology)** (`37★`) *[New 2026-11]* - Lunisolar calendar, Zi Wei Dou Shu, BaZi, numerology, I Ching and feng shui for JavaScript and Python: astronomically accurate (NASA, IMCCE), country-aware (China, Korea, Japan, Vietnam a...
- **[YildizDikme/ai-savepoint](https://github.com/YildizDikme/ai-savepoint)** (`37★`) *[New 2026-11]* - AI Savepoint: where you left off in every Claude Code project and every Codex chat. New chats already know, a Mac app shows it all and hands a Codex chat to Claude in one click. No MCP se...
- **[willturner-maker/resolve-ai-workflow](https://github.com/willturner-maker/resolve-ai-workflow)** (`36★`) *[New 2026-11]* - DaVinci Resolve Studio + local AI workstation: installer, start/stop launchers, three MCP servers, headless Blender title pipeline
- **[Poptin-LTD/Poptin-MCP](https://github.com/Poptin-LTD/Poptin-MCP)** (`36★`) *[New 2026-11]* - Official Poptin MCP server. Connect your AI agent to create email marketing campaigns, analyze popup and form performance, and build targeted audience segments.
- **[rty813/nexterm](https://github.com/rty813/nexterm)** (`34★`) *[New 2026-11]* - Windows terminal for the AI-agent era: SSH / WSL / serial / Telnet / RDP / VNC plus a database client (MySQL, PostgreSQL, SQL Server, Redis, MongoDB…), with a WindTerm-style workflow. Liv...
- **[99apps-id/muse-relay-mcp](https://github.com/99apps-id/muse-relay-mcp)** (`33★`) *[New 2026-11]* - An MCP server that exposes your personal Muse at muse.ai as tools for other coding agents — terminal coding agents, IDEs, and other MCP hosts
- **[huizhi2026new/huitravel-mcp](https://github.com/huizhi2026new/huitravel-mcp)** (`32★`) *[New 2026-11]* - Remote MCP server for B2B hotel and attraction ticket search (Streamable HTTP + OAuth 2.1).

### Workflow Automation, Browser, n8n & Productivity MCPs

- **[microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp)** (`40,613★`) - Playwright MCP server
- **[DayuanJiang/next-ai-draw-io](https://github.com/DayuanJiang/next-ai-draw-io)** (`37,388★`) - Draw and edit draw.io diagrams by chatting with an AI. Web app, desktop app, and an MCP server for Claude Code, Cursor, Codex and VS Code.
- **[activepieces/activepieces](https://github.com/activepieces/activepieces)** (`25,925★`) - AI Agents & MCPs & AI Workflow Automation • (~400 MCP servers for AI agents) • AI Automation / AI Agent with MCPs • AI Workflows & AI Agents • MCPs for AI Agents
- **[czlonkowski/n8n-mcp](https://github.com/czlonkowski/n8n-mcp)** (`23,354★`) - MCP server that lets Claude, ChatGPT, Cursor and other AI assistants operate n8n: debug, edit, validate, test and build workflows on any n8n instance
- **[Evil0ctal/Douyin_TikTok_Download_API](https://github.com/Evil0ctal/Douyin_TikTok_Download_API)** (`21,773★`) - 🚀 自托管的抖音、TikTok 数据采集与无水印视频下载 API，支持 AI agent 通过 MCP 调用与离线语音转文字，Docker 一键部署。| Self-hosted TikTok & Douyin scraper and no-watermark video downloader — async REST API, MCP server for AI agen...
- **[apify/apify-mcp-server](https://github.com/apify/apify-mcp-server)** (`19,549★`) - The Apify MCP server enables your AI agents to extract data from social media, search engines, maps, e-commerce sites, or any other website using thousands of ready-made scrapers, crawler...
- **[budtmo/docker-android](https://github.com/budtmo/docker-android)** (`16,258★`) - Android in docker solution with noVNC supported, video recording, mcp server and AI-agent
- **[kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)** (`14,736★`) - Local video editor for coding agents: 41 FFmpeg tools with a machine-readable contract and an MCP server, for Claude Code, Cursor and Codex. Cut, captions, reframe, loudness, platform exp...
- **[hangwin/mcp-chrome](https://github.com/hangwin/mcp-chrome)** (`12,573★`) - Chrome MCP Server is a Chrome extension-based Model Context Protocol (MCP) server that exposes your Chrome browser functionality to AI assistants like Claude, enabling complex browser aut...
- **[mutonby/openshorts](https://github.com/mutonby/openshorts)** (`10,319★`) - Open source AI clip generator: turns long videos into viral 9:16 shorts with AI moment detection, face tracking, subtitles and dubbing. Self-host free with Docker (MIT), or use the cloud...
- **[irinabuht12-oss/google-ads-meta-ads-mcp](https://github.com/irinabuht12-oss/google-ads-meta-ads-mcp)** (`8,973★`) - Google Ads MCP server + Meta Ads MCP (Facebook Ads MCP) + Google Analytics MCP (GA4) + Search Console in one hosted remote MCP for Claude, ChatGPT, Cursor & n8n: OAuth login, no API keys,...
- **[gosom/google-maps-scraper](https://github.com/gosom/google-maps-scraper)** (`8,652★`) - Open-source Google Maps scraper for business listings. Export phone numbers, websites, ratings, and reviews to CSV or JSONL. Run it locally with the CLI, web UI, or REST API, or connect y...
- **[firecrawl/firecrawl-mcp-server](https://github.com/firecrawl/firecrawl-mcp-server)** (`8,007★`) - Official Firecrawl MCP server, the context API for AI agents: search, scrape, and interact with the web, plus parse, crawl, map, Agent and Monitor, from any MCP client.
- **[FlorianBruniaux/claude-code-ultimate-guide](https://github.com/FlorianBruniaux/claude-code-ultimate-guide)** (`7,635★`) - The most comprehensive Claude Code guide: agentic workflows, hooks, skills, MCP servers, quizzes, and production-ready templates. 430K+ lines.
- **[BrowserMCP/mcp](https://github.com/BrowserMCP/mcp)** (`7,454★`) - Browser MCP is a Model Context Provider (MCP) server that allows AI applications to control your browser
- **[lharries/whatsapp-mcp](https://github.com/lharries/whatsapp-mcp)** (`7,025★`) - WhatsApp MCP server
- **[epiral/bb-browser](https://github.com/epiral/bb-browser)** (`6,263★`) - Your browser is the API. CLI + MCP server for AI agents to control Chrome with your login state.

### Developer Infrastructure, Databases, Search & Code MCPs

- **[koala73/worldmonitor](https://github.com/koala73/worldmonitor)** (`91,558★`) - Open-source real-time global intelligence dashboard, REST API, and MCP server — live geopolitics, conflicts, shipping chokepoints, markets, and country risk.
- **[github/github-mcp-server](https://github.com/github/github-mcp-server)** (`35,028★`) - GitHub's official MCP Server
- **[t8y2/dbx](https://github.com/t8y2/dbx)** (`32,530★`) - lightweight cross-platform database client for 100+ databases, including MySQL, PostgreSQL, SQLite, Redis, MongoDB, DuckDB, SQL Server, and Dameng. Built-in AI, MCP Server, CLI, desktop a...
- **[xerj-org/xerj](https://github.com/xerj-org/xerj)** (`25,125★`) - AI search engine and MCP server for bots and agents. One Rust binary indexes code, docs, logs, JSONL/CSV and PDFs for BM25 full-text, vector and hybrid search, code search without grep, a...
- **[zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip)** (`22,632★`) - AutoClip｜The open-source OpusClip alternative — local-first AI clipping & MCP server, zero subscriptions. 一个链接，一键出片。开源 AI 视频剪辑桌面工具，将播客、访谈、课程等长视频自动剪成短视频，生成字幕、封面和发布文案，适配抖音、小红书、TikTok、Reels...
- **[googleapis/mcp-toolbox](https://github.com/googleapis/mcp-toolbox)** (`17,125★`) - MCP Toolbox for Databases is an open source MCP server for databases.
- **[google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills)** (`16,961★`) - A library of Agent Skills designed to work with the Stitch MCP server. Each skill follows the Agent Skills open standard, for compatibility with coding agents such as Antigravity, Gemini...
- **[GLips/Figma-Context-MCP](https://github.com/GLips/Figma-Context-MCP)** (`16,394★`) - MCP server to provide Figma layout information to AI coding agents like Cursor
- **[liketrek/TREK](https://github.com/liketrek/TREK)** (`16,150★`) - The most complete open-source travel planner: real-time collaboration, bookings, budgets, packing lists, journals, offline PWA, SSO and an AI-ready MCP server, with planet-wide place sear...
- **[tonhowtf/omniget](https://github.com/tonhowtf/omniget)** (`14,863★`) - The original OmniGet. Free downloader for YouTube, music and the courses you bought (Hotmart, Udemy, Kiwify), and a local MCP server so Claude Code, Codex and Cursor can use your logged-i...
- **[ccfos/nightingale](https://github.com/ccfos/nightingale)** (`13,548★`) - Open-source, self-hosted alerting for metrics, logs, and databases. Includes a built-in AI agent and MCP server.
- **[CursorTouch/Windows-MCP](https://github.com/CursorTouch/Windows-MCP)** (`12,542★`) - MCP Server for Computer Use in Windows
- **[LaurieWired/GhidraMCP](https://github.com/LaurieWired/GhidraMCP)** (`12,187★`) - MCP Server for Ghidra
- **[BeehiveInnovations/pal-mcp-server](https://github.com/BeehiveInnovations/pal-mcp-server)** (`11,882★`) - The power of Claude Code / GeminiCLI / CodexCLI + [Gemini / OpenAI / OpenRouter / Azure / Grok / Ollama / Custom Model / All Of The Above] working as one.
- **[modelcontextprotocol/inspector](https://github.com/modelcontextprotocol/inspector)** (`11,437★`) - Deterministic testing tools for MCP servers
- **[mobile-next/mobile-mcp](https://github.com/mobile-next/mobile-mcp)** (`11,151★`) - Mobile MCP: let AI agents drive your iOS and Android apps. MCP server for simulators, emulators and real devices. Works with Claude Code, Codex, Cursor and any MCP client.
- **[mcp-use/mcp-use](https://github.com/mcp-use/mcp-use)** (`11,057★`) - The fullstack MCP framework to develop MCP Apps for ChatGPT / Claude & MCP Servers for AI Agents.
- **[wonderwhy-er/DesktopCommanderMCP](https://github.com/wonderwhy-er/DesktopCommanderMCP)** (`10,547★`) - This is MCP server for Claude that gives it terminal control, file system search and diff file editing capabilities
- **[awslabs/mcp](https://github.com/awslabs/mcp)** (`9,997★`) - Open source MCP Servers for AWS
- **[Gentleman-Programming/gentle-ai](https://github.com/Gentleman-Programming/gentle-ai)** (`9,793★`) - Gentle-AI configures the AI coding agents you already use: Claude Code, Cursor, OpenCode, Codex, Pi, and more. Choose persistent memory, Organic-Driven Development, curated skills, MCP se...
- **[homarr-labs/dashboard-icons](https://github.com/homarr-labs/dashboard-icons)** (`9,223★`) - 3,400+ curated icons and logos for dashboards and AI agents. SVG, PNG and WEBP on a free CDN, plus an MCP server for Claude Code, Codex, ChatGPT, Cursor, Hermes and OpenClaw.
- **[idosal/git-mcp](https://github.com/idosal/git-mcp)** (`8,542★`) - Put an end to code hallucinations! GitMCP is a free, open-source, remote MCP server for any GitHub project
- **[Gentleman-Programming/engram](https://github.com/Gentleman-Programming/engram)** (`8,424★`) - Persistent memory system for AI coding agents. Agent-agnostic Go binary with SQLite + FTS5, MCP server, HTTP API, CLI, and TUI.
- **[qybaihe/bla](https://github.com/qybaihe/bla)** (`8,389★`) - 🛡️ BLA (bla-agents / Blind LLM Agents) — Open-source Blue Defense MCP server & CLI protecting JS/TS, Electron ASAR, WASM, Python, Native Binaries, SQLite, GGUF/Safetensors & Android DEX a...
- **[webiny/webiny-js](https://github.com/webiny/webiny-js)** (`8,062★`) - Open-source, self-hosted CMS platform on AWS serverless (Lambda, DynamoDB, S3). TypeScript framework with multi-tenancy, lifecycle hooks, GraphQL API, and AI-assisted development via MCP...
- **[modelcontextprotocol/registry](https://github.com/modelcontextprotocol/registry)** (`7,542★`) - A community driven registry service for Model Context Protocol (MCP) servers.
- **[Coding-Solo/godot-mcp](https://github.com/Coding-Solo/godot-mcp)** (`6,919★`) - MCP server for interfacing with Godot game engine. Provides tools for launching the editor, running projects, and capturing debug output.
- **[jacob-bd/gemini-notebook-mcp-cli](https://github.com/jacob-bd/gemini-notebook-mcp-cli)** (`6,684★`) - Programmatic access to Gemini Notebook - via command-line interface (CLI), Model Context Protocol (MCP) server, and AI agent skills.
- **[kucherenko/jscpd](https://github.com/kucherenko/jscpd)** (`6,663★`) - Copy/paste detector for source code. 220+ languages, Rust engine, SARIF/HTML/badge reporters, GitHub Action, MCP server for AI agents.
- **[getsentry/MobileBuildMCP](https://github.com/getsentry/MobileBuildMCP)** (`6,630★`) - A Model Context Protocol (MCP) server and CLI that provides tools for agent use when working on iOS and macOS projects.
- **[bethington/ghidra-mcp](https://github.com/bethington/ghidra-mcp)** (`6,452★`) - Ghidra MCP Server — 200+ MCP tools for AI-powered reverse engineering. GUI plugin + headless server, lazy tool loading, convention enforcement, batch operations, Ghidra Server integration...
- **[Q00/ouroboros](https://github.com/Q00/ouroboros)** (`6,411★`) - Agent OS: the agent gets smarter on its own. We just hold the line: Interview-gated, staged evaluation, budgeted evolution loop. MCP server, 14 runtimes: Claude Code, Codex CLI, Gemini CL...
- **[sooperset/mcp-atlassian](https://github.com/sooperset/mcp-atlassian)** (`6,187★`) - MCP server for Atlassian tools (Confluence, Jira)
- **[btraceio/btrace](https://github.com/btraceio/btrace)** (`5,996★`) - Trace a running JVM in one line: no restart, nothing left behind. Production-safe dynamic tracing for Java 8–27, with an MCP server for coding agents.
