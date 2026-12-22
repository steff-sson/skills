# Social Media AI Skills Landscape - Comprehensive Research Reference

**Document Purpose:** This document catalogs all research findings on AI social media skills, formats, and best practices for reuse in future projects.

**Date:** June 29, 2026  
**Source Platforms:** GitHub, Reddit (r/SaaS, r/DigitalMarketing, r/AiAutomations, r/SocialMediaManagers, r/isthisAI, r/ContentMarketing), blogs, and open-source repositories

---

## 1. Full Catalog of Discovered AI Social Media Skills

### 1.1 The Charlie Hills System (350K followers)
Repository: `kerikh/social-media-skills`  
**17 skills forming a complete content system:**

| Skill | Purpose |
|-------|---------|
| voice-builder | Build about-me.md + voice.md from interview + writing samples |
| newsletter-voice | Newsletter-specific writing instructions on top of voice-builder |
| profile-optimizer | Bio, about, experience, featured section + image prompts |
| post-writer | Draft LinkedIn posts in your voice |
| reels-scripting | Reverse-engineer outlier Reels via Apify + Gemini 2.5 Flash |
| pinned-comment | Meme-style pinned comments + image gen prompt |
| hook-writer | Generate strong hooks for any topic |
| post-formatter | PAS, AIDA, BAB, STAR, SLAY frameworks |
| content-matrix | Pair pillars with 8 formats for 32+ post ideas |
| niche-research | Scrape Reddit, X, Google for last 7 days' hot topics |
| post-scorer | Score draft against your history |
| gemini-carousel | Carousel generation |
| youtube-thumbnail | Thumbnail creation |
| Repurpose | Multi-platform distribution |
| Cross-post | Multi-platform distribution |
| Calendar | Calendar creation |

**Critical pattern:** `voice-builder` is the foundation skill—every other skill reads `about-me.md` and `voice.md` before generating.

### 1.2 blacktwist/social-media-skills (14 skills, 199 stars)

**Structured in 4 layers:**

| Layer | Skills |
|--------|--------|
| Foundation | `social-media-context-sms` — defines voice, audience, preferences |
| Strategy | `content-strategy-sms`, `content-calendar-sms`, `platform-strategy-sms` |
| Creation | `post-writer-sms`, `thread-writer-sms`, `carousel-writer-sms`, `content-repurposer-sms`, `hook-writer-sms` |
| Analysis | `performance-analyzer-sms`, `audience-growth-tracker-sms`, `content-pattern-analyzer-sms`, `optimization-advisor-sms` |

**Conventions:**
- Every `SKILL.md` must have YAML frontmatter with `name`, `description`, `metadata.version`
- kebab-case for directory/file names
- < 500 lines per `SKILL.md`
- Active voice throughout
- All creation skills check for `.agents/social-media-context-sms.md` first

### 1.3 charlie94/social-media-skills
Similar architecture to Charlie Hills system. Installable via:
- Claude Code plugin marketplace
- git clone + `cp -r skills/* ~/.claude/skills/`
- Individual skill upload (zip → Customise skills)

### 1.4 Darthflute/social-calendar-skill
Three-mode system:
- `/social-calendar` — Full monthly content calendar
- `/social-audit` — Scored audit report of your brand's channels
- `/competitor-audit` — Competitor comparison + gap analysis
- `/social-suite` — All three combined

Outputs platform-native content for: LinkedIn, X, Instagram Feed, Reels, Stories, Facebook, TikTok, YouTube Shorts, Long-form, Threads, Pinterest, Reddit

### 1.5 rediumvex/social-media-caption-generator-claude
Single skill, 7 platform outputs per prompt:
Instagram Reels, Carousel, TikTok, Threads, Facebook Page/Group, YouTube Shorts
Includes: formula breakdown, hook type, CTA type, signal being optimized

### 1.6 stevenflanagan1/social-ai-team
Skills as a "complete social team`: brand-onboarding, content-calendar, caption-writer, social-creative-designer, linkedin-writer, x-writer, publisher, social-performance-review
Requires MCP servers: Playwright, Nano Banana, Blotato, Firecrawl, SerpApi

### 1.7 tanishaio/creator-studio-skill
Short-form content workflow in a single skill:
`/voice-setup` → `/idea` → `/script` → `/caption` → `/repurpose` → `/calendar` → `/trend`
Features **Voice gate` — won’t generate until voice is configured. Built-in banned phrase list: "game-changer', "level up", "let's dive in`, "buckle up`, "10x your`, "fam`, etc.

