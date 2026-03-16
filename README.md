# swarm
Intelligent agent workers
Prototype 1
---


# Reddit Conversational CRM & Post Generation System

## Overview

A sophisticated Reddit account warming and engagement system that combines **relationship-driven conversational marketing** with **intelligent gap discovery**. The system uses Gemini models via OpenAI compatibility layer to generate contextually aware, persona-matched content while maintaining strict subreddit rule compliance.

**Core Philosophy:** Transform Reddit accounts from passive broadcasters into active listeners and trusted community members. Never post and ghost — engage in genuine conversations that earn the right to mention brands.

**Key Design Decision:** This system operates in **manual posting mode** — team members manually post content using their own Reddit accounts, while the system handles draft generation, conversation tracking, reply monitoring, and strategic timing of brand mentions.

---

## Dual-Engine Architecture

### Engine 1: Conversational CRM (Reply & Thread Management)
Manages ongoing conversations, reply detection, context assembly, and earned pitch timing.

### Engine 2: Post Generation (Gap Discovery & Original Content)
Actively listens for community pain points, matches them to brand solutions, and creates original posts in team members' authentic voices.

---

## Technical Stack

| Component | Technology | Purpose |
|-----------|------------|---------|
| LLM | Gemini 1.5 Pro/Flash via OpenAI compatibility | Content generation, analysis, filtering |
| Reddit API | PRAW 7.7+ | Read public comments and posts |
| Spreadsheet | Google Sheets API v4 | Team dashboard and state management |
| Orchestration | Python 3.11+ with asyncio | Core logic |
| State Management | SQLite + JSON | Conversation persistence, persona profiles |
| Scheduling | APScheduler / cron | Background jobs (30-min polling, daily gap scan) |
| Environment | python-dotenv | Configuration management |

---

## System Components

### 1. Inbox Poller (Comment Monitoring)

**Purpose:** Transform accounts from passive broadcasters into active listeners.

**How It Works:**
- When a team member posts a comment and pastes the live URL, the system extracts the Comment ID and logs it
- Every 30 minutes, the system polls the Reddit API to check the "children" (replies) of those specific comments
- If OP or another redditor replies to our team member, the system catches it immediately

**Why This Design:**
- No Reddit credentials needed for team member accounts
- Uses public Reddit API endpoints (anyone can read public comments)
- Respects Reddit's automation boundaries (manual posting, automated monitoring)

### 2. Thread Context Assembler

**Purpose:** Maintain perfect conversational memory and context awareness.

**How It Works:**
When a reply is detected, the system does NOT look at the new message in isolation (which leads to AI hallucinations). Instead, it traverses the comment tree upwards and packages:

1. **The Original Post** — baseline context for the entire thread
2. **Our Account's First Comment** — maintains our persona's established stance
3. **The Redditor's Reply** — what we are specifically responding to
4. **Full Conversation History** — all previous back-and-forth

This entire conversational chain is fed to the LLM. The prompt instructs the persona to:
- Specifically acknowledge what the other user just said
- Defend our previous point if challenged
- Agree and expand if aligned
- Never contradict our earlier statements

### 3. Thread Dashboard (Google Sheet Interface)

**Purpose:** Replace chaotic flat spreadsheets with a ticketing system for conversation management.

**Structure:**
- **Parent/Child Grouping:** Conversations grouped by Thread ID. When a reply notification comes in, it appends under the original comment
- **Conversation Depth Metric:** Tracks how deep the thread goes
  - Depth 0 = Our first comment (reply to post)
  - Depth 1 = Their reply to us
  - Depth 2 = Our reply to their reply
  - Depth 3+ = Continued engagement
- **Urgency Flags:** LLM detects direct questions (contains "?") and flags that row in RED
  - Tells human team member: "Do not ignore this — organic user is asking for details"
- **Status Pipeline:** `PENDING` → `POSTED` → `AWAITING_REPLY` → `PROMO_ELIGIBLE` → `THREAD_EXHAUSTED` → `ARCHIVED`

### 4. Earned Pitch Logic

**Purpose:** The holy grail of Reddit marketing — brand mentions that don't look like marketing.

**How It Works:**
- System tracks Conversation Depth religiously
- **Depth 0 (First Comment):** Purely organic, highly empathetic, ZERO brand mention
  - Solve their problem, add value, establish credibility
- **Depth 1 (Their Reply):** They engage back — system detects this
- **Depth 2 (Our Follow-up):** Only NOW is Promo logic triggered
  - Trigger condition: They replied with engagement ("Yeah, that's exactly my problem, what did you end up doing?")
  - Brand mention feels like a veteran user sharing a solution to someone who practically asked for it

