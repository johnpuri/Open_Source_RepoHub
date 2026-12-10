<div align="center">

# 🚀 Open Source RepoHub

> **A curated collection of open-source projects, tools, and resources for builders, developers, and AI enthusiasts.**

[![GitHub Stars](https://img.shields.io/github/stars/johnpuri33/Open_Source_RepoHub?style=for-the-badge&color=FFD700&labelColor=1a1a2e)](https://github.com/johnpuri33/Open_Source_RepoHub)
[![Last Updated](https://img.shields.io/badge/Updated-November%202026-blue?style=for-the-badge&labelColor=1a1a2e)](https://github.com/johnpuri33/Open_Source_RepoHub)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge&labelColor=1a1a2e)](LICENSE)

</div>


## 📌 Table of Contents

> 📎 Companion lists: **[50 Places to Launch Your Startup](LAUNCH-PLATFORMS.md)** — launch platforms, directories and communities. · **[SEO & Growth Playbooks](SEO-AND-PLAYBOOKS.md)** — tactics from reels that aren't repos (`.gov` backlinks, skill-section rules, research notes).

- [🧩 Agent Skills & Plugins](#-agent-skills--plugins)
- [🤖 AI Agents & Frameworks](#-ai-agents--frameworks)
- [💻 Coding & AI Development](#-coding--ai-development)
- [🎨 Front End & Design](#-front-end--design)
- [🕸️ Web Scraping & Data Extraction](#-web-scraping--data-extraction)
- [🕹️ Browser Automation](#-browser-automation)
- [📊 Token Usage & Cost Management](#-token-usage--cost-management)
- [🦜 Personal AI Assistants](#-personal-ai-assistants)
- [🌐 Public APIs & Resources](#-public-apis--resources)
- [🌍 Diversity in Open Source](#-diversity-in-open-source)
- [💼 Portfolio & Career Tools](#-portfolio--career-tools)
- [🏠 Self-Hosted Services](#-self-hosted-services)
- [🏡 Real Estate & Property Tech](#-real-estate--property-tech)
- [🔧 Infrastructure & DevOps](#-infrastructure--devops)
- [🛡️ Security & Pentesting](#-security--pentesting)
- [🧠 ML Models & Training](#-ml-models--training)

## 🧩 Agent Skills & Plugins

> Reusable skill packs and plugins that extend AI coding agents — Claude Code, Codex, Cursor, DeepSeek Harness, OpenClaw and **Hermes Agent**. For a skill that ships inside an app, see that app's row elsewhere; this section is for the skills themselves.

| Project | Description |
|---|---|
| [🛠️ Matt Pocock Skills](https://github.com/mattpocock/skills) | ⭐**341.9k** — Small, focused **Claude Code skills** by Matt Pocock — many narrow skills instead of one giant prompt, so the agent aligns on requirements before writing code. (MIT) (post Dgc5d_AEzFz) |
| [🛠️ skills](https://github.com/VictorMccormick/skills) | ⭐292.6k — Skills for Real Engineers, straight from the author's .agents directory (from syntaix.ai post DehfepDkqmj) |
| [🔧 agent-skills](https://github.com/addyosmani/agent-skills) | ⭐**123.3k** — Addy Osmani's **production-grade engineering skills** library — the handbook for writing skills of your own rather than just consuming them. (MIT) (post Dgc5d_AEzFz) |
| [✨ awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) | ⭐80.5k — Curated list of Claude Skills, resources and tooling (from reel DeR3K9LAq97 "Composio skills") |
| [🎞️ claude-animation-skills](https://github.com/artemnovitckii/claude-animation-skills) | ⭐1.4k — Eleven Claude Code skills that make animations for reels with no footage: low-poly, Minecraft-style, kinetic type and more (MIT) |
| [🎼 Conductor](https://github.com/gemini-cli-extensions/conductor) | ⭐3.9k — **Spec-Driven Development plugin** for AI coding agents (Antigravity, Claude Code, Gemini CLI): "measure twice, code once." Turns the agent into a proactive PM on a strict **Context → Spec & Plan → Implement** lifecycle, treating context as a managed artifact beside the code so the repo becomes the single source of truth rather than relying on conversation memory. Apache-2.0, Python. ⚠️ Last push Sept 2026 — slower cadence than the other entries, though the protocol itself is stable. (from codehype_ carousel DgP6uvfk1ns) |
| [🔁 ralph-loop-for-antigravity](https://github.com/abhishekbhakat/ralph-loop-for-antigravity) | ⭐74 — VS Code extension running **Antigravity in a Ralph loop**: spawns a fresh session per iteration and externalises memory to files (`PRD.md` tasks, `progress.txt`) so context never rots. Each pass reads tasks, completes exactly **one**, appends progress, commits, repeats until done or max iterations. Community issue tracker — ⚠️ the repo holds only `README`, `LICENSE` and `knowledge_base/`, **no source**; the extension itself is distributed separately. MIT. For the maintained general version see [ralph-claude-code](https://github.com/frankbria/ralph-claude-code) (⭐9.8k, MIT, Shell). (from codehype_ carousel DgP6uvfk1ns) |
| [📱 LumReels](https://github.com/lumtekvn/lumreels) | ⭐632 — **Text → 1080×1920 vertical video in 100+ styles**, no stock footage and no templates: the AI *codes* a new HTML/SVG/WebGL scene per video, then renders an MP4 with synthesized music, ~30 sound effects and voice-over (Kokoro English / VieNeu Vietnamese, running locally; edge-tts fallback; mixed to −14 LUFS). Each style is a **text file** (palette, fonts, layout, beat timing), not a video. Up to 12 styles at once from one input. **Built for agents** — MCP server, CLI and REST, so Claude/Codex/any agent can create, preview, render, schedule and drop the MP4 into Drive. 3 s–10 min; every frame is a pure function of time, so renders are deterministic. Also beta: talking-head edit (Whisper large-v3 + Claude cuts pauses/retakes, word-timed captions, 9:16 face-tracking reframe) and long-video→reels (podcast up to 4 h, scored 0–100). ⚠️ Needs an **Anthropic key or Claude Code login** — the AI writes each scene, so it is not fully offline. ⚠️ Web UI is Vietnamese-only for now (API/CLI/MCP are English). Node 22+, ffmpeg, Chrome. MIT (from gittrend.io reel Dgv5M6QsJpN) |
| [🎬 Cinematic Skill](https://github.com/Moh4696/cinematic-skill) | ⭐1.7k — **Narrated cinematic films built entirely from code** by exploraX, the one behind the "Claude makes full documentaries" reels. Ask for "a 90 second documentary about the Wright brothers" and it writes the script, records a voice, finds **public-domain photos with their licences**, and builds one continuous camera move over a single designed world — stamps slam, highlighters swipe and numbers roll up **on the exact word the narrator says**, ending with sound effects, optional score and burned-in captions. Nothing is generated video: every frame is drawn by **Skia in Python**, so renders are deterministic, edits are cheap and a new voice re-times the whole film. Works with Claude Code, Codex, Cursor, Gemini CLI and OpenCode. MIT, Python. `Moh4696/open-3d-skills` above is the same author. (from Techdaily.ai reel 1Fx8PriScG) |
| [🎞️ purffle-shorts](https://github.com/Chamanrajragu/purffle-shorts) | ⭐143 — Open-source **faceless YouTube Shorts generator** in Python: any LLM (GPT, Claude, Gemini, Ollama) writes the script, then TTS + stock footage or AI images + **word-synced captions**; also does Reddit story videos, text-message chat videos, podcast/long-video clipping to shorts. **Ships an MCP server** (`plan_ideas`, script, upload) so an agent can plan 10 ideas from real YouTube search demand, generate, then **auto-upload and schedule to YouTube Shorts** — the exact "autopilot" loop the promo reels demo. TikTok and Reels ready. MIT, Python. ⚠️ Fourth-party upload credentials required for the autopilot step. (from Faceless Launchpad reel 1A6DT6MXSh) |
| [🎮 godogen](https://github.com/htdt/godogen) | ⭐7.4k — Skills for Claude Code, Codex and Antigravity to build games and anything else a game engine renders, from a prompt (MIT) |
| [📬 boring-marketing-skills](https://github.com/boringmarketer/boring-marketing-skills) | ★903 — **Exactly 32 verified marketing skills** (counted: 32 `SKILL.md` files) for Claude Code/Codex, MIT, no paid tool required. Positioning, copy, landing pages, SEO, AI-search, ads, email, content — plus a **local-business pack** that is the same workflow as the "Claude killed cold calling" pitch: `find-local-clients` picks one trade + one town, gathers businesses from free sources (search, licence lists, directories, map pack checked by hand), then ranks who is losing the most customers with a can-pay tier and one evidence-backed problem each; `pitch-the-fix` finds the owner and writes a ~120-word email about one broken thing plus two follow-ups. Optional keys (Places/Firecrawl/Treg) enhance it but are not required. Created 16 Nov 2026. |
| [🔎 github-locker-mcp](https://github.com/zer0person/github-locker-mcp) | ★2 — MCP server over the public GitHub.Locker catalog: 8,000+ repos with 300+ stars, each with a plain-language Q&A summary written from its README, re-ranked daily by stars gained. Tools `search_projects` (by task, every word must match), `trending_projects` (day/week/month) and `get_project` (`owner/repo` → summary, stars, licence, platform FAQ). Read-only, no account, no API key. **Hosted endpoint, not local code** — `plugin.json` self-declares `"trust": "untrusted"` and points at `https://github.locker/mcp`. Works from any shell with one `curl` POST, so the plugin is optional. MIT. Created 27 Nov 2026. |
| [🎥 MotionClone](https://github.com/LPengYang/MotionClone) | ⭐619 — ICLR 2025 reference implementation of training-free motion cloning for controllable video generation. ⚠️ research code, no LICENSE file |
| [🛡️ security-audit-skill](https://github.com/cloudflare/security-audit-skill) | ⭐76.2k — Cloudflare's coding-agent skill for multi-phase security audits with independently verified, machine-readable findings (MIT, from bestapps.ai post Ddtin7OjDg_) (from carousel Df934_WH2mt) |
| [🤖 humanizer](https://github.com/blader/humanizer) | ⭐**78.0k** — Removes the **AI smell** from generated writing — strips the tells that make text read as machine-written. (MIT) (post Dgc5d_AEzFz) |
| [📣 marketingskills](https://github.com/coreyhaines31/marketingskills) | ⭐**65.0k** — **Copywriting, SEO and growth** skills for AI agents — landing page audits, cold email, welcome sequences, CRO. (MIT) (post Dgc5d_AEzFz) |
| [🧬 Scientific Agent Skills](https://github.com/K-Dense-AI/scientific-agent-skills) | ⭐48k — 177 ready-to-use validated skills plus 100+ scientific databases for biology, chemistry, medicine, and drug discovery; works with Cursor, Claude Code, Codex, Pi, Antigravity and the open Agent Skills standard |
| [🤖 anthropic-cybersecurity-skills](https://github.com/mukul975/anthropic-cybersecurity-skills) | ⭐35.3k — 817 structured cybersecurity skills for AI agents · Mapped to 6 frameworks: MITRE ATT&CK, NIST CSF 2.0, MITRE ATLAS, ... (from post DdoRKQUAdeM) |
| [💼 knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) | ⭐33.2k — Open-source plugins for knowledge workers to use in Claude Cowork (GitHub trending monthly #9, Oct 2026) |
| [🌑 Obsidian Skills](https://github.com/obsidianmd/obsidian-skills) | ⭐57.4k — Claude works inside your Obsidian vault (from shwetacreates carousel Dghtn49ibkp) |
| [📈 Claude SEO](https://github.com/AgriciDaniel/claude-seo) | ⭐35.2k — 28 sub-skills for full SEO audits (from shwetacreates carousel Dghtn49ibkp) |
| [📢 Claude Ads](https://github.com/AgriciDaniel/claude-ads) | ⭐11.6k — Paid-media skills across 12 ad platforms (from shwetacreates carousel Dghtn49ibkp) |
| [🎯 GEO SEO](https://github.com/zubair-trabzada/geo-seo-claude) | ⭐12.2k — Get your site cited in AI answers (from shwetacreates carousel Dghtn49ibkp) |
| [skills](https://github.com/emilkowalski/skills) | ⭐32.2k — Skills for Designers and Engineers. |
| [awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) | ⭐31.9k — A curated collection of 1000+ agent skills from official dev teams and the community, compatible with Claude Code, Codex, Gemini CLI, Cur... |
| [reverse-skill](https://github.com/zhaoxuya520/reverse-skill) | ⭐29.2k — Reverse Engineering / Authorized Penetration Testing / Security Research Skill Router Pack AI-powered routing + On-demand toolchain boots... |
| [book-to-skill](https://github.com/virgiliojr94/book-to-skill) | ⭐25.5k — Turn any technical book PDF into a Claude Code skill — ready to study, reference, and use while you work. |
| [🎨 ai-design-skills](https://github.com/elayadesign/ai-design-skills) | ⭐15.5k — Design skills for AI coding tools (Claude Code, Cursor, Codex, Windsurf): **landing-page-design** (intake questions, page structure, conversion copy + full visual system for type/spacing/radius/motion) and **figma-designer** (real Figma structure — variables, named text styles, auto layout, components with every state). Install via `npx skills add elayadesign/ai-design-skills`. MIT; sibling repo `redesign-skill` for upgrading existing sites (from reel DfYJGHxKsL2) |
| [🚫 unslop](https://github.com/heydamir/unslop) | ⭐25.2k — Claude Code / Codex / Antigravity skill that turns vibecoded, AI-looking UI into a designed interface: audits every slop tell (purple gradients, glows, emoji labels, shouty copy, uneven spacing), proposes a direction from your product, then fixes in 9 named passes (spacing→color→icons→copy→type→layout→details→visuals→motion) in React/Vue/Svelte/Tailwind/plain CSS, even from a live URL. Optional square <10 s story video (Playwright + ffmpeg). Also a writing variant (theclaymethod/unslop) for de-AI-ing prose (CC-BY-4.0 — credit + link required even commercially; from reel DffJDq9hen- and DgM5WWRTAx3) |
| [🖱️ plugins](https://github.com/cursor/plugins) | ⭐14.2k — Cursor plugin specification and official plugins (GitHub trending monthly #10, Oct 2026) |
| [awesome-dsh-plugin](https://github.com/awesome-dsh-plugin/awesome-dsh-plugin) | ⭐12.3k — A curated list of plugins for DeepSeek Harness (dsh) · DeepSeek Harness 插件精选列表 |
| [🔍 open-seo-mcp-skills](https://github.com/Ryze-AI-Adgent/open-seo-mcp-skills) | ⭐10.7k — Free SEO MCP server + open skills for Claude: keyword research, rank tracking, audits, backlinks and AI-visibility (GEO), computed from your own Search Console / GA4 / ads data rather than a reseller's index. `claude mcp add ryze --transport http https://connector.get-ryze.ai/mcp` (MIT, Shell; from reel DgIMBzhx90H) |
| [Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | ⭐10.5k — A Claude Code skill bundle for bug hunting and external red-team work - 82 skills, 15 slash commands, 681 disclosed-report patterns curated across 24 core vulnerability classes, plus enterprise identi (MIT) |
| [🧬 replica-skill](https://github.com/Jakeschincariol/replica-skill) | ⭐6.6k — 11 free Claude skills that clone any app: reverse-engineer it, rebuild it, test it for bugs |
| [claude-trading-skills](https://github.com/tradermonty/claude-trading-skills) | ⭐5.2k — Claude Code skills for equity investors and traders — market analysis, technical charting, economic calendars, screeners, and trading strategy development. (MIT) |
| [SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator) | ⭐4.3k — Multi-tier framework for evaluating AI agent skills and plugins with quality gates, security scanning, harness compatibility checks, semantic overlap detection, synthetic evaluation dataset generation (Apache-2.0) |
| [🎨 make-interfaces-feel-better](https://github.com/jakubkrehel/make-interfaces-feel-better) | ⭐3.9k — Agent skill with design-engineering principles for polished interfaces (from reel DeR3K9LAq97) |
| [🦀 SkillClaw](https://github.com/AMAP-ML/SkillClaw) | ⭐2.7k — Agent skills that evolve from every real interaction across sessions, agents and devices (from reel DeR3K9LAq97) |
| [unlazy](https://github.com/Leonxlnx/unlazy) | ⭐2.2k — Anti-laziness skill for AI agents. Core: the Depth Tree method, which splits a task N layers deep and gives every leaf the full time budg... |
| [effective-html](https://github.com/plannotator/effective-html) | ⭐2.1k — Agent skills for useful HTML artifacts, wireframes, interactive prototypes, plans, and diagrams. |
| [💼 LinkedIn Agent Skill](https://github.com/Jakeschincariol/linkedin-agent-skill) | ⭐2.1k — Eleven free Claude skills that run a whole LinkedIn account: posts off 21 hook formulas, comments, replies, profile score, weekly plan, plus `/li-human` humanizer that strips AI patterns and zero-width hidden characters (MIT; from reel DeWmkUKBpBO) |
| [📸 Instagram Agent Skill](https://github.com/Jakeschincariol/instagram-agent-skill) | ⭐12.4k — **13 verified Claude skills** (counted: 13 `SKILL.md`) that run an Instagram account, MIT, no signup or API key. Sibling of the LinkedIn skill below. `/ig-reel` turns one idea into a Reel off **26 scored hook formulas** (counted in `hooks.json`: Cost Confession, Negative Command, Nobody Tells You, The Replacement, Time Collapse …); `/ig-viral` ranks what beats each account's own median and names the formula; `/ig-caption` lints the caption and shows the 125 chars the feed displays; `/ig-carousel`, `/ig-story`, `/ig-profile` (12-part rubric, /100), `/ig-plan`, `/ig-comment`, `/ig-reply`, `/ig-dm`, `/ig-repurpose`, `/ig-audit`, and `/ig-human` — a humanizer that strips em dashes, slop vocabulary and invisible watermark characters, then scores against a 5-check panel. Five dependency-free local Python tools run on your text, nothing uploaded. **Writes, never posts** — you approve. ⚠️ **Dormant since v1.0** — both commits landed 2026-09-13 and nothing since (2 months), 87 open issues including spam. Fork it if you depend on it. |
| [📞 Twring](https://github.com/saasagelabs/twring) | ★18 — Give your AI agent a **live voice on your phone**: iPhone/Android app plus a self-hostable server (TypeScript, LiveKit + Deepgram). Install as a Hermes platform — `hermes plugins install twring`, `hermes twring link` — and it appears alongside Telegram, except you can talk: two-way calls, typed chat in the same thread, voice-or-tap approval of risky commands, and cron jobs can deliver to `twring` so your phone rings with the result. Twring does the speech only; Hermes keeps its own model, memory, tools and permissions, and **silence means no** on approvals. Also adapters for Claude Code, Codex and OpenAI-compatible REST agents. 1,816 files, 23.7k-char security doc (SSRF hardening, sealed keys, redacted approvals). Apache-2.0, in the curated Hermes catalog as `community`. **Needs an invite** (twring.com/beta) and free only while it launches — self-hosting will carry a yearly ring-service charge. |
| [🛠️ Herk Edit Kit](https://github.com/nateherkai/herk-edit-kit) | ⭐1.9k — Video-editing skills for AI coding assistants (Codex, Claude Code): cut dead air, add captions, place B-roll, motion graphics via natural-language instructions (from @syntaix.ai carousel DerBr2vCehg) |
| [claude-blog](https://github.com/AgriciDaniel/claude-blog) | ⭐1.8k — Claude Code blog skill suite: 30 sub-skills, 5 agents, 5-gate v1.9.0 Blog Delivery Contract, dual-optimized for Google rankings and AI ci... |
| [📚 tutor-skills](https://github.com/bevibing/tutor-skills) | ⭐1.3k — Claude Code skill that turns PDFs, docs, and codebases into Obsidian study vaults (MIT, from syntaix.ai carousel DdwWsGUiaY3) |
| [🎬 ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | ⭐12.2k — Agent skill giving your AI coder a local video editor: cut, join, captions via ffmpeg |
| [🎨 Higgsfield Skills](https://github.com/higgsfield-ai/skills) | ⭐1.0k — Official agent skills for Higgsfield AI video and image generation, Seedance models, and visual branding across Claude Code, Cursor, and Codex |
| [▶️ youtube-skills](https://github.com/ZeroPointRepo/youtube-skills) | ⭐962 — YouTube transcript API skills for AI agents: transcripts, search, workflow automation (MIT, from syntaix.ai carousel DdwWsGUiaY3) |
| [claude-council](https://github.com/hex/claude-council) | ⭐662 — Claude Code plugin that asks several AI coding agents the same question and shows their answers side by side. Gemini, OpenAI, Grok, Perpl... |
| [backlink_skills](https://github.com/flaqai/backlink_skills) | ⭐556 — Awesome skills for submitting url to free websites. Get more backlinks for your website to get more traffic. |
| [evals-skills](https://github.com/ai-evals-course/evals-skills) | ⭐435 — Skills that guide AI coding agents to help you build product-specific AI evals. |
| [🕵️ detect-skill](https://github.com/resemble-ai/detect-skill) | ⭐98 — Agent skill for deepfake detection and media safety: AI-generated audio, images, video (from reel DeR3K9LAq97 "Resemble Detect") |
| [antigravity-plugin-context-mode](https://github.com/Domush/antigravity-plugin-context-mode) | ⭐77 — Reduce context size by 90%+ *and* make your agent smart |
| [🌐 OmniSocials Agent Skills](https://github.com/OmniSocials/omnisocials-agent-skills) | ⭐26 — Multi-platform social media skills and CLI for AI agents (Claude Code, Cursor, Codex, Gemini CLI) to create, schedule, and publish posts across 11 platforms via OmniSocials API |
| [🖨️ printwatch](https://github.com/clawsyndicate/printwatch) | ⭐3 — Hermes Agent plugin: control 3D printers over LAN — Anycubic Kobra (stock LAN Mode, clean-room protocol) + Klipper/Moonraker, no cloud or rooting (Python) (from post DfZxxYxFRcn) |
| [🦴 Caveman](https://github.com/JuliusBrussee/caveman) | ⭐**125.4k** — Token saver: terse replies plus compression of what the agent reads. ⚠️ The viral "65% fewer output tokens" is **not** in the repo — its own numbers are 3% shorter than 'be concise', 8.5% fewer output tokens per JetBrains, with the real 42.9% saving coming from reading less. (Apache-2.0) (post Dgc5d_AEzFz) |
| [🦞 Pokee OpenClaw Skill](https://github.com/Pokee-AI/pokee-deep-research-openclaw-skill) | Deep research integration for the OpenClaw framework |
| [🛠️ Anthropic Skills](https://github.com/anthropics/skills) | ⭐**205.5k** — The **official** Anthropic starter pack for extending Claude — documents, spreadsheets, slides, PDFs and design workflows. Start here before third-party packs. (no licence declared) (post Dgc5d_AEzFz) |
| [🎓 Academic Research Skills](https://github.com/Imbad0202/academic-research-skills) | Curated AI skills optimized for scientific writing and academic research |
| [🔧 taste-skill](https://github.com/Leonxlnx/taste-skill) | ⭐**126.7k** — Design **taste** skill — stops agents producing generic AI-looking UI by giving opinionated type, spacing and colour direction. (MIT) (post Dgc5d_AEzFz) |
| [🎨 taste-skill](https://github.com/senlindesign/taste-skill) | ⭐558 — Claude Code skill that reverse-engineers any site's design taste into concrete tokens + opinionated trade-offs — the WHY, not just WHAT (JavaScript; featured in codewithaltin 10-repos post DfrsUrYiPFW) |
| [🎯 emilkowalski/skills](https://github.com/emilkowalski/skills) | ⭐63.7k — Design-engineering skills from the maker of Sonner & Vaul: which elements deserve animation, correct easing/duration, and the invisible details that make UI feel finished (from creative_vaani "42 things to install in Claude" DgpsrVdE9xD) |
| [🔧 nature-skills](https://github.com/yuan1z0825/nature-skills) | 符合nature论文学术表达和科研绘图的Skill |
| [🤖 codex-plugin-cc](https://github.com/openai/codex-plugin-cc) | Use Codex from Claude Code to review code or delegate tasks. |
| [🤖 claude-skills](https://github.com/alirezarezvani/claude-skills) | 345 Claude Code skills & agent skills & plugins (30+ Agents, 70+ custom commands, 330+ skills, customizable reference... |
| [🔧 guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill) | AI-agent Skill for generating polished HTML slide decks: editorial magazine and Swiss layouts, image prompts, social ... |
| [🔧 skills](https://github.com/davidondrej/skills) | access to david ondrej's personal agent skills |
| [📊 Product-Manager-Skills](https://github.com/deanpeters/Product-Manager-Skills) | 68 battle-tested product-management frameworks (opportunity-solution trees, PRDs) as agent skills for Claude Code / Cowork |
| [🎬 clipify](https://github.com/louisedesadeleer/clipify) | Claude skill to transform long-form videos into social-ready clips |
| [🎨 UI/UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | ⭐**160.4k** — Design intelligence for agents: dozens of **UI styles**, design rules for web and mobile, palettes and font pairings. (MIT) (post Dgc5d_AEzFz) |
| [🌍 scroll-world](https://github.com/oso95/scroll-world) | Agent skill that turns any brand into a scrollable, scroll-scrubbed 3D world landing page |
| [🏗️ Archify](https://github.com/tt-a1i/archify) | ⭐**105.3k** — Turns an idea, plan or codebase into an **interactive diagram** or one-page answer, with dark/light themes and SVG/PNG export. (Apache-2.0) (post Dgc5d_AEzFz) |
| [🔎 last30days-skill](https://github.com/mvanhorn/last30days-skill) | ⭐**81.9k** — Researches any topic across **Reddit, X, YouTube, TikTok, HN and Polymarket** limited to the **last 30 days**, then synthesizes one report. (MIT) (post Dgc5d_AEzFz) |
| [📄 resume-tailoring-skill (amanattar)](https://github.com/amanattar/resume-tailoring-skill) | Claude skill for AI-powered resume customization |
| [📄 resume-tailoring-skill (varunr89)](https://github.com/varunr89/resume-tailoring-skill) | Forked variant with additional workflow improvements |
| [🛸 antigravity-awesome-skills](https://github.com/sickn33/antigravity-awesome-skills) | Collection of creative AI skills and prompts |
| [🤖 andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills) | ⭐**239.2k** — A single **`CLAUDE.md`** file of rules that fixes bad agent habits, distilled from Andrej Karpathy's observations: think first, keep it simple, surgical changes, stay goal-driven. ⚠️ Unmaintained since Apr 2026, no licence. (no licence declared) (post Dgc5d_AEzFz) |
| [deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) | ⭐194k — DeepSeek Harness: Everything is a Plugin. |
| [🤖 DeepSeek-Bot](https://github.com/Fei2411/DeepSeek-Bot) | ⭐2.5k — Bot plugin for DeepSeek Harness: create bots by talking, Chief main bot, group chats, per-bot memory (Apache-2.0; from gittrend.io reel DelFvATjIvb) |
| [codex](https://github.com/openai/codex) | ⭐118k — Lightweight coding agent that runs in your terminal |
| [AgnesAI-Models](https://github.com/AgnesAI-Labs/AgnesAI-Models) | ⭐4.4k — Official Agnes AI gateway and model catalog for OpenAI-compatible text, image, video, and agent workflows. |
| [dsh-desktop](https://github.com/anywhere-labs/dsh-desktop) | ⭐20.2k — 为 DeepSeek Harness (DSH) 插件生态打造的现代化桌面端解决方案。万物皆「插件」，桌面本身也是「插件」。 |
| [claude-plugins-community](https://github.com/anthropics/claude-plugins-community) | ⭐1.6k — Community plugin marketplace for Claude Cowork and Claude Code. Read-only mirror — submit plugins at clau.de/plugin-directory-submission. |
| [maka](https://github.com/apache/maka) | ⭐2.9k — Apache Maka (Incubating) is a local-first AI agent workspace. Model messages, tool calls, tool results, permission decisions, and termina... |
| [pi](https://github.com/earendil-works/pi) | ⭐96.7k — AI agent toolkit: unified LLM API, agent loop, TUI, coding agent CLI |
| [openmuse](https://github.com/CopilotKit/openmuse) | ⭐2.3k — Personal agent with a browser, terminal, files, and work that keeps going, built with CopilotKit |
| [DeepSeek-Balance-Whale-Widget](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget) | ⭐876 — DeepSeek Harness（DSH）一只住在 DSH 界面右下角的小鲸鱼娘，帮你盯着DeepSeek账户余额。QQ弹弹，支持拖拽吸附、左吸附翻转、数字滚动动画，随界面自动启用，建议直接喊来你的dsh安装 |
| [dsh-market](https://github.com/dsh-market/dsh-market) | ⭐2.2k — The plugin market inside DeepSeek Harness — browse, search, one-click install · DSH 可视化插件市场 |
| [hax](https://github.com/OleksandrChekhovskyi/hax) | ⭐633 — A minimalist, terminal-native coding agent written in C. |
| [ai-agent-book](https://github.com/bojieli/ai-agent-book) | ⭐42.1k — 《深入理解 AI Agent：设计原理与工程实践》（李博杰 著）开源主仓库：全书正文、编译版 PDF 与按章配套代码 |
| [open-connector](https://github.com/oomol-lab/open-connector) | ⭐5.2k — Open-source auth gateway connecting 1000+ SaaS providers to AI agents through SDK, CLI, MCP, HTTP, and OpenAPI. |
| [ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | ⭐48.8k — Learn it. Build it. Ship it for others. |
| [🎯 i-have-adhd](https://github.com/ayghri/i-have-adhd) | ⭐**65.2k** — Output style that stops the agent **burying the answer**: answer first, every single time, no preamble. (MIT; updated from stale 23.9k — the post's 63k was closer to reality than our old row.) (post Dgc5d_AEzFz) |
| [ai-memory](https://github.com/akitaonrails/ai-memory) | ⭐4.6k — Solution for long term memory for agent coding CLIs and to facilitate handoff between different agent vendors |
| [oh-my-pi](https://github.com/can1357/oh-my-pi) | ⭐27.2k — ⌥ Coding agent with the IDE wired in |
| [skillsbench](https://github.com/benchflow-ai/skillsbench) | ⭐1.7k — SkillsBench evaluates how well skills work and how effective agents are at using them. |
| [⚙️ ECC](https://github.com/affaan-m/ECC) | ⭐**318.3k** — Agent harness **performance optimization system**: skills, instincts, memory, security and research-first development in one bundle. (MIT) (post Dgc5d_AEzFz) |
| [codex-chatgpt-web](https://github.com/miuuyy/codex-chatgpt-web) | ⭐1.5k — Use ChatGPT Web (including Pro) as a native model in the Codex app — with context, tools, streaming and images beyond Codex usage limits. |
| [trueforge](https://github.com/truefoundry/trueforge) | ⭐4.1k — The open-source agent harness - the runtime layer that turns an LLM into a working agent. |
| [🧰 harness2](https://github.com/google-research/harness2) | ⭐15.2k — Google Research recursive agent-harness system: keeps the model frozen and builds all logic around it (prompts, middleware, plugins); auto-improves via propose/probe/compose, +11.5 pts on WorkBuddy-Bench (Python, Apache-2.0; from @citysignal reel DepnbyJsLYK) |
| [Screendrop](https://github.com/fayazara/Screendrop) | ⭐1.3k — A beautiful screenshot + screen recording + Loom alternative - all native, self hostable and free. |
| [AI-Youtube-Shorts-Generator](https://github.com/SamurAIGPT/AI-Youtube-Shorts-Generator) | ⭐4.7k — Open-source alternative to Opus Clip, Vidyo.ai, Klap & SubMagic. Turn long-form YouTube videos into viral 9:16 shorts using LLM highlight... |
| [📊 diagram-design](https://github.com/cathrynlavery/diagram-design) | ⭐**80.3k** — **Editorial diagram types** for Claude Code/Codex as self-contained HTML + SVG — no shadows, no Mermaid. Draws sharp, clean diagrams. (MIT) (post Dgc5d_AEzFz) |
| [img2threejs](https://github.com/img2threejs/img2threejs) | ⭐13.7k — Rebuild the object in a reference image as a code-only, procedural, quality-gated, animation-ready Three.js model. Token-efficient image-... |
| [animal-island-ui](https://github.com/guokaigdg/animal-island-ui) | ⭐4.4k — Animal Crossing-style React UI component library, inspired by Nintendo's game visuals Vue version available.  Animal 风格的 React 组件库 灵感来源于任... |
| [Pekingman](https://github.com/osama-fawad/Pekingman) | ⭐1.2k — A clean, responsive HTML template that presents a personal portfolio with smooth scrolling, a grid gallery, and a contact form. The desig... |
| [dembrandt](https://github.com/dembrandt/dembrandt) | ⭐3.2k — Extract any website’s design system into tokens in seconds: logo, colors, typography, borders & more. One command. |
| [sony-vegas-pro-nexus](https://github.com/spikesocialmagnify/sony-vegas-pro-nexus) | ⭐406 — Sony Vegas Pro Nexus |
| [Financial-API](https://github.com/HiThink-Tech/Financial-API) | ⭐1.8k — 同花顺官方 A股金融数据服务，提供股票实时行情、历史行情、财务报表、指数、板块、涨停等数据，适用于 AI Agent、量化研究和应用开发，支持 API、MCP、CLI 和 Python。Official Tonghuashun (HiThink) A-share finan... |
| [solomd](https://github.com/zhitongblog/solomd) | ⭐912 — A markdown editor — and the bridge to your LLM. Local-first, MIT, ~15 MB. Bundled MCP server lets Claude Code / Codex / Cursor drive your... |
| [waku](https://github.com/egoist/waku) | ⭐1.2k — ⚡ A native app for all your coding agents. |
| [proliferate](https://github.com/proliferate-ai/proliferate) | ⭐382 — The open-source AI IDE for Claude Code, Codex, OpenCode, and more. Run agents in parallel, locally or in the cloud, and build reusable wo... |
| [gpuix](https://github.com/remorses/gpuix) | ⭐1.1k — Node.js & React bindings for Zed GPUI. |
| [codiff](https://github.com/nkzw-tech/codiff) | ⭐1.3k — a fast local diff viewer |
| [nodeterm](https://github.com/eneskirca/nodeterm) | ⭐1.2k — Node-based terminal manager for AI coding agents — tmux-backed terminals and parallel agent sessions as draggable nodes on an infinite pa... |
| [plane](https://github.com/makeplane/plane) | ⭐62.4k — 🔥🔥🔥 Open-source Jira, Linear, Monday, and ClickUp alternative. Plane is a modern project management platform to manage tasks, sprints, do... |
| [hermes-browser-extension](https://github.com/abundantbeing/hermes-browser-extension) | ⭐1.4k — Browser-native side panel for Hermes Agent — connect web context to your local Hermes runtime. |
| [scriptcat](https://github.com/scriptscat/scriptcat) | ⭐5.2k — ScriptCat, a browser extension that can execute userscript; 脚本猫，一个可以执行用户脚本的浏览器扩展 |
| [🎨 hallmark](https://github.com/Nutlope/hallmark) | ⭐65.1k — Anti-AI-slop design skill for Claude Code, Cursor, and Codex (from sansser.ai reel DgNJdLjB5Mq) |
| [🎬 MotionSites Web Builder](https://github.com/Motionsites-AI/claude-skill) | ⭐3k — Free Claude skill that builds cinematic landing pages from 16 real MotionSites designs: 76 hero background videos on contact sheets, 55+ technique recipes with working code (seamless video loops, liquid glass, mouse-scrubbed video, Three.js 3D), taste rules with real numbers, plus a screenshot-and-fix QA step. Works in React/Next/Vite or a single index.html; prompt mode for Lovable/Bolt/v0/Cursor. ⚠️ NOASSERTION licence (from Charles Liu FB reel 2363260394512708) |
| [🧩 21st MCP](https://github.com/21st-dev/magic-mcp) | ⭐6.7k — Search **10,000+ React/Tailwind components and templates** and pull them straight into Claude Code, Cursor, Codex, Windsurf or VS Code. ⚠️ **The repo is now a compatibility proxy**: Magic MCP was replaced by the unified *21st MCP*, installed via `npx @21st-dev/cli@latest init --client claude` (also cursor, codex, vscode, windsurf), or added as a plain HTTP MCP server at `https://21st.dev/api/mcp`. ⚠️ **It is not key-free** — you need a free-tier 21st.dev API key, and **all old Magic API keys were reset** and no longer work anywhere. Old `@21st-dev/magic` configs keep running through the proxy. ISC, TypeScript. From reel Dgc2pEQAIr2 |
| [📐 Hairline](https://github.com/lucasmarkes/hairline) | ⭐4.3k — **33 isometric line figures that answer the pointer** — delicate SVG line drawings that react to cursor position, for React or anything with a DOM. This is the *animation* one from the reel, **not** the similarly-named finance component library (`Hubertformin/hairline`, ★1). `npm i @lucasmarkes/hairline` (v0.5.1, 6 releases), MIT, TypeScript, topics `isometric`/`svg`/`shadcn`. ⚠️ The reel calls it one of *"5 Claude plugins"* — it is **not a plugin**: it is a standalone npm/SVG component package with no Claude or MCP integration, so the agent will not reach for it by itself. From reel Dgc2pEQAIr2 |
| [🍋 squeezevid](https://github.com/tahayusufkomur/squeezevid-mcp) | ⭐0 (new) — Hermes plugin + MCP connector that answers **"will this video upload?"** with verified per-platform limits: Discord 20 MB free (target 19 MB @720p), WhatsApp 64–100 MB (target 60 MB), Gmail 25 MB (target 10 MB), TikTok ~72 MB on Android vs 287 MB on iOS (target 72 MB so it works everywhere), Instagram Reels ~650 MB, X free tier 512 MB / 2 min 20 s, Telegram 2 GB free. Also plans target-size bitrate and builds shell-safe 1-pass/2-pass FFmpeg commands. **Endpoints independently curl-tested** — `get_platform_upload_limits` returns all 7 platforms live. MIT, catalog `1.0.0 @ 9fc01b1b`, needs `hermes >=0.21.6`; hosted-only with no local runtime code, but the package self-declares `trust: untrusted` and the remote tool inventory is **not covered by the pinned SHA**. Install: `hermes plugins install squeezevid --enable`. From reel DgUPkN1tAnk |
| [🎬 make-the-film](https://github.com/JamesDimachkie/make-the-film) | ⭐638 — **57-line Agent Skill** that makes a short film from one sentence: the agent writes custom renderers in code (NumPy, OpenGL/GLSL shaders, Skia, Cairo, Pillow) and **synthesizes picture + music + sound on the same clock** — no AI image/video models, no Blender, no Remotion, no templates. Five-step workflow (find what happens → proof the biggest doubt → workprint → look/name/change → verify the master by measurement: clean decode, exact duration, A/V sync, loudness headroom). Works with Claude Code, Codex, Cursor, Gemini CLI, Copilot, OpenCode. Install: `npx skills add JamesDimachkie/make-the-film`. **Needs `ffmpeg`/`ffprobe`; a strong NVIDIA GPU recommended** (CPU-only OK for crisp 2D/pixel/vector) — companion `colab-gpu` skill rents a Colab GPU for renders. Apache-2.0, created 29 Nov 2026. |
| [🎞️ hyperframes](https://github.com/heygen-com/hyperframes) | ⭐97.4k — Open-source AI video editor: edit your own footage or create/remake any video from Claude Code, Codex or other agents — write HTML, render MP4 with motion graphics (from aiagently 10-repos carousel Dgihm7dCEY8) |
| [💯 Slavingia Skills](https://github.com/slavingia/skills) | ⭐11.3k — **10 verified Claude skills** (counted: 10 `SKILL.md`) distilling *The Minimalist Entrepreneur*: `/first-customers` (sell one by one — friends → community → cold outreach, the concentric circles that actually grew Gumroad), `/validate-idea`, `/find-community`, `/mvp`, `/pricing`, `/marketing-plan`, `/processize`, `/company-values`, `/grow-sustainably`, `/minimalist-review`. Install as a Claude Code plugin. ⚠️ **No LICENSE file in the repo** — default copyright applies, so it is source-available rather than open source; fine to use locally, not to redistribute. Dormant since 14 Apr 2026 despite 11k stars. (from reel DgmBH-juAli) |
| [📱 Kapso Agent Skills](https://github.com/gokapso/agent-skills) | ⭐235 — **4 verified skills** (counted: 4 `SKILL.md`) teaching Claude Code/Codex to work with **WhatsApp's official Meta Cloud API**: `integrate-whatsapp` (webhooks, messages, templates, flows), `automate-whatsapp` (workflows, agents, functions, databases), `observe-whatsapp` (log search, delivery debugging, health checks), `integrate-whatsapp-calling` (voice agents, inbound/outbound calls). Install: `npx skills add gokapso/agent-skills`; needs `KAPSO_API_KEY` from app.kapso.ai. **Free tier: 2,000 messages/month, 1 number, 5 deployed functions, no credit card** — Pro $25/mo for 100k messages, Platform $299/mo; Meta fees pass through at cost, no markup. ⚠️ **The 24-hour rule:** free-form replies only inside the 24h customer-service window that opens when they message you; after that only **pre-approved templates**. Get opt-in first. Official API so **no ban risk** (unlike unofficial WhatsApp automation). ⚠️ Repo marks itself **Alpha**, and has **no LICENSE file** — source-available, not open source. Companion: [claude-code-whatsapp](https://github.com/gokapso/claude-code-whatsapp) ★54 runs Claude Code inside WhatsApp; [openclaw-kapso-whatsapp](https://github.com/Enriquefft/openclaw-kapso-whatsapp) ★212 (MIT, Go) does the same for **OpenClaw**. (from reel Dgnljc3RbT5) |
| [🧠 awesome-jev](https://github.com/yibie/awesome-jev) | ⭐2.7k — Curated list of projects, integrations and discussions built on **Jev**, TypeSafe AI's "System One" decision model. Jev **cannot chat** — it takes state + typed questions and returns a bounded answer (a choice, a yes/no, a score), which is what makes it cheap and fast for routing decisions inside software. Relevant if you already have `jev-latest` wired as an Experiential provider: pair it with a chat model that decides *what* to ask and let Jev answer the tight questions. ⚠️ No LICENSE file on the list repo. (from reel DgnjnMjxpVv — the reel itself sells a paid "200+ use cases" guide) |
| [☁️ colab-gpu](https://github.com/JamesDimachkie/colab-gpu) | ⭐2 — Agent Skill that **rents a Google Colab GPU** from your own machine, runs a long render on it, pulls every frame home and shuts the session down. Companion to `make-the-film` for anyone without a strong local NVIDIA card. Install: `npx skills add JamesDimachkie/colab-gpu` (Apache-2.0, very new — 2 stars, 5 Dec 2026) |

## 🤖 AI Agents & Frameworks

> Multi-agent orchestration, RAG frameworks, and autonomous research agents.

| Project | Description |
|---|---|
| [🔌 awesome-mcp-servers](https://github.com/punkpeye/awesome-mcp-servers) | ⭐95k — Curated list of Model Context Protocol (MCP) servers and tools for AI coding agents |
| [🤖 awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) | ⭐139k — Curated collection of 100+ LLM, RAG, and AI agent applications with code and tutorials |
| [🪿 goose](https://github.com/aaif-goose/goose) | Open-source AI agent framework by Block |
| [🔭 AgentScope](https://github.com/agentscope-ai/agentscope) | Production-ready multi-agent framework with memory and tool support |
| [🦉 OWL](https://github.com/camel-ai/owl) | Optimized Workforce Learning — multi-agent collaboration by CAMEL-AI |
| [🤖 Agency-agents](https://github.com/msitarzewski/agency-agents) | ⭐158.2k — Framework for building agency-based AI agent systems with 280+ specialist AI agent personas across 22 departments (engineering, design, marketing, sales, finance, security…) (from reels DdKN83sCY7G, DeMGDaxEj3t) |
| [🤖 wshobson Agents](https://github.com/wshobson/agents) | ⭐43.4k — Agents, skills and commands in one plugin pack (from shwetacreates carousel Dghtn49ibkp) |
| [📋 Claude Code Templates](https://github.com/davila7/claude-code-templates) | ⭐34.9k — Registry of agents, hooks and skills for Claude Code (from shwetacreates carousel Dghtn49ibkp) |
| [🌀 Awesome Claude Subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) | ⭐27k — 100+ specialised Claude Code subagents (from shwetacreates carousel Dghtn49ibkp) |
| [⚡ SuperClaude](https://github.com/SuperClaude-Org/SuperClaude_Framework) | ⭐24k — Specialist agent framework layer for Claude Code (from shwetacreates carousel Dghtn49ibkp) |
| [✅ Claude Task Master](https://github.com/eyaltoledano/claude-task-master) | ⭐28.6k — Breaks big projects into small agent tasks (from shwetacreates carousel Dghtn49ibkp) |
| [🔀 Claude Code Router](https://github.com/musistudio/claude-code-router) | ⭐38.5k — Routes each task to the right model (from shwetacreates carousel Dghtn49ibkp) |
| [🖥️ OpenHarness](https://github.com/autonomous-ai/openharness) | ⭐1.2k — One native (non-Electron, Dart) command-center window for all your coding agents on all your machines: Claude Code, Codex, Cursor, OpenCode, Devin, Amp, Copilot + 7 more, side by side; link machines with a password (no SSH keys/Tailscale/port forwarding), end-to-end encrypted relay, keyboard-first, agents keep running when the app closes; MIT (from reel DePGHMiki4X) |
| [🚀 ruflo](https://github.com/ruvnet/ruflo) | AI-powered workflow automation framework |
| [🌊 Claude Code Flow](https://github.com/INTGworld/claude-code-flow) | Orchestration platform for Claude Code to coordinate multiple AI agents |
| [📚 graphify](https://github.com/Graphify-Labs/graphify) | ⭐**158.1k** — Turns a codebase or document set into a **queryable map** — ask questions of the structure instead of grepping. (Apache-2.0) (post Dgc5d_AEzFz) |
| [🖇️ Paperclip](https://github.com/paperclipai/paperclip) | Orchestration platform for managing "zero-human" agent-led companies |
| [🤖 nanobot](https://github.com/HKUDS/nanobot) | ⭐48k — Free open-source self-hosted personal AI agent: memory, web search, subagents, scheduled automations |
| [🧠 memanto](https://github.com/moorcheh-ai/memanto) | ⭐2.1k — Permanent memory for coding agents, one pip install, 13 memory types, <90ms recall |
| [🧠 memory-os](https://github.com/ClaudioDrews/memory-os) | ⭐1.4k — 7-layer memory operating system **built for Hermes Agent**: persistent memory via Qdrant, structured facts, fabric recall, auto-curated — fully local, no cloud (Python; gittrend.io reel Dgr_wVUtbfo) |
| [⚙️ gawkbot](https://github.com/najmuzzaman-mohammad/gawkbot) | ⭐1.4k — Open-source tool turning any AI model into a local workflow bot, microapps included |
| [🎮 highball](https://github.com/gauthierpiarrette/highball) | ⭐571 — Run Windows games on Apple Silicon, free and open source with a compatibility database |
| [🪟 Win11Debloat](https://github.com/Raphire/Win11Debloat) | ⭐62.2k — PowerShell script that strips Windows 11 of preinstalled apps, telemetry, Copilot/Recall, and the ads Microsoft sprinkles through the OS — take the defaults or pick from the list, fully reversible (MIT; from 🔓 debloat carousel De_70UnCtez) |
| [🍎 MacDock](https://github.com/gadgetcue/MacDock) | ⭐139 — macOS-style desktop shell for Windows 11: dock, menu bar, Mission Control, Launchpad, Spotlight, folder fans and minimized-window tiles. C#/WinForms, builds with the compiler that already ships in Windows (no SDK, no admin). ~15 MB RAM, idle CPU down 45% in v2.3, no account and no telemetry. **No LICENSE file in the repo despite the "free & open source" billing — treat as source-available only** (from carousel Df8m-52iHEC) |
| [⚡ Superpowers](https://github.com/obra/superpowers) | ⭐**334.4k** — Composable **agentic skills framework** + software-development methodology: brainstorm and plan first, then a forcing **Spec → Plan → TDD → Review** loop with subagents. The post's recommended starting point. (MIT) (post Dgc5d_AEzFz) |
| [🦙 LlamaIndex](https://github.com/run-llama/llama_index) | Leading data framework for building agentic RAG applications |
| [🖥️ DeepSeek Harness Desktop](https://github.com/anywhere-labs/deepseek-harness-desktop) | ⭐13.5k — Desktop app for DeepSeek Harness (DSH) — runs plugins locally as native app, no terminal, Win/macOS, 609 forks |
| [🧩 FrontierAgent](https://github.com/ApodexAI/FrontierAgent) | ⭐4.3k — Apodex agent framework (from reel DdjRMHHhhUx): native CLI TUI, ReAct + Agent Team modes, up to 150 parallel agents for deep research, Apache-2.0 |
| [🧠 RAG-Anything](https://github.com/HKUDS/RAG-Anything) | All-in-One multimodal RAG framework for complex retrieval |
| [🦌 DeerFlow](https://github.com/bytedance/deer-flow) | Deep Exploration and Efficient Research Flow for long-horizon tasks |
| [🧬 Hermes Agent](https://github.com/NousResearch/hermes-agent) | ⭐263.2k — The agent that grows with you: self-improving agent with cross-session memory, skill creation, 185+ on-demand tools, cron/scheduling, multi-platform (Telegram/Discord), plugin system. MIT, Python (GitHub top-30 all-time; from reel DfE2G9jxqFH) |
| [📚 awesome-hermes-agent](https://github.com/0xNyk/awesome-hermes-agent) | ⭐6.0k — Independent curated directory of Hermes Agent skills, plugins, memory providers and tools — the place to browse before writing your own (from reel DfE2G9jxqFH) |
| [🦞 OpenClaw](https://github.com/openclaw/openclaw) | ⭐393.1k — The AI that really does things. Any OS, any platform (GitHub #6 all-time, Oct 2026) |
| [🚢 rowboat](https://github.com/rowboatlabs/rowboat) | Local-first AI coworker that builds a personal knowledge graph |
| [🧠 claude-mem](https://github.com/thedotmack/claude-mem) | ⭐**122.1k** — **Persistent memory** plugin for Claude Code sessions — carries the last chat into the next one instead of starting cold. (Apache-2.0) (post Dgc5d_AEzFz) |
| [🔭 Hindsight](https://github.com/vectorize-io/hindsight) | ⭐50.5k — Agent memory that learns and lasts between sessions, with a Jev reranker (from @lumen_arcade post Ddt16ilkRGB; also juliusbrus reel DeMiU-fpv6M shared-memory guide) |
| [🔍 iFixAi](https://github.com/ifixai-ai/iFixAi) | ⭐21.2k — Independent auditing for AI agents, run by human or the agent itself (from carousel DeGDWLNDm86) |
| [🪟 Magpie](https://github.com/yetone/magpie) | ⭐5.1k — Every agent's model, one place — Codex on DeepSeek, Claude Code on Kimi, from the menu bar (from carousel DeGDWLNDm86) |
| [📑 PageIndex](https://github.com/VectifyAI/PageIndex) | ⭐38.7k — Vectorless reasoning-based RAG, tree indexes over long docs with page citations (from carousel DeGDWLNDm86) |
| [🌐 hyperspace-agi](https://github.com/hyperspaceai/agi) | Fully distributed, peer-to-peer AGI system |
| [🦞 PicoClaw](https://github.com/sipeed/picoclaw) | Ultra-lightweight AI agent for minimal hardware with MCP support |
| [🖥️ holaOS](https://github.com/holaboss-ai/holaOS) | Open agent computer for automating repetitive digital work-streams |
| [🖼️ Z-Image](https://github.com/Tongyi-MAI/Z-Image) | Multimodal image generation and processing tool |
| [🌐 metaai-api](https://github.com/mir-ashiq/metaai-api) | Unofficial API wrapper for Meta AI services |
| [🦙 meta-ai-api](https://github.com/Strvm/meta-ai-api) | MetaAI reverse-engineered API — Llama 3 70B & 405B access (409★, no license stated) |
| [🧪 PokeeResearchOSS](https://github.com/Pokee-AI/PokeeResearchOSS) | Open-source Deep Research agent for autonomous, multi-turn web research |
| [📈 TradingAgents](https://github.com/TauricResearch/TradingAgents) | ⭐107.4k — Multi-agent LLM framework for financial trading with analyst, trader, and risk manager agents |
| [📡 RuView](https://github.com/ruvnet/RuView) | WiFi sensing platform for real-time spatial intelligence and presence detection |
| [🧠 agentmemory](https://github.com/rohitg00/agentmemory) | Persistence layer and long-term memory management for AI agents |
| [💰 Financial Services](https://github.com/anthropics/financial-services) | Modular skills and prompts for AI-driven financial analysis and services |
| [👐 OpenHands](https://github.com/OpenHands/OpenHands) | Open-source platform for AI software engineering agents (formerly OpenDevin) |
| [🤝 OpenManus](https://github.com/FoundationAgents/OpenManus) | ⭐58.3k — Open-source implementation of Manus AI agent: general-purpose autonomous agent that plans, browses, and codes |
| [🌟 MetaGPT](https://github.com/FoundationAgents/MetaGPT) | ⭐71.6k — Multi-agent framework: first AI software company, towards natural-language programming (from bitbyybit post DgpwAb8H3cB) |
| [🤖 Manus](https://manus.im/) | Autonomous general-purpose AI agent platform that executes complex tasks across web, code, and APIs |
| [🌐 Open WebUI](https://github.com/open-webui/open-webui) | Feature-rich WebUI for LLMs with full offline support |
| [🪄 oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent) | Multi-agent framework for building complex autonomous applications |
| [🏛️ MemPalace](https://github.com/MemPalace/mempalace) | Advanced hierarchical memory management for AI agent architectures |
| [ Anything to NotebookLM](https://github.com/joeseesun/qiaomu-anything-to-notebooklm) | AI skill to convert diverse content to NotebookLM with paywall bypass |
| [🔎 GPT Researcher](https://github.com/assafelovic/gpt-researcher) | Open deep research agent for web & local research with citations, multi-agent support, and MCP integration |
| [🏛️ Council of High Intelligence](https://github.com/0xNyk/council-of-high-intelligence) | 18 AI personas deliberate your hardest decisions across multiple LLM providers — structured multi-round deliberation, confidence-weighted verdicts |
| [🐋 Orca](https://github.com/stablyai/orca) | ⭐87.4k — ADE for working with a fleet of parallel agents — run Claude Code, Codex, OpenCode side-by-side |
| [🔥 firecrawl](https://github.com/firecrawl/firecrawl) | ⭐198.9k — Turn entire websites into LLM-ready markdown or structured data with crawl, scrape, search, and native MCP server integration |
| [🤖 claude-code](https://github.com/anthropics/claude-code) | Claude Code is an agentic coding tool that lives in your terminal, understands your codebase, and helps you code fast... |
| [🤖 cc-switch](https://github.com/farion1231/cc-switch) | A cross-platform desktop All-in-One assistant for Claude Code, Codex, OpenCode, OpenClaw, Gemini CLI & Hermes Agent. ... |
| [🦔 Ponytail](https://github.com/DietrichGebert/ponytail) | ⭐**206.5k** — Makes the agent think like the **laziest senior dev in the room** — the best code is the code you never wrote. Fights over-engineering and YAGNI violations. (MIT) (post Dgc5d_AEzFz) |
| [🤖 understand-anything](https://github.com/egonex-ai/understand-anything) | ⭐**95.8k** — Turns any codebase into an **interactive knowledge graph** you can explore and question — graphs that teach, not graphs that impress. (MIT) (post Dgc5d_AEzFz) |
| [🧭 Open Deep Research](https://github.com/langchain-ai/open_deep_research) | Official LangChain deep research graph — planner/researcher/supervisor workflow with citations, MIT |
| [🔧 hello-agents](https://github.com/datawhalechina/hello-agents) | 📚 《从零开始构建智能体》——从零开始的智能体原理与实践教程 |
| [🧠 mem0](https://github.com/mem0ai/mem0) | ⭐65.5k — The memory layer for AI agents (OpenMemory) — persistent, self-improving memory across sessions with native MCP support |
| [🔦 Beacon](https://github.com/Asymptote-Labs/agent-beacon) | ⭐4.1k — **Cross-harness memory layer for coding agents**: captures session history from **Claude Code, Cursor, Codex, OpenCode, Cline, Copilot** and 20+ others, normalizes it into one **OpenTelemetry** event model (sessions, prompts, responses, tool calls, commands, file activity, approvals, MCP interactions, token usage), then turns workflows, corrections and debugging patterns into knowledge future agents retrieve via **MCP or Agent Skills**. Also ingests via SDKs (`@asymptote/sdk`, `Observe.wrapClaudeAgentQuery()`, Vercel AI SDK tracer) and LLM gateways (LiteLLM, Envoy/Istio, Portkey). Local-first JSONL at `~/.beacon/endpoint/logs/runtime.jsonl`, no harness lock-in. ⚠️ **Read before installing:** the setup wizard *preselects Beacon Cloud* and on confirm starts forwarding your history to Asymptote Labs as operator (explicit Local opt-out exists). Backends include Splunk/Datadog/Elastic/Sentinel/S3/GCS. Separately, the `beacon` CLI sends product usage events (not prompts/code/paths) — disable with `BEACON_TELEMETRY=0` or `DO_NOT_TRACK=1`. (MIT, Go, created 12 May 2026, pushed today — from FB post by Chris KE) |
| [🔧 headroom](https://github.com/headroomlabs-ai/headroom) | ⭐**81.7k** — Compresses **tool outputs, logs, files and RAG chunks** before they reach the LLM — 60-95% fewer tokens, same answers. Library + proxy. (Apache-2.0) (post Dgc5d_AEzFz) |
| [🔍 Agent Reach](https://github.com/Panniantong/Agent-Reach) | ⭐**118.3k** — Gives the agent eyes on the open web: reads and searches **X/Twitter, Reddit, YouTube, GitHub, Bilibili, Xiaohongshu and LinkedIn**, read-only — covers the blind spot where an agent can write to a platform but cannot read it. (MIT, Python — reel DertHe1RiL5) |
| [🤖 system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks) | Extracted system prompts from Anthropic - Claude Fable 5, Opus 4.8, Claude Code, Claude Design. OpenAI - ChatGPT 5.5 ... |
| [🔧 codebase-memory-mcp](https://github.com/deusdata/codebase-memory-mcp) | ⭐47.9k — High-performance code intelligence MCP server. Indexes codebases into a persistent knowledge graph — average repo in ... |
| [🧠 cognee](https://github.com/topoteretes/cognee) | Cognee is the open-source AI memory platform for agents. Give your AI agents persistent long-term memory across sessi... |
| [⚚ oh-my-hermes](https://github.com/rlaope/oh-my-hermes) | ⭐5.0k — Coding harness with Hermes Agent wired into the IDE (from reel DeR3K9LAq97) |
| [🍿 defuddle](https://github.com/kepano/defuddle) | ⭐9.8k — Extract the main content of any page as Markdown; reader-mode skill for agents (from reel DeR3K9LAq97) |
| [🔁 loopy](https://github.com/Forward-Future/loopy) | ⭐3.2k — Library of practical AI-agent loops plus an installable skill (from reel DeR3K9LAq97) |
| [🐝 minions](https://github.com/agent37-platform/minions) | ⭐652 — Mission Control for Hermes agents: one screen to create, supervise and review autonomous work (from reel DeR3K9LAq97) |
| [📊 ppt-master](https://github.com/hugohe3/ppt-master) | ⭐**83.0k** — AI turns documents or topics into **real native PowerPoint** decks, not HTML pretending to be slides. Documents in, .pptx out. (No licence declared; star count updated from stale 56.6k.) (post Dgc5d_AEzFz) |
| [⛽ gastown](https://github.com/gastownhall/gastown) | Gas Town - multi-agent workspace manager |
| [🐑 herdr](https://github.com/herdrdev/herdr) | ★53.4k — "the runtime your coding agents live on": Rust agent multiplexer that owns the terminals of Claude Code, Codex, Cursor, opencode and Grok. Agents run in a background server so work survives a detach, closed client or dropped SSH; saved layout restores after a restart (processes don't). Panes are marked working/blocked/idle so a stuck agent is obvious, several SSH machines share one window, and agents drive it via CLI + socket API to spawn panes and wait on each other. tmux-style prefix keys *and* mouse splits, plugins, one binary, no Electron. Apache-2.0. |
| [🤖 Qwen-Agent](https://github.com/QwenLM/Qwen-Agent) | Alibaba agent framework with web-browsing (Page Agent), function calling, code interpreter, and autonomous tasks |
| [🤖 Qwen Code](https://github.com/QwenLM/qwen-code) | Alibaba terminal coding agent — Qwen3 Coder 480B, 256K ctx (to ~1M), free tier via DashScope/OpenRouter |
| [🤖 omniroute](https://github.com/diegosouzapw/omniroute) | Never stop coding. Free AI gateway: one endpoint, 231+ providers (50+ free), connect Claude Code, Codex, Cursor, Clin... |
| [🔧 skillspector](https://github.com/nvidia/skillspector) | Security scanner for AI agent skills. Detect vulnerabilities, malicious patterns, and security risks. |
| [🔧 skillopt](https://github.com/microsoft/skillopt) | SkillOpt is a text-space optimizer that trains reusable natural-language skills for frozen LLM agents through traject... |
| [🤖 ai-berkshire](https://github.com/xbtlin/ai-berkshire) | AI 时代的伯克希尔：基于 Claude Code / Codex 的价值投资研究框架。巴菲特·芒格·段永平·李录四大师方法论 + 多Agent并行研究。\| AI-era Berkshire: a value investing r... |
| [🔧 everos](https://github.com/evermind-ai/everos) | One portable memory layer for every AI agent: local-first, Markdown-native, user-owned, and self-evolving across apps... |
| [🤖 claude-obsidian](https://github.com/agricidaniel/claude-obsidian) | Self-organizing AI second brain for Obsidian + Claude Code. Drop any source and Claude reads, links, and files it int... |
| [⭐ awesome-gpt-image-2](https://github.com/freestylefly/awesome-gpt-image-2) | Prompt as Code \| GPT-Image2 工业级提示词引擎与模板库，470+ 个案例逆向工程，20+ 套工业级模板，并提炼出Skills，持续更新中 |
| [⚡ ian-xiaohei-illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations) | 中文小黑怪诞正文配图生成 Skill \| 16:9 白底手绘 \| 少量红橙蓝批注 \| Codex Skill |
| [🤖 ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) | ⭐71.6k — AI job application framework on Claude Code: 6 commands (`/setup` profile, `/scrape` boards, `/rank` fit, `/apply` tailored CV+cover letter, `/interview` prep, `/outcome` tracking). Drafter **+ reviewer** agent critiques each application before the PDF. ⚠️ **Job-portal skills are Danish-only** (Jobindex, Jobnet, Akademikernes) — the pattern is swappable but you must retarget it for US boards. Needs **Claude Pro/Max/Team or API credits** (no free tier), Python 3.10+, Bun, and LaTeX (lualatex + xelatex). Stores your personal data — keep your fork private. MIT; moved from `MadsLorentzen/` which now redirects (from reel Deq8KfOvQyQ) |
| [🧠 engram](https://github.com/gentleman-programming/engram) | Persistent memory system for AI coding agents. Agent-agnostic Go binary with SQLite + FTS5, MCP server, HTTP API, CLI... |
| [🔧 open-interface](https://github.com/ambersahdev/open-interface) | Control Any Computer Using LLMs. |
| [🔧 t3mp3st](https://github.com/elder-plinius/t3mp3st) | autonomous red teaming platform; multi-agent offensive-security meta-harness |
| [🤖 claude-design-system-prompt](https://github.com/trystan-sa/claude-design-system-prompt) | Reverse-engineered system prompt and skill library that turns an LLM into an opinionated, accessibility-aware, AI-slo... |
| [⚡ cyberppt](https://github.com/crazyykhllc-bit/cyberppt) | 一个用于生成高密度、可编辑、咨询风格 PowerPoint 的 Codex Skill，支持 SCR 叙事、风格确认和 PPTX 质量检查。 |
| [🤖 Strix](https://github.com/usestrix/strix) | Autonomous AI security engineer — finds, triages, and helps fix vulnerabilities across your codebase |
| [📨 Postiz](https://github.com/gitroomhq/postiz-app) | ⭐40.2k — The ultimate agentic social media scheduling and automation platform — AI-driven content generation, visual calendar, and multi-platform publishing across X, LinkedIn, Instagram, TikTok, YouTube, and Threads |
| [🦀 lad](https://github.com/franzvill/lad) | An open protocol for discovering A2A-capable AI agents on local networks — the discovery & trust bootstrap layer bene... |
| [🤫 pluely](https://github.com/iamsrikanthnani/pluely) | ⭐2.3k — Open-source undetectable AI assistant for meetings & interviews. Tauri-based, 10MB, privacy-first, works with Zoom/Meet/Teams/Discord (TypeScript/Rust) |
| [🎙️ Natively](https://github.com/Natively-AI-assistant/natively-cluely-ai-assistant) | ★3.4k — AI meeting assistant & interview copilot, a source-available Cluely alternative (site: heynatively.com). Dual-channel audio capture in Rust (<500 ms, separate pipelines for system audio vs your mic), 100% on-device STT via local ONNX — Moonshine, Whisper-large-v3-turbo, distil-large-v3 and Parakeet CTC/TDT (25 languages), hardware-accelerated on Apple Silicon/Windows. Local RAG, meeting history, BYOK or its own paid key from $8/mo, stealth overlay. **Source-available, NOT open source**: custom Natively Personal Use Source License — personal/educational/research only, Commercial Use forbidden without written permission, forks must keep the same licence. macOS + Windows; **no Linux yet** (maintainers wanted). |
| [👁️ Cue](https://github.com/Blueturboguy07/cue) | ⭐806 — Open-source macOS AI copilot that floats over your screen, sees/hears meetings, hidden from screen shares. BYOK (JavaScript) |
| [🔓 OpenCluely](https://github.com/TechyCSR/OpenCluely) | ⭐498 — Open-source Cluely alternative for technical interviews — invisible overlay, real-time AI help, DSA/OAs/CP (JavaScript) |
| [🐦 Buzz](https://github.com/block/buzz) | ⭐31.3k — Block's open-source agent workspace: humans and AI agents share one channel for conversations, workflows and code; model/agent-agnostic (Claude Code, Codex, goose), Apache-2.0 |
| [🦜 LangChain](https://github.com/langchain-ai/langchain) | ⭐143.3k — The agent engineering platform — build LLM apps, agents, and RAG systems with composable chains |
| [🕸️ LangGraph](https://github.com/langchain-ai/langgraph) | ⭐38.8k — Build resilient, stateful multi-agent workflows as graphs with checkpointing and human-in-the-loop |
| [⚡ Prime Agent](https://github.com/PrimeIntellect-ai/prime-agent) | ⭐7.9k — Prime Intellect's self-improving AI coding agent: Recursive Language Models (RLMs), spawns sub-agents, persistent self-modifying state, programmatic tool calls (MIT) |
| [🧠 TencentDB Agent Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) | ⭐18.6k — Team-level memory hub for AI agents: turns conversations/docs/code into 4 reusable assets (Chat Memory, Skill, LLM-Wiki, Code-Graph); ships as an OpenClaw plugin |
| [🦁 Brigade](https://github.com/spinabot/brigade) | ⭐2.8k→11.3k — Your personal intelligence, built enterprise-grade — crew of AI agents on a real org chart sharing Tideline long-term memory; self-hosted via `npm i -g @spinabot/brigade`, self-improving, 1000+ app integrations |
| [📞 pipecat](https://github.com/pipecat-ai/pipecat) | ⭐17.2k — Open-source framework for voice agents, multimodal apps, and realtime AI — $8K phone agent (Claude as brain: answers, books, calendars) |
| [⌨️ cline](https://github.com/cline/cline) | ⭐71.1k — Autonomous coding agent as SDK/IDE extension/CLI — $5K website builder (Claude builds file-by-file) |
| [🧠 anything-llm](https://github.com/Mintplex-Labs/anything-llm) | ⭐68.2k — Own your intelligence: local-first AI for docs, teams & agents — $3.5K AI setup (drop docs, point at Claude) |
| [👥 crewAI](https://github.com/crewAIInc/crewAI) | ⭐60.3k — Framework for orchestrating role-playing autonomous AI agents — $5K/month retainer (one person covers 3 roles) |
| [🤖 AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | ⭐187.8k — Pioneering autonomous AI agent: give it a goal, it plans and executes (GitHub #40 all-time, Oct 2026) |
| [🦀 claw-code](https://github.com/ultraworkers/claw-code) | ⭐195k — Agent-managed project built in Rust (GitHub #35 all-time, Oct 2026) |
| [🧠 Letta](https://github.com/letta-ai/letta) | ⭐25.2k — Stateful agents framework with persistent long-term memory across sessions (formerly MemGPT; Apache-2.0; from @citysignal carousel DeeksLymAvI) |
| [🤖 AutoGen](https://github.com/microsoft/autogen) | ⭐61.5k — Microsoft Research multi-agent conversation framework: researcher/engineer/critic agents coordinate to solve problems (from @citysignal carousel DeeksLymAvI) |
| [⚡ Agno](https://github.com/agno-agi/agno) | ⭐42.8k — Lightweight multi-modal agent framework with memory, tools, structured outputs, reasoning; 10x faster than LangChain, zero heavy deps (formerly Phidata; MPL-2.0; from @citysignal carousel DeeksLymAvI) |
| [🛡️ Pydantic AI](https://github.com/pydantic/pydantic-ai) | ⭐20.8k — Type-safe agent framework: structured outputs and schema-guaranteed tool calls, no malformed JSON (MIT; from @citysignal carousel DeeksLymAvI) |
| [☀️ Suna](https://github.com/kortix-ai/suna) | ⭐20.3k — Complete open-source generalist AI employee: browser, files, APIs, memory, scheduling in one docker-compose deploy (Apache-2.0; from @citysignal carousel DeeksLymAvI) |
| [💻 OpenWorker](https://github.com/andrewyng/openworker) | ⭐18.6k — Andrew Ng's open-source AI coworker for the desktop: plans tasks, works automatically, ships security-vetted finished work (docs, code review, inbox triage); BYOK or local Ollama, NVIDIA OpenShell sandbox (from techwith.ram carousel DejgPniCYB-) |
| [🏢 Munder Difflin](https://github.com/chaitanyagiri/munder-difflin) | ⭐4.5k — Desktop office of AI clones — wraps Claude Code, Codex, Grok, Copilot, Qwen & more as avatars on a Pixi.js floor; your clone Michael routes work with hive-mind memory (Electron, from reel DcbJE6Tj4vY) |
| [🔧 OpenWork](https://github.com/different-ai/openwork) | ⭐23k — Open-source alternative to Claude Cowork (powered by opencode) — multi-agent workspace for dev workflows |
| [OpenBot](https://github.com/CopilotKit/openbot) | 3.1k stars - Open-source Grok Bot alternative - each bot gets its own computer (browser, files, logins), watch live and take over (from reel DcY0yX1R-9O) |
| [🎮 Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | ⭐38.9k — Turn Claude Code into a full game dev studio: **49 AI agents** (directors, leads, specialists) plus 72 workflow skills that build a game together (MIT; from reel DffJDq9hen-) |
| [🔍 craft-anything](https://github.com/storytold/craft-anything) | ⭐44.3k — See how any website, app or game works with evidence-backed answers, then have AI build your own; desktop app + CLI + MCP server, 100% Rust (MIT OR Apache-2.0; from reel DffJDq9hen-) |
| [🐭 OpenMausBot](https://github.com/milind-soni/OpenMausBot) | ⭐22.1k — Open-source Grok Bot alternative: team of AI bots in a chat app on your own machine — own API keys/subs, scheduled tasks, computer use, Gmail/GitHub/Slack integrations (Apache-2.0) |
| [OpenSandbox](https://github.com/alibaba/OpenSandbox) | 14.7k stars - Secure, fast, extensible sandbox runtime for AI agents (from reel DcY0yX1R-9O) |
| [Graft](https://github.com/trailhq/Graft) | 4.9k stars - Maps your codebase once into linked markdown files - up to 4x fewer tokens (from reel DcY0yX1R-9O) |
| [🗺️ Trail-Code](https://github.com/trailhq/Trail-Code) | ⭐10.5k — Self-learning context layer for coding agents (Claude Code, Cursor, Codex): code map of every function + team learnings from conversations (from techwith.ram carousel DejgPniCYB-) |
| [🏖️ Cube Sandbox](https://github.com/TencentCloud/CubeSandbox) | ⭐11.9k — Tencent's instant sandbox for AI agents — microVMs via KVM+Rust VMM, 60ms startup, 5MB RAM, E2-B compatible, self-hosted |
| [⚡ E2B](https://github.com/e2b-dev/E2B) | ⭐13.9k — Secure open-source cloud sandbox for AI agents to run code, analyze data, and execute workloads |
| [🔌 Composio](https://github.com/ComposioHQ/composio) | ⭐30.2k — Tooling and integration platform connecting AI agents to 1,000+ apps, auth, and sandboxed workbenches |
| [🔍 Brave Search MCP](https://github.com/brave/brave-search-mcp-server) | ⭐1.4k — Official MCP server integrating Brave Search API for real-time web, news, and AI summarization |
| [💳 Stripe AI & MCP](https://github.com/stripe/ai) | ⭐1.8k — Official Stripe AI SDKs, remote MCP server, and agent tools for payments, billing, and invoices |
| [📈 FinceptTerminal](https://github.com/Fincept-Corporation/FinceptTerminal) | ⭐31.7k — Open-source financial analysis, market analytics, and interactive trading terminal |
| [📱 ARTEMIS](https://github.com/google/artemis) | ⭐13.5k — Google's open-source Android automation agent that turns natural-language instructions into phone workflows with MCP integration for Antigravity, Codex, and Claude Code (Apache-2.0, from reels Ddg3yiFRtMg + DehEdBbgQFZ — #1 AndroidWorld 99.1%, self-reported) |
| [🍕 Pizza Bot](https://github.com/pizza-bot-app/pizza-bot) | ⭐342 — Local-first desktop inbox for long-running background AI agents built with DeepAgents & LangGraph (Apache-2.0, from reel Ddg3yiFRtMg) |
| [🏫 OpenMAIC](https://github.com/THU-MAIC/OpenMAIC) | ⭐39.4k — Open Multi-Agent Interactive Classroom — type a topic, get an immersive AI classroom with teacher-style agents (from @lindsay.ai reel Dd1XUPNDlgO) |
| [🧠 Company Brain](https://github.com/supermemoryai/company-brain) | ⭐741 — AI teammate in Slack that remembers everything the team says, answers, opens issues, reads PRs — runs on your Cloudflare account (from reel Dd1F7meCvdk) |
| [👥 OpenDots](https://github.com/CopilotKit/OpenDots) | ⭐4.9k — Always-on AI coworkers with their own computer — browse, write, take calls, answer in Slack (MIT, open-source OpenAI Dots; from post DeWwPtmDvqV) |
| [🔀 OpenGrok](https://github.com/onlyterp/opengrok) | ⭐481 — Run any model in Grok Bot — one-command setup, model picker UI, evidence-based provider wire maps, update-proof health checker (MIT; from github_dev reel DecByRbyA4f) |
| [🕵️ REA](https://github.com/morluto/rea) | ⭐**492.4k** — Reverse-engineers **how any app was really built**; local MCP server, model-agnostic, uses Hopper/Ghidra/IDA/Kuna. ⚠️ You must own your decompiler licence. (MIT) (post Dgc5d_AEzFz) |
| [💻 OpenClaude](https://github.com/sutrambe/openclaude) | ⭐33.9k — Claude Code-style agentic workflow on any model, including local ones — runs anywhere, uses anything (from lindsay.ai reel DejR-hTDDA8) |
| [SAG-Wiki](https://github.com/Zleap-AI/SAG-Wiki) | ⭐1.2k — A lightweight knowledge base for people and agents, with ultra fast indexing and most precise retrieval (MIT) |
| [jev-seo](https://github.com/AgriciDaniel/jev-seo) | ⭐841 — Live SEO audit for any website from one homepage URL, judged by Jev. PDF, XLSX and Markdown reports. (MIT) |
| [📣 unifapi-agent/agents](https://github.com/unifapi-agent/agents) | ⭐622 — Open-source marketing agents that work across Claude, ChatGPT, Codex, OpenClaw **and Hermes**: SEO audits, GEO/AI-visibility, local SEO, KOL pricing, social listening and competitive intel, all from read-only public data over MCP (MIT; from reel DgIMBzhx90H) |
| [GestaltX](https://github.com/huamidev/GestaltX) | ⭐8.0k — An MobileGestalt editor for iOS 27.x, featuring region-code tweaks, device presets, backups. (GPL-3.0) |
| [youtube-shorts-pipeline](https://github.com/rushindrasinha/youtube-shorts-pipeline) | ⭐2.4k — Automated YouTube Shorts pipeline: news → script → AI visuals → voiceover → captions → upload (MIT) |
| [sherlock](https://github.com/sherlock-project/sherlock) | ⭐114.0k — Hunt down social media accounts by username across social networks (MIT) |
| [jiangshan-map](https://github.com/DeanChensj/jiangshan-map) | ⭐8.4k — 江山时序 · 中国历史交互地图时间轴 (403 BCE – Present) / Interactive Historical Atlas of China across 18 dynasties, 198 territory snapshots, ancient-to-modern place genealogy & classical poetry routes (GPL-3.0) |
| [gtavi-claudecode](https://github.com/Vivian1987/gtavi-claudecode) | ⭐24 —  (MIT) |
| [Wireless-Device-Battery-Monitor](https://github.com/krisgfx9/Wireless-Device-Battery-Monitor) | ⭐5.0k — Show the battery level of wireless mice, headsets, keyboards and controllers on the Windows 10/11 taskbar. Lightweight tray app, no vendor software needed. Supports Logitech, Razer, SteelSeries, Corsa (GPL-3.0) |
| [🐘 elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | ⭐21.6k — Google plugin for collaborating with AI agents on software design and code reviews from the earliest stages (Apache-2.0) (from carousel Df934_WH2mt) |
| [anymachine](https://github.com/apekshik/anymachine) | ⭐928 — Working mechanical rigs from a generated mesh: hinges, legs, and soft goods, every control a 0-1 parameter (MIT) |
| [splat](https://github.com/sventmueller/splat) | ⭐91 — Native macOS Markdown editor with a live, editable preview: write in the source or straight in the preview. LaTeX, Mermaid, Graphviz and PlantUML offline, export to PDF, HTML and Word. Rust on AppKit, (Apache-2.0) |
| [xcl](https://github.com/xcl-dev/xcl) | ⭐8.4k — Xbox Series compatibility layer for Windows - runs console game code natively, reimplements the console system libraries and recompiles RDNA2 shaders to DXIL (GPL-2.0) |
| [Motion-Capture-By-Shubham](https://github.com/shubhamgtm/Motion-Capture-By-Shubham) | ⭐54 — A clean, simple screen recorder for Windows. Record your full screen or a single window to MP4. Written in C with the Win32 API and FFmpeg. |
| [VIctory](https://github.com/Marvisak/VIctory) | ⭐13.0k — An attempt at running GTA VI on PC (GPL-3.0) |
| [LazaScope](https://github.com/kimineechan/LazaScope) | ⭐10 — Portable Windows utility that shows what a PC is doing (start-up items, running programs, connections, protections) and explains anything worth a second look in plain English. Read-only. (MIT) |
| [portwatch-vi](https://github.com/4lwayz/portwatch-vi) | ⭐6.3k — Does GTA VI run on PC yet? A live tracker of community recompilation and emulation efforts, updated daily. |
| [WinePS4](https://github.com/iHaiDeeZ/WinePS4) | ⭐152 — Wine 11 on the PS4: Windows programs and games on a jailbroken PS4, as a native app (LGPL-2.1) |
| [jailbreaks](https://github.com/togg53192-cmd/jailbreaks) | ⭐23.8k — LIST OF ALL MY JAILBREAKS |
| [mandy](https://github.com/ProjectLeonida/mandy) | ⭐4.0k — A continuation of Leonida, the Xbox > PC port interface for GTA VI (GPL-3.0) |
| [AFFiNE](https://github.com/toeverything/AFFiNE) | ⭐81.5k — There can be more than Notion and Miro. AFFiNE(pronounced [ə‘fain]) is a next-gen knowledge base that brings planning, sorting and creating all together. Privacy first, open-source, customizable and r |
|[window-sweaters](https://github.com/saragordic/window-sweaters) | ⭐1.6k — A macOS menu-bar app that dresses your windows in knitted borders. (GPL-3.0) |
||| [Handy](https://github.com/cjpais/Handy) | ⭐41.8k — A free, open source, and extensible speech-to-text application that works completely offline. (MIT) |


## 💻 Coding & AI Development

> LLM inference, coding agents, and developer-focused AI tooling.

| Project | Description |
|---|---|
| [⚡ fast-anything](https://github.com/EL4CTEO/fast-anything) | ⭐5.5k — **"Don't rewrite it in Rust. Rewrite the 5% that's slow."** Profiles your app, ranks hot functions by time *and* portability, then has **Claude Code or Codex** port only those to Rust (`fast-anything go --agent claude -- python app.py`). The trust mechanism is the point: it records up to 500 real calls, holds back every 5th from the agent so a port can't special-case what it was shown, replays all of them plus edge cases (NaN, ±infinity, -0.0, empty, non-ASCII, oversize inputs), and **only enables a port when every case matches AND it is faster per call**. One function at a time, reversible (`enable`/`disable`), `FAST_ANYTHING_DISABLE=1` escapes to the original. Published results on a 12-thread i5-10500: Python fuzzy-dedupe 4.91s → 42ms (**116×**), PHP 55×, Go 21×, TypeScript 20×, Ruby 14×, PowerShell 14×, C# 13×, Java 3× (11× on the function; rest is JVM startup), C 3.4×. Independently reproduced at 337× on a 16-thread i7 — **whole-app speedup scales with thread count**, so treat the multipliers as machine-dependent. 12 languages (Python, JS/TS, Ruby, Java, Kotlin, Go, PHP, C/C++, C#, R, PowerShell); Android is **profile-only** via simpleperf over adb — ART code is never ported or compared against host times. Installs from npm or crates.io; ships a Claude Code plugin, Codex marketplace entry, an MCP server and an agent Skill. Dual MIT/Apache-2.0 (Rust). From reel DgbwTrQhjeZ |
| [🛠️ Serena](https://github.com/oraios/serena) | ⭐29.6k — MCP coding agent toolkit for semantic codebase retrieval and symbol-level editing (Claude Code, Codex, Antigravity) |
| [✋ Freehand](https://github.com/microsoft/FreeHand) | ⭐8.1k — **Microsoft Research coding-agent harness that leaves the decisions to the model**: one `bash` tool, a ~200-word runtime description, and a context the model manages itself, plus a meter for context/cost/time. Claims it beats Codex, Claude Code, Gemini CLI, OpenCode, Pi and DeepSeek Harness on 5 benchmarks across 3 model families — highest score and lowest cost in every setting, fastest on average. ⚠️ **Only pays off with frontier models** — with weaker models traditional harnesses win (Microsoft's own result, stated in the README). ⚠️ **Alpha and no sandbox** — the model's commands run with your permissions and nothing asks first; use a container/VM for untrusted code. `pip install freehand-ai` (Python 3.10+), MIT, part of the AgentOpt series, paper arXiv:2612.02442. (from aiadventureryt reel DgscXJQhPwP — slug is `FreeHand` with a capital H, the reel writes "Freehand") |
| [📚 Context7](https://github.com/upstash/context7) | ⭐62.2k — MCP server providing up-to-date documentation directly into AI agent context to eliminate hallucinated APIs |
| [🔥 Hono](https://github.com/honojs/hono) | ⭐32.6k — Small, ultrafast web framework on Web Standards: one codebase runs on Cloudflare Workers, Deno, Bun, Vercel, Lambda, Node (MIT; from techwith.ram carousel DejgPniCYB-) |
| [🚀 llama.cpp](https://github.com/ggml-org/llama.cpp) | Efficient LLM inference in C/C++ for consumer hardware |
| [🪜 Strata](https://github.com/Niko1221/Strata) | ⭐53.5k — **Big AI models on consumer hardware, one-click**: free MIT desktop app (Win/Linux/Mac) running chat, code and image models locally, no account. Ships curated **packs sized to your card** — Qwen4-35B-A3B: Compact 11.49 GB @12 GiB, Balanced 22.64 GB @24 GiB, Ultra 28.08 GB @32 GiB; **every pack starts on a 6 GiB GPU or a 16 GiB Mac**. Hy4-Flash packs are named after system RAM (SQ-64/96/128 = 64/96/128 GiB). Hosts packs on Hugging Face (`strata-engine`), recommends ISTA-DASLab then Unsloth quantizations. `strata connect` wires it to **Claude Code, Codex CLI, OpenCode, pi.dev, Hermes Agent, OpenClaw** via OpenAI/Anthropic-compatible APIs. **Supported cards: NVIDIA RTX 20/30/40/50, AMD RX 7700-7900 & 9060/9070, Intel Arc (Linux), Apple M1+** — older NVIDIA/AMD cards run via opt-in experimental paths (CUDA 12 engine). `v0.2.28` (5 Dec 2026), 2.4k open issues. (MIT, C++) |
| [🛠️ Grok Build](https://github.com/xai-org/grok-build) | ⭐24.3k — SpaceXAI's terminal-based AI coding agent ("Cursor killer") — full-screen TUI that reads your codebase, edits files, runs shell commands, searches the web, manages long-running tasks; interactive/headless/ACP (Apache-2.0) |
| [🔋 airllm](https://github.com/lyogavin/airllm) | Run large LLMs on consumer hardware using memory-efficient inference |
| [💻 claude-code](https://github.com/yasasbanukaofficial/claude-code) | Claude-powered coding utilities and experiments |
| [🏇 claude-code-harness](https://github.com/Chachamaru127/claude-code-harness) | Utility for enhancing and managing Claude Code workflows |
| [💻 jcode](https://github.com/1jehuang/jcode) | High-performance Rust coding agent harness with self-editing |
| [🤖 OpenHands](https://github.com/All-Hands-AI/OpenHands) | Autonomous AI software developer — writes code, fixes bugs, runs commands, browses web; replaces Devin AI (91.5k★) |
| [🔍 code-review-graph](https://github.com/tirth8205/code-review-graph) | Graph-based AI code review assistant |
| [� codegraph](https://github.com/colbymchenry/codegraph) | Code visualization and dependency graph analysis tool |
| [�📜 spec-kit](https://github.com/github/spec-kit) | Toolkit from GitHub for authoring and validating specifications |
| [🧩 n8n-mcp](https://github.com/czlonkowski/n8n-mcp) | MCP server for designing and building n8n workflows with AI |
| [📡 Proxima](https://github.com/Zen4-bit/Proxima) | Multi-model MCP server and local AI gateway |
| [🚦 9router](https://github.com/decolua/9router) | Local AI routing gateway for unified endpoint management |
| [🔓 free-claude-code](https://github.com/Alishahryar1/free-claude-code) | Collection of alternative tools for open-source Claude workflows |
| [📦 Everything Claude Code](https://github.com/affaan-m/everything-claude-code) | Comprehensive configuration framework and skill system for AI coding agents |
| [🎮 universal-modder](https://github.com/rehan-remade/universal-modder) | ⭐8.5k — Point any AI coding agent at PC games you own: skills, tools and knowledge base to build/test mods (Doom-in-Skyrim in ~1hr); MIT, Discord community (from @lumen_arcade carousel DeexTgFif7T) |
| [📚 gstack](https://github.com/garrytan/gstack) | ⭐**142.8k** — Garry Tan's Claude Code stack: review, QA, a **destructive-command guard** and PRs that carry their own evidence. Runs Claude like a small startup team. (MIT) (post Dgc5d_AEzFz) |
| [📐 BMAD Method](https://github.com/bmad-code-org/BMAD-METHOD) | ⭐**56.3k** — **Breakthrough Method for Agile AI-Driven Development**: splits a big build into small planned steps with role-based agents and workflows. Heaviest-weight method in the set. ⚠️ NOASSERTION licence. (post Dgc5d_AEzFz) |
| [🗂️ GSD (get-shit-done)](https://github.com/glittercowboy/get-shit-done) | ⭐**64.1k** — Lightweight **meta-prompting + context-engineering + spec-driven** framework that turns a rough idea into a clear ordered plan before any code. ⚠️ The post claims **12k** stars; actual is **64.1k** — a 5× undercount, the worst inaccuracy in that carousel. MIT. (post Dgc5d_AEzFz) |
| [🐙 GitHub MCP Server](https://github.com/github/github-mcp-server) | Official MCP bridge for interacting with GitHub repositories and APIs |
| [🧭 Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) | ⭐62.2k — Official Chrome DevTools MCP: Claude drives and debugs a real Chrome (from shwetacreates carousel Dghtn49ibkp) |
| [🔥 Firecrawl MCP](https://github.com/firecrawl/firecrawl-mcp-server) | ⭐8k — Search and scrape any site into clean agent-ready text (from shwetacreates carousel Dghtn49ibkp) |
| [🔍 Exa MCP](https://github.com/exa-labs/exa-mcp-server) | ⭐5.3k — Exa web-search MCP server for agents (from shwetacreates carousel Dghtn49ibkp) |
| [🔌 mcptoon](https://github.com/activeing123/mcptoon) | ⭐355 — One zero-dependency 342KB CLI for every MCP server and agent skill: token-optimized for coding agents (from gittrend.io reel Demkg_Xgmmz) |
| [📓 Notion MCP Server](https://github.com/makenotion/notion-mcp-server) | ⭐4.6k — Official MCP server for reading, writing, and searching Notion workspaces, pages, and databases |
| [🍞 Bun](https://github.com/oven-sh/bun) | Fast all-in-one JavaScript/TypeScript runtime, package manager, and bundler |
| [🖥️ DeepSeek-TUI](https://github.com/Hmbown/DeepSeek-TUI) | Terminal-based interface for efficient interaction with DeepSeek LLMs |
| [🚀 Hysteria](https://github.com/apernet/hysteria) | Feature-packed network tunnel optimized for harsh network environments |
| [🔥 freeCodeCamp](https://github.com/freeCodeCamp/freeCodeCamp) | Massive open-source curriculum and community for learning to code |
| [🔓 OpenCode](https://github.com/anomalyco/opencode) | Open-source development platform for AI-powered coding tools |
| [🖥️ Pinchtab](https://github.com/pinchtab/pinchtab) | ⭐9.7k — Browser automation bridge for AI agents — single Go binary, HTTP API, stealth mode, no framework lock-in |
| [🖥️ RustDesk](https://github.com/rustdesk/rustdesk) | Open-source remote desktop infrastructure and client |
| [📱 Argent](https://github.com/software-mansion/argent) | ⭐2.9k — Agentic toolkit letting Claude control iPhone/Android apps via the accessibility layer — tap, type, swipe, record flows (from @lumen_arcade post Ddt16ilkRGB) |
| [🔌 claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | ⭐44.7k — Official Anthropic-managed directory of high-quality Claude Code plugins (GitHub trending monthly #8, Oct 2026) |
| [🪟 context-mode](https://github.com/mksglu/context-mode) | ⭐32.4k — Context-window optimization for AI coding agents: sandboxes tool output (98% reduction), persists sessions (GitHub trending monthly #5, Oct 2026) |
| [💬 prompts.chat](https://github.com/f/prompts.chat) | ⭐174.7k — Share, discover and collect ChatGPT prompts (GitHub #51 all-time, Oct 2026) |
| [📲 LocalSend](https://github.com/localsend/localsend) | Privacy-focused local file sharing across any platform |
| [📤 AlterSend](https://github.com/denislupookov/altersend) | ⭐2.1k — P2P file transfer directly between devices, E2E encrypted (Noise protocol), no accounts/cloud/size limits — **500GB+ transfers**, QR code or link share, **browser recipients need no app or account**, resume interrupted transfers, Windows/Mac/Linux/Android/iPhone (Apache-2.0; from reel DfKG3kHofbS) |
| [🚀 Coolify](https://github.com/coollabsio/coolify) | All-in-one self-hosted Platform-as-a-Service (PaaS) solution — replaces Heroku, Netlify, Vercel; push-to-Git deploy, auto SSL, multi-server, DB backups (63.3k★) |
| [� Telegraf](https://github.com/influxdata/telegraf) | Plugin-driven server agent for collecting and processing metrics and logs |
| [🎮 Unity-MCP](https://github.com/CoplayDev/unity-mcp) | Bridge between AI assistants and Unity Editor — manage assets, control scenes, edit scripts, and automate tasks |
| [📖 OpenWiki](https://github.com/langchain-ai/openwiki) | CLI that writes and maintains agent documentation for your codebase |
| [👁️ Supervision](https://github.com/roboflow/supervision) | Reusable computer vision tools — detect, track, count, segment without boilerplate |
| [🎤 Whisper](https://github.com/openai/whisper) | Robust speech recognition via large-scale weak supervision (by OpenAI) |
| [🎙️ Handy](https://github.com/cjpais/Handy) | ⭐41.8k — Free Wispr Flow alternative: speech-to-text dictation that runs **100% locally**, even offline (Rust; from aiagently 10-repos carousel Dgihm7dCEY8) |
| [🎙️ VoiceStudio](https://github.com/debpalash/VoiceStudio) | ⭐42.8k — Fully-local ElevenLabs alternative — voice cloning, voice design, video dubbing, transcription, audiobooks in 646 languages, Claude MCP (from reel Dd1F7meCvdk) |
| [🎵 YuE2-Studio](https://github.com/timoncool/YuE2-Studio) | ⭐272 — Local AI song generator with editable sheet music — full songs with vocals on a 6GB NVIDIA card, Windows installer (from reel Dd1F7meCvdk) |
| [🚗 openpilot](https://github.com/commaai/openpilot) | Operating system for robotics — upgrades driver assistance on 300+ supported cars |
| [🔨 build-your-own-x](https://github.com/codecrafters-io/build-your-own-x) | Master programming by recreating your favorite technologies from scratch. |
| [🐧 linux](https://github.com/torvalds/linux) | Linux kernel source tree |
| [🔧 freedomain](https://github.com/digitalplatdev/freedomain) | DigitalPlat FreeDomain: Free Domain For Everyone |
| [🔧 hellogithub](https://github.com/521xueweihan/hellogithub) | :octocat: 分享 GitHub 上有趣、入门级的开源项目。Share interesting, entry-level open source projects on GitHub. |
| [📝 markitdown](https://github.com/microsoft/markitdown) | Python tool for converting files and office documents to Markdown. |
| [🟢 node](https://github.com/nodejs/node) | Node.js JavaScript runtime ✨🐢🚀✨ |
| [🦀 rust](https://github.com/rust-lang/rust) | Empowering everyone to build reliable and efficient software. |
| [⭐ awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | ⭐133.1k — Plain-text DESIGN.md design systems that coding agents read before writing UI (palette + hex, type scale, spacing, shadows, do/don't, responsive rules). **134 DESIGN.md files** across 134 brands (Anthropic, OpenAI, Stripe, Linear, Vercel, Apple, Tesla, Ferrari; retro Dell 1996 / Nintendo 2001). Drop one in your repo root. **Caveat: only ~50 brands ship the file in-repo — 83 entries link out to the paid getdesign.md site, and the caption's "one-line command" does not exist in the README.** (MIT) |
| [🧠 nanogpt](https://github.com/karpathy/nanogpt) | The simplest, fastest repository for training/finetuning medium-sized GPTs. |
| [🔧 openspec](https://github.com/fission-ai/openspec) | Spec-driven development (SDD) for AI coding assistants. |
| [🔧 ai-for-beginners](https://github.com/microsoft/ai-for-beginners) | 12 Weeks, 24 Lessons, AI for All! |
| [🤖 awesome-claude-code](https://github.com/hesreallyhim/awesome-claude-code) | A hand-picked collection of the finest of resources for the most awesome of agents, Claude Code, the undisputed champ... |
| [🔧 impeccable](https://github.com/pbakaus/impeccable) | ⭐**123.5k** — **Design critic** skill — the design language that makes your harness better at design and calls out AI slop instead of shipping it. (Apache-2.0) (post Dgc5d_AEzFz) |
| [🔧 gitnexus](https://github.com/abhigyanpatwari/gitnexus) | GitNexus: The Zero-Server Code Intelligence Engine -       GitNexus is a client-side knowledge graph creator that run... |
| [🔧 cs249r_book](https://github.com/harvard-edge/cs249r_book) | Machine Learning Systems |
| [🔧 free-llm-api-resources](https://github.com/cheahjs/free-llm-api-resources) | A list of free LLM inference resources accessible via API. |
| [🔧 design.md](https://github.com/google-labs-code/design.md) | A format specification for describing a visual identity to coding agents. DESIGN.md gives agents a persistent, struct... |
| [🔧 frontend-slides](https://github.com/zarazhangrui/frontend-slides) | Create beautiful slides on the web using a coding agent's frontend skills |
| [🔧 ds4](https://github.com/antirez/ds4) | DeepSeek 4 Flash and PRO local inference engine for Metal, CUDA and ROCm |
| [🤖 codexbar](https://github.com/steipete/codexbar) | Show usage stats for OpenAI Codex and Claude Code, without having to login. |
| [🔧 freellmapi](https://github.com/tashfeenahmed/freellmapi) | OpenAI-compatible proxy that stacks the free tiers of 16 LLM providers (~1.7B tokens/month) behind one /v1 endpoint —... |
| [🔧 llm_wiki](https://github.com/nashsu/llm_wiki) | LLM Wiki is a cross-platform desktop application that turns your documents into an organized, interlinked knowledge b... |
| [🔧 mapcn](https://github.com/anmolsaini16/mapcn) | Beautiful map components. 100% Free, Zero config, one command setup. |
| [🔧 lingbot-map](https://github.com/robbyant/lingbot-map) | A feed-forward 3D foundation model for reconstructing scenes from streaming data |
| [🤖 open-code-review](https://github.com/alibaba/open-code-review) | Open-source & free — Battle-tested at Alibaba's scale. Hybrid architecture code review tool: deterministic pipelines ... |
| [🔧 knowledge-catalog](https://github.com/googlecloudplatform/knowledge-catalog) | Google Cloud Knowledge Catalog Tools and Samples |
| [✅ qodo-cover](https://github.com/qodo-ai/qodo-cover) | Qodo-Cover: An AI-Powered Tool for Automated Test Generation and Code Coverage Enhancement! 💻🤖🧪🐞 |
| [🔧 msdfgen](https://github.com/chlumsky/msdfgen) | Multi-channel signed distance field generator |
| [🔧 mediator](https://github.com/martinothamar/mediator) | A high performance implementation of Mediator pattern in .NET using source generators. |
| [🔧 rewrite](https://github.com/openrewrite/rewrite) | Automated mass refactoring of source code. |
| [🔧 python-ai](https://github.com/kzbkzb/python-ai) | 深度学习100例、深度学习DL、图片分类、目标识别、目标检测、自然语言处理nlp、文本分类、TensorFlow、PyTorch |
| [🔧 swiftui-animations](https://github.com/shubham0812/swiftui-animations) | A repository containing a variety of animations and Animated components created in SwiftUI that you can use in your o... |
| [🔧 fstar](https://github.com/fstarlang/fstar) | A Proof-oriented Programming Language |
| [🧠 train-llm-from-scratch](https://github.com/FareedKhan-dev/train-llm-from-scratch) | Build an LLM from scratch in PyTorch — full pipeline from tokenizer to pretraining |
| [⚡ LMCache](https://github.com/LMCache/LMCache) | KV-cache layer for LLM inference — faster prefill, multi-turn caching, and disaggregated serving |
| [📱 httpSMS](https://github.com/NdoleStudio/httpsms) | Turn your Android phone into an SMS gateway — send & receive SMS programmatically via a simple HTTP API. Free, self-hosted |
| [🔧 llmfit](https://github.com/AlexsJones/llmfit) | Scans your RAM/CPU/GPU and scores hundreds of models for fit, speed & quality — best quantization per hardware, one command |
| [📺 Castor](https://github.com/stupside/castor) | Point it at any web page — finds the video, extracts the stream, transcodes, and casts to TV (Chromecast/DLNA). Burns subtitles |
| [🔧 openopc](https://github.com/hkuds/openopc) | OpenOPC: Build Your Personal AI-Native Company — Self-Built, Self-Run, Self-Grown |
| [🧑‍💻 Open Interpreter](https://github.com/openinterpreter/openinterpreter) | ⭐67k — A coding agent for open models like Kimi K3. Install with one command and control your computer from the terminal (Rust) |
| [🚢 OpenShip](https://github.com/oblien/openship) | ⭐9.2k — Self-hosted deployment platform — deploy your code to your own server with one command |
| [🤖 Kimi CLI](https://github.com/MoonshotAI/kimi-cli) | ⭐11k — AI coding agent CLI by Moonshot AI — reads, edits, and runs code from your terminal with natural language |
| [🦙 Ollama](https://github.com/ollama/ollama) | ⭐177.7k — Run Llama, Mistral, Gemma, DeepSeek and more locally with one command — beginner-friendly, macOS/Windows/Linux |
| [📓 Jupyter](https://github.com/jupyter/notebook) | ⭐13.3k — Interactive notebook coding environment — the standard for AI/ML experiments and data science |
| [💻 Continue](https://github.com/continuedev/continue) | ⭐35.9k — Leading open-source AI coding assistant and agent for VS Code and JetBrains |
| [⚡ ZCode](https://github.com/zai-org/ZCode) | ⭐7k — Z.ai's coding agent harness — desktop app, browser UI, terminal agent in one repo, Claude Code-style workflow (from reel Dd1F7meCvdk) |
| [🦘 Roo Code](https://github.com/RooCodeInc/Roo-Code) | ⭐24.3k — Dev team of AI agents in your editor (moved from RooCodeInc/Roo; from carousel DeCkVcSCbrH) |
| [🤝 Aider](https://github.com/Aider-AI/aider) | ⭐49.4k — AI pair programming in your terminal (from carousel DeCkVcSCbrH) |
| [🪿 Goose](https://github.com/block/goose) | ⭐54.9k — Open-source extensible AI agent beyond code suggestions (from carousel DeCkVcSCbrH) |
| [🧪 SWE-agent](https://github.com/SWE-agent/SWE-agent) | ⭐20.5k — Takes a GitHub issue and auto-fixes it with your LM (from carousel DeCkVcSCbrH) |
| [🗺️ Plandex](https://github.com/plandex-ai/plandex) | ⭐15.7k — AI coding agent for large projects and real-world tasks (from carousel DeCkVcSCbrH) |
| [✈️ GPT Pilot](https://github.com/Pythagora-io/gpt-pilot) | ⭐33.7k — The first real AI developer (from carousel DeCkVcSCbrH) |
| [📑 Tabby](https://github.com/TabbyML/tabby) | ⭐33.9k — Self-hosted AI coding assistant (from carousel DeCkVcSCbrH) |
| [🔩 chisel](https://github.com/HikmetBisen/chisel) | Text-to-CAD — describe a part in one sentence, Claude writes CADQuery and the OpenCascade kernel verifies it; printable/CNC/sheet-metal files (MIT, from post DeWwPtmDvqV) |
| [t3code](https://github.com/pingdotgg/t3code) | ⭐67.4k — The best way to control Claude Code, Codex and more from any computer or phone (MIT) (from carousel Df934_WH2mt) |
| [modern-web-guidance-src](https://github.com/GoogleChrome/modern-web-guidance-src) | ⭐9.5k — Keep your coding agent up to date with the latest web best practices; renamed from modern-web-guidance (⭐23.8k) (Apache-2.0) |


## 🎨 Front End & Design

> UI/UX tools, design-to-code, and AI-powered visual asset generation.

| Project | Description |
|---|---|
| [🎬 Maestro](https://github.com/Blizaine/Maestro) | ⭐569 — Local AI video, image, and music studio. Director Mode plans scenes, shots, and visuals end-to-end from a prompt or track (via Pinokio) |
| [🎨 Open Design](https://github.com/nexu-io/open-design) | ⭐**111.4k** — Collaborative **AI design agent workspace**, local-first: motion, prototypes, websites, apps, dashboards, presentations, images and video, with your team and agents in one canvas. **Hermes is officially supported:** `od mcp install hermes` (one of **26 coding-agent CLIs** it wires up, alongside Claude Code, Codex, OpenCode, Antigravity, Qwen, Kimi and more). Carries a literal `hermes-agent` GitHub topic. ⚠️ 1,545 open issues; the desktop app is **macOS and Windows only**. (Apache-2.0, TypeScript — reel DertHe1RiL5) |
| [🪄 Magic UI](https://github.com/magicuidesign/magicui) | ⭐24.1k — **"UI Library for Design Engineers"**: 150+ animated React components and effects to copy-paste into your app — the "simple animations that add motion" one from the $10k-website carousel. Built on React, TypeScript, Tailwind, Motion; ships an MCP-friendly registry and a shadcn-style CLI. Free, MIT. ⚠️ Of that carousel's 7 "free tools" this is the **only one with a public repo** — Land-book (land-book.com), 21st.dev, Aceternity UI and Scroll Tide are closed sites/products with no GitHub source, so they are not listable here. (from mobileappdaily_ carousel DgrUSF4kk43) |
| [🎨 Portfolio Website](https://github.com/MoncyDev/Portfolio-Website) | Clean and modern developer portfolio template |
| [🎨 design-extract](https://github.com/Manavarya09/design-extract) | Tool for extracting design assets and data from UI mockups |
| [🎬 GSAP](https://github.com/greensock/GSAP) | ⭐32.0k — Industry-standard JS animation platform: scroll-driven motion, timelines, SVG — what agencies charge thousands for (lindsay.ai reel Dgr_Nr1matF) |
| [🎞️ gsap-skills](https://github.com/greensock/gsap-skills) | ⭐19.7k — **Official** AI skills teaching coding agents to use GSAP correctly — the scroll-animation skill from the "4 free skills" reel (lindsay.ai Dgr5SYlHINx) |
| [✨ transitions.dev](https://github.com/Jakubantalik/transitions.dev) | ⭐6.8k — UI motion agent + library of 43+ crafted CSS transitions, packaged as an agent skill — the polish/transition skill (lindsay.ai Dgr5SYlHINx) |
| [🌀 lenis](https://github.com/darkroomengineering/lenis) | ⭐17.7k — Smooth-scroll library that makes pages glide instead of jump; pairs with GSAP for agency-grade motion (TypeScript) |
| [⚛️ react-bits](https://github.com/davidhdev/react-bits) | ⭐53.8k — Largest open-source library of animated, interactive React/Next.js components — drop-in motion pieces (also from lindsay.ai reel Dgr_Nr1matF) |
| [🎬 video-use](https://github.com/browser-use/video-use) | Conversation-driven video editing for coding agents |
| [🎬 DAPI](https://github.com/diffusionstudio/editor) | ⭐2.1k — AI-native video editing CLI: agents write TSX compositions, DAPI mounts into editor; FFmpeg for agents with generative AI + multimodal built-in (Diffusion Studio) |
| [🎬 CineHD.xyz](https://github.com/marcusluer1/CineHD.xyz) | Resources and documentation for movie/TV streaming apps |
| [🎨 multica](https://github.com/multica-ai/multica) | ⭐52.1k — Multi-modal AI creation platform; humans + AI agents working as one team (Apache-2.0 + additional conditions) |
| [🖼️ Open Generative AI](https://github.com/Anil-matcha/Open-Generative-AI) | ⭐28.7k — Open-source alternative to Higgsfield AI and video platforms; self-hosted generation studio for image, video, and lip-sync with 600+ models |
| [🎬 OpenHiggsfield](https://github.com/wide-trace/open-higgsfield) | ⭐2.3k — Open-source alternative to Higgsfield AI; browser studio for image and video generation across 38 models with unified prompt composer and gallery |
| [🎨 Figma Context MCP](https://github.com/GLips/Figma-Context-MCP) | ⭐15.9k — MCP server providing Figma layout and styling data to AI coding agents like Cursor and Claude Code |
| [🔊 Supertonic](https://github.com/supertone-inc/supertonic) | Lightning-fast, on-device text-to-speech system powered by ONNX |
| [🩺 react-doctor](https://github.com/millionco/react-doctor) | Performance analysis tool for identifying bottlenecks in React applications |
| [✨ supersplat](https://github.com/playcanvas/supersplat) | Web-based 3D Gaussian Splatting editor and visualization tool |
| [🎨 shadcn/ui](https://github.com/shadcn-ui/ui) | Reusable component library built with Radix UI and Tailwind CSS |
| [🎬 Recordly](https://github.com/webadderallorg/Recordly) | ⭐24.5k — Create polished demo videos without editing skills — cursor glide, zoom-on-click, gradient frames, cross-platform |
| [🎬 OpenCut](https://github.com/OpenCut-app/OpenCut) | Open-source web-based video editor and production tool |
| [✂️ LosslessCut](https://github.com/mifi/lossless-cut) | ⭐42.4k — The Swiss Army knife of lossless video/audio editing — trim without re-encoding |
| [📥 yt-dlp](https://github.com/yt-dlp/yt-dlp) | ⭐211.3k — Feature-rich command-line audio/video downloader (GitHub #30 all-time, Oct 2026) |
| [🎬 OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | ⭐**86.1k** — Open-source **agentic video production** system: many pipelines and 700+ agent skills turning a coding agent into a video studio. (AGPL-3.0) (post Dgc5d_AEzFz) |
| [🎬 Video Search & Summarization](https://github.com/NVIDIA-AI-Blueprints/video-search-and-summarization) | NVIDIA blueprints for building GPU-accelerated vision agents |
| [⚛️ react-strict-dom](https://github.com/react/react-strict-dom) | React Strict DOM (RSD) standardizes development of styled React components for web and native |
| [⚛️ React](https://github.com/facebook/react) | ⭐251.9k — The library for web and native user interfaces (GitHub #22 all-time, Oct 2026) |
| [💚 Vue](https://github.com/vuejs/vue) | ⭐212.6k — Vue 2 repo (for Vue 3 see vuejs/core) (GitHub #26 all-time, Oct 2026) |
| [💙 Flutter](https://github.com/flutter/flutter) | ⭐180.4k — Build beautiful native-compiled apps for mobile, web, desktop from one codebase (GitHub #47 all-time, Oct 2026) |
| [🅱️ Bootstrap](https://github.com/twbs/bootstrap) | ⭐175k — The classic HTML/CSS/JS framework for responsive sites (GitHub #50 all-time, Oct 2026) |
| [🎬 Remotion](https://github.com/remotion-dev/remotion) | Make videos programmatically with React — perfect for AI-generated video content |
| [🎞️ Remotion Skills](https://github.com/remotion-dev/skills) | ⭐9k — Video-building agent skills from the Remotion team (from shwetacreates carousel Dghtn49ibkp) |
| [🎭 Lemo-Opuscar](https://github.com/lemomo-ai/lemo-opuscar) | ⭐27.1k — 98 film styles, all made in code (from shwetacreates carousel Dghtn49ibkp) |
| [🖥️ OpenScreen](https://github.com/siddharthvaddem/openscreen) | ⭐40k — Free open-source Screen Studio alternative: smooth zooms, captions, no watermark (from wiseversity post DgHctbQCIIJ) |
| [🎨 Astryx](https://github.com/meta/astryx) | ⭐34.4k — Meta's open-source, agent-ready design system — 150+ customizable components (MIT) (from carousel Df934_WH2mt) |
| [🏗️ system-design-primer](https://github.com/donnemartin/system-design-primer) | Learn how to design large-scale systems. Prep for the system design interview.  Includes Anki flashcards. |
| [📚 free-programming-books](https://github.com/EbookFoundation/free-programming-books) | ⭐400.2k — Freely available programming books (GitHub #5 all-time, Oct 2026) |
| [🗺️ developer-roadmap](https://github.com/kamranahmedse/developer-roadmap) | ⭐370.5k — Interactive roadmaps, guides and educational content for developers (GitHub #9 all-time, Oct 2026) |
| [🎓 coding-interview-university](https://github.com/jwasham/coding-interview-university) | ⭐363.4k — Complete computer science study plan to become a software engineer (GitHub #10 all-time, Oct 2026) |
| [📝 project-based-learning](https://github.com/practical-tutorials/project-based-learning) | ⭐288.1k — Curated list of project-based tutorials (GitHub #16 all-time, Oct 2026) |
| [🎓 OSSU computer-science](https://github.com/ossu/computer-science) | ⭐210.4k — Path to a free self-taught CS education (GitHub #27 all-time, Oct 2026) |
| [🧠 TheAlgorithms/Python](https://github.com/TheAlgorithms/Python) | ⭐225.5k — All algorithms implemented in Python (GitHub #23 all-time, Oct 2026) |
| [📜 javascript-algorithms](https://github.com/trekhleb/javascript-algorithms) | ⭐196.7k — Algorithms and data structures in JS with explanations (GitHub #32 all-time, Oct 2026) |
| [📖 You-Dont-Know-JS](https://github.com/getify/You-Dont-Know-JS) | ⭐184.8k — Deep book series on the JavaScript language (GitHub #44 all-time, Oct 2026) |
| [🐍 Python-100-Days](https://github.com/jackfrued/Python-100-Days) | ⭐187.5k — Python from beginner to master in 100 days (GitHub #41 all-time, Oct 2026) |
| [📚 CS-Notes](https://github.com/CyC2018/CS-Notes) | ⭐186.3k — Interview essentials: OS, networks, algorithms, system design (GitHub #42 all-time, Oct 2026) |
| [☕ JavaGuide](https://github.com/Snailclimb/JavaGuide) | ⭐159.3k — Java + backend interview guide: CS basics, DB, distributed, high concurrency (GitHub #57 all-time, Oct 2026) |
| [🎨 stable-diffusion-webui](https://github.com/automatic1111/stable-diffusion-webui) | Stable Diffusion web UI |
| [🎨 comfyui](https://github.com/comfy-org/comfyui) | The most powerful and modular diffusion model GUI, api and backend with a graph/nodes interface. |
| [💰 MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) | ⭐124.5k — Automated AI short video generator — create HD videos from topic or keyword with LLM workflow |
| [🎨 penpot](https://github.com/penpot/penpot) | ⭐61.9k — Penpot: The open-source design platform for Product teams that need scalable collaboration. |
| [🐧 upscayl](https://github.com/upscayl/upscayl) | 🆙 Upscayl - #1 Free and Open Source AI Image Upscaler for Linux, MacOS and Windows. |
| [⚛️ react-bits](https://github.com/davidhdev/react-bits) | An open source collection of animated, interactive & fully customizable React components for building memorable websi... |
| [⭐ awesome-nano-banana-images](https://github.com/picotrex/awesome-nano-banana-images) | A curated collection of fun and creative examples generated with Nano Banana & Nano Banana Pro🍌, Gemini-2.5-flash-ima... |
| [🔧 unlimited-ocr](https://github.com/baidu/unlimited-ocr) | Unlimited OCR Works: Welcome the Era of One-shot Long-horizon Parsing. |
| [🎬 toonflow-app](https://github.com/hbai-ltd/toonflow-app) | Toonflow 是开源一站式 AI 短剧创作工具，将小说、剧本快速转化为动画短剧。集成 AI 编剧、智能分镜、角色与视频生成，跨平台桌面端轻量部署，助力创作者低成本批量产出视觉内容。Toonflow is an open-sourc... |
| [🎥 FreeVideo](https://github.com/FlashML-org/FreeVideo) | ⭐904 — Make videos on the computer you already own — MiniMax H3 in 8GB VRAM/16GB RAM, ComfyUI node, image/clip/audio references (from reel DeFMkiNFJ3L) |
| [🎞️ fframes](https://github.com/dmtrKovalenko/fframes) | ⭐2.1k — Programmatic video rendering framework that's actually fast, Rust+SVG on GPU (from carousel DeGDWLNDm86) |
| [🔤 tiktoken](https://github.com/openai/tiktoken) | ⭐18.8k — OpenAI's fast BPE tokenizer for estimating and managing LLM token usage efficiently |
| [🪶 LLMLingua](https://github.com/microsoft/LLMLingua) | ⭐6.5k — Compress prompts and KV-cache by up to 20x while preserving task performance |
| [🔗 LiteLLM](https://github.com/BerriAI/litellm) | ⭐54.7k — AI Gateway calling 100+ LLM APIs in OpenAI format with cost tracking, load balancing, and guardrails |
| [📐 Outlines](https://github.com/dottxt-ai/outlines) | ⭐15.4k — Structured text generation from LLMs: JSON, regex, grammars, and more |
| [⚡ vLLM](https://github.com/vllm-project/vllm) | ⭐87.2k — High-throughput, memory-efficient LLM inference and serving engine |
| [⭐ awesome-gpt-image-2](https://github.com/youmind-openlab/awesome-gpt-image-2) | 🚀 World's largest GPT Image 2 prompt library, updated daily — 2000+ curated prompts with preview images, 16 languages... |
| [✨ Motion Primitives](https://github.com/ibelick/motion-primitives) | ⭐5.9k — UI kit to make beautiful, animated interfaces, faster — drop-in animated components with zero animation code |
| [🎨 Real-time Colors](https://github.com/juxtopposed/realtimecolors) | ⭐929 — Real-time UI color-picking tool: test palettes and fonts on a live site before writing a single line of code |
| [✨ threeui](https://github.com/MengTo/threeui) | ⭐3.9k — Open-source ThreeUI Community catalog with live interactive components and complete Community source — 50 components, 111 routes, React + Three.js/WebGL |
| [🎬 Donkey](https://github.com/DonkeyCut/Donkey) | ⭐186 — Open-source CapCut alternative — browser-based video editor with full timeline, effects, and AI assistant that generates clips, images, voiceovers & music from chat; no install, no watermark |
| [🍉 Watermelon Platform](https://github.com/WatermelonCorp/watermelon-platform) | ⭐525 — Open-source UI platform behind ui.watermelon.sh: animated components, blocks, dashboards, and templates built with React 19, Tailwind CSS 4, and Motion |
| [🌐 Godly](https://godly.website/) | Curated web design inspiration gallery showcasing astronomical web design, micro-interactions, and animations |
| [🎬 hyperframes](https://github.com/heygen-com/hyperframes) | ⭐**97.0k** — Turns **HTML/CSS/media + seekable animations into deterministic MP4** — write HTML, render a finished video. (Apache-2.0) (post Dgc5d_AEzFz) |
| [🌐 Webstudio](https://github.com/webstudio-is/webstudio) | ⭐9k — Professional visual website builder for agents and humans — automate the build with agents, review/adjust every detail in the visual editor, publish to Webstudio Cloud or export and self-host; connects headless CMSs; AGPL-3.0 (from post Dd2tZCCDofx) |
| [🧩 Plasmic](https://github.com/plasmicapp/plasmic) | ⭐7.1k — Visual builder for your existing tech stack: drag-and-drop editing plus CMS workflows that integrate with your own codebase; MIT (from post Dd2tZCCDofx) |
| [✂️ OpenChatCut](https://github.com/0xsline/OpenChatCut) | ⭐2.5k — Local-first conversational AI video editor: describe the cut and an agent adds captions, music and transitions, then refine picture and sound on an editable multitrack timeline (from post Dd2tZCCDofx; also @syntaix.ai carousel DerBr2vCehg) |
| [📸 Snapzy](https://github.com/duongductrong/Snapzy) | ⭐3.3k — Native macOS screenshots and screen recording app: capture, annotate media, edit video, export clips or GIFs; BSD-3-Clause (from post Dd2tZCCDofx) |
| [🎙️ OpenWhispr](https://github.com/OpenWhispr/openwhispr) | ⭐9.2k — Open-source voice-to-text desktop assistant on macOS, Windows and Linux: speech-to-text, meeting notes, AI chat and audio upload with local or cloud models; private by design; MIT (from post Dd2tZCCDofx) |
| [✂️ AutoClip](https://github.com/zhouxiaoka/autoclip) | ⭐9.6k — Open-source AI desktop tool turning long podcasts/interviews/lessons into vertical shorts: auto-finds highlights, generates subtitles, covers and publishing copy (MIT; from @syntaix.ai carousel DerBr2vCehg) |
| [💬 auto-subs](https://github.com/tmoroney/auto-subs) | ⭐4.4k — On-device subtitle generation with speaker identification, exports straight into DaVinci Resolve, Premiere Pro and After Effects — no cloud needed (MIT; from @syntaix.ai carousel DerBr2vCehg) |
| [🔎 StoryToolkitAI](https://github.com/octimot/StoryToolkitAI) | ⭐1.0k — Semantic footage search: transcribe, find moments by meaning, assemble story selections for your NLE (GPL-3.0; from @syntaix.ai carousel DerBr2vCehg) |
| [📱 FunClip](https://github.com/modelscope/FunClip) | ⭐6.4k — FunASR-powered video clipping with local Gradio UI: transcription, subtitle generation and LLM-assisted highlight clipping into vertical Reels/Shorts/TikTok (MIT; from @syntaix.ai carousel DerBr2vCehg — slide credited a wrong owner) |
| [🎙️ NarratoAI](https://github.com/linyqh/NarratoAI) | ⭐11.5k — AI script-to-video: one-click narration and editing with AI voices, visuals and subtitles for YouTube/Reels/Shorts (MIT; from @syntaix.ai carousel DerBr2vCehg — slide credited a wrong owner) |
| [🖼️ backgroundremover](https://github.com/nadermx/backgroundremover) | ⭐8.1k — One-click AI background removal for images and video, sharp cutouts with no editing skills needed (MIT; from @syntaix.ai carousel DerBr2vCehg) |
| [👄 LatentSync](https://github.com/bytedance/LatentSync) | ⭐6.2k — ByteDance open-source lip-sync model: realistic facial animation from any audio, any voice or language (Apache-2.0; from @syntaix.ai carousel DerBr2vCehg) |
| [🧊 react-three-fiber](https://github.com/pmndrs/react-three-fiber) | ⭐33.1k — React renderer for Three.js: build 3D scenes declaratively with reusable components (from reel Det5xG1iNIN) |
| [🫧 liquid-glass-react](https://github.com/rdev/liquid-glass-react) | ⭐6.4k — Apple's Liquid Glass effect for React — frosted specular UI components (from reel Det5xG1iNIN) |
| [🌈 shadergradient](https://github.com/ruucm/shadergradient) | ⭐2.9k — Beautiful moving mesh/shader gradients for Framer, Figma and React, customizable at shadergradient.co (from reel Det5xG1iNIN) |
| [💧 liquid-logo](https://github.com/paper-design/liquid-logo) | ⭐1.3k — Turn your logo into flowing liquid metal with Paper Shaders (from reel Det5xG1iNIN) |
| [🎬 FireRed-OpenStoryline](https://github.com/FireRedTeam/FireRed-OpenStoryline) | ⭐3.5k — AI video editing agent: describe edits in everyday language, auto-removes filler words and repeated sentences, cuts and rearranges footage (Apache-2.0; from @syntaix.ai carousel DerBr2vCehg) |
| [🔍 morphic](https://github.com/miurla/morphic) | ⭐9.2k — AI search engine with cited answers and multiple model providers; fork into a niche research assistant (from @syntaix.ai post DfHtl2MiQg1) |
| [🎙️ moonshine](https://github.com/moonshine-ai/moonshine) | ⭐11.3k — On-device speech recognition for desktop, mobile and browsers; build a private voice productivity app (Apache-2.0; from @syntaix.ai post DfHtl2MiQg1) |
| [📄 unstract](https://github.com/Zipstack/unstract) | ⭐7.4k — Turn PDFs, scans and images into structured data through an API; AI invoice processing tool (Apache-2.0; from @syntaix.ai post DfHtl2MiQg1) |
| [📑 pdfme](https://github.com/pdfme/pdfme) | ⭐4.9k — PDF generator with visual template designer; branded document generator SaaS (MIT; from @syntaix.ai post DfHtl2MiQg1) |
| [🔄 docetl](https://github.com/ucbepic/docetl) | ⭐4.2k — AI-powered ETL for unstructured text: classify, extract, summarize at scale; customer feedback analyzer (MIT; from @syntaix.ai post DfHtl2MiQg1) |
| [💬 assistant-ui](https://github.com/assistant-ui/assistant-ui) | ⭐12.8k — React toolkit for elegant AI chat interfaces with streaming and file attachments; industry-specific AI assistant (Apache-2.0; from @syntaix.ai post DfHtl2MiQg1) |
| [📝 OpnForm](https://github.com/OpnForm/OpnForm) | ⭐3.9k — Open-source form builder with logic, file uploads and webhooks; client onboarding portal (MIT; from @syntaix.ai post DfHtl2MiQg1) |
| [⚡ LitServe](https://github.com/Lightning-AI/LitServe) | ⭐4.0k — Turn AI models into production APIs with batching and scaling; hosted AI processing API (Apache-2.0; from @syntaix.ai post DfHtl2MiQg1) |
| [🚀 next-forge](https://github.com/vercel/next-forge) | ⭐7.7k — Complete Next.js SaaS starter: auth, Stripe, DB, email, analytics; micro-SaaS foundation (MIT; from @syntaix.ai post DfHtl2MiQg1) |
| [🧩 puck](https://github.com/puckeditor/puck) | ⭐13.6k — Visual drag-and-drop editor for React; niche website builder SaaS (MIT; from @syntaix.ai post DfHtl2MiQg1) |
| [misterdownloadmanager](https://github.com/anefzaoui/misterdownloadmanager) | ⭐10.0k — misterdownloadmanager: The ultimate open-source, clean-room download manager written from scratch in pure Rust for Windows, Mac, and Linux (GPL-3.0) |
| [exact](https://github.com/expo/exact) | ⭐4.5k — Write an app once. It runs natively on the web, macOS, iOS, and Linux, and an AI agent can build it, run it, see it, and test it on every one of them. (MIT) |
| [ag-ui](https://github.com/ag-ui-protocol/ag-ui) | ⭐20.6k — AG-UI: the Agent-User Interaction Protocol. Bring Agents into Frontend Applications. (MIT) |
| [Camlo](https://github.com/Kianuni/Camlo) | ⭐219 — Camlo · 开幕 — Bring your iPhone Lock Screen to life: 1-tap slide-to-unlock morphs, 3D depth & motion wallpapers, no PC/jailbreak (iOS / iPhone Duo 26–27)｜让锁屏活起来：免电脑一键直写上滑变身、裸眼 3D 与动态锁屏 (GPL-3.0) |
| [openmotion](https://github.com/nexu-io/openmotion) | ⭐17.1k — The open-source Claude Motion & CapCut alternative. Upload a reference video or paste a social link, and your agent recreates it with your brand kit and copy: shots, transitions and timing become editable HTML/Motion.md, rendered to MP4 for YouTube, Shorts, Reels and TikTok. 300+ Motion.md guides, 22 supported agents (Claude Code, Codex, DSH). **BYOK** — the code is free but the image/video/music/voice models are your own paid keys. Install as a skill: `npx skills add nexu-io/openmotion --skill openmotion` (Apache-2.0, TypeScript, Node 22.18+; from reel DgA4iQ9AkJP) |
| [YouDash](https://github.com/sa4hnd/YouDash) | ⭐450 — YouDash brings native YouTube to Apple CarPlay with YouMod ad blocking, responsive layouts, and an on-screen keyboard. Open-source iOS integration. Formerly YouTube Car. (GPL-3.0) |
| [doory](https://github.com/shaongitbd/doory) | ⭐2.9k — Open source canva alternative |
| [rune](https://github.com/anomalyco/rune) | ⭐7.9k — Rune: Native UI framework (MIT) |
| [age-of-decomp](https://github.com/iCosiSenpai/age-of-decomp) | ⭐31 — Native Windows/Linux build of your own Hyrule Warriors: Age of Imprisonment (Switch 2): static recompilation, step-by-step setup, full settings, native controllers, RecompLauncher-ready. No game files (GPL-3.0) |
| [quiet-md](https://github.com/s1dashu/quiet-md) | ⭐2.8k — Blazing-fast native notes app and rich-text editor for macOS, Windows, and Linux. Built with Rust + GPUI. Local-first and beautifully designed. (MIT) |
| [🎨 ArtCraft](https://github.com/storytold/artcraft) | ⭐42.5k — The IDE for artists: compose AI image/video in 2D, stage scenes in 3D, pick your own models; desktop app, Rust (Apache-2.0) |
| [unslop-anything](https://github.com/erkamyaman/unslop-anything) | ⭐420 — Your app looks AI-generated. Vincent Van Gogh noticed. An agent skill that finds and fixes AI-looking UI and UX in mobile apps, web apps, and websites. (MIT) |
| [🎮 OpenGame](https://github.com/nexu-io/opengame) | ★3.1k — "The Super Game Agent", a self-styled Unity/Unreal for AI agents. Turns Claude Code, Codex, DeepSeek or Gemini into a full-stack game studio: remix and re-style playable templates (3D via three.js, voxel, anime, pixel, 9:16 ad format), automated logic checks and headless playtesting plus covers and trailers, then publish to WeChat Mini Games, TikTok or Douyin. Verified: **277 playable game folders** under `templates/games/` (README understates it as "25 built-in") and 287 catalogue templates, reported as 22 local agents. MCP-native, local-first, Node 22.18+. Apache-2.0. Created 25 Nov 2026 — very new and moving fast. |
| [VIctory-NVIDIA](https://github.com/trustno1-coder/VIctory-NVIDIA) | ⭐10.2k — VIctory (Xbox Series compatibility layer) tuned for NVIDIA RTX cards: Series X at 2560x1440 with DLSS, about 26-30 fps on an RTX 5070, DLSS frame generation 2x-6x, an F1 settings menu and F3 stats pan (GPL-3.0) |
| [phonebox](https://github.com/ersinkoc/phonebox) | ⭐9.2k — Turn an old Android phone into a customizable desk panel and touch control deck for Windows, Linux and macOS. 124 widgets and 30 templates for system stats, AI coding, media and automation, in 13 lang (MIT) |
| [Wiretap](https://github.com/aixisstudio/Wiretap) | ⭐893 — The firewall that knows whether YOU were there when data left. Presence-correlated exfiltration detection, flow DNA, kill-chain correlation, tamper-evident forensics — local-first, 8 languages. / Le p (AGPL-3.0) |
| [Awwwards-mcp](https://github.com/INSANE0777/Awwwards-mcp) | ⭐1.0k — Free, open-source MCP server that gives AI coding agents (Claude Code, Codex, Cursor, OpenCode, ZCode…) design inspiration from award-winning websites — search with real screenshots, pull design DNA,  (MIT) |
| [WacOS](https://github.com/renzyxx/WacOS) | ⭐2.0k — A macOS-style desktop shell for Windows 11: menu bar, Dock, Finder, Spotlight, Control Center and Liquid Glass, in native C++. |
| [awesome-reverse-engineered](https://github.com/alexgaoth/awesome-reverse-engineered) | ⭐1.7k — Don't reverse engineer it twice. 17,000+ open-source tools built by reverse engineering closed apps, APIs, devices, protocols, file formats, games and AI tools. Search site + agent skill + MCP server, (MIT) |
|[GymMane](https://github.com/InlitX/GymMane) | ⭐2.1k — Offline gym log for Android. No account, no ads, no internet. (GPL-3.0) |
|[Windows-Use](https://github.com/Jeomon/Windows-Use) | ⭐709 — An AI Agent that interacts with Windows OS at GUI level. (MIT) |
|[mcncarl](https://github.com/mcncarl/mcncarl) | ⭐4 — AI product builder, open-source maintainer, and AI content creator. |
||| [superfile](https://github.com/yorukot/superfile) | ⭐24.2k — Pretty fancy and modern terminal file manager (MIT) |


## 🕸️ Web Scraping & Data Extraction

> LLM-powered scrapers, crawlers, and data extraction frameworks.

| Project | Description |
|---|---|
| [🕸️ ScrapeGraphAI](https://github.com/ScrapeGraphAI/Scrapegraph-ai) | Python scraping library using LLM and direct graph logic |
| [🔍 changedetection.io](https://github.com/dgtlmoon/changedetection.io) | ⭐35.7k — Best and simplest self-hosted tool for website change detection and monitoring (34.5k★, Apache-2.0) |
| [🕸️ Scrapling](https://github.com/D4Vinci/Scrapling) | ⭐75.8k — Adaptive web scraping framework that's 774x faster than BeautifulSoup, auto-bypasses Cloudflare/anti-bot defenses, handles JS and tracking iframes, with native MCP server integration |
| [🔴 Monid](https://github.com/monid-ai/monid) | ⭐6.8k — **"OpenRouter for agent tools"**: one base URL and one key for **2,000+ tools across 72+ providers** (web search/scraping, social platforms, people & company enrichment, reviews, market data, image/video/voice gen). This repo is the *connector layer* — connectors are declarative, so an agent can write one and adding an API is a PR. Usage metered per call (flat, per-result, or per-unit) and settled on the raw response envelope before output mapping. ⚠️ **The reel's "no signup, no API key" claim is false** — I tested it: `api.monid.ai/v1/free/reddit/search` returns `401 UNAUTHENTICATED` with no key, and the landing page itself says *"Get your free key"*. What's actually true is a **free tier**: 50 Reddit calls/hour, 200/day (~2,000–5,000 posts/day, 50 comments/call), resets 00:00 UTC, empty results not counted; the 5 Reddit endpoints cost $0.00 within that. MIT, TypeScript. (from rammcodes_ reel DgtC11uIjPo, source monid.ai/free-reddit-api) |
| [🕸️ crawl4ai](https://github.com/unclecode/crawl4ai) | Open-source LLM-friendly Web Crawler & Scraper — converts JS-heavy sites to clean Markdown/JSON; replaces Firecrawl, Apify (86.0k★) |
| [🕸️ Maxun](https://github.com/getmaxun/maxun) | ⭐18.0k — No-code web data extraction platform — point, click, auto-builds scrapers; turns sites to APIs/spreadsheets; replaces Octoparse, Browse AI (AGPL-3.0) (from post Dd2tZCCDofx) |
| [🕸️ gpt-crawler](https://github.com/BuilderIO/gpt-crawler) | Crawl a site to generate knowledge files for custom GPTs |
| [🧬 ai-website-cloner-template](https://github.com/JCodesMore/ai-website-cloner-template) | ⭐32.3k — Clone any website with one command using AI coding agents — AI-powered template (JS, 4.7k forks) |
| [🕸️ crawlee](https://github.com/apify/crawlee) | Web scraping and browser automation library for Node.js |
| [🕸️ colly](https://github.com/gocolly/colly) | Fast and elegant Scraper and Crawler Framework for Golang |
| [🔌 reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) | ⭐1.5k — Agent that turns any website into a typed API client (Python/JS/TS/Go/Java/C#/PHP/Ruby/C/PowerShell): browser captures traffic to HAR, LLM writes the client — no more DevTools + hand-copied headers (reverseapi.dev; from reel DeuPC8oPU8v) |
| [🗺️ Google Maps Scraper](https://github.com/omkarcloud/google-maps-scraper) | Google Maps scraper & lead generation tool extracting 50+ data points including business emails, phone numbers, and social profiles |
| [🔐 CUPP](https://github.com/Mebus/cupp) | Common User Passwords Profiler (CUPP) for security research and password analysis |
| [👁️ voidaccess](https://github.com/KatrielMoses/voidaccess) | Self-hosted dark web OSINT platform for automated threat intelligence from query to report |
| [📄 MinerU](https://github.com/opendatalab/MinerU) | Transform PDFs and Office docs into LLM-ready markdown/JSON for agentic workflows |
| [📄 paddleocr](https://github.com/paddlepaddle/paddleocr) | Turn any PDF or image document into structured data for your AI. A powerful, lightweight OCR toolkit that bridges the gap between documents and LLMs. |
| [📕 anydoc](https://github.com/firecrawl/anydoc) | ⭐23.0k — Firecrawl's fast Rust library converting Word/PPT/Excel/PDF/CSV/EPUB to clean GitHub-Flavored Markdown in milliseconds; Node/Python/browser-WASM bindings, ships as an agent skill (MIT; from techwith.ram carousel DejgPniCYB-) |
| [🕷️ Scrapy](https://github.com/scrapy/scrapy) | Industry-standard Python web scraping framework — fast, extensible, battle-tested at scale |
| [🌊 Wigolo](https://github.com/KnockOutEZ/wigolo) | ⭐5.2k — Local-first web search, fetch, crawl, extract & deep-research for AI coding agents — no API keys, no per-search fees |
| [🎯 AutoScraper](https://github.com/alirezamika/autoscraper) | Learn a scraping pattern once and automatically scrape similar data without writing selectors |
| [🗺️ google-maps-scraper](https://github.com/gosom/google-maps-scraper) | ⭐7.4k — Scrape Google Maps: name, address, phone, website, rating, reviews, email into Excel; Go, Docker, distributed (MIT; from @adovionlabs post DfCtVI9E_p3; refreshed from DfSbambiIOH) |
| [🎯 LeadHunt](https://github.com/Guru-Panda/leadhunt) | ⭐7 — Multi-tenant outbound lead-gen: ICP-aware hunting across 12 free sources + LLM-powered source discovery — describe your ideal client, get a scored lead list (Python; from post DfSbambiIOH) |
| [🔨 LeadForge](https://github.com/professai/leadforge) | ⭐7 — Autonomous B2B lead gen, enrichment, scoring & cold outreach — turn a company list into ranked sales opportunities (Python; from post DfSbambiIOH) |
| [🧩 OpenProspector](https://github.com/clawnify/OpenProspector) | ⭐26 — Open-source Clay alternative: find & enrich B2B leads on your own provider keys, at cost with no per-lead markup — provider fallback chain, email validation, caching (TypeScript; from post DfSbambiIOH) |
| [📧 Reacher](https://github.com/reacherhq/check-if-email-exists) | ⭐10.4k — Verify email existence without sending mail — MX/SMTP reachability, catch-all, disposable, syntax checks; Rust + HTTP backend (via IG reel Ddrmm4pRt7c) |
| [🛡️ curl-impersonate](https://github.com/lwthiker/curl-impersonate) | Mimic real browser TLS fingerprints to improve compatibility with anti-bot websites |
||| [ai-job-scraper](https://github.com/Kurt-Chan/ai-job-scraper) | ⭐184 —  (MIT) |


## 🕹️ Browser Automation

> Tools for programmatic browser control and AI-driven web navigation.

| Project | Description |
|---|---|
| [🎭 stagehand](https://github.com/browserbase/stagehand) | AI-focused web browsing framework for Playwright/Puppeteer |
| [playwright-cli](https://github.com/microsoft/playwright-cli) | 12.8k stars - CLI for common Playwright actions - record/generate code, inspect selectors, take screenshots; lets Claude open websites and catch broken UI (from reel DcWQCQdN28T) |
| [🕹️ browser-harness](https://github.com/browser-use/browser-harness) | Self-healing browser automation for LLM agents using CDP |
| [🌐 auto-browser](https://github.com/LvcidPsyche/auto-browser) | MCP-native browser control with human-in-the-loop approvals |
| [🖥️ UI-TARS-Desktop](https://github.com/bytedance/ui-tars-desktop) | Native GUI agent for desktop and browser automation |
| [🖥️ Cua / trycua](https://github.com/trycua/cua) | ⭐**34.9k** — **Computer-use 2.0**: agents inspect and operate *native* desktop apps and browsers on **macOS, Windows and Linux** via CLI, MCP or typed SDKs. **Background delivery** means the agent works without moving your pointer or stealing focus *(where the app and platform support it)*. **One command:** `curl -fsSL https://cua.ai/install.sh \| sh -s -- --select cua-driver`. **Hermes is officially supported:** run `hermes tools enable computer_use --platform cli` then `hermes -t computer_use chat` — it is built in, so do **not** add a second raw MCP server; repair with `hermes computer-use install` and `doctor`. Also connects OpenClaw (`openclaw mcp set cua-driver`), Claude Code, Codex, Cursor, Gemini/Antigravity, OpenCode, Qwen, Kimi, Copilot CLI and more. **Lume** spins up local macOS/Linux VMs as sandboxes — ⚠️ **Apple Silicon only** (Apple Virtualization.Framework), so it does not work on this Linux host. **Cua Bench** measures how good an agent is at computer use. ⚠️ **Licensing is split:** SDK/CLI/Cua Driver/Lume are **MIT**, but **Cua Spaces** and Cua Driver Bench are **FSL-1.1-MIT** (source-available, no competing hosted service, converts to MIT after 2 years). Cua Spaces is free for individuals, Pro $18/mo, Teams $30/seat/mo. 1,670 open issues. (MIT parts, Rust — reel Dd3uyXDjk2P) |
| [🎣 OpenOutreach](https://github.com/eracle/OpenOutreach) | ⭐3.5k — Open-source AI agent for B2B lead generation — describe your product, it finds matching people, explains why each fits, and emails them from your mailbox; self-hosted CLI (from post DfSbambiIOH) |
| [🛡️ CloakBrowser](https://github.com/CloakHQ/CloakBrowser) | Multi-profile browser for automation with advanced anti-fingerprinting |
| [🌐 browser-use](https://github.com/browser-use/browser-use) | Library to make websites accessible for AI agents via browser automation — autonomous form filling, web nav, ecommerce checkout, JS scraping; replaces UiPath, Zapier (118.8k★) |
| [🌑 obscura](https://github.com/h4ckf0r0day/obscura) | ⭐29.4k — Headless browser built for AI agents and web scraping |
| [📄 Page Agent](https://github.com/alibaba/page-agent) | JavaScript in-page GUI agent — control any webpage with natural language, no extensions needed |
| [📲 Togo](https://github.com/gettogo/togo) | ⭐23 — Your coding agents in your pocket: **16 agent harnesses in one native iOS chat** (OpenCode, Claude Code, Codex, Copilot CLI, Cursor CLI, Aider, Cline, Crush, Droid, Goose, Kilo, Kimi Code, Amp, Pi, OMP, Mistral Vibe) — answer approvals from Lock Screen/Live Activities/Apple Watch, open the agent's real tmux terminal, review diffs and commit. **100% free, no subscription, no account**, GPL-3.0+App-Store-exception, Go helper (macOS/Linux arm64+amd64). Needs **iOS/iPadOS 26+**, tmux 3.2+, SSH + Tailscale for remote (from reel DfrJEhuFS21) |
| [📱 poki](https://github.com/JosssphZhou/poki) | ⭐880 — Let AI agents operate a **real iPhone**: tap, type and navigate the actual device via a local MCP server. No jailbreak, no extra hardware. Swift, AGPL-3.0 (from reel DfjgiyAmkdz) |
| [📲 phoneuse](https://github.com/lxe/phoneuse) | ⭐663 — See and **operate an unmodified iPhone from a Linux PC**: AirPlay mirror in, Bluetooth HID mouse/keyboard out, plus CLI (tap/type/swipe/open/back), agent skill and MCP server; OCR runs out of band so the agent reads text instead of screenshots. **Voided caption claims:** requires the Phone Use iOS app from the App Store (not "no app"), and it is alpha. MIT, Python (from reel DfdElXks4CM) |
| [📱 phone-harness](https://github.com/phone-harness/phone-harness) | ⭐5.4k — Let Claude Code, Codex or any agent use your **real** phone: scroll, tap, type, read the screen. Android over **adb** from macOS/Linux/Windows (exactly your S23-over-ADB setup), iPhone through the Mac's iPhone Mirroring window (needs macOS 15+ and iOS 18+). Ships a **native Hermes plugin** — `hermes plugins install phone-harness/phone-harness/integrations/hermes` — plus OpenClaw and MCP. Paid cloud phones optional. MIT, Python (from reel Df7sbyXCDEk) |
| [🎵 Opentune](https://github.com/justshivv/Opentune) | ⭐263 — Ad-free Android music player for YouTube Music: talks to YouTube's internal Innertube API directly, so no API key, no account and no server of your own; synced lyrics, background playback, offline downloads. Kotlin + Jetpack Compose + Media3, Android 8.0+. GPL-3.0 — note the sibling **Arturo254/OpenTune** is DMCA-blocked on GitHub, so this is the surviving fork (from reel Dfry-dpBz_h) |
| [📱 scrcpy](https://github.com/Genymobile/scrcpy) | Control any Android phone from your laptop — access app-only data that doesn't exist on websites |
| [📱 AutoSocial Studio](https://github.com/Katzca/AutoSocial) | Local multi-account automation dashboard for TikTok, Instagram & YouTube — Playwright-powered uploads, queues, scheduling, and FFmpeg video uniquification |
| [🌐 Lightpanda Browser](https://github.com/lightpanda-io/browser) | ⭐41.4k — Headless browser built from scratch in Zig for AI agents & automation; not a Chromium fork or WebKit patch — 16× less memory (123MB vs 2GB/100 pages) and 9× faster (5s vs 46s) than headless Chrome. CDP + WebDriver BiDi servers, Puppeteer-compatible, `--dump markdown/structured-data`, built-in plain-English agent mode that replays as JavaScript (AGPL-3.0; from reel DfPySw1jooq) |
| [⚡ API Anything](https://github.com/goodnight000/api-anything) | ⭐36 — Teach your agent a website once, then call it as an API over MCP/CLI/TS instead of driving a browser; learns from the site's own XHR, self-heals when the site changes, tier-1 = plain HTTP no browser; MIT (from reel DeON0MOB5oi) |
| [🪪 FingerprintJS](https://github.com/fingerprintjs/fingerprintjs) | ⭐28.1k — Most advanced free & open-source browser fingerprinting library — identify returning visitors without cookies/logins, even incognito (MIT) |
| [🎭 Playwright MCP](https://github.com/microsoft/playwright-mcp) | ⭐37.2k — Official Microsoft MCP server enabling AI agents to drive real browser automation, testing, and web interaction |
| [⚡ jev-ultrafast](https://github.com/browser-use/jev-ultrafast) | ⭐11.1k — Browser agent with dynamic, indexed action space driven by TypeSafe Jev; sub-second decisions without screenshots or coordinate clicks (from reel DdgnSJECUE3) |
| [🏰 fortress](https://github.com/tiliondev/fortress) | Stealth Chromium engine — fingerprint fixes in C++ so scrapers/agents read as human, one-line CDP switch from Playwright/Puppeteer (from reel DdMgKczjl3g) |
| [🧠 laya](https://github.com/NandhaKishorM/laya) | ⭐5.0k — Open-source local System 1 decision model (421M params, ~1GB RAM, 86.5 decisions/sec, P50 ~9ms, Apache-2.0) — typed agent decisions in one forward pass, no network (from reel Ddh509zOSrT) |
| [FluentRead](https://github.com/FluentRead/FluentRead) | ⭐10.8k — Open-source browser extension for bilingual translation (English/Chinese) — 开源浏览器双语翻译插件 (GPL-3.0) |
| [agentes-chat](https://github.com/agentes-chat/agentes-chat) | ⭐1.6k — Open-source, self-hosted Slack alternative where your team and AI agents work together in channels and DMs. Agents run on Claude, ChatGPT/Codex, Gemini or Grok, with MCP tools, their own computer and  (AGPL-3.0) |
| [WebsiteBench](https://github.com/TIGER-AI-Lab/WebsiteBench) | ⭐454 — Can AI agents rebuild websites through browser exploration? (Apache-2.0) |
| [rescript](https://github.com/wassgha/rescript) | ⭐1.1k — 🎬 Open source, transcript-based video/audio editor that lives in the browser. |
| [qr-snip](https://github.com/IsaacJoel06/qr-snip) | ⭐92 — A fast, lightweight, privacy-focused browser Extension (Manifest V3) that scans any QR code visible on your screen or inside images, with built-in security screening and zero external network calls. W (MIT) |
| [🖥️ agent-desktop](https://github.com/vercel-labs/agent-desktop) | ⭐25.7k — Computer-use CLI letting AI agents control desktop apps by clicking, typing and interacting (Apache-2.0) (from carousel Df934_WH2mt) |
| [🌐 agent-browser](https://github.com/vercel-labs/agent-browser) | ⭐53.0k — Browser automation CLI for AI agents — navigate sites, interact with pages, fill forms (Apache-2.0) (from carousel Df934_WH2mt)er. Antigravity Context Mode is a local-first plugin built specifically for the Google Antigravity App. It prevents terminal commands, build logs (MIT) |
| [prism-download-manager](https://github.com/FortoGraphy/prism-download-manager) | ⭐1.0k — The fast, beautiful, open-source download manager for Windows, macOS and Linux — up to 32 connections, browser integration, video & MP3 downloads, crash-safe resume. (MIT) |
| [posewear](https://github.com/atuizz/posewear) | ⭐1.9k — 姿势、服装、人像参考图库，附中英文提示词，可在浏览器里 AI 试穿 · Pose, outfit & portrait reference library with bilingual prompts and in-browser AI try-on (MIT) |
| [MROffice](https://github.com/XinaTian/MROffice) | ⭐3.6k — MR Office — the open-source editors of the AI office suite closest to Microsoft Office: documents, spreadsheets, presentations, PDF and code in the browser. Copilot in every editor edits real Word, Ex (AGPL-3.0) |
| [FlyDrones](https://github.com/SpikeCalls/FlyDrones) | ⭐287 — A fruit fly connectome as a drone pilot. Camera -> fly eyes -> spiking brain -> descending neurons -> drone. Live 3D demo in your browser. (MIT) |
| [open-3d-skills](https://github.com/Moh4696/open-3d-skills) | ⭐557 — Eight agent skills for 3D and animated websites: three.js scenes from code, scroll films, transparent video, cursor rigs, exploded views, AI motion assets, browser checks and 60 fps recording. Claude  (MIT) |
| [rustyfiles](https://github.com/gelenmedya/rustyfiles) | ⭐2.9k — A fast file manager for Windows and macOS that never freezes: tabs, dual panes, archives as folders, Quick Look-style previews. A File Explorer and Finder alternative written in Rust. (MIT) |
|[AgentVerse-OS](https://github.com/agentverse-os/AgentVerse-OS) | ⭐1.2k — Personal cloud OS for a developer and their AI agents on a single server. One-command install on Ubuntu, then everything in the browser: a windowed desktop, isolated workspaces with VS Code, Claude Co (Apache-2.0) |
|[openmed](https://github.com/maziyarpanahi/openmed) | ⭐5.9k — Local-first healthcare AI: clinical NER and HIPAA PII de-identification on hardware you control. 2,200+ medical models, 35 model-backed PII languages, and Python, MLX, Android and browser runtimes. Ap (Apache-2.0) |

## 📊 Token Usage & Cost Management

> Observability tools for tracking token consumption, costs, and limits.

| Project | Description |
|---|---|
| [🔥 codeburn](https://github.com/getagentseal/codeburn) | TUI dashboard for tracking AI token costs and usage |
| [📊 claude-counter](https://github.com/she-llac/claude-counter) | Browser extension for tracking token usage on claude.ai |
| [🧠 GPTCache](https://github.com/zilliztech/GPTCache) | ⭐8.1k — Semantic cache for LLM responses, reducing API costs by serving cached results |
| [🦀 rtk](https://github.com/rtk-ai/rtk) | CLI proxy that reduces LLM token consumption by 60-90% on common dev commands. Single Rust binary, zero dependencies |
| [🔧 pxpipe](https://github.com/teamchong/pxpipe) | cut Fable 5 token usage by rendering text context as images |
| [🆓 dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | ⭐88.1k — DSH plugin that unlocks free DeepSeek V4.1 Flash and other models with no login, signup or API key (from sansser.ai reel DgNJdLjB5Mq) |
| [📟 ccusage](https://github.com/ccusage/ccusage) | ⭐19.8k — See exactly what your tokens cost (from shwetacreates carousel Dghtn49ibkp) |
| [📶 ccstatusline](https://github.com/sirmalloc/ccstatusline) | ⭐13.8k — Smart status line for your terminal (from shwetacreates carousel Dghtn49ibkp) |


## 🦜 Personal AI Assistants

| Project | Description |
|---|---|
| [🧠 GBrain](https://github.com/garrytan/gbrain) | ⭐**34.0k** — **Long-term memory for agents** over plain Markdown: save a decision in one harness and find it in another (Claude Code, Codex, Cursor, ChatGPT) via **MCP or CLI**. Default keyless brain retrieves and **cites** using keyword search + a typed knowledge graph; synthesis needs a connected agent or chat API key. PGLite local store at `~/.gbrain`. **Hermes is officially supported** — `docs/mcp/HERMES.md`; install with `bun install -g github:garrytan/gbrain#stable`. ⚠️ `0.x`, frequent releases; opt-in Rust engine is experimental. (MIT, TypeScript — reel DertHe1RiL5) |
| [🧩 HermesHub](https://github.com/amanning3390/hermeshub) | ⭐53 — Community **skills hub built for Hermes Agent**: browse, share and install skills. **22 `SKILL.md` files** (counted) plus a TS registry and UI. Low star count, but it is the only index written specifically for Hermes rather than adapted from Claude. ⚠️ Dormant since Jun 2026. (MIT — reel DertHe1RiL5) |
| [🖥️ Hermes Studio](https://github.com/JPeetz/Hermes-Studio) | ⭐433 — Self-hosted **web UI and dashboard for Hermes Agent**: chat, memory, skills, terminal, approvals and multi-agent orchestration in one pane — the "control center" from the reel. ⚠️ NOASSERTION licence (check terms) and last pushed Jul 2026, so it tracks an older Hermes. (TypeScript — reel DertHe1RiL5) |
| [🤖 jarvis (vierisid)](https://github.com/vierisid/jarvis) | Personal AI assistant project |
| [🤖 jarvis (isair)](https://github.com/isair/jarvis) | Conversational assistant with task management |
| [🤖 OpenJarvis](https://github.com/open-jarvis/OpenJarvis) | Full-featured open Jarvis-like assistant |
| [🕶️ Friday — Tony Stark Demo](https://github.com/SAGAR-TAMANG/friday-tony-stark-demo) | Tony Stark–inspired voice AI assistant demo |
| [✈️ trvl](https://github.com/MikkoParkkola/trvl) | MCP server and CLI tool functioning as an AI travel agent |
| [👤 OpenHuman](https://github.com/tinyhumansai/openhuman) | Privacy-focused personal AI with local "Memory Tree" data ingestion |
| [🤖 Meetily](https://github.com/Zackriya-Solutions/meetily) | Privacy-first AI meeting assistant with 4x faster live transcription, speaker diarization, and Ollama summarization -- 100% local processing |
| [🦊 Airi](https://github.com/moeru-ai/airi) | Open-source Gemini/Grok/Dify AI companion for desktop — chat, voice, play games, self-hosted |
| [🤖 Skales](https://github.com/skalesapp/skales) | Your personal AI desktop agent — run models, search web, execute commands on your machine |
| [⛰️ LifeOS](https://github.com/danielmiessler/LifeOS) | ★20.4k — Daniel Miessler's MIT "AI-powered Life Operating System": a general-purpose AI harness centred on moving you from Current State → Ideal State. Ships 98 SKILL.md skills (research, security, writing, art, video, publishing, home), persistent memory + context so the agent already knows your goals/contacts, agentic routing, and self-improvement. Harness-agnostic (TypeScript + Bash, built on Claude Code) and installs *by* an AI: `Read https://ourlifeos.ai/install and install LifeOS for me`. Needs bun. Notable for Hermes users: it has a first-class **Hermes Sidecar** — mounts Hermes as a second front door sharing the same identity/skills, with a guard plugin blocking credential files, plus an optional 10-min heartbeat that only spends model calls when something needs you. Actively released (v8.761.0). |
| [✈️ TREK](https://github.com/mauriceboe/TREK) | Self-hosted trip planner and travel assistant that handles your entire travel workflow |
| [💻 Claude Fable 5 Desktop](https://github.com/SewLightningTake35/claude-fable-5-free-desktop-app) | Free native desktop client for Claude Fable 5 — runs locally, no subscriptions |
| [🔧 odysseus](https://github.com/odysseus-dev/odysseus) | ⭐86.3k — Self-hosted AI workspace — ChatGPT-like interface for local LLMs, self-hosted (Apache-2.0) |
| [🔧 thaw](https://github.com/stonerl/thaw) | Menu bar manager for macOS 26 |
| [💬 Lobe Chat](https://github.com/lobehub/lobe-chat) | ⭐82k — Modern AI chat framework — supports multi-model (OpenAI, Claude, Ollama), plugins, knowledge base, self-hosted |
| [💬 LibreChat](https://github.com/danny-avila/LibreChat) | ⭐44.3k — Enhanced ChatGPT clone supporting agents, MCP, multi-model switching, artifacts, secure auth, and full self-hosting |
| [🦾 Herald OS](https://github.com/iamlukethedev/Herald-OS) | ⭐238 — Agent-native operating system with Hermes Agent as the interface: opens with "Good morning" + your day, talk to it out loud like Jarvis, hand it missions it plans step by step, every state-changing action goes through a permission system you control; independent project (not Nous Research), MIT, alpha 0.1 — Hermes needs a model provider (from reel DeOjGD5jApL) |
| [🔊 hermes-voice](https://github.com/majorminorlabs/hermes-voice) | ⭐732 — Talk to a Hermes Agent profile through Home Assistant Assist — turn an old Amazon Echo into a Hermes speaker; on an Echo Show the screen shows what it heard, the answer as written, and the tools being used (MIT, Python) (from posts DfZxxYxFRcn and reel Dfe-LoAExde) |
| [🔓 echo-dot-assist](https://github.com/Gamer92000/echo-dot-assist) | ⭐1.4k — The prerequisite for the above: unlock an Amazon Echo (Dot 2/3, Echo 2, Echo Input, Show 5/8) and replace Alexa with a local Home Assistant voice satellite. Keeps Amazon's mic processing and wake word engine, runs a small C daemon over ESPHome/Wyoming, no cloud. **Check the exact model number and installed Fire OS build before buying** — a used unit with a newer Amazon update is un-unlockable (MIT, C; from reel Dfe-LoAExde) |
| [📱 HermiVoiceApp](https://github.com/virse/HermiVoiceApp) | ⭐3 — Native Kotlin Android app (sideload) for voice-controlling Hermes and OpenAI-compatible cloud models: hold, speak, on-device STT, then send (Apache-2.0) (from post DfZxxYxFRcn) |
| [🖥️ cindl](https://github.com/FlintSH/cindl) | ⭐2 — Cross-device home (web, desktop, Android) for a self-hosted Hermes agent — chat and tap approve when it asks to do something (MIT, TypeScript) (from post DfZxxYxFRcn) |
| [👨‍👩‍👧 household-tiers](https://github.com/chevlume/household-tiers) | ⭐3 — Per-user tool tiers for Hermes Agent households: one shared bot, different permissions per family member, plus curfews and limits for kids (MIT, Python) (from post DfZxxYxFRcn) |
| [hermes-official-plugins](https://github.com/NousResearch/hermes-official-plugins) | ⭐707 — Official plugin set for Hermes Agent from Nous Research (MIT) — includes **advanced-delegation** (per-subagent model routes `fast`/`deep`/`local`, or run a subagent as one of your own profiles with its own model, keys, skills and SOUL.md; needs Hermes ≥0.22.5), plus camofox, homeassistant, langfuse, blender, spotify, mcp-serve, snyk, touchdesigner and more (from reel DgH6DvejYpF) |
| [📞 agentring](https://github.com/mutonby/agentring) | ⭐449 — Let your AI agents **call your phone** over VoIP and call them back: rings like a real call even locked/Doze, a voice AI explains what happened, you talk it through, the agent gets the transcript and carries on. Missed call becomes a message. Self-hosted, **no phone numbers and no Twilio** (VoIP to their app, Android 8+); hosted free tier = 1 phone / 10 voice minutes a month. Works via MCP with Claude Code, Codex, opencode, OpenClaw, Hermes. Apache-2.0, Python (from reel DfUqZ1ChjH1) |
| [rust-anything](https://github.com/erkamyaman/rust-anything) | ⭐6.0k — Rewrite your whole app in Rust, one piece at a time, checked against the original's recorded behavior at every step. CLIs, HTTP servers and libraries in TypeScript, Python, C, Go, Ruby and Java. (MIT) |
| [AI-Video-Factory](https://github.com/ersinkoc/AI-Video-Factory) | ⭐633 — AI video factory: from one topic to a finished, multilingual YouTube video. Claude agents write, plan, draw and review; a Studio keeps the human in charge. (MIT) |
| [rea-video](https://github.com/JuneYaooo/rea-video) | ⭐13.2k — Reverse-engineer any video, shot by shot: filmed, AI-generated or coded, and how to remake it. Breakdowns in the open VIDEO.md format. 逆向一切视频，逐个镜头看是拍的、AI 生成的还是代码做的，再告诉你怎么复刻；拆解结果按 VIDEO.md 格式输出。 (Apache-2.0) |
| [InteraOne](https://github.com/InteraOne/InteraOne) | ⭐150 — ⚡ Open source, agentic alternative to Intercom & Zendesk |
| [human-review](https://github.com/petergyang/human-review) | ⭐1.5k — A visual tool to edit HTML and Markdown files, leave comments like a Google Doc, and send feedback to your AI agent. Works inside your favorite AI harness. (MIT) |
| [atticus-mac](https://github.com/SaarthurR/atticus-mac) | ⭐923 — Fast, free voice assistant for your Mac. No API key. Remembers you and learns your shortcuts. Hold ⌃⌥Space and talk. (MIT) |
| [atticus-windows](https://github.com/FindlayHi/atticus-windows) | ⭐36 — Community Windows port of Atticus. Same hold-to-talk voice control (apps, windows, screen reading) on a ChatGPT/Claude plan, no API key. Early: last pushed 2026-10-14, 0 releases. (MIT) |
| [clipy](https://github.com/clipy-recorder/clipy) | ⭐1.8k — The AI-native screen recorder. Record your screen and talk; the people you share it with and your AI agents both get it. (Apache-2.0) |
| [100x-engineer-skill](https://github.com/DeadInternetStudios/100x-engineer-skill) | ⭐3.8k — 100x is a skill by a former Cursor engineer that turns prompts into formally verified, production-ready code (MIT) |
|[typesafe-computer-use](https://github.com/awlevin/typesafe-computer-use) | ⭐1.3k — Computer use for about $0.0002 a step: OCR the screen, classify the next action with TypeSafe, click. macOS. (MIT) |


## 🌐 Public APIs & Resources

| Resource | Description |
|---|---|
| [🧭 FMHY](https://github.com/fmhy/FMHY) | ★15.7k — **FreeMediaHeckYeah**, the largest hand-curated index of free stuff on the internet: adblocking/privacy, AI, gaming, reading, downloading, streaming and more, maintained as a community wiki at fmhy.net rather than a code project (no licence file — it is a content list, not software). 1.2k forks, 0 open issues; edits land in the companion `fmhy/edit` repo (★13.1k). Useful as a discovery index, but links point off-site and some categories are legally grey — no code to audit. From reel DevT5cUJeuu |
| [📦 public-apis](https://github.com/public-apis/public-apis) | Massive curated list of free public APIs |
| [🔓 unsecuredapikeys.com](https://unsecuredapikeys.com/) | Directory of exposed/test API keys for research |
| [🌐 publicapis.dev](https://publicapis.dev/) | Searchable public API directory with categorized listing |
| [🔑 ApiVault](https://github.com/exa-studio/ApiVault) | ⭐751 — Gateway to a world of public APIs: tons of useful free APIs in one directory (apivault.dev; from Facebook reel) |
| [🦙 ollamafreeapi](https://github.com/mfoud444/ollamafreeapi) | Free public API providing access to Ollama models |
| [💪 free-exercise-db](https://github.com/yuhonas/free-exercise-db) | Open Public Domain Exercise Dataset in JSON format, over 800 exercises with a broad range of muscles and equipment |
| [⭐ awesome](https://github.com/sindresorhus/awesome) | 😎 Awesome lists about all kinds of interesting topics |
| [⭐ awesome-selfhosted](https://github.com/awesome-selfhosted/awesome-selfhosted) | A list of Free Software network services and web applications which can be hosted on your own servers |
| [🐍 awesome-python](https://github.com/vinta/awesome-python) | ⭐330.5k — The definitive "I want to do X in Python, which tool?" list (GitHub #12 all-time, Oct 2026) |
| [🐹 awesome-go](https://github.com/avelino/awesome-go) | ⭐190.5k — Curated list of Go frameworks, libraries and software (GitHub #38 all-time, Oct 2026) |
| [⌨️ the-art-of-command-line](https://github.com/jlevy/the-art-of-command-line) | ⭐162.6k — Master the command line in one page (GitHub #55 all-time, Oct 2026) |
| [🙈 gitignore](https://github.com/github/gitignore) | ⭐176.1k — GitHub's official collection of .gitignore templates (GitHub #49 all-time, Oct 2026) |
| [✨ oh-my-zsh](https://github.com/ohmyzsh/ohmyzsh) | ⭐190.2k — Delightful community-driven framework for managing zsh config (GitHub #39 all-time, Oct 2026) |
| [💻 VS Code](https://github.com/microsoft/vscode) | ⭐194.3k — Visual Studio Code source (GitHub #36 all-time, Oct 2026) |
| [🔑 Microsoft-Activation-Scripts](https://github.com/massgravel/Microsoft-Activation-Scripts) | ⭐196.3k — Open-source Windows/Office activation scripts (HWID, Ohook, TSforge) (GitHub #33 all-time, Oct 2026) |
| [📖 the-book-of-secret-knowledge](https://github.com/trimstray/the-book-of-secret-knowledge) | ⭐253.5k — Inspiring lists, manuals, cheatsheets, blogs, hacks, one-liners, CLI/web tools (GitHub #21 all-time, Oct 2026) |
| [🕘 996.ICU](https://github.com/996icu/996.ICU) | ⭐277.2k — Protest repo against 996 work culture (GitHub #17 all-time, Oct 2026) |
| [🔧 free-for-dev](https://github.com/ripienaar/free-for-dev) | A list of SaaS, PaaS and IaaS offerings that have free tiers of interest to devops and infradev |
| [🤖 sub2api](https://github.com/wei-shaw/sub2api) | Sub2API 一站式开源中转服务，让 Claude、Openai 、Gemini、Grok订阅统一接入，支持拼车共享，更高效分摊成本，原生工具无缝使用。 |
| [⭐ awesome-embodied-vla-va-vln](https://github.com/jonyzhang2023/awesome-embodied-vla-va-vln) | A curated list of state-of-the-art research in embodied AI, focusing on vision-language-action (VLA) models, vision-l... |
| [⭐ awesome-engineering-articles](https://github.com/ashishps1/awesome-engineering-articles) | A curated collection of 300+ engineering blog articles from top tech companies. Learn how the best engineering teams ... |
| [🔌 Nango](https://github.com/NangoHQ/nango) | ⭐12.2k — Unified API integration and OAuth platform to build product integrations with AI |
| [📚 SoBrief](https://sobrief.com/) | Book summaries and audiobook recaps — read/listen to key ideas in minutes (proprietary website, from artificialzone post DeT7Qt2DVWW) |
| [📝 Privnote](https://privnote.com/) | Send self-destructing encrypted notes that vanish after being read (proprietary website, from artificialzone post DeT7Qt2DVWW) |
| [📺 TV.Garden](https://tv.garden/) | Watch live TV channels from around the world, free in the browser (proprietary website, from artificialzone post DeT7Qt2DVWW) |
| [🛰️ gods-eye-view](https://github.com/bilawalsidhu/gods-eye-view) | ⭐56.8k — Spy satellite simulator in the browser with real live data: 3D globe, live planes/ships, city cameras (from syntaix.ai post DehfepDkqmj) |


## 🌍 Diversity in Open Source

| Resource | Description |
|---|---|
| [👩‍💻 santifer (GitHub)](https://github.com/santifer) | Developer profile — diversity-focused open source contributor |
| [💼 career-ops](https://github.com/career-ops-hq/career-ops) | ⭐**87.2k** — AI **job search agent**: scans job boards, scores each role against your profile, and tailors your CV per application. (MIT) (post Dgc5d_AEzFz) |


## 💼 Portfolio & Career Tools

| Project | Description |
|---|---|
| [🤖 Resume AI](https://github.com/resume-llm/resume-ai) | Local privacy-first resume builder using LLMs + Markdown to generate ATS-ready DOCX — no cloud, no tracking |
| [📝 Cheating Daddy Setup](https://www.notion.so/Set-up-Cheating-Daddy-32366d0bd4f0802ebb2ee4b6dbd88cb1) | Notion workspace setup guide *(private)* |
| [💸 AiToEarn](https://github.com/yikart/AiToEarn) | Web3-integrated ecosystem for AI-driven monetization and contributions |
| [🌍 remote-jobs](https://github.com/remoteintech/remote-jobs) | ⭐41.0k — Community directory of remote-friendly tech companies; filter by skill and pitch freelance services (from @adovionlabs post DfCtVI9E_p3) |
| [💹 AutoHedge](https://github.com/The-Swarm-Corporation/AutoHedge) | ⭐2.8k — Enterprise-grade autonomous AI hedge fund: swarm intelligence + specialized agents for end-to-end market analysis, risk management, execution; Solana now, Coinbase coming (PyPI: autohedge) |
| [💹 AI-Trader](https://github.com/HKUDS/AI-Trader) | Quantitative stock trading framework leveraging LLMs and technical analysis |
| [📈 QuantMuse](https://github.com/0xemmkty/QuantMuse) | Quantitative trading system with AI-powered analysis |
| [📈 Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | Your personal AI-powered trading agent for automated market analysis and decision support |
| [🔧 daily_stock_analysis](https://github.com/zhulinsen/daily_stock_analysis) | ⭐73.5k — LLM 驱动的多市场股票智能分析系统：多源行情、实时新闻、决策看板与自动推送，支持零成本定时运行。  LLM-powered multi-market stock analysis system with multi-source m... |
| [🔧 generals-mac-ios-ipad](https://github.com/ammaarreshi/generals-mac-ios-ipad) | Command & Conquer Generals: Zero Hour running natively on macOS, iPhone & iPad — real engine (EA GPL v3 source, via G... |
| [🔧 simqn](https://github.com/qnlab-ustc/simqn) | A network-layer simulator for the quantum network investigation |

## 🏠 Self-Hosted Services

> Privacy-first, self-hosted alternatives to cloud services, media managers, and infrastructure.

| Project | Description |
|---|---|
| [👥 KiroCrew](https://github.com/kirodotdev/KiroCrew) | ⭐1.8k — Persistent, self-improving AI dev workspace — runs locally/remotely on your hardware, remembers across sessions, keeps working unattended via desktop app, web dashboard, CLI, Slack/Discord (Apache-2.0) |
| [📱 Homedroid](https://github.com/sudiptacmd/homedroid) | ⭐369 — Turn a spare Android phone into a **no-root home server from one APK** (no Termux): Jellyfin with on-chip hardware transcoding, NAS on USB/microSD, Immich photo backup, qBittorrent, Home Assistant, local llama.cpp AI, DNS ad-blocking and web hosting, plus SSH on :8022 and a web dashboard. Start the server in the app, then reach it from any device on the same Wi-Fi by typing the phone's IP; Tailscale/Cloudflare Tunnel for remote access. At v0.9.6.4-beta (tags only, no GitHub releases) it also has a standby clock, MacroPads button deck and phone-as-webcam. **Android 10+, ARM64 for Immich/llama.cpp; beta** — keep it ventilated and use a charge limit, the battery is the UPS (GPL-3.0, Kotlin; reels DgJddp8SGYD + FB 1Dry3RzJka) |
| [🎬 Jellyfin](https://github.com/jellyfin/jellyfin) | ★59.9k — The Free Software Media System: self-hosted Plex/Netflix replacement. Streams your own library to phone, TV and browser with hardware transcoding, no account or subscription. GPL-2.0. The server half of the stack below. |
| [🔎 Seerr](https://github.com/seerr-team/seerr) | ★13.4k — Media **request and discovery** manager for Jellyfin/Plex: friends browse a Netflix-style catalogue, request titles, and you approve. Successor to Overseerr (★4.9k, last pushed Feb 2026) and Jellyseerr. MIT. |
| [📺 Sonarr](https://github.com/Sonarr/Sonarr) | ★17.9k — Smart PVR for TV: monitors RSS for the shows you want, grabs releases, renames and files them, and upgrades quality automatically. GPL-3.0. |
| [🎥 Radarr](https://github.com/Radarr/Radarr) | ★14.9k — The movie equivalent of Sonarr: watchlist, automatic grab, rename, file and upgrade. GPL-3.0. |
| [🔗 Prowlarr](https://github.com/Prowlarr/Prowlarr) | ★7.7k — Indexer manager/proxy that syncs your indexers into Sonarr and Radarr in one place. GPL-3.0. |
| [⬇️ qBittorrent](https://github.com/qbittorrent/qBittorrent) | ★42.1k — The download client that completes the media stack above: feature-rich BitTorrent client with a full web UI, RSS auto-download, sequential downloading and an API that Sonarr/Radarr drive directly. GPL-2.0-or-later (repo reports NOASSERTION). Alternate: Transmission (★15.5k), or `linuxserver/docker-qbittorrent` (★1.8k) for a ready container. |
| [📸 immich](https://github.com/immich-app/immich) | High performance self-hosted photo and video management solution. |
| [⚡ open-compute](https://github.com/elliothux/open-compute) | ⭐1.2k — Self-hosted Cloudflare Workers-compatible platform (KV, D1, R2, Durable Objects, Queues) in one binary — Workers on your own server (Apache-2.0) |
| [💾 9drive](https://github.com/zenhosta/9drive) | ⭐2.1k — Storage gateway pooling multiple Google Drive accounts into one virtual dashboard (Apache-2.0) |
| [🔎 searxng](https://github.com/searxng/searxng) | SearXNG is a free internet metasearch engine which aggregates results from various search services and databases. Use... |
| [🎮 romm](https://github.com/rommapp/romm) | A beautiful, powerful, self-hosted rom manager and player. |
| [🔧 lan-mouse](https://github.com/feschber/lan-mouse) | mouse & keyboard sharing via LAN |
| [🖥️ TwinDesk](https://github.com/InukaAsith/TwinDesk) | ★5.2k — One keyboard, mouse and clipboard across **Mac, Windows, Linux, Android, iOS/iPadOS and any browser**: push the cursor off one screen's edge and it continues on the next machine, drag files across that edge, copy/paste between them, and open another computer's apps in windows on yours. Phones are full peers, not notification mirrors — calls, texts, notifications, camera-as-webcam and remote control. An open alternative to Synergy, KVM-alikes, Phone Link, KDE Connect and Intel Unison in one GPL-3.0 app (Electron/JavaScript). No account, no cloud; **no shared network needed** and an iPhone or iPad can join with no app at all by opening `twindesk.local` in Safari. v3.2.1 ships .dmg (Apple-silicon + Intel), .exe (incl. Windows-on-ARM), AppImage, .deb, Arch, APK (incl. FullKVM build) and an AltStore source. From reel DgZlX1ltsRN |
| [🔧 documentdb](https://github.com/documentdb/documentdb) | MongoDB-compatible database engine for cloud-native and open-source workloads. Built for scalability, performance, an... |
| [☁️ Cloudflare AI](https://github.com/cloudflare/ai) | ⭐1.1k — Ecosystem for AI on Cloudflare — Workers AI + AI Gateway + AI Search + Vectorize — Vercel/TanStack AI SDK providers, chat/image/embeddings/TTS/reranking, gateway caching/fallback |
| [📧 Cloudflare Agentic Inbox](https://github.com/cloudflare/agentic-inbox) | ⭐7.8k — Autonomous AI email client running on Cloudflare Workers — catch-all receiving, full-text search, AI reply drafting |
| [🕳️ Pi-hole](https://github.com/pi-hole/pi-hole) | ⭐61.7k — The original network-wide DNS ad-blocker: run it on a Raspberry Pi or any old PC and it kills ads + trackers for every phone, TV and laptop on the Wi-Fi — **nothing installed on any device** (from 🔓 debloat carousel De_70UnCtez) |
| [🛡️ AdGuard Home](https://github.com/AdguardTeam/AdGuardHome) | ⭐38.3k — Network-wide DNS ad/tracker blocker, Pi-hole's more polished sibling: per-client rules, DNS-over-HTTPS/TLS upstreams, nicer UI, single Go binary |
| [🛡️ esp32-c3-adblock](https://github.com/M-Abozaid/esp32-c3-adblock) | ⭐591 — Pi-hole-class DNS ad-blocker on a $2 ESP32-C3 — 537k domains as 40-bit FNV-1a hashes in flash, binary-searched |
| [⚙️ n8n](https://github.com/n8n-io/n8n) | ⭐199k — Fair-code workflow automation (the "Zapier killer", self-hosted). 400+ integrations + native AI nodes |
| [📦 n8n-workflow-all-templates](https://github.com/zengfr/n8n-workflow-all-templates) | ⭐125 — **12,191 real n8n workflow JSONs** (counted in tree; 6/6 sampled parse as genuine `nodes`+`connections` exports), organized in `00/00/00` shards with descriptive filenames. The largest collection found. Covers Telegram bots, Postgres/Excel/XML transforms, Google Sheets sync and thousands more. Copy the JSON straight into n8n. (Apache-2.0, pushed Sep 2026) |
| [📦 n8n-automation-templates-5000](https://github.com/ritik-prog/n8n-automation-templates-5000) | ⭐536 — **6,260 workflow JSONs** (counted; 6/6 sampled verified real), filed by platform + category (`Templates based on paltforms/AWS/…`) across AWS, AI agents, health, IT operations and more. Filenames encode the trigger type (`webhook`, `schedule`, `api_polling`), so you can filter by how the flow starts. (MIT, pushed Jul 2026) |
| [📦 awesome-n8n-templates](https://github.com/enescingoz/awesome-n8n-templates) | ⭐26.7k — The **most-starred** n8n collection, but far fewer files than its fame suggests: **369 JSONs** (counted), described as 280+ templates. Best *curated* quality — Gmail, Telegram, Slack, Discord, WhatsApp and AI workflows with setup notes. Use this one to learn, the two above to bulk-import. (NOASSERTION licence — read it, pushed Sep 2026) |
| [📚 awesome-n8n](https://github.com/restyler/awesome-n8n) | ⭐3.0k — Index rather than a dump: **community nodes, tutorials and tooling** for n8n. Pairs with `n8n-mcp` above for building flows with an agent. (No licence file, pushed Nov 2026) |
| [📦 awesome-n8n-templates (ScraperNode)](https://github.com/ScraperNode/awesome-n8n-templates) | ⭐125 — Claims **13,593 templates / 25 categories / 249 integrations**. Layout is one **folder per template** holding `README.md` + `workflow.json` — verified a sample parses as a real 11-node workflow. Categories: `ai-and-llm`, `ai-chatbots`, `ai-rag`, `crm`, `crypto-trading`, `devops` and 19 more. Tree too large to enumerate (111 MB), so the count is the repo's own badge, not a recount. (MIT, pushed Oct 2026) |
| [📦 n8n-free-templates](https://github.com/wassupjay/n8n-free-templates) | ⭐6.3k — **202 workflow JSONs** (counted, 3/3 sampled verified). 200+ plug-and-play flows fusing classic automation with the AI stack — **vector DBs, embeddings, RAG**. One of the highest-starred collections that is actually mostly workflows. ⚠️ No licence file. (pushed Aug 2025) |
| [📦 awesome-n8n-workflows (felipfr)](https://github.com/felipfr/awesome-n8n-workflows) | ⭐416 — **2,056 workflow JSONs** (counted, **8/8 random-sampled verified real**). Curated for automation, integration and productivity. Best-tested of the mid-size collections. (MIT, pushed Aug 2025) |
| [📦 n8n-workflow-templates (Danitilahun)](https://github.com/Danitilahun/n8n-workflow-templates) | ⭐730 — **2,053 workflow JSONs** (counted, 3/3 verified) with a documentation system for instant searching. Filenames follow `NNNN_Service_Trigger_Type`, so the whole set is greppable. ⚠️ No licence file, untouched since Jul 2025. |
| [📦 my-n8n-templates](https://github.com/itseffi/my-n8n-templates) | ⭐60 — **231 workflow JSONs** (counted, 3/3 verified) across many platforms and services. Small but broad integration coverage. ⚠️ No licence file. (pushed Jan 2026) |
| [📦 n8n-ai-automations](https://github.com/lucaswalter/n8n-ai-automations) | ⭐1.7k — **38 workflow JSONs** (counted, 3/3 verified) built for the **Recap AI YouTube channel** — AI automations and AI agents rather than generic plumbing. Quality over volume. ⚠️ No licence file. (pushed Mar 2026) |
| [📦 n8n-marketing-flows](https://github.com/YuriCrystal/n8n-marketing-flows) | ⭐187 — **81 workflow JSONs** (counted, 3/3 verified) for **marketing automation**: social listening, news, ads, SEO. Includes a **free local Ollama variant** so no paid API is required to run them. (MIT, pushed Jun 2026) |
| [📦 awesome-n8n-workflows (lqshow)](https://github.com/lqshow/awesome-n8n-workflows) | ⭐144 — **24 JSONs, of which 21 are real workflows** (counted and checked file by file — 3 are supporting `demo-verification`/`verification` files). Practical flows incl. Feishu cards and fullstack webhook demos, several with Chinese-language titles. ⚠️ No licence file. (pushed Nov 2026) |
| [📦 n8n-templates (jipraks)](https://github.com/jipraks/n8n-templates) | ⭐74 — **15 hand-picked workflow JSONs** (counted, 3/3 verified). Personal favourites, ready to import and remix. ⚠️ No licence file. (pushed Jan 2026) |
| [🧩 antigravity-n8n-skills](https://github.com/WilkoMarketing/antigravity-n8n-skills) | ⭐110 — **Google Antigravity skills** for expert n8n work: node configuration, workflow authoring and validation. Ported from `n8n-mcp`. **Contains zero workflow JSONs** — it teaches an agent to build flows, so pair it with a template collection above rather than expecting importables. ⚠️ No licence file. (pushed Nov 2026) |
| [📚 awesome-workflow-automation](https://github.com/dariubs/awesome-workflow-automation) | ⭐1.3k — Curated **list** (no JSON) of workflow-automation software, engines and tools — n8n alongside the alternatives. Useful for choosing the engine, not for templates. (MIT, pushed Apr 2026) |
| [📚 awesome-n8n (Synaptiv-AI)](https://github.com/Synaptiv-AI/awesome-n8n) | ⭐192 — **List only, no workflow files** — advanced n8n workflows, templates and resources as links. ⚠️ No licence file, stale since Jun 2025. |
| [👁️ Huginn](https://github.com/huginn/huginn) | ⭐50.2k — Agents that monitor the web and act on your behalf: social-listening lead gen, alerts (MIT; from @adovionlabs post DfCtVI9E_p3) |
| [🤖 Dify](https://github.com/langgenius/dify) | ⭐161.1k — Production-ready LLM app development platform — visual workflow designer, RAG, agents, LLMOps; replaces Voiceflow, Coze. ⚠️ **Modified Apache-2.0** — commercial use OK but a paid licence is required to run it as a **multi-tenant** service (from reel Dd4EKiTtJvn) |
| [🤖 Open WebUI](https://github.com/open-webui/open-webui) | Self-hosted AI chat interface — RAG, multi-model, prompt library, offline with Ollama; replaces ChatGPT Plus, Claude Pro (156.4k★) |
| [🤖 Langflow](https://github.com/langflow-ai/langflow) | Visual AI agent & RAG pipeline builder — drag-drop canvas, custom Python components, one-click API deploy; replaces Flowise (155.9k★) |
| [📊 Supabase](https://github.com/supabase/supabase) | Open-source Firebase alternative — Postgres, Auth, Storage, Realtime, Edge Functions; self-hostable via Docker (112.9k★) |
| [🗄️ PocketBase](https://github.com/pocketbase/pocketbase) | ⭐61.5k — Open-source realtime backend in a single Go executable: SQLite DB, auth, file storage, admin dashboard, REST API (from techwith.ram carousel DejgPniCYB-) |
| [📄 Stirling PDF](https://github.com/Stirling-Tools/Stirling-PDF) | ⭐96.3k — 50+ PDF tools offline — merge, split, OCR, sign, redact, convert; replaces Adobe Acrobat Pro, Smallpdf (94.7k★) |
| [📊 Grist](https://github.com/gristlabs/grist-core) | ⭐12.1k — Open-source Airtable alternative: spreadsheet-database hybrid with real formulas, access rules and self-hosting (replaces Airtable) |
| [📝 Formbricks](https://github.com/formbricks/formbricks) | ⭐13.2k — Open-source Typeform alternative: surveys with logic, targeting and in-app/website embeds, self-hosted (replaces Typeform) |
| [📈 Metabase](https://github.com/metabase/metabase) | ⭐50.3k — Open-source BI: point it at your database and build dashboards without SQL (replaces Tableau) |
| [💼 Ghostfolio](https://github.com/ghostfolio/ghostfolio) | ⭐9.7k — Open-source personal wealth tracker: multi-account portfolio, performance and allocation across stocks/crypto (replaces Kubera) |
| [🔎 Vane](https://github.com/ItzCrazyKns/Vane) | ⭐38.2k — Open-source AI answering engine with cited sources, runs on local or cloud models (replaces Perplexity Pro) |
| [🏦 OpenBB](https://github.com/OpenBB-finance/OpenBB) | ⭐75.3k — Open-source investment research platform: equities, options, macro and crypto data in one terminal-style workspace (replaces Bloomberg Terminal) (from reel DfAYTblT-vi) |
| [📅 Cal.com](https://github.com/calcom/cal.diy) | ⭐47k — Open-source scheduling infrastructure (the "Calendly twin"), white-labelable booking engine |
| [📊 Plausible](https://github.com/plausible/analytics) | ⭐28k — Cookie-free, privacy-first web analytics, lightweight & self-hosted (Google Analytics alternative) |
| [📧 Listmonk](https://github.com/knadh/listmonk) | ⭐24.2k — High-performance self-hosted newsletter & mailing-list manager (the "Mailchimp twin"), single binary |
| [💼 Twenty](https://github.com/twentyhq/twenty) | ⭐60.5k — Open-source CRM (the "Salesforce twin"), designed for modern teams & AI |
| [✍️ DocuSeal](https://github.com/docusealco/docuseal) | ⭐18k — Open-source DocuSign alternative — create, fill & sign digital documents |
| [📱 Evolution Go](https://github.com/evolution-foundation/evolution-go) | ⭐848 — Free, self-hosted WhatsApp REST API — send messages, media & real-time webhooks via Docker |
| [📧 Mailflare](https://github.com/hieunc229/mailflare) | ⭐2.8k — Custom-domain email routing on Cloudflare — 1-click deploy, auto DNS, free |
| [📧 Cloud Mail](https://github.com/maillab/cloud-mail) | ⭐14.8k — Self-hosted Gmail-style email on your own domain — free Cloudflare Workers hosting, unlimited mailboxes, attachments, admin panel (MIT; from reel Deqnm-XgY6z) |
| [📬 HQBase](https://github.com/HQBase/hqbase) | ⭐354 — AI-native shared email workspace for teams, runs entirely in your own Cloudflare account — one Worker + one D1 database on the free plan, unlimited mailboxes (`support@`, `billing@`, `legal@`…) and shared inboxes with **no per-seat pricing**; AGPL-3.0 (from reel DfYDF2-lI9-) |
| [📥 OpenInbox](https://github.com/sums001/OpenInbox) | ⭐132 — Free unlimited business email on your own domains, running entirely in your free Cloudflare account — no per-user fee (MIT) |
| [📮 IRIS](https://github.com/Urdemonlord/irisproject) | ⭐40 — Self-hosted webmail in **one 13 MB Rust binary** (~12 MB RAM, single process, no Docker, no Cloudflare account): permanent mailboxes with server-side search/compose/attachments/DMARC previews, anonymous 1-hour temp inbox, transactional email API, HTML mail sandboxed on a separate origin behind one-time tokens; Apache-2.0 (from reel DfX1VV0jPyB) |
| [🍿 K7](https://github.com/kaybi-gh/K7) | ⭐222 — Self-hosted private media server for family & close friends with synchronized playback (watch together) |
| [📥 libreget](https://github.com/OpenSelena/libreget) | ⭐6.1k — Open-source download manager for courses (Udemy/Hotmart), YouTube, music & 1,800+ sites. Tauri 2.0 + Rust + Svelte (GPL-3.0). *Renamed from `igect/omniget`* |
| [HermesEnabler](https://github.com/pookjw/HermesEnabler) | ⭐1.8k — Enable Hermès Watch Faces on any Apple Watch device — unrelated to Nous Hermes Agent (MIT) |
| [💬 Chatwoot](https://github.com/chatwoot/chatwoot) | ⭐41k — Open-source omni-channel support desk — live chat, email, WhatsApp, Instagram in one inbox; the "Intercom/Zendesk twin" (MIT core, enterprise/ dir commercially licensed) |
| [⚡ Activepieces](https://github.com/activepieces/activepieces) | ⭐26k — Open-source AI-first workflow automation with ~400 MCP servers; the "Zapier twin" (MIT core, ee/ dirs commercially licensed) |
| [✍️ Documenso](https://github.com/documenso/documenso) | ⭐16k — Open-source DocuSign alternative — self-hosted e-signatures, templates, audit trail (AGPL-3.0) |
| [vorssaint-utils](https://github.com/vorssaintapp/vorssaint-utils) | ⭐10.9k — Free and open-source macOS menu bar toolkit. |
| [🧹 Burrow (Mole-GUI)](https://github.com/khan-umirzakoff/Mole-GUI) | ⭐64 — Free open-source Mac cleaner: native SwiftUI app over the Mole CLI engine — clean caches, uninstall apps with leftovers, disk map, health score. CleanMyMac alternative ($19 vs free); safety checks/Trash-first deletes inherited from Mole; Touch ID for sudo. **Requires macOS 26+ on Apple silicon**, ad-hoc signed so two Gatekeeper dialogs (or `xattr -dr com.apple.quarantine`); GPL-3.0 (from reel DfNmNrpgNMs) |
| [OpenLogi](https://github.com/AprilNEA/OpenLogi) | ⭐16.3k — ⚡️A native, local-first alternative to Logitech Options+, written in Rust 🦀 — remap buttons, DPI, and SmartShift over HID++. No account, ... |
| [Sunrise](https://github.com/stanuwu/Sunrise) | ⭐901 — Destiny 2 Offline Exploration Mod |
| [curbox-android](https://github.com/curbox-app/curbox-android) | ⭐1.2k — Free Open Source App & Website Blocker |
| [🧹 UAD-ng](https://github.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation) | ⭐9.9k — Cross-platform Rust GUI that debloats **non-rooted** Android over ADB: tick the preinstalled apps you never asked for and they're gone, every removal reversible (GPL-3.0). No root, no bootloader unlock (from 🔓 debloat carousel De_70UnCtez) |
| [🍬 Canta](https://github.com/samolego/Canta) | ⭐6.9k — Uninstall system apps on a **non-rooted** phone using Shizuku as the privileged bridge — debloat from the app itself or from a browser, with per-app restore |
| [💊 ReVanced Manager](https://github.com/ReVanced/revanced-manager) | ⭐30.1k — Patch the apps you already use: tick "hide ads" / "hide sponsored posts" and it builds a clean modified copy of the APK (GPL-3.0, Kotlin). The Android replacement ecosystem for YouTube, Reddit et al. |
| [🎵 Myspoti](https://github.com/kota-zo/myspoti) | ⭐1.8k — Spotify **without ads on a free account**: a native Android app that hides the official web player inside its own UI so ad breaks never reach your ears. Unlimited skips, no Premium, no root, no modified Spotify app. Login happens on Spotify's own page (the app never sees your password) and plays still count toward Wrapped. Offline downloads via installable extensions. Kotlin, GPL-3.0, Android 10+ (from reel DfRkg7VAawI) |
| [🎧 SpotX](https://github.com/SpotX-Official/SpotX) | ⭐23.7k — SpotX patcher for the Spotify **desktop** app: blocks ads/banners, unhides lyrics, no Premium needed (PowerShell patcher, Windows; from sansser.ai reel Dgp43aJTpDa) |
| [TizenTube](https://github.com/reisxd/TizenTube) | ⭐2k — A TizenBrew module to remove ads and add support for SponsorBlock for your Tizen TV. |
| [🖼️ Glass Home](https://github.com/victaphu/glass-home-samsung-tv) | ⭐230 — Minimal Apple TV-style home screen for Samsung Tizen TVs: full-screen photos crossfading every 45s, frosted-glass app dock, clock + Open-Meteo weather, screensaver, evening dimming. Runs a small password-protected upload site on the TV itself so you add photos/shortcuts from your phone — plain HTML/CSS/JS, no frameworks or tracking; MIT (from reel DfZO0PbCo4U) |
| [🛋️ couch-tv](https://github.com/Seagey/couch-tv) | ⭐428 — Replace your Google TV / Android TV home screen with your own: custom screensaver set, the apps and shows you actually use, and a phone remote you can just ask for what you want. Ships with an optional Claude assistant. Set up by handing the repo to an AI agent. Works on Google TV, Android TV, Fire TV, and Samsung/LG with a small always-on host (MIT, JavaScript; from reel Dfg-BsnkXQU) |
| [▶️ SmartTube](https://github.com/yuliskov/SmartTube) | ⭐36.1k — Ad-free YouTube client for Android TV / TV boxes: blocks ads, auto-skips in-video sponsor segments, up to 8K playback (MIT, Java) — the fix for the ad-stuffed stock YouTube app on any set-top box (from 🔓 debloat carousel De_70UnCtez) |
| [📺 CleanYourTV](https://github.com/Gathin23/cleanyourtv) | ⭐10.9k — Debloat any Android/Google TV over Wi-Fi (no root, reversible one-script restore) and swap the ad-filled home screen for an Apple TV-style launcher; AI-assisted via PROMPT.md (from @citysignal reel DerXFfpFOKs and gittrend.io reel DetdAB8jwWp; formerly tv-vibehack) |
| [🛒 Open Shelf](https://github.com/wingedpanther/openshelf) | ⭐474 — App store for Android TV / Google TV / Fire TV: ~3,000 open-source TV apps from GitHub in 18 categories, installed straight from each project's releases with only the remote. Picks the APK matching your CPU, verifies the signing key before updating (holds if it changed), and skips Android 12+ install confirmation. Install code `3399820` via Downloader (GPL-3.0, Kotlin; brand new Nov 2026; from reel Dfmbp7bvlnJ) |
| [VirtualMacOniPad](https://github.com/nfzerox/VirtualMacOniPad) | ⭐1.1k — People have dreamed of running macOS on iPad for more than a decade. Today, that dream comes true. With Virtual Mac, iPad finally breaks ... |
| [📅 Mixpost](https://github.com/inovector/mixpost) | ⭐3.8k — Self-hosted social media management software — schedule, publish, and manage content across 10+ platforms on your own server (open-source Buffer alternative); MIT |
| [📣 Shoutrrr](https://github.com/coollabsio/shoutrrr) | ⭐416 — Open-source social scheduler alternative to Buffer, Typefully and Hootsuite: draft once, publish to X, LinkedIn, Instagram and four more networks with live per-network character count and auto-threading; self-host or managed cloud; Apache-2.0 (from post Dd2tZCCDofx) |
| [📄 Papermark](https://github.com/papermark/papermark) | ⭐9.2k — Open-source DocSend alternative and secure data rooms with built-in analytics and custom domains |
| [📁 FileSync](https://github.com/polius/FileSync) | ⭐1.7k — P2P file transfer in the browser — send files device-to-device in real-time, no size limits, no cloud middleman (MIT) |
| [🔥 Appwrite](https://github.com/appwrite/appwrite) | ⭐57.5k — Self-hosted backend platform — auth, databases, storage, functions; open-source Firebase alternative (from @rananjayrajai 20-repos carousel) |
| [🚀 Strapi](https://github.com/strapi/strapi) | ⭐73.2k — Leading open-source headless CMS — content + APIs, 100% JavaScript/TypeScript (from @rananjayrajai 20-repos carousel) |
| [🛒 Medusa](https://github.com/medusajs/medusa) | ⭐36.5k — Modular commerce backend for online stores (from @rananjayrajai 20-repos carousel) |
| [🔔 Novu](https://github.com/novuhq/novu) | ⭐40k — Notification workflows for inbox, email, SMS, push (moved novahq → novuhq; from @rananjayrajai 20-repos carousel) |
| [💬 Mattermost](https://github.com/mattermost/mattermost) | ⭐39.2k — Self-hostable team messaging (open-source Slack alternative; from @rananjayrajai 20-repos carousel) |
| [📝 Outline](https://github.com/outline/outline) | ⭐40.7k — Collaborative team knowledge base, realtime (open-source Notion/Confluence alternative; from @rananjayrajai 20-repos carousel) |
| [🧱 ToolJet](https://github.com/ToolJet/ToolJet) | ⭐41k — Visual builder for internal apps (from @rananjayrajai 20-repos carousel) |
| [🚚 Fleetbase](https://github.com/fleetbase/fleetbase) | ⭐5.0k — Modular logistics & supply-chain operating system (LSOS) — orders, fleets, dispatch, inventory, storefront; AGPL-3.0 (from reel/p Dd7ykrhDr9b, DgCChD7hiyo) |
| [📻 Meshtastic](https://github.com/meshtastic/firmware) | ⭐8.4k — Off-grid mesh communicator — encrypted text/GPS over LoRa radios with no cell or WiFi, self-hosted; replaces paid satellite messengers (from post DeCpzfAjQeJ) |
| [💸 Aurelio Finance](https://github.com/LosaLosSantos/aurelio-finance) | ⭐2.4k — Local-first AI finance advisor — net worth, positions, fund holdings with chat over your own numbers, data stays on your computer (MIT, Monarch Money killer; from post DeWwPtmDvqV) |
| [🧾 TaxHacker](https://github.com/vas3k/TaxHacker) | ⭐6.9k — Self-hosted AI accounting: snap a receipt or drop an invoice PDF and an LLM extracts items, prices, dates, merchants and taxes into an Excel-like searchable database. Auto-categorizes transactions, splits invoice line items, converts **170+ currencies + 14 cryptos at the transaction-date historical rate**, custom AI-prompt fields/categories/projects, full-text search, CSV export with source docs. Bring your own LLM — OpenAI, Gemini, Mistral **or fully local** (Ollama/LM Studio/vLLM/LocalAI) so records never leave your server. Docker + PostgreSQL 17, MIT, TypeScript (from reel Df0wQDskd1k) |
| [⬇️ cobalt](https://github.com/imputnet/cobalt) | ⭐44.9k — Save what you love — video/audio downloader supporting hundreds of sites, no ads or tracking, self-hostable (AGPL-3.0; from artificialzone post DeT7Qt2DVWW) |
| [📊 NocoDB](https://github.com/nocodb/nocodb) | ⭐65.3k — Open-source Airtable alternative — turn any database into a smart spreadsheet/database app, self-hosted (from lindsay.ai reel Deb3e1_Ai1W). ⚠️ **Sustainable Use License** (open-core, not OSI) — read terms before reselling (from reel Dd4EKiTtJvn) |
| [📈 Sellbird](https://github.com/ethanplusai/sellbird) | ★7.7k — **Renamed from Harvey** (Nov 2026; `ethanplusai/harvey` redirects here, verified). Autonomous AI sales agent on your Claude Pro/Max or ChatGPT-Codex plan — **no API key, no per-token billing** — finds companies via OpenStreetMap (free), reads their sites for buying signals, finds the decision maker, verifies the email, writes a personalised cold sequence from your own Gmail/M365/SMTP, and drafts replies. **v0.5.0** (25 Nov 2026) runs *inside* Claude Code, Claude desktop and Codex via `sellbird connect`, so you ask the agent "what needs sending?" instead of using a UI. Everything queued for human approval before sending; honours opt-outs; runs locally. ⚠️ **AGPL-3.0** (not MIT — a network-service fork must publish its source); Python 3.11+, 25 MB. Free discovery is OSM, paid sources ~$0.37/1k. 1,617 forks, 114 open issues. |
| [📈 Freqtrade](https://github.com/freqtrade/freqtrade) | ⭐57.6k — Free open-source **crypto trading bot** in Python, controlled via Telegram or built-in WebUI. **Backtesting, plotting, money management and ML strategy optimization** (`hyperopt`), plus **FreqAI** which self-trains adaptive models on live exchange data. Dry-run mode to trade with no money, SQLite persistence, whitelist/blacklist pairlists, fiat P/L, `lookahead-analysis` and `recursive-analysis` to catch self-deceiving backtests. **Spot:** Binance, Bitget, Bybit (+EU), Gate (+EU), Kraken, OKX/MyOKX, HTX, BingX, Hyperliquid (DEX), community-tested Bitvavo/Kucoin; **Futures:** Binance, Bitget, Bybit, Gate, Kraken, OKX, Hyperliquid. Peer-reviewed in JOSS (DOI 10.21105/joss.04864). Release **2026.11** (30 Nov 2026), default branch `develop`. ⚠️ Authors state **educational purposes only** — always start in Dry-Run; needs real Python skill to write strategies. (GPL-3.0) |
| [▶️ Invidious](https://github.com/NWY-jkk/invidious) | ⭐25.5k — Alternative privacy-first front-end to YouTube, self-hostable (from lindsay.ai reel DejR-hTDDA8) |
| [🎵 LastWave](https://github.com/Clash-Projects/LastWave-Native) | ⭐2.0k — Native Android YouTube Music client: ad-free streaming, algorithmic smart playlists, karaoke-synced lyrics, universal Last.fm scrobbler, offline downloads (GPL-3.0; from gittrend.io reel Des22JYgKf4) |
| [💳 YouPI-PG](https://github.com/youpi-pg/YouPI-PG) | ⭐1.9k — Self-hosted UPI + COD payment gateway with zero per-transaction fees: drop-in script + pay button, bank SMS/email observers auto-verify payments (from reel Del85_MSK8M; formerly under zenux) |
| [OpenTodo](https://github.com/OpenTodoApp/OpenTodo) | ⭐862 — Your tasks, your server. An open-source, local-first task manager you can host yourself. Everything you expect from a commercial task app, without the subscription or the lock-in. (AGPL-3.0) |

## 🏡 Real Estate & Property Tech

> Open-source tools for finding deals, tracking listings, managing rentals and underwriting property.

| Project | Description |
|---|---|
| [🏡 HomeHarvest](https://github.com/ZacharyHampton/HomeHarvest) | ⭐772 — Python library pulling **US property data in MLS style**: for sale, sold, pending, rentals and open houses, with listing-agent phone/email. Exports CSV/Excel/Pandas/Pydantic, filters by beds, baths, price, sqft, lot size and year built, and queries by hours or date ranges. Ships an MCP server so your AI agent can read property data directly. **The closest open equivalent to what Tranchi AI does behind a paywall.** (MIT, Python) |
| [❤️ Fredy](https://github.com/orangecoding/fredy) | ⭐1.7k — Self-hosted **apartment/house hunter that never sleeps**: it re-searches Immobilienscout, ImmoWelt, ImmoScout24, eBay Kleinanzeigen and other German portals on a schedule and pushes new matches to Telegram, Slack, email or a web app. Docker one-liner, `v31.6.0` released 2 Dec 2026. German-market portals, so only useful if you ever look in DE. (Apache-2.0, JavaScript) |
| [🏢 MicroRealEstate](https://github.com/microrealestate/microrealestate) | ⭐1.2k — **Self-hosted landlord platform**: leases, rents, receipts, tenants, properties and accounting reports. A free alternative to Buildium/RentRedi for someone with a handful of units. (NOASSERTION licence — read it, TypeScript) |
| [☀️ Building Sunlight Simulator](https://github.com/SeanWong17/building-sunlight-simulator) | ⭐495 — **Frontend-only** tool that takes a site plan and renders 3D shadow/sunlight visualisation per unit and per hour. Useful for judging a listing's real light before you visit, or flagging a unit that is dark all winter. Runs entirely in the browser, nothing uploaded. (MIT, JavaScript) |
| [🏠 Property Web Builder](https://github.com/etewiah/property_web_builder) | ⭐653 — Create a **full real-estate website on Rails in minutes**: listings, maps, agent pages, multi-language and multi-currency. For agents building their own portal instead of renting one. (MIT, Ruby) |
| [🎫 Open Condo](https://github.com/open-condo-software/condo) | ⭐439 — **Open-source property-management SaaS** for HOAs and condo associations: tickets, resident contacts, meters, billing and news. The building-management side rather than the sales side. (MIT, JavaScript) |
| [🗝️ movinin](https://github.com/aelassas/movinin) | ⭐233 — **Rental property management platform with a mobile app** — bookings, availability calendars and agency workflow for short-let operators. (MIT, TypeScript) |
| [📋 Online Rental Property Manager](https://github.com/bigprof-software/online-rental-property-manager) | ⭐178 — PHP/MySQL app for rental properties, units, applications, leases and tenants. Smaller and simpler than MicroRealEstate; drops onto any cheap LAMP host. (MIT, PHP) |
| [🏨 QloApps](https://github.com/Qloapps/QloApps) | ⭐14.6k — Free open-source **hotel and hospitality booking engine** (fork lineage from PrestaShop): property pages, room inventory, reservations and payments. Only relevant if you ever run short-term-rental inventory as a business. (OSL-3.0, PHP) |
| [🗺️ streamlit-geospatial](https://github.com/opengeos/streamlit-geospatial) | ⭐1.0k — Multi-page Streamlit app for **geospatial analysis** — split map views, Earth Engine, vector/raster layers, heatmaps. Useful for plotting comps, school catchments or flood zones around an address. (MIT, Python) |
| [📐 Skills for Architects](https://github.com/AlpacaLabsLLC/skills-for-architects) | ⭐464 — **68 verified Claude Code / Codex skills** (counted: 68 `SKILL.md`) for architecture, real estate and workplace strategy — space planning, code checks, site analysis, briefs. Install as a plugin and call `/skill-name`. (MIT, Python) |
| [💰 cash-buyer-scraper](https://github.com/marcmunoz-uno/cash-buyer-scraper) | ⭐3 — Local-first **cash-buyer discovery mesh for wholesalers**, built explicitly *for* [Tranchi](https://tranchi.ai): pulls all-cash settlements from county public records, dedupes buyer entities across properties and pushes qualified buyers into the Tranchi pipeline. Python query layer over generated CLIs. ★3 and one author — treat as a working prototype, not a product, but it is the only open implementation of the "find me every cash buyer in this county" workflow the reel demos. (NOASSERTION licence) |

## 🔧 Infrastructure & DevOps

> Cloud infrastructure, containers, networking, proxy tools, and observability platforms.

| Project | Description |
|---|---|
| [🐧 clash-verge-rev](https://github.com/clash-verge-rev/clash-verge-rev) | A modern GUI client based on Tauri, designed to run in Windows, macOS and Linux for tailored proxy experience |
| [🔒 wireguard-install](https://github.com/Nyr/wireguard-install) | ⭐4.9k — One-script WireGuard VPN installer for Ubuntu/Debian/Fedora-family servers: answers, QR code for the WireGuard phone app, preshared key per client (from simpleton.io reel Dgnv3Z-OfTp) |
| [🛠️ mise](https://github.com/jdx/mise) | ⭐14.2k — Universal dev environment tool: replaces `.tool-versions`, `.nvmrc`, `.python-version`, `direnv`, `asdf`; manages tools, env vars, tasks in one config (`mise.toml`); cross-platform, fast, shell-agnostic |
| [🐧 container](https://github.com/apple/container) | A tool for creating and running Linux containers using lightweight virtual machines on a Mac. It is written in Swift,... |
| [🔧 edgetunnel](https://github.com/cmliu/edgetunnel) | edgetunnel2 VLESS/Trojan/SS 多功能面板 |
| [📊 signoz](https://github.com/signoz/signoz) | SigNoz is an open-source observability platform native to OpenTelemetry with logs, traces and metrics in a single app... |
| [🔧 floci](https://github.com/floci-io/floci) | Light, fluffy, and always free - The AWS Local Emulator alternative |
| [🔧 zvec](https://github.com/alibaba/zvec) | A lightweight, lightning-fast, in-process vector database |
| [🔧 mineradio](https://github.com/xxhuberrr/mineradio) | 一款以电影镜头、粒子视觉和歌词舞台为核心的沉浸式音乐播放器。 |
| [🔧 coraza](https://github.com/corazawaf/coraza) | OWASP Coraza WAF is a golang modsecurity compatible web application firewall library |
| [🐧 dory](https://github.com/augani/dory) | A free, open-source native macOS app for Docker & Linux containers, an alternative to OrbStack and Docker Desktop. Un... |
| [🔐 authentik](https://github.com/goauthentik/authentik) | ⭐23.8k — Self-hosted identity provider: one account for all apps, SAML/OAuth2/LDAP, Okta alternative; free core + enterprise add-ons (MPL-2.0) |
| [aws-emulator](https://github.com/aws/aws-emulator) | ⭐7.6k — AWS Emulator — local emulator of the AWS APIs, run your AWS workflows offline (CC0-1.0) |
| [kiri](https://github.com/libracoder/kiri) | ⭐9.7k — A small, fast container runtime for macOS, Windows and Linux with free Ngrok alternative (Apache-2.0) |
| [apkstart](https://github.com/RoutineMiku/apkstart) | ⭐8.6k — Windows 上的安卓应用运行器：双击 APK 即装，应用以独立窗口与桌面图标运行，自持 QEMU 运行时 (MIT) |
| [Skykeep](https://github.com/YashwanthKamireddi/Skykeep) | ⭐625 — iCloud, set free: Apple Notes, Reminders, Calendar, Contacts, iCloud Drive and Photos as native apps on Windows, Linux and Android. Works offline. Open source, Rust. (GPL-3.0) |
| [flowplan](https://github.com/yannicschuller/flowplan) | ⭐184 — Open-source alternative to Notion and AppFlowy – documents, databases, whiteboards and a daily journal. (AGPL-3.0) |
| [Lichii](https://github.com/zortos293/Lichii) | ⭐10.2k — VERY experimental Nintendo Switch 2 emulator (GPL-3.0) |
| [alma-relay](https://github.com/yetone/alma-relay) | ⭐606 — Self-host the relay for Alma Remote Access — control your desktop Alma from your phone, anywhere. Docker or Cloudflare Workers. (MIT) |
| [omarchy](https://github.com/basecamp/omarchy) | ⭐30.8k — Beautiful, Modern & Opinionated Linux |
| [xyops](https://github.com/pixlcore/xyops) | ⭐5.7k — A complete workflow automation and server monitoring system. |
| [best-cf-ips](https://github.com/LancelotRar/best-cf-ips) | ⭐635 — 为多个公开或开源Cloudflare优选IP项目进行聚合&去重&加国家区域标注&加旗帜 Unicode，每3小时更新 |
| [🔄 Dagu](https://github.com/dagucloud/dagu) | ⭐4.3k — Self-hostable workflow orchestrator (DAG engine, web UI, no DB required) for teams whose main work isn't orchestration; GPL-3.0 (from reel/p Dd7ykrhDr9b) |
| [🐸 Pullfrog](https://github.com/pullfrog/pullfrog) | ⭐1.3k — Model-agnostic BYOK GitHub bot that runs in GitHub Actions — PR review/fix automation, no vendor lock-in; MIT (from reel/p Dd7ykrhDr9b) |

## 🛡️ Security & Pentesting

> Offensive security, vulnerability scanning, reverse engineering, and AI-driven pentesting.

| Project | Description |
|---|---|
| [🔍 ghidra](https://github.com/nationalsecurityagency/ghidra) | Ghidra is a software reverse engineering (SRE) framework |
| [🕵️ strix](https://github.com/usestrix/strix) | Open-source AI penetration testing tool to find and fix your app’s vulnerabilities. |
| [🐞 Open-Kritt](https://github.com/kritt-ai/open-kritt) | ⭐2.3k — Self-hosted AI vulnerability research: orchestrates agents to map entrypoints, trace flows and find real exploitable bugs; dedupes/ranks findings, custom rules (AGPL-3.0; from techwith.ram carousel DejgPniCYB-) |
| [🔑 bitwarden-server](https://github.com/bitwarden/server) | ⭐20.5k — Self-hosted password manager backend: API, database, Docker; 10M users, replaces 1Password (from @lumen_arcade post DezMk9EjKjT) |
| [📱 MVT](https://github.com/mvt-project/mvt) | ⭐14.9k — Amnesty's Mobile Verification Toolkit — forensic triage for Android/iOS compromise (Pegasus-era tooling) |
| [🔧 backend-cheats](https://github.com/cheatsnake/backend-cheats) | 📃 White paper for Backend developers |
| [🐬 Unleashed Firmware](https://github.com/DarkFlippers/unleashed-firmware) | ⭐21.9k — Stable custom firmware for Flipper Zero unlocking extra radio, NFC, Sub-GHz, and bad USB features |
| [🦈 Bruce](https://github.com/BruceDevices/firmware) | ⭐7.4k — The Flipper Zero substitute you can actually buy: offensive-security firmware for a **$5–15 ESP32** (the chip in smart plugs and doorbells), not a banned device. Wi-Fi/Bluetooth scanning, router tests, IR/TV remotes, NFC/RFID, Sub-GHz and 2.4 GHz with an add-on radio. Flash straight from the browser at bruce.computer/flasher — no toolchain. Runs on M5Stack Cardputer/StickC, LILYGO T-Deck/T-Embed, M5Core and Elecrow boards. AGPL-3.0, C++ (from reel DgHCAD4ktqQ) |
| [FreeToken](https://github.com/FlashML-org/FreeToken) | ⭐7k — A lightweight Python toolkit for creating, validating, and managing token-based authentication, supporting JWT, opaque tokens, and config... |
| [SearchPhone](https://github.com/HackUnderway/SearchPhone) | ⭐1.8k — Phone number OSINT toolkit with multi-API search (Google, GitHub, Numverify, Reddit, DuckDuckGo), Hudson Rock infostealer intelligence, a... |
| [Safetycore-placeholder](https://github.com/daboynb/Safetycore-placeholder) | ⭐845 — Placeholder APK to permanently block Google SafetyCore installation and updates |
| [watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | ⭐18.2k — Strip multi-vendor AI provenance marks: Unicode text hygiene, statistical rewrite hooks, and C2PA/metadata from PNG/JPEG/SVG/PDF/DOCX/HTM... |
| [MailAccess](https://github.com/KatrielMoses/MailAccess) | ⭐677 — Free email OSINT tool, 2500+ platforms, identity clustering, breach detection. No API keys required. pip install mailaccess |
| [awesome-osint-arsenal](https://github.com/rawfilejson/awesome-osint-arsenal) | ⭐2.2k — OSINT & recon toolkit // 100+ tools, one-command installer, SOCMINT, GEOINT, network recon, dark web, forensics & more. |
| [🕵️ flowsint](https://github.com/reconurge/flowsint) | ⭐8.8k — Modern visual graph-based OSINT investigation, reconnaissance, and intelligence analysis platform |
| [🧪 Trail of Bits Skills](https://github.com/trailofbits/skills) | ⭐8.7k — Security-auditing agent skills from Trail of Bits (from shwetacreates carousel Dghtn49ibkp) |

## 🧠 ML Models & Training

> Foundation models, training frameworks, and model-serving infrastructure.

| Project | Description |
|---|---|
| [🤗 transformers](https://github.com/huggingface/transformers) | 🤗 Transformers: the model-definition framework for state-of-the-art machine learning models in text, vision, audio, a... |
| [🤖 localai](https://github.com/mudler/localai) | LocalAI is the open-source AI engine. Run any model - LLMs, vision, voice, image, video - on any hardware. No GPU req.. |
| [⚡ gpu-unlock](https://github.com/Zagitta/gpu-unlock) | ⭐18.3k — Removes the artificial FP16/BF16/TF32 tensor-core rate limit NVIDIA ships on consumer GeForce cards (RTX 20/30/40). A **3090 goes 75 → 125 TFLOPS (+65%)**, 3080 65→113, 3060 27→51 (+87%) — the 3090's AI math is otherwise capped at half its pro twin. Kernel-level patch via `gpu_unlock.ko` on Linux, no VBIOS flash; C, no license file. 100+ stable user reports on Ampere (from 🔓 gpu-unlock carousel De_70UnCtez). |
| [🔥 PyTorch](https://github.com/pytorch/pytorch) | ⭐102.2k — Deep learning framework with dynamic computation graphs — the standard for AI research and development |
| [🧠 TensorFlow](https://github.com/tensorflow/tensorflow) | ⭐196.8k — Machine learning framework for building and training AI models at scale |
| [🧬 Keras](https://github.com/keras-team/keras) | ⭐64.2k — High-level deep learning framework (Python) — fast experimentation on top of JAX, TensorFlow, or PyTorch |
| [📊 scikit-learn](https://github.com/scikit-learn/scikit-learn) | ⭐66.9k — Machine learning library for Python — classification, regression, clustering, and model evaluation |
| [🐟 MiroFish](https://github.com/666ghj/MiroFish) | ⭐80.8k — Simple universal swarm-intelligence optimization engine: fish-school algorithms for prediction/optimization problems, from logistics routing to medical diagnosis (from @lumen_arcade carousel DeexTgFif7T) |
| [🌙 Kimi K3](https://github.com/MoonshotAI/Kimi-K3) | ⭐9.1k — Moonshot's official **2.8T-parameter** open-weight native-multimodal agentic model (Kimi Delta Attention + Attention Residuals), **1,000,000-token context**, native text/image/video. World's first open 3T-class model. Note: the reel calls it "K3.1 Pro" — no such repo exists, this is Kimi K3 (from reel DffJDq9hen-) |
| [⚡ Kimi K3 in C](https://github.com/FareedKhan-dev/kimi-k3-in-c) | ⭐2.4k — 2.78T-param Kimi K3 inference in portable C99, no BLAS/GPU — disk-streams 4-bit MoE experts from NVMe, runs in 8.24 GB RAM (Apache-2.0). Builds clean + weightless oracle tests pass |
| [kokon](https://github.com/GabrieleLozupone/kokon) | ⭐401 — Edit photos by describing the change, on your own GPU — free open-source alternative to Nano Banana and ChatGPT image editing, no daily limits, photos never leave your machine (AGPL-3.0) |
| [Veyra-NRVideo](https://github.com/Likely7/Veyra-NRVideo) | ⭐1.8k — Advanced Windows video player and capture enhancement tool with real-time preview for videos, images and capture-card sources (GPL-3.0) |
| [Infradeck](https://github.com/karlo-ks/Infradeck) | ⭐79 — Self-hosted monitoring for homelabs: host and container metrics and uptime checks from all your machines in one dashboard, with an optional AI agent that diagnoses incidents and suggests fixes. (AGPL-3.0) |
| [textfold](https://github.com/chenxiachan/textfold) | ⭐1.2k — Fold papers, web pages, files, and AI replies into five levels of detail. Zoom from an overview to the original text. (Apache-2.0) |
| [trnrt](https://github.com/RunanywhereAI/trnrt) | ⭐1.6k — The open LLM inference engine for AWS Trainium: NKI megakernels, 1M-token context, OpenAI-compatible API. By RunAnywhere. (Apache-2.0) |
| [bla](https://github.com/qybaihe/bla) | ⭐6.1k — 🛡️ BLA (bla-agents / Blind LLM Agents) — Open-source Blue Defense MCP server & CLI protecting JS/TS, Electron ASAR, WASM, Python, Native Binaries, SQLite, GGUF/Safetensors & Android DEX against AI rev (MIT) |
| [marimba-api](https://github.com/Charcot-AI/marimba-api) | ⭐13 — Marimba: typed, calibrated decisions about streaming audio. Inference package, demo, integrations and benchmark. (Apache-2.0) |
| [LoopForge](https://github.com/Tencent/LoopForge) | ⭐5.4k — Self-hosted workflows for coding-agent delivery. Orchestrate CodeBuddy, Codex and Claude Code with scripts and human approval gates. Includes Local workflows for coding assistants. |
| [linger](https://github.com/simplexai-labs/linger) | ⭐3.2k — Linger is An Open-Source Personal Agent That Runs Fully on Your PC.  We aim to break Big Tech’s grip on AI by bringing powerful local AI to everyday computers through efficient model–harness co-design |
| [blender-ai-mcp-addon](https://github.com/bookwjitchieni1986/blender-ai-mcp-addon) | ⭐2.7k — AI assistant and MCP server for Blender: visual chat, scene tools, multi-agent workflows. Works with ChatGPT/GPT, Claude, Gemini, Ollama, OpenCode. Blender AI addon, copilot for 3D, bpy Python scripti (MIT) |
| [MiniCPM-OCR](https://github.com/OpenBMB/MiniCPM-OCR) | ⭐1.0k — Fast, accurate OCR with correctness assessment. (Apache-2.0) |
| [neonclipping](https://github.com/iamajmeena/neonclipping) | ⭐2.2k — Paste a link, get captioned 9:16 clips in ~2 min. Free, local, open-source clipping engine (audio-first, YouTube captions, local LLM). (MIT) |
| [offline-file-converter-windows](https://github.com/zero5122/offline-file-converter-windows) | ⭐1.1k — Free offline file converter for Windows – convert PDF, documents, images, audio and video privately. (MIT) |
| [OXR](https://github.com/SoMarkAI/OXR) | ⭐3.9k — An open-source document parsing model with SOTA accuracy and speed, using an RSI loop during post-training. |
| [hob](https://github.com/FrigadeHQ/hob) | ⭐578 — An easier way to use AI on your own computer. A free, open-source alternative to Claude and ChatGPT that runs open-weight models like Gemma and gpt-oss locally on Mac, Windows and Linux. Private, and  (MIT) |
| [openset-llm](https://github.com/opensetlabs/openset-llm) | ⭐2.3k — Fast local LLM inference on plain CPUs. No GPU, 8 GB of RAM. OpenAI-compatible server. (MIT) |
| [openGym](https://github.com/arvids-unavailable/openGym) | ⭐4.8k — https://github.com/DuarteSantos8/openGym |
| [🧠 MiniMind](https://github.com/PSMWVVVNSG/minimind) | ⭐63.8k — Train a 64M-parameter LLM from scratch in ~2h; learn how small language models work (from lindsay.ai reel DejR-hTDDA8) |
| [arc-task-gen](https://github.com/pathwaycom/arc-task-gen) | ⭐5.5k — Generates original ARC-AGI-1-style tasks distribution-matched to the public eval set. |
| [TurboOCR](https://github.com/aiptimizer/TurboOCR) | ⭐1k — TurboOCR, &gt;200 img/s OmnidocBench. TensorRT FP16, PP-OCRv6, HTTP + gRPC |
| [uniface](https://github.com/yakhyo/uniface) | ⭐1.5k — UniFace: A Unified Face Analysis Library for Python - Detection, alignment, landmarks, face-mesh, recognition, parsing, gaze, attributes ... |
| [OpenViking](https://github.com/volcengine/OpenViking) | ⭐41.4k — Self-evolving Context Database for AI Agents. Unify Agent Memory, Knowledge RAG and Skills (from reel Ddg3yiFRtMg, post DdoRKQUAdeM). |
| [🧠 Agent-Memory](https://github.com/Threesided-Studios/Agent-Memory) | ⭐6 — Persistent memory for AI coding agents built on the iii engine; no more re-explaining. Works with Claude Code, Cursor, Gemini CLI, Codex CLI, Hermes, OpenClaw, Pi, OpenCode and any MCP client; Apache-2.0 (from post DdoRKQUAdeM) |
| [🛠️ awesome-harness-engineering](https://github.com/yenanjing/awesome-harness-engineering) | ⭐12 — Auto-updating curated index of 708 harness-engineering repos across 9 categories: tools, patterns, evals, memory, MCP, permissions (from post DdoRKQUAdeM) |
| [coreai-models](https://github.com/apple/coreai-models) | ⭐2k — Model export recipes, Python primitives, and Swift runtime utilities for on-device AI |
| [Robotics_Tutorial](https://github.com/Michael-Jetson/Robotics_Tutorial) | ⭐582 — 体系化的机器人教学文档，涵盖数学基础、C++进阶、规划控制、SLAM等 |
| [🔥 Unsloth](https://github.com/unslothai/unsloth) | ⭐76.5k — Finetune and run LLMs 2x faster with 70% less VRAM — supports Llama, Qwen, Mistral, Gemma and more |
| [GLM-5](https://github.com/zai-org/GLM-5) | ⭐7.2k — Z.ai GLM-5.3 flagship 320B total / 18B active, top score on Terminal-Bench (from reel DcY0yX1R-9O) |
| [🗣️ VoxCPM](https://github.com/OpenBMB/VoxCPM) | ⭐37.7k — Tokenizer-free multilingual TTS and creative voice cloning foundation model by OpenBMB |
| [🌐 SwarmLLM](https://github.com/Nehanth/swarmllm) | ⭐343 — Peer-to-peer browser LLM inference via WebGPU & WebRTC splitting models across local devices |
| [🌲 Bonsai 2](https://github.com/PrismML-Eng/Bonsai-demo) | ⭐2.8k — PrismML's 27B-parameter ternary compressed reasoning model with 262k context and local GGUF/MLX inference (Apache-2.0, from reel Ddg3yiFRtMg) |
| [🧠 MiniMind](https://github.com/jingyaogong/minimind) | ⭐62.8k — Train a 64M-parameter LLM from scratch in 2h — lightweight learn-how-LLMs-are-built project (from @lindsay.ai reel Dd1XUPNDlgO) |
| [⚡ Laya MLX](https://github.com/mizorewww/laya-mlx) | ⭐6.6k — Open-weight decision model for Apple Silicon — routes requests like refunds to billing in ~13ms, one pip install, no cloud (from reel Dd1F7meCvdk) |
| [🔬 LangWatch](https://github.com/langwatch/langwatch) | ⭐4.9k — Open-source LLM agent observability & evals — trace, test, and evaluate agents; Apache-2.0 (from reel/p Dd7ykrhDr9b) |
| [🔗 auto-ontology](https://github.com/NVIDIA/auto-ontology) | ⭐14.0k — NVIDIA Python framework that auto-infers semantic, graph-based relationships across datasets (Apache-2.0) (from carousel Df934_WH2mt) |
| [opera](https://github.com/MaestroAI-Company/opera) | ⭐28 — Open-source private AI assistant for Android, Windows, macOS and Linux. Runs on your own hardware with on-device models, Google AI Core or Ollama. No server, no tracking. (AGPL-3.0) |
| [Valen](https://github.com/Valen-Team/Valen) | ⭐949 — Open multimodal decision models, 0.8B to 27B, for text, images and video. Decide with probabilities over your own candidates and locate with bounding boxes, in place of generated text. Free API, ONNX, (Apache-2.0) |
| [Tracely-ai](https://github.com/jwuthri-cloud/Tracely-ai) | ⭐847 — Trace-native CI/CD for AI agents: grade production traces, cluster failures, freeze them into replayable regression tests, and block PRs that regress. Self-hostable. (MIT) |
| [openvino](https://github.com/openvinotoolkit/openvino) | ⭐13.7k — OpenVINO™ is an open source toolkit for optimizing and deploying AI inference (Apache-2.0) |
| [opensre](https://github.com/Tracer-Cloud/opensre) | ⭐17.8k — The open-source agent for CI/CD reliability. (Apache-2.0) |
| [agoragentic-desktop](https://github.com/Agoragentic/agoragentic-desktop) | ⭐8 — Agoragentic Desktop — a local agent workspace for Windows and macOS. (Apache-2.0) |
| [paperless-ngx](https://github.com/paperless-ngx/paperless-ngx) | ⭐48.9k — A community-supported supercharged document management system: scan, index and archive all your documents (GPL-3.0) |
|[coco](https://github.com/coco-research/coco) | ⭐357 — Coco Super Intelligence: agent skills, slash commands and subagents for Claude Code, Cursor and Codex. One command installs them into the tool you already use. (Apache-2.0) |
|[open-vetta](https://github.com/openvetta/open-vetta) | ⭐585 — Open-source, local-first AI agent for real work. (Apache-2.0) |
|[SemIf-OpenJev](https://github.com/TheoLeeCJ/SemIf-OpenJev) | ⭐5.0k — Semantic ifs from open models, on a 3090 at home. Independent; not affiliated with Jev or TypeSafe. (MIT) |
|[NanoJev](https://github.com/TianyuCodings/NanoJev) | ⭐2.6k — A nano replica of Jev: parallel decisions, dynamic candidates, and an end-to-end training pipeline. (MIT) |
||| [awesome-free-models](https://github.com/12britz/awesome-free-models) | ⭐2.8k — A curated list of free AI models, APIs, and tools you can use without paying a cent. |
||| [memory-os](https://github.com/ClaudioDrews/memory-os) | ⭐1.4k — A 7-layer memory operating system for Hermes Agent — persistent memory with Qdrant, structured facts, fabric recall, auto-curated wiki, and surgical context injection. Runs locally, any LLM provider. (MIT) |
||| [claude-real-video](https://github.com/HUANGCHIHHUNGLeo/claude-real-video) | ⭐2.4k — Let Claude (or any LLM) actually watch a video — scene-aware, deduplicated frames + transcript, from a URL or local file. Runs locally, MIT. (MIT) |
||| [QwenPaw](https://github.com/agentscope-ai/QwenPaw) | ⭐38.6k — Your Personal AI Assistant; easy to install, deploy on your own machine or on the cloud; supports multiple chat apps with easily extensible capabilities. (Apache-2.0) |


<div align="center">

**⭐ If you find this useful, give it a star and share it with a friend!**

*Maintained with ❤️ — contributions and suggestions welcome.*

</div>