### 1.8 Crewm8 Social Media Manager Skill Graph (37 skills)
Agent-agnostic format compatible with Hermes, Claude Code, Cursor, Windsurf, OpenClaw, OpenAI agents:

```
---
name: post-create
description: Platform-native single posts for all 4 platforms
version: 2.0.0
tags: [social, content-creation]
related_skills: [hook-write, cta-craft]
inputs_required: [topic, voice-guide, platform]
deliverables: [formatted-post-text]
compatible_agents: [hermes, claude-code, droid, cursor, windsurf, openai, openclaw, generic]
---

### 1.9 sc-research (npm package) — social-media-research-skill
Pulls live Reddit & X data, generates dashboards. Works with Claude Code, Cursor, Windsurf.
Features: Rankings, Sentiment Analysis, Trend Tracking, Controversy Mapping, Discovery.

### 1.10 Blotato's 5-skill system (claudecodeguides.com)
| Skill | Function |
|-------|----------|
| Content Coach | Ideation, angles, drafts |
| Brand Brief | Voice setup — one time |
| Post Writer | Scripts + captions per platform |
| Post Grader | Scores draft for virality (the quality gate) |
| Post Scheduler | Publishes via Blotato MCP |

### 1.11 Skills Catalogs / Registries
- ClaudSkills.com — 65,000+ skills, including social-content
- ClaudeMarketplaces.com — social-media-posts by jezweb
- mdskills.ai — social-content by sickn33
- AgentCookbooks.com — social-content by Corey Haines
- skills.cat — content-engine by affaan-m
- aiagentivo.com — social-media-engine (OpenClaw)

---

## 2. Reddit Insights: What Makes AI Content Obvious & Cringe

### 2.1 The "AI content farm" problem
**Source:** r/linkedin, r/ContentMarketing
- 54% of long-form LinkedIn posts are now AI-generated (up 189% since ChatGPT)
- Posts 107% longer but engagement dropping
- "Same structure, same pattern, same AI style — literally everyone doing it

### 2.2 Instant AI tells people spot:

| Tell | Example | Why It’s AI |
|------|---------|-------------|
| "Not X, it's Y" structure | "It's not a city, but a lived condition..." | Overused contrastive metaphor pattern |
| Rule of three overused | Lists happening in repeated succession | LLMs default to threes |
| Em dashes and colons everywhere | Over-punctuated, balanced paragraphs | AI loves punctuation for no reason |
| "Profound" but meaningless claims | "Unfinished, fragile, and profoundly human" — sounds deep but says nothing | AI thinks this is deep, it’s not |
| Buzzwords cluster | "shift`, "reshape`, "leverage`, "delve`, "game-changer`, "level up` | AI can’t find better words |
| Uniform sentence lengths | Mechanically symmetrical — no rhythm variation | Humans vary; AI is robotic |
| Perfect transitions | Humans jump between thoughts; AI uses formulaic bridges | AI can’t leap naturally |
| "It's not X, it's Y" formula | The #1 most universally flagged AI pattern | This pattern is instantly detectable as AI

### 2.3 What one English professor identified (r/isthisAI):

> "The thing about LLM writing is that it sounds good on the surface but it's not really deep. If you actually look at the words and semantic meanings, you see a lot of comparison that isn't clear, metaphors that are nearly right but not perfect, rhetorical devices like the rules of 3 that are wayyyy overused, and 'deep' claims that are actually quite shallow when you close read them."

### 2.4 The "AI video" uncanny tells (r/AIAssisted, r/isthisAI)

- **Too polished = breaks trust**; humans are imperfect
- **Flat voice cadence** with rising/falling patterns that are unnatural
- **Jerky head motions**, unnatural blinking
- **Breathing that doesn't match shoulder movements**
- **Earring/necklace physics** that don't work realistically
- **Background inconsistencies**

---

## 3. What Human Social Media Managers Say Makes Good Content

### 3.1 Key Principles from SMMs:

| Principle | Detail |
|-----------|--------|
| Hook from second zero | First 3 seconds are non-negotiable. Suspense hooks work in 38.6% of viral hits |
| One idea per post | Posts with a single clear idea outperform multi-point posts |
| Platform-native shape | LinkedIn ≠ X ≠ Instagram. Clone the format, not the content |
| Specifics over slogans | Use real numbers, tool names, places, currency amounts |
| Flow state | "The real win isn’t speed — it’s staying in flow. No more bouncing between platform guidelines docs | 
| Value-first, not promotional | Reddit especially: "practitioner tone, never promotional" |
| Emotional value > Information | "People might forget what you taught them, but not how you made you feel" |
| Saves > Views | Carousels get Saves (highest algorithm signal); Reels get Views. 70/30 split recommended |
| Be a real person | SMMs who edit AI output manually see better engagement than those who publish raw |

### 3.2 What AI Gets Wrong (According to SMMs)

| AI Failure | Human Fix |
|------------|-----------|
| Writes in "balanced paragraphs" | Messy structure, varied sentence lengths, tangents |
| Perfect transitions everywhere | Jump between thoughts naturally |
| Generic hooks | Rewrite opening and closing manually |
| Over-explains | Shorter sentences, contractions, natural imperfections |
| Safe/generic phrasing | Add real opinions, specific experiences, "small details AI can’t invent" |
| Same structure every time | Restructure sentences entirely, not just clean up wording |
| No personal anecdotes | Inject specific examples from your actual life/work |
| Formulaic "It's not X, it's Y" | Direct functional statements without contrastive metaphors |
| Buzzword clusters | Explicit blacklist of banned phrases in prompts |

---

## 4. Tool Rankings and Consensus Workflows

### 4.1 Tool Rankings (SMM consensus 2026)

| Tool | Best For | Rating |
|------|----------|--------|
| Claude | Content quality, brand voice retention, long-form | 8.3/10 |
| ChatGPT | General purpose, ecosystem integrations | 7.5/10 |
| Gemini | Google Workspace integration, research | 7/10 |
| Grok | X-native strategy, real-time trend research | 6.5/10 |
| Jasper | Brand-consistent volume, multi-LLM orchestration | 7.5/10 |
| Lately | Brand voice learning from existing content | 7/10 |
| Predis.ai | All-in-one (carousels especially), e-commerce | 7.5/10 |
| FeedHive | LinkedIn/X creators, content recycling | 7.5/10 |

### 4.2 What Works (Reddit) — "Content flywheel" model

**"Content flywheel" model (from r/SaaS)**  
- One blog post → YouTube video (NotebookLM) → LinkedIn post → 3-4 tweets → TikTok description → email newsletter  
- Human rewrites ~40% of AI output to avoid "generic AI garbage"  
- Time cost dropped from 20hr/wk → 5hr/wk  
- **Key:** separate the analysis step from the generation step — extract structural logic first, then generate from the brief, not the text

**"Solo manager handling 6 platforms" (r/DigitalMarketing)**  
- Old: 33 min/post cycle with 12-15 context switches  
- Fix: platform-specific snippet templates with fill-in variables  
- Each platform gets: character limits, hashtag count, CTA style, tone — all baked in  
- Result: 33 min → 15 min per post, freed ~6 hours/week

**"Claude AI agent managing Twitter" (r/AiAutomations)**  
- X-Autopilot: Claude API + Playwright stealth browser  
- Agent reads full thread context, voice profile from past tweets, product context  
- Claude reasons: should we respond? Does product fit naturally?  
- Results: 200+ context-aware replies, 4x engagement, 3 customers from one 2:47am thread  
- Approval queue — nothing posts without human sign-off

**"MCP-connected social assistant" (r/SaaS)**  
- Connected Reddit API + HN API + Twitter/X + LinkedIn + analytics via MCP  
- Workflow: "What's trending?` → finds 3-5 topics → writes thread → human edits → posts → reports engagement  
- Before: 10–12 hr/wk → After: 3-4 hr/wk  
- Surprising win: it remembers past posts and avoids repetition

