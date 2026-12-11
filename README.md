<div align="center">

# awesome-claude-skills

**136 agent skills for Claude Code (and other coding agents), sorted by what they do and credited to their authors where the source is known.**

![skills](https://img.shields.io/badge/skills-136-8B5CF6?style=for-the-badge) ![categories](https://img.shields.io/badge/categories-4-0EA5E9?style=for-the-badge)

</div>

> These are the skills I run day to day. This list **links** to the original authors; it does not copy their files. If you wrote a skill marked "source not recorded", open an issue and I will credit you.

## How to install a skill

Put the skill's folder (the one containing `SKILL.md`) in `~/.claude/skills/<name>/`, or install it from its author's repo with their instructions. Claude Code picks skills up on the next session.

## Contents
- [🤖 Agents, engineering & code quality](#agents-engineering-code-quality) (26)
- [🎞️ Animation & motion](#animation-motion) (14)
- [🎨 Design & UI](#design-ui) (44)
- [📣 Social media, reels & growth](#social-media-reels-growth) (52)

## 🤖 Agents, engineering & code quality

| Skill | What it does | Source |
|---|---|---|
| `afk` | Works through a project while you're away, finding improvements and new ideas, building the best of them on a local branch and leaving a report for when you're back. | _source not recorded_ |
| `agent-browser` | Browser automation CLI for AI agents. | [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) |
| `agent-reach` | MUST USE when user wants to 调研/research/搜索/search/查/找/look up anything on the internet — e.g. | [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) |
| `ai-brain` | Give Claude a permanent, searchable long-term memory using an Obsidian vault as the store. | _source not recorded_ |
| `brag` | Turn the current project website into a short, polished, shareable launch video using Hyperframes. | _source not recorded_ |
| `brag-slim` | Turn a project directory or a website URL into a short, shareable launch video with music, motion, and share copy. | _source not recorded_ |
| `cross-review` | Cross review code using a subagent with a specified model. | [zencoderai/skills](https://github.com/zencoderai/skills) |
| `freellmapi` | Install, run, use and troubleshoot FreeLLMAPI, the self-hosted gateway that pools free LLM tiers behind one OpenAI-compatible endpoint (port 3001), and offload … | _source not recorded_ |
| `init` | Use when the user asks to initialize a repo, create AGENTS.md, generate contributor guidelines, or set up agent-oriented documentation for a codebase. | [zencoderai/skills](https://github.com/zencoderai/skills) |
| `omniroute` | Install, run, use and troubleshoot OmniRoute, the self-hosted AI gateway with one OpenAI-compatible endpoint (port 20128) and an omniroute CLI that launches coding tools. | _source not recorded_ |
| `plan` | Planning agent for task breakdown and implementation planning. | _source not recorded_ |
| `ponytail` | Lazy senior dev mode: the smallest change that fully solves the task, and a reply a busy human understands in one read. | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) |
| `ponytail-audit` | Quality audit of a whole repo: bugs, security holes, what breaks under real load, risky code without tests, slow paths, and what to delete, merge or split. | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) |
| `ponytail-debt` | List every `shortcut:` comment (and older `ponytail:` ones) as a debt ledger. | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) |
| `ponytail-gain` | Show ponytail's measured savings (code, cost, speed) from the benchmark. | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) |
| `ponytail-help` | Quick reference for ponytail levels, skills and commands. | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) |
| `ponytail-review` | Quality review of a change: is the logic right, is it safe, does it hold under real load, is risky code tested, is it fast enough, and is every line needed. | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) |
| `research` | Fast agent specialized for exploring codebases and searching for code patterns. | _source not recorded_ |
| `reverse-engineer-anything` | Reverse engineer native, managed, Electron/JavaScript, packaged, firmware, and browser targets with REA. | [morluto/rea](https://github.com/morluto/rea) |
| `simplify-codebase` | Simplification audit or authorized codebase simplification whose stated objective is to remove accidental complexity. | _source not recorded_ |
| `skill-creator` | Create new skills, modify and improve existing skills, and measure skill performance. | [anthropics/skills](https://github.com/anthropics/skills) |
| `test-value` | Improve test value and feedback cost when auditing slow, flaky, redundant or brittle tests; choosing tests during implementation; or reviewing test changes befo… | [tt-a1i](https://github.com/tt-a1i) |
| `upskill` | Studies a project and your past agent sessions on it, proposes the skills, hooks and automations that would have saved you the most time, then builds the ones you pick. | _source not recorded_ |
| `write-swift` | How to write modern Swift well — modeling with value types, Swift 6 data-race safety and approachable concurrency (@concurrent, main-actor-by-default, actors, t… | _source not recorded_ |
| `zen-comprehensive-review` | Orchestrate a multi-model code review: spawn 3 review subagents, merge findings. | _source not recorded_ |
| `zen-review` | Expert code reviewer. | _source not recorded_ |

## 🎞️ Animation & motion

| Skill | What it does | Source |
|---|---|---|
| `animate` | Build an animation from scratch, making the decisions in the order that determines whether it feels right — should it animate at all, what purpose, which tool, … | _source not recorded_ |
| `animate-expo` | Build animations in React Native and Expo, making the decisions in the order that determines whether they feel right — should it animate, which thread it runs o… | _source not recorded_ |
| `animation-performance` | Keep web animations inside the frame budget — animate composite-only properties, keep motion off the main thread when the page is busy, and find the cause when … | _source not recorded_ |
| `animation-vocabulary` | Reverse-lookup glossary that turns a vague description of a web animation or motion effect into its exact term ("the bouncy thing when a popover opens" → Pop in… | _source not recorded_ |
| `choreograph` | Coordinate several elements that animate together — decide what moves, in what order, how much they overlap, and what stays still — so a group reads as one inte… | _source not recorded_ |
| `dimensional-drawing-motion` | Turn a finished dimensional drawing sheet into a ~10 s Apple-style motion film — lines draw themselves in, the camera pulls back, layers lift into an exploded v… | _source not recorded_ |
| `find-animation-opportunities` | Search a codebase or UI for places that don't animate but should, and reject everything that shouldn't. | _source not recorded_ |
| `gestures` | Build drag, swipe, and sheet interactions that track the finger 1:1 and stay interruptible. | _source not recorded_ |
| `improve-animations` | Survey a codebase's animation and motion code as a senior motion advisor, then produce a prioritized audit and self-contained implementation plans for other age… | _source not recorded_ |
| `remove-animations` | Find the animations an interface doesn't need and remove them — motion on keyboard actions, high-frequency surfaces, functional data, and decoration with no pur… | _source not recorded_ |
| `review-animations` | Reviews animation and motion code against a high craft bar derived from Emil Kowalski's design engineering philosophy. | _source not recorded_ |
| `transitions-dev` | Production-ready CSS transitions for web apps. | [transitions.dev](https://transitions.dev) |
| `transitions-polish` | Polish and refine existing motion against the transitions.dev motion-token scale — duration, distance, scale, blur, and easing — plus the rules for WHEN each to… | [transitions.dev](https://transitions.dev) |
| `transitions-ui-generation` | Make any UI, headline or image appear as if an AI agent is generating it. | [transitions.dev](https://transitions.dev) |

## 🎨 Design & UI

| Skill | What it does | Source |
|---|---|---|
| `apple-design` | Apple's approach to interface design and fluid, physical motion, translated for the web. | _source not recorded_ |
| `archify` | Create validated architecture, workflow, sequence, data-flow, lifecycle/state, ERD, class, tree, timeline, and waterfall diagrams as explorable standalone HTML … | _source not recorded_ |
| `archify-pr` | Explain git branch changes, diffs, and GitHub pull requests or GitLab merge requests with visual architecture, workflow, sequence, ERD, or lifecycle walkthroughs. | _source not recorded_ |
| `archify-review` | Review Archify issues, PRs, or code through value, cost, and impact to support evidence-based maintenance decisions. | _source not recorded_ |
| `archify-tuning` | Improve Archify diagram accuracy, visual quality and complete authoring speed with fewer repairs. | _source not recorded_ |
| `ask-emil` | Ask which skill or flow fits your situation. | _source not recorded_ |
| `ask-sonner` | Guide to Sonner, the React toast library — install and wire up the Toaster, pick the right toast() call, promise and loading toasts, updating, dismissing and pe… | _source not recorded_ |
| `banner-design` | Design banners for social media, ads, website heroes, creative assets, and print. | _source not recorded_ |
| `better-accessibility` | Reviews and fixes keyboard and focus behavior, ARIA, accessible names, forms, screen-reader announcements, motion and zoom against WCAG 2.2. | _source not recorded_ |
| `better-colors` | Builds and checks color systems by generating palettes, naming semantic tokens, converting between formats and measuring contrast. | _source not recorded_ |
| `better-interface` | Reviews a screen, flow or whole interface across accessibility, layout, writing, typography, color, UI polish and motion, and returns one ranked report. | _source not recorded_ |
| `better-layout` | Sets grouping, alignment, reading order, responsive structure and room for translated text, so a layout holds up when it is resized, translated or mirrored. | _source not recorded_ |
| `better-motion` | Decides what should animate and builds it, with exact values for duration, easing, scale and distance and recipes for enters, exits, icon swaps, shared layout a… | _source not recorded_ |
| `better-typography` | Sets and reviews how text renders, from the type scale and spacing to font features, wrapping, truncation and punctuation. | _source not recorded_ |
| `better-ui` | Polishes surfaces and icons with exact values for border radius, optical alignment, shadows and icon states. | _source not recorded_ |
| `better-writing` | Writes and reviews interface copy, from labels and errors to empty states and confirmations, so it matches the product's voice and tells people what to do next. | _source not recorded_ |
| `brand` | Brand voice, visual identity, messaging frameworks, asset management, brand consistency. | _source not recorded_ |
| `break` | Renders a component you choose under every scenario that can reach it on a temporary page and stress tests it. | _source not recorded_ |
| `break-ui` | Try to break a piece of UI by feeding it worst-case data — long names, unbreakable emails, one-letter names, missing fields, huge counts, zero items, long label… | _source not recorded_ |
| `build-design` | Builds UI from a Figma file or a design image so it matches the design, using the project's existing tokens and components. | _source not recorded_ |
| `design` | Comprehensive design skill: brand identity, design tokens, UI styling, logo generation (55 styles, Gemini, Atlas Cloud, or MuAPI AI), corporate identity program… | _source not recorded_ |
| `design-system` | Token architecture, component specifications, and slide generation. | _source not recorded_ |
| `diagram-design` | Create branded architecture, architecture delta, IT current-state, flowchart, sequence, state machine, ER/data model, steps, timeline, git graph, swimlane, quad… | _source not recorded_ |
| `dimensional-drawing` | Make an Apple-style monochrome dimensional drawing of a UI component or physical product — title-block summary plus one dense drawing sheet with variable-based dimensions. | _source not recorded_ |
| `emil-design-eng` | Emil Kowalski's design-engineering philosophy for UI polish, component design, animation decisions, and the invisible details that make software feel great. | _source not recorded_ |
| `explain-interface` | Explains how a website, a visual effect or an animation was built, from a live URL or a screenshot. | _source not recorded_ |
| `figma-designer` | Design inside Figma the way this designer does: real variables, text styles, auto layout and components, on a fixed visual system (Tailwind type and radius scal… | _source not recorded_ |
| `frontend-design` | Design distinctive, production-grade frontend interfaces — mockups as HTML pages or working application pages. | [zencoderai/skills](https://github.com/zencoderai/skills) |
| `hallmark` | Design skill for websites and new pages that look designed, not generated. | _source not recorded_ |
| `huashu-design` | 花叔Design——用HTML做高保真原型、幻灯片、动画、可视化与专家评审。任何新设计100%先出三个方向初稿给用户选（指定风格/品牌也不豁免），选定后才执行。触发词：做原型、App原型、微信小程序、App Store宣传图/商店截图、PPT、幻灯片、动画、设计风格、评审、做个HTML页面、UI mockup、导出MP… | [alchaincyf](https://github.com/alchaincyf) |
| `impeccable` | Use to design, redesign, critique, audit, polish or animate a frontend: websites, landing pages, dashboards, app UI, components, native iOS/Android screens, or … | _source not recorded_ |
| `interface-review` | Reviews a branch, pull request or uncommitted change for the interface problems it introduced or regressed, across accessibility, layout, writing, typography, c… | _source not recorded_ |
| `landing-page-design` | Complete system for building high converting landing pages: intake questions, page structure, layout selection, conversion copywriting, SEO, plus strict visual … | [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) |
| `learn-taste` | Turn a session's design corrections into rules, with their why, in DESIGN.md, a project skill, or a lint check. | _source not recorded_ |
| `mobile-native` | Make a web app feel native on a phone — the small CSS and meta-tag fixes that separate "a website in a browser" from something that feels installed. | _source not recorded_ |
| `oil-ui` | UI/UX design skill for Claude Code, Cursor, Codex & AI coding agents: design, refine, and review frontend interfaces for websites, apps, dashboards, and compone… | [oil-oil](https://github.com/oil-oil) |
| `pick-ui-library` | Pick the library for a frontend task from a curated list — primitives, toasts, drawers, command menus, OTP, numbers, charts, virtualization, drag and drop, state, styling. | _source not recorded_ |
| `prototype` | Build multiple genuinely different versions of a UI piece you describe, rendered behind a visual picker so you can flip through them live and promote the one th… | _source not recorded_ |
| `slides` | Create strategic HTML presentations with Chart.js, design tokens, responsive layouts, copywriting formulas, and contextual slide strategies. | _source not recorded_ |
| `stageshow` | Build faux product UI that looks like a real product, as a still illustration or an animated demo with a cursor. | Benji Taylor |
| `state-machine` | Renders every state of a component you choose on a throwaway page, with mock data and a switcher, so you can work on each state. | _source not recorded_ |
| `ui-styling` | Create beautiful, accessible user interfaces with shadcn/ui components (built on Radix UI + Tailwind), Tailwind CSS utility-first styling, and canvas-based visual designs. | _source not recorded_ |
| `ui-ux-pro-max` | UI/UX design intelligence for web, mobile, and desktop. | [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) |
| `variant` | Builds multiple variants of a component you're working on and helps you iterate and pick one. | _source not recorded_ |

## 📣 Social media, reels & growth

| Skill | What it does | Source |
|---|---|---|
| `ab-hook-tester` | Generates two genuinely distinct hook variants for the same reel so you can post-test which opening actually wins. | _source not recorded_ |
| `analytics-readout` | Reads your reel insights and explains in plain English what to make more of and what to stop — no jargon. | _source not recorded_ |
| `audience-personas` | Build evidence-led social audience personas from customer interviews, comments, reviews, or CRM notes. | _source not recorded_ |
| `b-roll-shot-list` | Turns a script into a shoot-ready shot list — every clip, angle and visual you need to film, in order. | _source not recorded_ |
| `best-time-scheduler` | Recommends the posting times and weekly cadence that fit your audience's actual activity windows. | _source not recorded_ |
| `bio-profile-optimizer` | Rewrites your bio, name field and pinned-reel order to convert profile visits into follows and clicks. | _source not recorded_ |
| `campaign-brief` | Use when a social campaign needs a decision-ready brief before anyone writes posts, books creators, or spends budget. | _source not recorded_ |
| `caption-and-hashtags` | Write the caption, hashtag set, and first comment for a reel or post. | _source not recorded_ |
| `carousel-builder` | Turns one idea into a swipeable carousel — slide-by-slide copy, a slide 1 that stops the scroll, and a last slide worth saving. | _source not recorded_ |
| `collab-outreach` | Drafts personalized pitches to creators and brands for collab reels, shoutouts and partnerships. | _source not recorded_ |
| `comment-mining` | Reads your comments and DMs to surface the questions, objections and exact phrases your audience uses — and turns them into content ideas. | _source not recorded_ |
| `comment-responder` | Turn every comment into a lead on autopilot. | _source not recorded_ |
| `community-engagement-plan` | Use when a team needs a deliberate, human-led plan for participating in comments, communities, or audience conversations around an approved topic. | _source not recorded_ |
| `competitor-positioning` | Use when you need to compare supplied competitor messaging with your approved product facts and find a credible point of difference. | _source not recorded_ |
| `competitor-teardown` | Reverse-engineers a rival account's best posts into the patterns, hooks, and posting cadence actually driving their growth. | _source not recorded_ |
| `content-audit` | Reviews your last 30 posts to find what is worth doubling down on, what is dead weight, and the gaps to fill. | _source not recorded_ |
| `content-calendar` | Turn a batch of ideas (or your content pillars) into a 2-week reel posting calendar with hooks, formats, and a daily plan. | _source not recorded_ |
| `content-factory` | The whole setup in one command — run the entire reel factory end to end. | _source not recorded_ |
| `content-pillar-builder` | Defines the 3-5 themes your account posts against, so every reel ladders up to a clear position. | _source not recorded_ |
| `content-repurposer` | Turn one long-form source (blog post, podcast, YouTube video, webinar, transcript) into a batch of short-form reel ideas and scripts. | _source not recorded_ |
| `content-research` | Turn Claude into a content research machine for any niche. | _source not recorded_ |
| `cover-thumbnail-brief` | Writes the cover-frame text and visual brief that makes your reel stop the scroll on the grid and in Explore. | _source not recorded_ |
| `creator-outreach` | Use when a specific creator has been selected and you need a concise, personal, permission-respecting first contact about a relevant collaboration. | _source not recorded_ |
| `cross-platform-distribution` | Use when an approved campaign, launch, research finding, or asset needs a deliberate plan across several social channels. | _source not recorded_ |
| `cross-platform-reformatter` | Reshapes one Instagram reel into a TikTok and a YouTube Short — adjusting hook, length and captions per platform. | _source not recorded_ |
| `cta-writer` | Writes the end-of-reel call to action that drives the exact next step — follow, DM a keyword, save, or click. | _source not recorded_ |
| `dm-script-writer` | Writes the DM flow that turns an inbound comment or lead-magnet request into a booked call or a sale. | _source not recorded_ |
| `going-viral` | The strategy layer for making short-form video actually go viral — pick the goal, manufacture the emotion that drives it, then build the hook + funnel around it. | _source not recorded_ |
| `hashtag-keyword-research` | Builds searchable, niche-fit hashtag and keyword sets so your reels surface in Explore and in search. | _source not recorded_ |
| `hook-mining` | Mine a CSV of REAL top-performing hooks and generate alternatives that keep what made them work: hold the storytelling psychology and structure fixed, hot-swap … | _source not recorded_ |
| `influencer-partnerships` | Use when you need to decide whether a creator partnership is appropriate and prepare a truthful, mutually useful collaboration brief. | _source not recorded_ |
| `instagram-ads` | One-stop command for Instagram and paid-ad work. | _source not recorded_ |
| `launch-retrospective` | Use after a social launch, campaign, creator collaboration, or distribution test has enough evidence to decide what should be repeated, changed, or stopped. | _source not recorded_ |
| `linkedin-thought-leadership` | Use when a founder, operator, or subject-matter expert needs a credible LinkedIn point of view based on work they can genuinely explain. | _source not recorded_ |
| `on-screen-text-writer` | Writes the tight caption-style overlays that keep silent viewers watching to the end. | _source not recorded_ |
| `paid-social-brief` | Use when an approved social campaign needs a media-ready brief for paid distribution, creative testing, and measurement. | _source not recorded_ |
| `positioning-audit` | Audit a brand's social positioning from its profile, offer, customer proof, and competitor material. | _source not recorded_ |
| `profile-conversion-audit` | Use when an owned social profile needs an evidence-based audit of whether the right visitor can understand the account, trust it, and take the next approved step. | _source not recorded_ |
| `reel-analyzer` | Feed Claude any viral reel (a link or a file) and it studies the whole thing — frame by frame plus the transcript — then breaks down exactly why it works: the h… | _source not recorded_ |
| `reel-builder` | Turn a teardown (or a rough idea) into a finished, ready-to-shoot reel. | _source not recorded_ |
| `reel-scripter` | Turn an idea or hook into a full 30-45 second reel script — hook, value beats, payoff, and CTA, with on-screen text. | _source not recorded_ |
| `series-planner` | Designs a recurring, named reel series — a repeatable format viewers come back for and follow so they do not miss. | _source not recorded_ |
| `social-analytics-report` | Use when you need to turn supplied social performance data into a decision about what to keep, test, change, or stop. | _source not recorded_ |
| `social-listening` | Use when you need to turn a supplied set of comments, DMs, reviews, community posts, or call notes into an evidence-backed picture of what people ask, resist, and repeat. | _source not recorded_ |
| `social-proof-mining` | Use when you need to locate and prepare already-approved customer evidence for a social campaign, profile, post, or sales-adjacent explanation. | _source not recorded_ |
| `story-sequencer` | Plans a multi-frame Instagram Story arc with polls, questions and a clear tap-through to your reel or link. | _source not recorded_ |
| `trend-spotter` | Scans what is breaking in your niche right now — formats, sounds, angles — and tells you which trends actually fit your brand, and which to sit out. | _source not recorded_ |
| `ugc-creator-brief` | Writes a clear brief for a creator or freelancer to film a reel for you — hook, beats, dos and don'ts. | _source not recorded_ |
| `utm-campaign-plan` | Use when a campaign needs a consistent, approved way to label links so the team can distinguish sources and make later reporting possible. | _source not recorded_ |
| `viral-carousel` | Finds the carousels that actually went viral in your niche, fetches every slide, breaks down why each one worked, and builds your own carousel on that proven st… | _source not recorded_ |
| `viral-hook-writer` | Write scroll-stopping hooks for a short-form video (the first 1-3 seconds). | _source not recorded_ |
| `x-thread-strategy` | Use when a real lesson, analysis, launch explanation, or resource needs a structured X thread rather than a single post. | _source not recorded_ |

---

<div align="center"><sub>Curated by <a href="https://github.com/pnagasaisamith">@pnagasaisamith</a>. Descriptions are short excerpts from each skill's own SKILL.md. ⭐ if it saved you a search.</sub></div>