**Why This Works:**
By the time the brand name drops, it doesn't look like marketing. It looks like earned advice from a helpful community member.

### 5. Conversation Closure Rule

**Purpose:** Close loops and maintain quality over quantity.

**How It Works:**
- LLM analyzes sentiment of each new reply
- **Closure Indicators:** "Thanks," "I'll check that out," "Appreciate it," "👍," "Makes sense"
- When detected at Depth 2+, system marks thread as `THREAD_EXHAUSTED`
- Removes from active queue (no more drafts generated)
- Archives full conversation JSON for training and analysis

---

## Engine 2: Post Generation (Gap Discovery)

### 1. Pain-Point Extraction Engine

**Purpose:** Actively listen for frustration and curiosity rather than relying on static keywords.

**How It Works:**
- Background worker scrapes top growing threads in target subreddits daily
- Passes threads through lightweight LLM filter looking for "struggle markers":
  - "Is there a better way to..."
  - "I'm so tired of..."
  - "Does anyone else struggle with..."
  - "Why is this so hard..."
  - "I keep having issues with..."

**Gap Identification:**
- When complaint found, cross-reference against `pain_points_addressed` array in brand research JSON
- Semantic matching: Does this subreddit complaint align with what our brand solves?
- High match score (>70) = Live, highly relevant gap identified

### 2. Internal Persona Profiler

**Purpose:** Match content to specific team member's authentic voice.

**How It Works:**
- Analyzes historical Reddit activity of actual team members' accounts (read-only, public data)
- Extracts unique writing quirks:
  - Fragment usage rate (how often they use sentence fragments)
  - Capitalization patterns (title case vs. lowercase vs. mixed)
  - Favorite filler words ("just," "honestly," "actually," etc.)
  - Typical post length (short punchy vs. detailed)
  - Emoji usage patterns
  - Punctuation preferences (em dash, ellipses, etc.)

**Storage:** Permanent "Account Profile" in internal JSON database

**Application:** When system writes post addressing a gap, it assigns to specific team member and feeds their exact profile to the generator. If someone clicks on TeamMember_A's profile, their new post looks perfectly consistent with everything they published a year ago.

### 3. Rule Critic Layer

**Purpose:** Ensure every piece of content passes subreddit rules before reaching human eyes.

**How It Works:**
- Pulls rules for target subreddit via PRAW (cached daily)
- Feeds draft + rules to Critic LLM
- Critic's only job: Aggressively look for violations
- Violations detected? Rejects draft, explains why, sends back to Generator for rewrite
- Only reaches Google Sheet if it passes

**Checks Include:**
- Self-promotion red flags ("check out my," "DM me for," "link in bio")
- AI slop words ("delve," "moreover," "furthermore," "tapestry," "symphony")
- Formatting violations (excessive caps, wrong flair, missing recipe)
- Subreddit-specific rules (no direct links, must include budget, etc.)

### 4. 80/20 Honorable Mention Framework

**Purpose:** Brand mentions that are justified and native to context.

**Architectural Rule (Hardcoded):** The post must provide 80% of its value completely independent of the brand.

**Wrong Way:**
> "Are you tired of manual data entry? Try [Brand Name], it changed my life!"
> 
> *Removed by mods instantly*

**Honorable Way:**
> "I finally beat the manual data entry grind. Here is my 3-step workflow:
> 1. Standardize the inputs using a strict naming convention
> 2. Route it through [Brand Name] to clean the headers automatically
> 3. Export to a flat CSV for final review"

**The Brand:** Framed as a tool in a broader workflow, not the hero of the story. The value is the workflow itself. Community learns something useful; brand mention is entirely justified.

---

## Content Lifecycle (Full Flow)

### Original Post Flow (Gap Discovery)

```
Pain-Point Extraction Engine (daily background job)
    ↓
Scrape top growing threads in target subreddits
    ↓
LLM filter for "struggle markers"
    ↓
Cross-reference with brand pain_points.json
    ↓
High match score? → Gap identified
    ↓
Assign to TeamMember_B (matches their persona profile)
    ↓
Generate draft in their voice with 80/20 framework
    ↓
Rule Critic validates against subreddit rules
    ↓
Passes? → Push to ThreadDashboard with status PENDING
    ↓
TeamMember_B opens sheet, sees draft, posts to Reddit
    ↓
Pastes live URL back to sheet
    ↓
System extracts comment ID, updates status to POSTED
    ↓
Inbox Poller activated — monitoring begins
```

### Conversation Reply Flow