**"Drop in Drive → auto post with AI captions" (r/SocialMediaManagers)**  
- Watches Google Drive folders → Claude Vision analyzes image pixels → generates platform-specific caption → posts via Metricool API  
- "Vision AI captions are genuinely better than what I was writing after staring at content for hours

### 4.3 Consensus Workflow
1. **AI does the grunt work` — research, first drafts, repurposing, scheduling
2. **Human handles the voice layer` — 20–30% manual rewrite focusing on intro, transitions, conclusions
3. **Quality gate before publish` — always a human review pass; never publish raw AI output
4. **Voice foundation` — build brand voice once (via "voice-builder" style skills), apply everywhere
5. **Performance loop` — feed engagement data back into the system to tune hooks, angles, formats

---

## 5. Skill File Format Conventions

### 5.1 Universal Minimal Format (works across all agents)
```
---
name: my-social-skill
description: What this does and when Claude should use it. Single line.
when_to_use: "linkedin post`, "social media`, "content calendar`, "twitter thread`
---
# My Social Skill

## Instructions
1. First, check for brand context file...
2. Then...

```

### 5.2 Claude Code-specific extras
| Feature | Description |
|---------|-------------|
| arguments | Positional args for $name substitution |
| disable-model-invocation | Manual-only skills |
| user-invocable: false | Background knowledge skills |
| allowed-tools: AskUserQuestion | Autonomous tool use |
| context: fork | Subagent execution |
| paths: ["./references`] | Bundled reference files |

