# AI Skills Resource List

These are the agent skills I actually use, bookmarked in one place so I can find them again. Every entry links back to the original repo and the people who made it. I don't own any of this, I just keep a list.

I run a lot of this through Grok Bot with Grok Build (formerly Cursor) and Claude Code, but most of these skills are plain SKILL.md folders that work in other agents too. Check each repo's license before you use anything in a project.

This is a working list. I'll add to it as I find more.

Inspired by [Dennis's AI design resource list](https://github.com/whatisdennis/ai-design-resource-list). Thanks, Dennis.

## Browse by category

- [Design and taste](#design-and-taste)
- [Coding workflow](#coding-workflow)
- [Messaging, positioning and pricing](#messaging-positioning-and-pricing)
- [AI memory and tooling](#ai-memory-and-tooling)
- [Research](#research)
- [Video](#video)
- [Platform skills](#platform-skills)

## Design and taste

| Resource | What it does |
| --- | --- |
| [Impeccable](https://github.com/pbakaus/impeccable) | Design vocabulary for your coding agent. Steer with polish and bolder, review with critique and audit, catch AI slop. |
| [extract-taste](https://github.com/ibelick/skills/tree/main/skills/extract-taste) | Measures a reference (site, image, app) and rebuilds its palette, fonts and type scale as a live canvas. |
| [ux-heuristics](https://github.com/wondelai/skills/tree/main/ux-heuristics) | Usability audit that rates each problem by severity, with an accessibility checklist. |
| [steve-jobs-design-review](https://github.com/wondelai/skills/tree/main/steve-jobs-design-review) | Blunt focus and simplicity review. Great or not done, and what to cut. |
| [microinteractions](https://github.com/wondelai/skills/tree/main/microinteractions) | Specs for the small moments: buttons, toggles, validation, loading and undo. |
| [design-everyday-things](https://github.com/wondelai/skills/tree/main/design-everyday-things) | Explains why a control or screen confuses people, using Don Norman's principles. |
| [gstack design review](https://github.com/garrytan/gstack) | Garry Tan's design review and plan review skills. I adapted these for my own bots. |
| [Google DESIGN.md](https://github.com/google-labs-code/design.md) | Google Labs' open format for describing a visual identity to coding agents, tokens plus the reasoning behind them. |
| [Stitch design-md skill](https://github.com/google-labs-code/stitch-skills/tree/main/plugins/stitch-utilities/skills/design-md) | Google Labs' Stitch skill that analyzes a design and writes a DESIGN.md for it. |
| [Taste skill (my fork)](https://github.com/scottdeggert/taste-skill) | My fork of [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill), which gives your AI good taste and stops generic slop. |
| [diagram-design](https://github.com/cathrynlavery/diagram-design) | Cathryn Lavery's skill for drawing 54 types of editorial diagrams as self-contained HTML + SVG files in your brand, with no shadows. |
| [unslop-anything](https://github.com/erkamyaman/unslop-anything) | Finds and fixes AI-looking UI and UX so the product feels intentional, not generic. From the December 2026 Skill Leaderboard. |
| [apple-design-skill](https://github.com/dickwu/apple-design-skill) | Reviews UI and UX against Apple's Human Interface Guidelines on cross-platform stacks. From the December 2026 Skill Leaderboard. |
| [antialgorithm](https://github.com/mankidev/antialgorithm) | Pushes past the model's average first idea for names, copy, logos and other creative work. From the December 2026 Skill Leaderboard. |
| [papercraft](https://github.com/xikhar/papercraft) | Interactive pop-up book scenes, games and pages in a handcrafted papercraft look. From the December 2026 Skill Leaderboard. |
| [agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) | Turns prompts into 2D game art: characters, moves, maps and playable browser games. From the December 2026 Skill Leaderboard. |

## Coding workflow

| Resource | What it does |
| --- | --- |
| [pstack](https://github.com/cursor/plugins/tree/main/pstack) | Lauren Tan's (poteto) skills for rigorous AI-assisted engineering. Start with poteto-mode. |
| [pstack standalone mirror](https://github.com/backnotprop/pstack) | Community mirror of pstack for Claude Code, Codex and other agents, installable with `npx skills add`. |
| [gstack](https://github.com/garrytan/gstack) | Garry Tan's setup for shipping agent-written code you can trust: review, QA and PRs that carry evidence. |
| [icm-architect](https://github.com/RinDig/icm-architect) | Turns a process, idea or problem into an ICM workspace: folder structure as agent architecture. From the December 2026 Skill Leaderboard. |
| [100x-engineer-skill](https://github.com/DeadInternetStudios/100x-engineer-skill) | Builds and tests features in small steps toward production-ready code. From the December 2026 Skill Leaderboard. |

## Messaging, positioning and pricing

All from the same repo, [wondelai/skills](https://github.com/wondelai/skills), which turns well-known business books into agent skills.

| Resource | What it does |
| --- | --- |
| [cro-methodology](https://github.com/wondelai/skills/tree/main/cro-methodology) | Finds out why a landing page or funnel isn't converting. |
| [storybrand-messaging](https://github.com/wondelai/skills/tree/main/storybrand-messaging) | Structures a message with the customer as the hero. |
| [obviously-awesome](https://github.com/wondelai/skills/tree/main/obviously-awesome) | April Dunford's positioning method. |
| [made-to-stick](https://github.com/wondelai/skills/tree/main/made-to-stick) | A checklist for messages people remember. |
| [monetizing-innovation](https://github.com/wondelai/skills/tree/main/monetizing-innovation) | Pricing based on what buyers will actually pay. |
| [AI marketing skills (my fork)](https://github.com/scottdeggert/ai-marketing-skills) | My fork of [ericosiu/ai-marketing-skills](https://github.com/ericosiu/ai-marketing-skills): growth experiments, sales pipeline, content ops, outbound, SEO and more. |

## AI memory and tooling

| Resource | What it does |
| --- | --- |
| [GBrain](https://github.com/garrytan/gbrain) | Garry Tan's shared, cited memory for AI agents, stored as plain Markdown and reachable over MCP or the CLI. |
| [GBrain briefing](https://github.com/garrytan/gbrain/tree/master/skills/briefing) | Compiles a daily briefing with meeting context and active deals, with citations. |
| [GBrain capture](https://github.com/garrytan/gbrain/tree/master/skills/capture) | Saves any thought or content into the brain with one command. |
| [GBrain query](https://github.com/garrytan/gbrain/tree/master/skills/query) | Answers questions from the brain and cites where each answer came from. |
| [GBrain enrich](https://github.com/garrytan/gbrain/tree/master/skills/enrich) | Builds and updates person and company pages with a timeline and cross-links. |
| [GBrain meeting-ingestion](https://github.com/garrytan/gbrain/tree/master/skills/meeting-ingestion) | Turns meeting transcripts from any recorder into brain pages. |
| [GBrain draft-in-voice](https://github.com/garrytan/gbrain/tree/master/skills/draft-in-voice) | Ghostwrites posts and emails in a specific person's voice from a validated voice profile. |
| [rea](https://github.com/morluto/rea) | Reverse engineering toolkit for agents, from how an app behaves down to native binaries. |

## Research

| Resource | What it does |
| --- | --- |
| [last30days-skill](https://github.com/mvanhorn/last30days-skill) | Researches what people said about a topic in the last 30 days across Reddit, X, YouTube, HN and more. |

## Video

| Resource | What it does |
| --- | --- |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | HeyGen's open-source video tool. Write HTML, render MP4. |
| [rea-video](https://github.com/JuneYaooo/rea-video) | Reverse-engineers a reference video shot by shot and tells you how to remake it. |
| [Remotion skills](https://github.com/remotion-dev/skills) | Agent skills for making videos with React and Remotion. |
| [cinetic](https://github.com/Leonxlnx/cinetic) | Cinematic launch films and motion design from code, directed by your agent. From the December 2026 Skill Leaderboard. |
| [claude-animation-skills](https://github.com/artemnovitckii/claude-animation-skills) | Sixteen animation styles for reels and short video, no footage required. From the December 2026 Skill Leaderboard. |
| [blender-skills](https://github.com/EL4CTEO/blender-skills) | 3D modeling and animation in Blender for agent-driven workflows. From the December 2026 Skill Leaderboard. |

## Platform skills

Official skills from the companies behind the tools I build on.

| Resource | What it does |
| --- | --- |
| [Cloudflare skills](https://github.com/cloudflare/skills) | Teaches agents to build on Cloudflare. |
| [Supabase agent skills](https://github.com/supabase/agent-skills) | Skills for working with Supabase. |
| [Stripe AI](https://github.com/stripe/ai) | Stripe's toolkit for building AI products, including agent skills. |
| [Netlify context and tools](https://github.com/netlify/context-and-tools) | Netlify's agent skills and context. |
| [Webflow skills](https://github.com/webflow/webflow-skills) | Official Webflow agent skills. |
| [ElevenLabs skills](https://github.com/elevenlabs/skills) | Skills for building with ElevenLabs voice and audio. |
| [Firecrawl skills](https://github.com/firecrawl/skills) | Web search, scraping and crawling for agents. |
| [Customer.io plugin](https://github.com/customerio/claude-plugin) | Customer.io's official plugin with skills for journeys, pipelines and Design Studio. |
| [AgentMail skills](https://github.com/agentmail-to/agentmail-skills) | Skills for giving agents their own email inboxes. |
| [Notion skills](https://github.com/makenotion/skills) | Notion's skills for agents. |