```
Inbox Poller (every 30 minutes)
    ↓
Check all POSTED comments for new "children" (replies)
    ↓
New reply detected?
    ↓
Thread Context Assembler builds full conversation tree
    ↓
Save reply to database
    ↓
Analyze: Question? Closure? Continue?
    ↓
Update status (QUESTION_FLAGGED / PROMO_ELIGIBLE / THREAD_EXHAUSTED)
    ↓
Generate next draft (organic or earned pitch based on depth)
    ↓
Rule Critic validates
    ↓
Update ThreadDashboard with new draft
    ↓
Team member posts reply, pastes URL, cycle continues
```

---

## Google Sheet Structure

### Tab 1: TeamMembers

| Column | Field | Description |
|--------|-------|-------------|
| A | Username | Reddit username |
| B | Assigned Subs | Comma-separated target subreddits |
| C | Persona Profile JSON | Writing style fingerprint |
| D | Karma Count | Engagement metric |
| E | Dossier Count | Content pieces created |
| F | OP Count | Original posts drafted |

### Tab 2: ThreadDashboard (Primary Interface)

| Column | Field | Description |
|--------|-------|-------------|
| A | Thread ID | Unique identifier (PostID_TeamMember) |
| B | Team Member | Assigned Reddit username |
| C | Subreddit | Target community |
| D | Post Title | Original post title |
| E | Post URL | Full Reddit URL |
| F | Our Comment ID | Reddit comment ID (extracted from live URL) |
| G | Parent Comment ID | What we're replying to (if depth > 0) |
| H | Current Depth | 0=reply to post, 1=their reply, 2=our reply, etc. |
| I | Status | `PENDING` → `POSTED` → `AWAITING_REPLY` → `QUESTION_FLAGGED` / `PROMO_ELIGIBLE` → `THREAD_EXHAUSTED` → `ARCHIVED` |
| J | Last Activity | ISO timestamp |
| K | Urgency | `NORMAL` or `HIGH` (red highlight for questions) |
| L | Draft Content | Generated text for team member to post |
| M | Live URL | URL pasted by team member after posting |
| N | Brand Mentioned | Boolean |
| O | Conversation JSON | Full thread context |
| P | Notes | Human team member notes |

### Tab 3: GapQueue (Discovery Pipeline)

| Column | Field | Description |
|--------|-------|-------------|
| A | Gap ID | Unique identifier |
| B | Discovered At | Timestamp |
| C | Subreddit | Source community |
| D | Post URL | Opportunity source |
| E | Pain Point Summary | LLM-extracted frustration |
| F | Struggle Markers | Detected phrases ("tired of," "better way," etc.) |
| G | Brand Match Score | 0-100 semantic relevance |
| H | Suggested Angle | Content approach |
| I | Assigned To | Team member (or blank) |
| J | Status | `UNASSIGNED` → `ASSIGNED` → `DRAFTING` → `IN_DASHBOARD` → `POSTED` → `DECLINED` |

---

## Environment Variables

```bash
# Reddit API (main account for reading only)
REDDIT_CLIENT_ID=your_client_id
REDDIT_CLIENT_SECRET=your_client_secret
REDDIT_USER_AGENT=ConversationalCRM/1.1 by YourUsername

# Gemini/OpenAI
GEMINI_API_KEY=your_gemini_api_key
GEMINI_BASE_URL=https://generativelanguage.googleapis.com/v1beta/openai/

# Google Sheets
GOOGLE_SHEETS_CREDENTIALS_PATH=./Credentials.json
SHEET_ID=your_sheet_id

# System
POLL_INTERVAL_MINUTES=30
DAILY_GAP_SCAN_HOUR=9  # UTC hour for daily gap extraction
CRITIC_TEMPERATURE=0.1
GENERATOR_TEMPERATURE=0.7

# Brand
BRAND_NAME=Ube Superfood
BRAND_RESEARCH_JSON=./research_output_*.json
```

---

## File Structure