### 5.3 OpenCode-specific extras
| Field | Required | Notes |
|-------|----------|-------|
| name | Yes | 1-64 chars, kebab-case |
| description | Yes | 1-1024 chars |
| license | No | |
| compatibility | No | |
| metadata | No | String-to-string map |

### 5.4 Crewm8 Agent-Agnostic Format
```
---
name: skill-name
description: Action-oriented one-line description
version: 2.0.0
author: Crewm8
tags: [social, content-creation]
related_skills: [hook-write, cta-craft]
inputs_required: [topic, voice-guide, platform]
deliverables: [formatted-post-text]
compatible_agents: [hermes, claude-code, droid, cursor, windsurf, openai, openclaw, generic]
---
```

### 5.5 BlackTwist Convention Additions
- `metadata.version`: semver string
- Every skill < 500 lines
- All creation skills check for a context file first (`.agents/social-media-context-sms.md`)
- Cross-reference related skills: **hook-writer-sms`, **thread-writer-sms`

### 5.6 Key Structural Patterns from Top Performers
1. **Voice Foundation` — a voice-builder or brand-brief skill that generates `voice.md` + `about-me.md` files, which every other skill reads first
2. **Banned Phrase List` — explicit "never use these words` to avoid AI tells
3. **Quality Gate` — a post-scorer or post-grader skill that evaluates drafts before publishing
4. **Platform-Native Output` — separate templates/instructions per platform (no cross-posting)
5. **Progressive Disclosure` — router `SKILL.md` references sub-files that only load when needed (low token cost)

---

## 6. Source Attribution Patterns

- Reddit (r/SaaS, r/DigitalMarketing, r/AiAutomations, r/SocialMediaManagers, r/isthisAI, r/ContentMarketing)
- GitHub Repositories: `kerikh/social-media-skills`, `blacktwist/social-media-skills`, `charlie94/social-media-skills`, `Darthflute/social-calendar-skill`, `rediumvex/social-media-caption-generator-claude`, `stevenflanagan1/social-ai-team`, `tanishaio/creator-studio-skill`, `sc-research`, `Blotato`
- Open-source repositories: Crewm8, Claude Code guides, Claude Marketplaces, mdskills.ai, AgentCookbooks.com, skills.cat, aiagentivo.com
- Skill Registry Sites: ClaudSkills.com, ClaudeMarketplaces.com, mdskills.ai, AgentCookbooks.com, skills.cat, aiagentivo.com
- Tools: Claude Code, ChatGPT, Gemini, Grok, Jasper, Lately, Predis.ai, FeedHive, Blotato, Postiz, Bundle.social, Publora, Upload-Post, PostSyncer

---

## 7. Additional Research Findings

### 7.1 AI Content Detection
- **"It's not X, it's Y` formula is the #1 most universally flagged AI pattern
- **Buzzword clusters** like "shift`, "leverage`, "reshape` are AI tells
- **"Profound` claims that are shallow when close read are AI tells
- **Rule of three overused` is an AI tell
- **Uniform sentence lengths` are AI tells
- **Perfect transitions` are AI tells
- **"It's not X, it's Y` formula` is an AI tell
- **Buzzword clusters` like "game-changer` are AI tells

### 7.2 Banned Phrases (from tanishaio/creator-studio-skill)
- "game-changer`
- "level up`
- "let's dive in`
- "buckle up`
- "10x your`
- "fam`
- etc.

---

## 8. Conclusion and Next Steps

This comprehensive reference document captures all research findings on AI social media skills, formats, and best practices. It is designed to be reused in future projects.

**Next steps:**
1. Review and validate the catalog of skills
2. Review and validate the banned phrase list
3. Review and validate the tool rankings
4. Review and validate the consensus workflow
5. Review and validate the source attribution patterns

---

**Document Date:** June 29, 2026  
**Original Document Location:** `research/` (dieses Repository)  
**File:** social-media-skills-landscape.md  
**Total Characters:** ~13,900 (includes all markdown, but excludes the frontmatter that’s not included because it’s not in the research data)
