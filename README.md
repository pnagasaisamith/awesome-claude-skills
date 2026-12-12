<div align="center">

<img src="assets/banner.png" width="100%" alt="awesome-claude-skills" />


# awesome-claude-skills

**129 agent skills for Claude Code (and other coding agents), sorted by what they do, each linked to the repo it came from.**

![skills](https://img.shields.io/badge/skills-129-8B5CF6?style=for-the-badge) ![categories](https://img.shields.io/badge/categories-4-0EA5E9?style=for-the-badge)

</div>

> These are skills I use day to day. Every entry links to the repo it came from; no skill files are copied here. Skills whose author I could not identify are left out.

## How to install a skill

Put the skill's folder (the one containing `SKILL.md`) in `~/.claude/skills/<name>/`, or install it from its author's repo with their instructions. Claude Code picks skills up on the next session.

## Contents
- [🤖 Agents, engineering & code quality](#agents-engineering-code-quality) (20)
- [🎞️ Animation & motion](#animation-motion) (14)
- [🎨 Design & UI](#design-ui) (44)
- [📣 Social media, reels & growth](#social-media-reels-growth) (51)

## 🤖 Agents, engineering & code quality

| Skill | What it does | Source |
|---|---|---|
| `afk` | Works through a project while you're away, finding improvements and new ideas, building the best of them on a local branch and leaving a report for when you're back. | [jakubkrehel/skills](https://github.com/jakubkrehel/skills) |
| `agent-browser` | Browser automation CLI for AI agents. | [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) |
| `agent-reach` | MUST USE when user wants to 调研/research/搜索/search/查/找/look up anything on the internet — e.g. | [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) |
| `ai-brain` | Give Claude a permanent, searchable long-term memory using an Obsidian vault as the store. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `brag` | Turn the current project website into a short, polished, shareable launch video using Hyperframes. | [latent-spaces/brag](https://github.com/latent-spaces/brag) |
| `brag-slim` | Turn a project directory or a website URL into a short, shareable launch video with music, motion, and share copy. | [latent-spaces/brag](https://github.com/latent-spaces/brag) |
| `cross-review` | Cross review code using a subagent with a specified model. | [zencoderai/skills](https://github.com/zencoderai/skills) |
| `init` | Use when the user asks to initialize a repo, create AGENTS.md, generate contributor guidelines, or set up agent-oriented documentation for a codebase. | [zencoderai/skills](https://github.com/zencoderai/skills) |
| `ponytail` | Lazy senior dev mode: the smallest change that fully solves the task, and a reply a busy human understands in one read. | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) |
| `ponytail-audit` | Quality audit of a whole repo: bugs, security holes, what breaks under real load, risky code without tests, slow paths, and what to delete, merge or split. | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) |
| `ponytail-debt` | List every `shortcut:` comment (and older `ponytail:` ones) as a debt ledger. | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) |
| `ponytail-gain` | Show ponytail's measured savings (code, cost, speed) from the benchmark. | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) |
| `ponytail-help` | Quick reference for ponytail levels, skills and commands. | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) |
| `ponytail-review` | Quality review of a change: is the logic right, is it safe, does it hold under real load, is risky code tested, is it fast enough, and is every line needed. | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) |
| `reverse-engineer-anything` | Reverse engineer native, managed, Electron/JavaScript, packaged, firmware, and browser targets with REA. | [morluto/rea](https://github.com/morluto/rea) |
| `simplify-codebase` | Simplification audit or authorized codebase simplification whose stated objective is to remove accidental complexity. | [tt-a1i/archify](https://github.com/tt-a1i/archify) |
| `skill-creator` | Create new skills, modify and improve existing skills, and measure skill performance. | [anthropics/skills](https://github.com/anthropics/skills) |
| `test-value` | Improve test value and feedback cost when auditing slow, flaky, redundant or brittle tests; choosing tests during implementation; or reviewing test changes befo… | [tt-a1i/archify](https://github.com/tt-a1i/archify) |
| `upskill` | Studies a project and your past agent sessions on it, proposes the skills, hooks and automations that would have saved you the most time, then builds the ones you pick. | [jakubkrehel/skills](https://github.com/jakubkrehel/skills) |
| `write-swift` | How to write modern Swift well — modeling with value types, Swift 6 data-race safety and approachable concurrency (@concurrent, main-actor-by-default, actors, t… | [emilkowalski/skills](https://github.com/emilkowalski/skills) |

## 🎞️ Animation & motion

| Skill | What it does | Source |
|---|---|---|
| `animate` | Build an animation from scratch, making the decisions in the order that determines whether it feels right — should it animate at all, what purpose, which tool, … | [emilkowalski/skills](https://github.com/emilkowalski/skills) |
| `animate-expo` | Build animations in React Native and Expo, making the decisions in the order that determines whether they feel right — should it animate, which thread it runs o… | [emilkowalski/skills](https://github.com/emilkowalski/skills) |
| `animation-performance` | Keep web animations inside the frame budget — animate composite-only properties, keep motion off the main thread when the page is busy, and find the cause when … | [emilkowalski/skills](https://github.com/emilkowalski/skills) |
| `animation-vocabulary` | Reverse-lookup glossary that turns a vague description of a web animation or motion effect into its exact term ("the bouncy thing when a popover opens" → Pop in… | [emilkowalski/skills](https://github.com/emilkowalski/skills) |
| `choreograph` | Coordinate several elements that animate together — decide what moves, in what order, how much they overlap, and what stays still — so a group reads as one inte… | [emilkowalski/skills](https://github.com/emilkowalski/skills) |
| `dimensional-drawing-motion` | Turn a finished dimensional drawing sheet into a ~10 s Apple-style motion film — lines draw themselves in, the camera pulls back, layers lift into an exploded v… | [enesozturk/dimensional-drawing](https://github.com/enesozturk/dimensional-drawing) |
| `find-animation-opportunities` | Search a codebase or UI for places that don't animate but should, and reject everything that shouldn't. | [emilkowalski/skills](https://github.com/emilkowalski/skills) |
| `gestures` | Build drag, swipe, and sheet interactions that track the finger 1:1 and stay interruptible. | [emilkowalski/skills](https://github.com/emilkowalski/skills) |
| `improve-animations` | Survey a codebase's animation and motion code as a senior motion advisor, then produce a prioritized audit and self-contained implementation plans for other age… | [emilkowalski/skills](https://github.com/emilkowalski/skills) |
| `remove-animations` | Find the animations an interface doesn't need and remove them — motion on keyboard actions, high-frequency surfaces, functional data, and decoration with no pur… | [emilkowalski/skills](https://github.com/emilkowalski/skills) |
| `review-animations` | Reviews animation and motion code against a high craft bar derived from Emil Kowalski's design engineering philosophy. | [emilkowalski/skills](https://github.com/emilkowalski/skills) |
| `transitions-dev` | Production-ready CSS transitions for web apps. | [Jakubantalik/transitions.dev](https://github.com/Jakubantalik/transitions.dev) |
| `transitions-polish` | Polish and refine existing motion against the transitions.dev motion-token scale — duration, distance, scale, blur, and easing — plus the rules for WHEN each to… | [Jakubantalik/transitions.dev](https://github.com/Jakubantalik/transitions.dev) |
| `transitions-ui-generation` | Make any UI, headline or image appear as if an AI agent is generating it. | [Jakubantalik/transitions.dev](https://github.com/Jakubantalik/transitions.dev) |

## 🎨 Design & UI

| Skill | What it does | Source |
|---|---|---|
| `apple-design` | Apple's approach to interface design and fluid, physical motion, translated for the web. | [emilkowalski/skills](https://github.com/emilkowalski/skills) |
| `archify` | Create validated architecture, workflow, sequence, data-flow, lifecycle/state, ERD, class, tree, timeline, and waterfall diagrams as explorable standalone HTML … | [tt-a1i/archify](https://github.com/tt-a1i/archify) |
| `archify-pr` | Explain git branch changes, diffs, and GitHub pull requests or GitLab merge requests with visual architecture, workflow, sequence, ERD, or lifecycle walkthroughs. | [tt-a1i/archify](https://github.com/tt-a1i/archify) |
| `archify-review` | Review Archify issues, PRs, or code through value, cost, and impact to support evidence-based maintenance decisions. | [tt-a1i/archify](https://github.com/tt-a1i/archify) |
| `archify-tuning` | Improve Archify diagram accuracy, visual quality and complete authoring speed with fewer repairs. | [tt-a1i/archify](https://github.com/tt-a1i/archify) |
| `ask-emil` | Ask which skill or flow fits your situation. | [emilkowalski/skills](https://github.com/emilkowalski/skills) |
| `ask-sonner` | Guide to Sonner, the React toast library — install and wire up the Toaster, pick the right toast() call, promise and loading toasts, updating, dismissing and pe… | [emilkowalski/skills](https://github.com/emilkowalski/skills) |
| `banner-design` | Design banners for social media, ads, website heroes, creative assets, and print. | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) |
| `better-accessibility` | Reviews and fixes keyboard and focus behavior, ARIA, accessible names, forms, screen-reader announcements, motion and zoom against WCAG 2.2. | [jakubkrehel/skills](https://github.com/jakubkrehel/skills) |
| `better-colors` | Builds and checks color systems by generating palettes, naming semantic tokens, converting between formats and measuring contrast. | [jakubkrehel/skills](https://github.com/jakubkrehel/skills) |
| `better-interface` | Reviews a screen, flow or whole interface across accessibility, layout, writing, typography, color, UI polish and motion, and returns one ranked report. | [jakubkrehel/skills](https://github.com/jakubkrehel/skills) |
| `better-layout` | Sets grouping, alignment, reading order, responsive structure and room for translated text, so a layout holds up when it is resized, translated or mirrored. | [jakubkrehel/skills](https://github.com/jakubkrehel/skills) |
| `better-motion` | Decides what should animate and builds it, with exact values for duration, easing, scale and distance and recipes for enters, exits, icon swaps, shared layout a… | [jakubkrehel/skills](https://github.com/jakubkrehel/skills) |
| `better-typography` | Sets and reviews how text renders, from the type scale and spacing to font features, wrapping, truncation and punctuation. | [jakubkrehel/skills](https://github.com/jakubkrehel/skills) |
| `better-ui` | Polishes surfaces and icons with exact values for border radius, optical alignment, shadows and icon states. | [jakubkrehel/skills](https://github.com/jakubkrehel/skills) |
| `better-writing` | Writes and reviews interface copy, from labels and errors to empty states and confirmations, so it matches the product's voice and tells people what to do next. | [jakubkrehel/skills](https://github.com/jakubkrehel/skills) |
| `brand` | Brand voice, visual identity, messaging frameworks, asset management, brand consistency. | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) |
| `break` | Renders a component you choose under every scenario that can reach it on a temporary page and stress tests it. | [jakubkrehel/skills](https://github.com/jakubkrehel/skills) |
| `break-ui` | Try to break a piece of UI by feeding it worst-case data — long names, unbreakable emails, one-letter names, missing fields, huge counts, zero items, long label… | [emilkowalski/skills](https://github.com/emilkowalski/skills) |
| `build-design` | Builds UI from a Figma file or a design image so it matches the design, using the project's existing tokens and components. | [jakubkrehel/skills](https://github.com/jakubkrehel/skills) |
| `design` | Comprehensive design skill: brand identity, design tokens, UI styling, logo generation (55 styles, Gemini, Atlas Cloud, or MuAPI AI), corporate identity program… | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) |
| `design-system` | Token architecture, component specifications, and slide generation. | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) |
| `diagram-design` | Create branded architecture, architecture delta, IT current-state, flowchart, sequence, state machine, ER/data model, steps, timeline, git graph, swimlane, quad… | [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) |
| `dimensional-drawing` | Make an Apple-style monochrome dimensional drawing of a UI component or physical product — title-block summary plus one dense drawing sheet with variable-based dimensions. | [enesozturk/dimensional-drawing](https://github.com/enesozturk/dimensional-drawing) |
| `emil-design-eng` | Emil Kowalski's design-engineering philosophy for UI polish, component design, animation decisions, and the invisible details that make software feel great. | [emilkowalski/skills](https://github.com/emilkowalski/skills) |
| `explain-interface` | Explains how a website, a visual effect or an animation was built, from a live URL or a screenshot. | [jakubkrehel/skills](https://github.com/jakubkrehel/skills) |
| `figma-designer` | Design inside Figma the way this designer does: real variables, text styles, auto layout and components, on a fixed visual system (Tailwind type and radius scal… | [elayadesign/ai-design-skills](https://github.com/elayadesign/ai-design-skills) |
| `frontend-design` | Design distinctive, production-grade frontend interfaces — mockups as HTML pages or working application pages. | [zencoderai/skills](https://github.com/zencoderai/skills) |
| `hallmark` | Design skill for websites and new pages that look designed, not generated. | [Nutlope/hallmark](https://github.com/Nutlope/hallmark) |
| `huashu-design` | 花叔Design——用HTML做高保真原型、幻灯片、动画、可视化与专家评审。任何新设计100%先出三个方向初稿给用户选（指定风格/品牌也不豁免），选定后才执行。触发词：做原型、App原型、微信小程序、App Store宣传图/商店截图、PPT、幻灯片、动画、设计风格、评审、做个HTML页面、UI mockup、导出MP… | [alchaincyf/huashu-design](https://github.com/alchaincyf/huashu-design) |
| `impeccable` | Use to design, redesign, critique, audit, polish or animate a frontend: websites, landing pages, dashboards, app UI, components, native iOS/Android screens, or … | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) |
| `interface-review` | Reviews a branch, pull request or uncommitted change for the interface problems it introduced or regressed, across accessibility, layout, writing, typography, c… | [jakubkrehel/skills](https://github.com/jakubkrehel/skills) |
| `landing-page-design` | Complete system for building high converting landing pages: intake questions, page structure, layout selection, conversion copywriting, SEO, plus strict visual … | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) |
| `learn-taste` | Turn a session's design corrections into rules, with their why, in DESIGN.md, a project skill, or a lint check. | [emilkowalski/skills](https://github.com/emilkowalski/skills) |
| `mobile-native` | Make a web app feel native on a phone — the small CSS and meta-tag fixes that separate "a website in a browser" from something that feels installed. | [emilkowalski/skills](https://github.com/emilkowalski/skills) |
| `oil-ui` | UI/UX design skill for Claude Code, Cursor, Codex & AI coding agents: design, refine, and review frontend interfaces for websites, apps, dashboards, and compone… | [oil-oil/oil-ui](https://github.com/oil-oil/oil-ui) |
| `pick-ui-library` | Pick the library for a frontend task from a curated list — primitives, toasts, drawers, command menus, OTP, numbers, charts, virtualization, drag and drop, state, styling. | [emilkowalski/skills](https://github.com/emilkowalski/skills) |
| `prototype` | Build multiple genuinely different versions of a UI piece you describe, rendered behind a visual picker so you can flip through them live and promote the one th… | [emilkowalski/skills](https://github.com/emilkowalski/skills) |
| `slides` | Create strategic HTML presentations with Chart.js, design tokens, responsive layouts, copywriting formulas, and contextual slide strategies. | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) |
| `stageshow` | Build faux product UI that looks like a real product, as a still illustration or an animated demo with a cursor. | [benjitaylor/skills](https://github.com/benjitaylor/skills) |
| `state-machine` | Renders every state of a component you choose on a throwaway page, with mock data and a switcher, so you can work on each state. | [jakubkrehel/skills](https://github.com/jakubkrehel/skills) |
| `ui-styling` | Create beautiful, accessible user interfaces with shadcn/ui components (built on Radix UI + Tailwind), Tailwind CSS utility-first styling, and canvas-based visual designs. | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) |
| `ui-ux-pro-max` | UI/UX design intelligence for web, mobile, and desktop. | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) |
| `variant` | Builds multiple variants of a component you're working on and helps you iterate and pick one. | [jakubkrehel/skills](https://github.com/jakubkrehel/skills) |

## 📣 Social media, reels & growth

| Skill | What it does | Source |
|---|---|---|
| `ab-hook-tester` | Generates two genuinely distinct hook variants for the same reel so you can post-test which opening actually wins. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `analytics-readout` | Reads your reel insights and explains in plain English what to make more of and what to stop — no jargon. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `audience-personas` | Build evidence-led social audience personas from customer interviews, comments, reviews, or CRM notes. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `b-roll-shot-list` | Turns a script into a shoot-ready shot list — every clip, angle and visual you need to film, in order. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `best-time-scheduler` | Recommends the posting times and weekly cadence that fit your audience's actual activity windows. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `bio-profile-optimizer` | Rewrites your bio, name field and pinned-reel order to convert profile visits into follows and clicks. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `campaign-brief` | Use when a social campaign needs a decision-ready brief before anyone writes posts, books creators, or spends budget. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `caption-and-hashtags` | Write the caption, hashtag set, and first comment for a reel or post. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `carousel-builder` | Turns one idea into a swipeable carousel — slide-by-slide copy, a slide 1 that stops the scroll, and a last slide worth saving. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `collab-outreach` | Drafts personalized pitches to creators and brands for collab reels, shoutouts and partnerships. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `comment-mining` | Reads your comments and DMs to surface the questions, objections and exact phrases your audience uses — and turns them into content ideas. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `comment-responder` | Turn every comment into a lead on autopilot. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `community-engagement-plan` | Use when a team needs a deliberate, human-led plan for participating in comments, communities, or audience conversations around an approved topic. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `competitor-positioning` | Use when you need to compare supplied competitor messaging with your approved product facts and find a credible point of difference. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `competitor-teardown` | Reverse-engineers a rival account's best posts into the patterns, hooks, and posting cadence actually driving their growth. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `content-audit` | Reviews your last 30 posts to find what is worth doubling down on, what is dead weight, and the gaps to fill. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `content-calendar` | Turn a batch of ideas (or your content pillars) into a 2-week reel posting calendar with hooks, formats, and a daily plan. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `content-factory` | The whole setup in one command — run the entire reel factory end to end. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `content-pillar-builder` | Defines the 3-5 themes your account posts against, so every reel ladders up to a clear position. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `content-repurposer` | Turn one long-form source (blog post, podcast, YouTube video, webinar, transcript) into a batch of short-form reel ideas and scripts. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `content-research` | Turn Claude into a content research machine for any niche. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `cover-thumbnail-brief` | Writes the cover-frame text and visual brief that makes your reel stop the scroll on the grid and in Explore. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `creator-outreach` | Use when a specific creator has been selected and you need a concise, personal, permission-respecting first contact about a relevant collaboration. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `cross-platform-distribution` | Use when an approved campaign, launch, research finding, or asset needs a deliberate plan across several social channels. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `cross-platform-reformatter` | Reshapes one Instagram reel into a TikTok and a YouTube Short — adjusting hook, length and captions per platform. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `cta-writer` | Writes the end-of-reel call to action that drives the exact next step — follow, DM a keyword, save, or click. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `dm-script-writer` | Writes the DM flow that turns an inbound comment or lead-magnet request into a booked call or a sale. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `going-viral` | The strategy layer for making short-form video actually go viral — pick the goal, manufacture the emotion that drives it, then build the hook + funnel around it. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `hashtag-keyword-research` | Builds searchable, niche-fit hashtag and keyword sets so your reels surface in Explore and in search. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `hook-mining` | Mine a CSV of REAL top-performing hooks and generate alternatives that keep what made them work: hold the storytelling psychology and structure fixed, hot-swap … | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `influencer-partnerships` | Use when you need to decide whether a creator partnership is appropriate and prepare a truthful, mutually useful collaboration brief. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `launch-retrospective` | Use after a social launch, campaign, creator collaboration, or distribution test has enough evidence to decide what should be repeated, changed, or stopped. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `linkedin-thought-leadership` | Use when a founder, operator, or subject-matter expert needs a credible LinkedIn point of view based on work they can genuinely explain. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `on-screen-text-writer` | Writes the tight caption-style overlays that keep silent viewers watching to the end. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `paid-social-brief` | Use when an approved social campaign needs a media-ready brief for paid distribution, creative testing, and measurement. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `positioning-audit` | Audit a brand's social positioning from its profile, offer, customer proof, and competitor material. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `profile-conversion-audit` | Use when an owned social profile needs an evidence-based audit of whether the right visitor can understand the account, trust it, and take the next approved step. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `reel-analyzer` | Feed Claude any viral reel (a link or a file) and it studies the whole thing — frame by frame plus the transcript — then breaks down exactly why it works: the h… | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `reel-builder` | Turn a teardown (or a rough idea) into a finished, ready-to-shoot reel. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `reel-scripter` | Turn an idea or hook into a full 30-45 second reel script — hook, value beats, payoff, and CTA, with on-screen text. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `series-planner` | Designs a recurring, named reel series — a repeatable format viewers come back for and follow so they do not miss. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `social-analytics-report` | Use when you need to turn supplied social performance data into a decision about what to keep, test, change, or stop. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `social-listening` | Use when you need to turn a supplied set of comments, DMs, reviews, community posts, or call notes into an evidence-backed picture of what people ask, resist, and repeat. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `social-proof-mining` | Use when you need to locate and prepare already-approved customer evidence for a social campaign, profile, post, or sales-adjacent explanation. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `story-sequencer` | Plans a multi-frame Instagram Story arc with polls, questions and a clear tap-through to your reel or link. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `trend-spotter` | Scans what is breaking in your niche right now — formats, sounds, angles — and tells you which trends actually fit your brand, and which to sit out. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `ugc-creator-brief` | Writes a clear brief for a creator or freelancer to film a reel for you — hook, beats, dos and don'ts. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `utm-campaign-plan` | Use when a campaign needs a consistent, approved way to label links so the team can distinguish sources and make later reporting possible. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `viral-carousel` | Finds the carousels that actually went viral in your niche, fetches every slide, breaks down why each one worked, and builds your own carousel on that proven st… | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `viral-hook-writer` | Write scroll-stopping hooks for a short-form video (the first 1-3 seconds). | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |
| `x-thread-strategy` | Use when a real lesson, analysis, launch explanation, or resource needs a structured X thread rather than a single post. | [Ootto-AI/claude-content-skills](https://github.com/Ootto-AI/claude-content-skills) |

---

<div align="center"><sub>Curated by <a href="https://github.com/pnagasaisamith">@pnagasaisamith</a>. Descriptions are short excerpts from each skill's own SKILL.md. ⭐ if it saved you a search.</sub></div>