```
reddit_conversational_crm/
├── README.md
├── requirements.txt
├── .env.example
├── Credentials.json              # Google service account
├── crm_state.db                  # SQLite database
├── crm.log                       # Application logs
├── config/
│   ├── pain_points.json          # Brand pain point mappings
│   ├── subreddit_targets.json    # Monitored communities
│   └── prompts/                  # LLM prompt templates
│       ├── gap_extraction.txt
│       ├── persona_analysis.txt
│       ├── depth_0_organic.txt
│       ├── depth_1_organic.txt
│       ├── depth_2_promo.txt
│       ├── rule_critic.txt
│       └── closure_detection.txt
├── research_output_*.json        # Brand context (loaded dynamically)
├── data/
│   ├── persona_profiles/         # Team member writing fingerprints
│   └── conversation_archives/    # Exhausted thread histories
├── src/
│   ├── __init__.py
│   ├── main.py                   # Entry point
│   ├── state_manager.py          # SQLite interface
│   ├── sheet_manager.py          # Google Sheets interface
│   ├── content_generator.py      # Gemini/OpenAI wrapper
│   ├── rule_critic.py            # Content validation
│   ├── comment_poller.py         # 30-minute reply polling
│   ├── manual_workflow.py        # URL detection, status updates
│   ├── draft_creator.py          # Initial draft generation
│   ├── gap_extractor.py          # Daily pain point discovery
│   ├── persona_profiler.py       # Writing style analysis
│   └── context_assembler.py      # Conversation tree building
└── tests/
    └── test_*.py
```

---

## Command Line Operations

```bash
# Run full system (polling + gap extraction on schedule)
python src/main.py

# Force immediate gap scan
python src/main.py --extract-gaps-now

# Force immediate reply poll
python src/main.py --poll-now

# Create manual draft for specific post
python src/main.py --create-draft \
    --url="https://reddit.com/r/..." \
    --team-member="username" \
    --subreddit="subreddit"

# Build persona profile for team member
python src/main.py --profile-persona username

# Sync team members from sheet
python src/main.py --sync-team

# Archive exhausted threads
python src/main.py --archive

# Dry run (no sheet writes)
python src/main.py --dry-run

# Verbose logging
python src/main.py --verbose
```

---

## Safety, Compliance & Design Philosophy

### Why Manual Posting?

| Concern | Solution |
|--------|----------|
| **Security** | No storage of team member Reddit passwords or OAuth tokens |
| **Authenticity** | Team members use established accounts with real history |
| **Reddit TOS** | Automated posting prohibited; manual posting keeps us compliant |
| **Voice Matching** | Humans can edit drafts to match their personal style |
| **Moderator Evasion** | Manual accounts with real history are invisible to spam filters |

### How Comment Polling Works Without Credentials

1. Team member posts draft using their own account
2. Pastes live URL into sheet (e.g., `https://reddit.com/r/subreddit/comments/postid/commentid/`)
3. System extracts comment ID from URL pattern
4. Every 30 minutes, fetches `reddit.comment(id=comment_id)` via public API
5. Checks `.replies` attribute for new responses
6. New replies trigger draft generation for follow-up

**Why This Works:** Reddit comment IDs are public. Anyone can read public comments. No authentication required for read operations.

### Earned Pitch vs. Spam

| Spam Approach | Earned Pitch Approach |
|-------------|----------------------|
| Drop brand name immediately | Solve problem first, establish credibility |
| Generic copy-paste responses | Context-aware, conversation-specific replies |
| Ignore replies | Actively listen and engage in thread |
| One-off drive-by comments | Multi-depth conversations with closure tracking |
| Mods remove, users report | Looks like veteran community member sharing advice |

---

## Implementation Roadmap

### Phase 1: Core Infrastructure
- [ ] State manager (SQLite)
- [ ] Sheet manager (Google Sheets API)
- [ ] Manual workflow handler (URL detection)
- [ ] Basic draft creator

### Phase 2: Conversation Engine
- [ ] Comment poller (30-minute intervals)
- [ ] Context assembler (tree traversal)
- [ ] Content generator (Gemini integration)
- [ ] Rule critic (validation layer)
- [ ] Earned pitch logic (depth tracking)

### Phase 3: Gap Discovery
- [ ] Pain-point extraction engine
- [ ] Daily background scraper
- [ ] Semantic matching to brand pain points
- [ ] Gap queue management

### Phase 4: Persona System
- [ ] Persona profiler (historical analysis)
- [ ] Writing style fingerprinting
- [ ] Voice-matched generation

### Phase 5: Optimization
- [ ] Closure detection refinement
- [ ] Metrics dashboard
- [ ] A/B testing framework
- [ ] Conversation archive analysis

---

## Success Metrics

| Metric | Target | Why |
|--------|--------|-----|
| Average Conversation Depth | >2.5 | Indicates genuine engagement, not drive-by |
| Brand Mention Rate at Depth 0 | 0% | Never promotional in first contact |
| Brand Mention Rate at Depth 2+ | 60-80% | Earned pitches when relationship established |
| Thread Exhaustion Rate | >40% | Natural closures indicate quality |
| Rule Critic Rejection Rate | <15% | Efficient generation, minimal rewrites |
| Question Flag Response Time | <2 hours | High urgency items addressed quickly |

---



