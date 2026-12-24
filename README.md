# LinkedIn Funnel

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python: 3.10+](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)
[![Skills: 50](https://img.shields.io/badge/Agent_Skills-50-emerald.svg)](skills/README.md)
[![Agents: Codex · Claude · Antigravity](https://img.shields.io/badge/Agents-Codex%20%7C%20Claude%20%7C%20Antigravity-purple.svg)](AGENTS.md)
[![CI](https://github.com/Aditya-chouhan/linkedin-funnel/actions/workflows/ci.yml/badge.svg)](https://github.com/Aditya-chouhan/linkedin-funnel/actions)

**The full-funnel LinkedIn growth and B2B pipeline engineering system.**

Turn deep technical expertise into high-converting content, qualify inbound engagement with calibrated ICP rubrics, and drive qualified sales pipeline through consultative DM conversion.

Created by **[Aditya Chouhan](https://github.com/Aditya-chouhan)**.

---

## The Full-Funnel Architecture

Traditional LinkedIn growth creates empty impressions. This system treats your LinkedIn presence as an engineered B2B pipeline:

```mermaid
flowchart TD
    subgraph TOFU["1. TOFU · Create Attention"]
        A[Operator Experience & Proof] --> B[Weekly Core Thesis]
        B --> C[Long-Form Video Breakdown]
        C --> D[Multi-Channel Content Waterfall]
        D --> D1[Native LinkedIn Posts & Carousels]
        D --> D2[Technical Essays & Newsletters]
        D --> D3[Architectural Flowcharts & 3D Dioramas]
    end

    subgraph MOFU["2. MOFU · Social Signal & Inbound Capture"]
        D1 --> E[Profile Viewers & Post Engagers]
        D1 --> F["Comment KEYWORD" Lead Magnet Requests]
        E --> G[Engagement Watcher Queue]
        F --> H[Automated Asset Delivery Loop]
    end

    subgraph QUAL["3. 2D ICP Qualification Engine"]
        G --> I{Two-Dimensional ICP Scoring}
        H --> I
        I -->|Company Fit >= 70 & Person Fit >= 70| J[Qualified Account]
        I -->|Score 40-69| K[Review Required]
        I -->|Disqualified / Non-ICP| L[Archive / Nurture]
    end

    subgraph BOFU["4. BOFU · Consultative DM Conversion"]
        J --> M[Consultative Problem Discovery]
        M --> N[Tailored Architecture Solution]
        N --> O[Qualified Sales Pipeline & Demo Call]
    end

    style TOFU fill:#1f1e1d,stroke:#3d3834,stroke-width:1px,color:#f4ede4
    style MOFU fill:#1f1e1d,stroke:#3d3834,stroke-width:1px,color:#f4ede4
    style QUAL fill:#1f1e1d,stroke:#3d3834,stroke-width:1px,color:#f4ede4
    style BOFU fill:#1f1e1d,stroke:#3d3834,stroke-width:1px,color:#f4ede4
    style J fill:#d97757,stroke:#c97356,color:#ffffff
    style L fill:#4a4642,stroke:#6e6259,color:#ffffff
    style K fill:#c97356,stroke:#b85d3d,color:#ffffff
```

---

## What Is Included

| Component | What it gives you | Reference |
|---|---|---|
| **50 Agent Skills** | Modular, drop-in instructions for research, copywriting, 3D dioramas, video editing, qualification, and outreach. | [Browse all 50 skills](skills/README.md) |
| **The Content Waterfall** | Turn 1 core technical thesis a week into 10+ high-leverage assets across LinkedIn, X, and newsletters. | [Waterfall guide](guides/content-waterfall.md) |
| **Personal-Brand Second Brain** | Store your positioning, audience insights, proven receipts, tone, and visual brand rules in Git. | [Context architecture](context/README.md) |
| **2D ICP Qualification Engine** | Score company and persona fit separately, with a rubric worksheet and a JSON output schema. | [Qualification guide](guides/qualification.md) |
| **Deterministic CLI Suite** | Python CLI tools to score leads (`qualify.py`), generate weekly plans, draft posts, and verify the repository. | [`scripts/`](scripts/) |
| **Worked ABM Example** | Three short posts for billing and monetization buyers at one fictional account, with who each targets and why. | [ABM post set](examples/abm-billing/README.md) |
| **Consultative DM Framework** | Non-salesy conversation scripts to deliver assets, identify bottlenecks, and book calls. | [DM conversion](guides/dm-conversion.md) |
| **Visual Architecture System** | Editable Excalidraw maps and system animations, plus a starter for 3D Three.js dioramas in [`skills/diorama-3d`](skills/diorama-3d/SKILL.md). | [`assets/`](assets/) |
| **Automated Tests** | Unit tests for skill frontmatters, JSON files, asset hashes, the CLI and scoring logic. | [`tests/`](tests/) |

---

## The Visual Maps

### 1. The Content Waterfall System
[![The Content Waterfall](assets/content-waterfall.gif)](guides/content-waterfall.md)
*Transform 1 idea per week into a long video, technical newsletter, system map, carousels, and tactical posts.*
- [High-Resolution Still](assets/content-waterfall@2x.png)
- [Editable Excalidraw Source](assets/content-waterfall.excalidraw)
- [Full Waterfall Guide](guides/content-waterfall.md)

### 2. The Comprehensive Funnel Map
[![LinkedIn Funnel](assets/linkedin-funnel.png)](guides/sources.md)
*The complete blueprint from top-of-funnel reach to bottom-of-funnel pipeline conversion.*
- [Animated Workflow Walkthrough](assets/linkedin-funnel.gif)
- [Editable Excalidraw Blueprint](assets/linkedin-funnel.excalidraw)

---

## The 50 Agent Skills Library

All skills live in the **[`skills/`](skills/)** directory and are automatically discovered by **OpenAI Codex**, **Claude Code**, and **Google Antigravity** via `.agents/skills` and `.claude/skills`.

### 1. Context & Second Brain (4 Skills)
- [`capture-context`](skills/capture-context/SKILL.md) — Extract structured author context from interview notes, calls, and transcripts.
- [`voice-calibration`](skills/voice-calibration/SKILL.md) — Calibrate your writing voice from past samples without generic AI phrasing.
- [`setup-workspace`](skills/setup-workspace/SKILL.md) — Initialize brand preferences, local configurations, and Notion databases.
- [`qmd`](skills/qmd/SKILL.md) — Search and retrieve context with repo-scoped search.

### 2. Content Strategy & Copywriting (10 Skills)
- [`content-strategy`](skills/content-strategy/SKILL.md) — Define pillars, sub-arguments, and funnel jobs from audience and offer.
- [`linkedin-copywriter`](skills/linkedin-copywriter/SKILL.md) — Draft high-impact LinkedIn posts grounded in verified proof.
- [`linkedin-hook-writer`](skills/linkedin-hook-writer/SKILL.md) — Craft mobile-optimized opening hooks with strict character limits.
- [`lead-magnet-creator`](skills/lead-magnet-creator/SKILL.md) — Build actionable lead magnets with worked examples and clear payoffs.
- [`long-form`](skills/long-form/SKILL.md) — Write structured, argument-driven technical essays.
- [`newsletter-writer`](skills/newsletter-writer/SKILL.md) — Author high-signal email newsletters around one central thesis.
- [`repurpose-content`](skills/repurpose-content/SKILL.md) — Deconstruct long-form recordings into multi-format assets.
- [`researcher`](skills/researcher/SKILL.md) — Conduct primary source-backed B2B industry research.
- [`week-posts`](skills/week-posts/SKILL.md) — Plan and draft an entire week of cohesive content.
- [`x-copywriter`](skills/x-copywriter/SKILL.md) — Produce punchy, evidence-based X posts and threads.

### 3. Visuals & System Architecture (5 Skills)
- [`flowchart`](skills/flowchart/SKILL.md) — Create clean, editable architectural maps and funnels in Excalidraw.
- [`diorama-3d`](skills/diorama-3d/SKILL.md) — Build 3D Three.js dioramas representing systems as interactive places.
- [`graphics-designer`](skills/graphics-designer/SKILL.md) — Design clean editorial carousels and banners adhering to brand tokens.
- [`brand-system`](skills/brand-system/SKILL.md) — Establish visual design tokens, typography, and color palettes.
- [`brand-review`](skills/brand-review/SKILL.md) — Review visual layouts for clarity, contrast, and hierarchy.

### 4. Video & Media Engineering (7 Skills)
- [`youtube-script`](skills/youtube-script/SKILL.md) — Script engaging long-form technical breakdowns with strong demo beats.
- [`youtube-thumbnail`](skills/youtube-thumbnail/SKILL.md) — Design legible, high-CTR YouTube thumbnails matching video promises.
- [`youtube-description`](skills/youtube-description/SKILL.md) — Generate SEO chapters, timestamps, and resource links.
- [`youtube-publisher`](skills/youtube-publisher/SKILL.md) — Manage metadata and uploads for YouTube videos.
- [`launch-video`](skills/launch-video/SKILL.md) — Build narrative product launch videos from beat scripts.
- [`video-use`](skills/video-use/SKILL.md) — Edit videos via source-preserving transcripts and timelines.
- [`video-editor`](skills/video-editor/SKILL.md) — Produce publish-ready talking head edits with captions and -14 LUFS audio.

### 5. Content Waterfall Orchestration (12 Skills)
- [`content-waterfall`](skills/content-waterfall/SKILL.md) — Master orchestrator: turn 1 idea into a weekly multi-platform engine.
- [`youtube-video-research`](skills/youtube-video-research/SKILL.md) — Validate niche demand and cross-niche packaging before recording.
- [`youtube-title-outlier-packaging`](skills/youtube-title-outlier-packaging/SKILL.md) — Benchmark proven packaging structures for A/B titles.
- [`youtube-thumbnail-outlier-research`](skills/youtube-thumbnail-outlier-research/SKILL.md) — Research visual thumbnail outliers in your niche.
- [`x-article-writer`](skills/x-article-writer/SKILL.md) — Write deep-dive native technical articles for X.
- [`linkedin-article-adapter`](skills/linkedin-article-adapter/SKILL.md) — Port long-form articles into native LinkedIn formats.
- [`x-planner`](skills/x-planner/SKILL.md) — Plan and sequence X content slates across 3 strategic lanes.
- [`talking-head-video-cut`](skills/talking-head-video-cut/SKILL.md) — Precision cut pauses and false starts from raw footage.
- [`longform-edit`](skills/longform-edit/SKILL.md) — Combine animated intros with polished screen walkthroughs.
- [`lead-magnet-delivery`](skills/lead-magnet-delivery/SKILL.md) — Automated comment-to-DM delivery loops.
- [`linkedin-unibox-reply`](skills/linkedin-unibox-reply/SKILL.md) — Draft high-converting consultative DM replies.
- [`x-research`](skills/x-research/SKILL.md) — Extract viral niche topics and discussions from X.

### 6. Social Listening & Smart Engagement (2 Skills)
- [`linkedin-engage`](skills/linkedin-engage/SKILL.md) — Queue insightful comments on watchlist creator posts with real receipts.
- [`x-engage`](skills/x-engage/SKILL.md) — High-signal replies on targeted industry threads.

### 7. Advanced Motion & Shorts (6 Skills)
- [`manim-video`](skills/manim-video/SKILL.md) — Create mathematical and algorithmic animations in Manim.
- [`shorts-cut`](skills/shorts-cut/SKILL.md) — Cut vertical video takes with exact word boundary preservation.
- [`shorts-motion`](skills/shorts-motion/SKILL.md) — Add cue-aligned motion graphics to short-form clips.
- [`shorts-audio`](skills/shorts-audio/SKILL.md) — Professional noise suppression and audio leveling.
- [`shorts-edit`](skills/shorts-edit/SKILL.md) — Assemble complete short-form videos with captions and graphics.
- [`shorts-qa`](skills/shorts-qa/SKILL.md) — Verify frame pacing, caption alignment, and audio levels.

### 8. Claude & Model Context Protocol (MCP) Orchestration (4 Skills)
- [`claude-linkedin-marketing`](skills/claude-linkedin-marketing/SKILL.md) — Orchestrate Claude-native content delivery, signal capture, and conversion.
- [`claude-quickstart`](skills/claude-quickstart/SKILL.md) — Connect LinkedIn Funnel to Claude Code and verify MCP tool integrations.
- [`claude-sequencer`](skills/claude-sequencer/SKILL.md) — Bounded, consultative outreach cadences with strict stop triggers.
- [`claude-unibox`](skills/claude-unibox/SKILL.md) — Centralized direct message triage, objection handling, and call booking.

---

## Quickstart

### Step 1: Clone and Open in Your Agent

```bash
git clone https://github.com/Aditya-chouhan/linkedin-funnel.git
cd linkedin-funnel
```

Open the folder in your preferred AI environment:
- **OpenAI Codex**: Automatically reads `AGENTS.md` and discovers `.agents/skills`.
- **Claude Code**: Automatically reads `CLAUDE.md` and discovers `.claude/skills`.
- **Google Antigravity**: Discovers all skills from `skills/` and instructions in `AGENTS.md`.

### Step 2: Seed Your Context

Prompt your agent to capture your positioning and tone:

```text
Read AGENTS.md and README.md. Help me populate my personal-brand context.
Use setup-workspace, capture-context and voice-calibration to ingest my
audience, offer, and writing samples. Ask me for the few missing details that
matter, keep unknown claims empty, and draft my first useful LinkedIn
post in chat using linkedin-copywriter.
```

### Step 3: Run the Content Waterfall

Kick off your weekly content sprint:

```text
Read guides/content-waterfall.md. Run the content-waterfall skill for this week.
My thesis: "How We Scaled B2B Pipeline Using Agentic Workflows".
Generate the weekly schedule, draft the flagship newsletter, and map out the
supporting LinkedIn posts and architecture flowchart.
```

---

## Deterministic CLI Tools & Python Package

The project is packaged as a standard Python module and CLI (`linkedin-funnel`). It needs Python 3.10+. Install it in a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -e .
```

Without installing, `python3 -m linkedin_funnel <command>` does the same from the repository root.

### 1. ICP Qualification CLI
Score a prospect record with the fixed rules in `linkedin_funnel/qualification.py`. The output follows the shape in `templates/qualification-output.schema.json`. The scorer does not read your rubric files; `templates/icp-rubric.md` is a worksheet for people and prompts.

```bash
linkedin-funnel qualify examples/prospect.example.json
# or via standalone script:
python3 scripts/qualify.py examples/prospect.example.json
```

Output:
```json
{
  "company_score": 100.0,
  "persona_score": 90.0,
  "company_disqualified": false,
  "persona_disqualified": false,
  "fit_status": "qualified",
  "company_reason": "Strong B2B ICP match with ideal headcount and industry alignment.",
  "persona_reason": "High-leverage economic buyer or direct functional decision-maker.",
  "missing": [],
  "evidence_used": [
    "Business model: b2b saas",
    "Target headcount tier: 45 employees",
    "Target vertical: enterprise software",
    "Executive leadership with primary revenue and GTM budget ownership"
  ]
}
```

### 2. Content Waterfall Sprint Planner
Generate a complete 7-day multi-channel sprint schedule from a core topic:

```bash
linkedin-funnel waterfall "Full-Funnel Pipeline Architecture" --pillar "GTM Engineering"
# or via standalone script:
python3 scripts/content_waterfall_planner.py "Full-Funnel Pipeline Architecture" --pillar "GTM Engineering"
```

### 3. Template & Schema Verification
Ensure zero broken links, valid skill frontmatters, and exact asset hash matches:

```bash
linkedin-funnel verify
# or via standalone script:
python3 scripts/check-template.py
python3 context/scripts/wiki_lint.py
```

### 4. Claude + Apple LinkedIn Post Writer
Generate high-converting, authority-building LinkedIn posts and pinned first comments engineered according to the Claude + Apple editorial standard (zero links in body, contrarian hooks, technical pillars, velocity comment CTAs):

```bash
linkedin-funnel post "Pipeline Automation Architecture" --format teardown --cta FUNNEL
# or output structured JSON:
linkedin-funnel post "Content Waterfall System" --format waterfall --cta SYSTEM --json
```

---

## Automated Test Suite

Run the full unit test suite:

```bash
python3 -m unittest discover tests -v
```

Verification covers:
- All 50 skills have valid YAML frontmatters matching `skills/catalog.json`.
- `.agents/skills` and `.claude/skills` symlinks resolve correctly.
- JSON files parse, and the qualification schema declares the expected fields.
- Deterministic qualification engine scores properly across edge cases.
- Every asset listed in `assets/manifest.json` matches its SHA-256 hash.
- Unified CLI subcommands execute with zero exit codes.

---

## Repository Structure

```text
linkedin-funnel/
├── .agents/skills/            # Discovery symlink for OpenAI Codex & Antigravity
├── .claude/skills/            # Discovery symlink for Anthropic Claude Code
├── .github/workflows/ci.yml   # GitHub Actions automated test & verification pipeline
├── assets/                    # System maps, animations, and editable Excalidraw files
├── company/                   # ICP and buyer persona templates
├── context/                   # Personal-brand second brain (identity, voice, audience)
├── examples/                  # Synthetic examples: prospect, calibration cases, ABM posts
├── guides/                    # In-depth architectural guides (waterfall, DM, qualification)
├── linkedin_funnel/           # Python package (CLI, qualification, waterfall, validator)
├── scripts/                   # Deterministic Python CLI tools & verification scripts
├── skills/                    # 50 modular, agent-ready skills with full SKILL.md specs
├── templates/                 # ICP rubrics, qualification prompts, and JSON schemas
├── tests/                     # Comprehensive test suite (skills, schemas, scoring, CLI)
├── AGENTS.md                  # Multi-agent operating protocol
├── CLAUDE.md                  # Claude Code operating protocol
├── CONTRIBUTING.md            # Contribution guidelines & testing standards
├── LICENSE                    # MIT License (Aditya Chouhan)
├── pyproject.toml             # Python package configuration
└── README.md                  # Primary documentation and system blueprint
```

---

## License & Credits

Created by **[Aditya Chouhan](https://github.com/Aditya-chouhan)**.

Licensed under the **[MIT License](LICENSE)**. You are free to fork, adapt, commercialize, and build upon this system.
