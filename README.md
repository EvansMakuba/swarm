# swarm
Intelligent agent workers
Prototype 1

---

# Reddit Conversational CRM System

## Overview

A sophisticated Reddit account warming and engagement system that transforms traditional "fire and forget" comment posting into relationship-driven conversational marketing. The system uses Gemini models via OpenAI compatibility layer to generate contextually aware, persona-matched content while maintaining strict subreddit rule compliance.

---

## Architecture Components

### 1. Core System Modules

| Module | Purpose | Trigger |
|--------|---------|---------|
| `InboxPoller` | Monitors comment replies and thread activity | Cron (every 5-15 minutes) |
| `ThreadContextAssembler` | Builds conversation trees for context-aware responses | On reply detection |
| `ContentGenerator` | Generates persona-matched, rule-compliant content | On gap detection or reply need |
| `GoogleSheetManager` | Interface for team dashboard and state tracking | Real-time sync |
| `RuleCritic` | Validates content against subreddit rules | Pre-publication gate |
| `PainPointExtractor` | Identifies community gaps and frustration signals | Daily background job |
| `PersonaProfiler` | Maintains team member writing style profiles | One-time + periodic refresh |
| `PromoLogic` | Manages "Earned Pitch" timing and depth tracking | Conversation-state driven |

---

## Technical Stack

| Component | Technology | Purpose |
|-----------|------------|---------|
| LLM | Gemini 1.5 Pro/Flash via OpenAI compatibility | Content generation |
| Reddit API | PRAW 7.7+ | Data ingestion, posting, monitoring |
| Spreadsheet | Google Sheets API v4 | Team dashboard and state management |
| Orchestration | Python 3.11+ with asyncio | Async operations |
| State Management | JSON file system + Google Sheets | Conversation persistence |
| Scheduling | APScheduler / cron | Background job execution |
| Environment | python-dotenv | Configuration management |

---

## Google Sheet Structure

### Tab 1: `TeamMembers`
Column A starting at A2: Reddit usernames of team members.
- Updated manually as team grows
- Used for assignment and persona lookup

### Tab 2: `ThreadDashboard` (Primary Interface)

| Column | Field | Description |
|--------|-------|-------------|
| A | Thread ID | Unique identifier (Post ID + root comment ID) |
| B | Team Member | Assigned Reddit username |
| C | Subreddit | Target community |
| D | Post Title | Original post title |
| E | Post URL | Full Reddit URL |
| F | Our First Comment ID | Depth 0 comment |
| G | Current Depth | Integer (0=posted, 1=reply to us, 2=our reply, etc.) |
| H | Status | `PENDING`, `AWAITING_REPLY`, `QUESTION_FLAGGED`, `PROMO_ELIGIBLE`, `THREAD_EXHAUSTED`, `ARCHIVED` |
| I | Last Activity | Timestamp |
| J | Urgency | `NORMAL`, `HIGH` (red flag for direct questions) |
| K | Conversation JSON | Serialized thread context |
| L | Draft Content | Pre-generated reply (if applicable) |
| M | Live URL | Posted comment URL |
| N | Brand Mentioned | Boolean |
| O | Notes | Human team member notes |

### Tab 3: `GapQueue` (Background Discovered Opportunities)

| Column | Field | Description |
|--------|-------|-------------|
| A | Gap ID | Unique identifier |
| B | Discovered At | Timestamp |
| C | Subreddit | Source community |
| D | Post URL | Opportunity source |
| E | Pain Point Summary | LLM-extracted frustration |
| F | Brand Match Score | 0-100 semantic relevance |
| G | Suggested Angle | Content approach |
| H | Assigned To | Team member (or blank) |
| I | Status | `UNASSIGNED`, `ASSIGNED`, `DRAFTING`, `IN_DASHBOARD`, `POSTED`, `DECLINED` |

### Tab 4: `PersonaProfiles` (Internal Reference)

| Column | Field | Description |
|--------|-------|-------------|
| A | Reddit Username | Team member ID |
| B | Writing Style JSON | Extracted linguistic patterns |
| C | Typical Fragment Rate | Sentence structure preference |
| D | Caps Usage Pattern | Title case vs lowercase |
| E | Common Filler Words | "just", "honestly", etc. |
| F | Average Post Length | Character count trends |
| G | Last Updated | Profile refresh timestamp |

---

## Environment Variables

```bash
# Reddit API Credentials
REDDIT_CLIENT_ID=your_client_id
REDDIT_CLIENT_SECRET=your_client_secret
REDDIT_USER_AGENT=ConversationalCRM/1.0 by YourUsername

# Gemini/OpenAI Compatibility
GEMINI_API_KEY=your_gemini_api_key
GEMINI_BASE_URL=https://generativelanguage.googleapis.com/v1beta/openai/

# Google Sheets
GOOGLE_SHEETS_CREDENTIALS_PATH=/path/to/service_account.json
GOOGLE_SHEET_ID=your_sheet_id

# System Configuration
POLL_INTERVAL_MINUTES=5
MAX_CONVERSATION_DEPTH=4
PROMO_MIN_DEPTH=2
CRITIC_TEMPERATURE=0.1
GENERATOR_TEMPERATURE=0.7

# Brand Configuration
BRAND_NAME=Ube Superfood
BRAND_PAIN_POINTS_JSON=./config/pain_points.json
SUBREDDIT_RULES_CACHE=./cache/subreddit_rules.json
```

---

## File Structure

```
reddit_conversational_crm/
├── README.md
├── requirements.txt
├── .env.example
├── config/
│   ├── pain_points.json          # Brand pain point mappings
│   ├── subreddit_targets.json    # Monitored communities
│   └── generation_prompts/       # LLM prompt templates
│       ├── depth_1_organic.txt
│       ├── depth_2_promo.txt
│       ├── rule_critic.txt
│       └── pain_point_extractor.txt
├── src/
│   ├── __init__.py
│   ├── main.py                   # Entry point and orchestration
│   ├── poller.py                 # InboxPoller implementation
│   ├── context_assembler.py      # ThreadContextAssembler
│   ├── content_generator.py      # Gemini/OpenAI interface
│   ├── sheet_manager.py          # Google Sheets API wrapper
│   ├── rule_critic.py            # Content validation layer
│   ├── pain_point_extractor.py   # Gap discovery engine
│   ├── persona_profiler.py       # Writing style analysis
│   └── promo_logic.py            # Earned pitch timing
├── cache/
│   ├── subreddit_rules/          # Cached PRAW rule objects
│   ├── comment_trees/            # Serialized conversations
│   └── persona_profiles/         # Team member style JSONs
├── logs/
│   └── app.log
└── tests/
    ├── test_poller.py
    ├── test_context_assembler.py
    ├── test_rule_critic.py
    └── test_sheet_manager.py
```

---

## Key Workflows

### Workflow 1: Gap Discovery to Dashboard

```
PainPointExtractor (daily cron)
    ↓
Scrape top growing threads in target subreddits
    ↓
LLM filter for "struggle markers"
    ↓
Cross-reference with brand pain_points.json
    ↓
High match (>70 score)? → Add to GapQueue
    ↓
Human review or auto-assign to team member
    ↓
Push to ThreadDashboard with status PENDING
```

### Workflow 2: Reply Detection to Response

```
InboxPoller (every 5 min)
    ↓
Check all Comment IDs in ThreadDashboard with status AWAITING_REPLY
    ↓
New reply detected?
    ↓
ThreadContextAssembler builds conversation tree
    ↓
Detect if direct question (contains "?" or "how/what/when/why")
    ↓
Question detected → Flag HIGH urgency, color RED in sheet
    ↓
Check conversation depth
    ↓
Depth < PROMO_MIN_DEPTH? → Generate organic reply
    ↓
Depth >= PROMO_MIN_DEPTH and positive sentiment? → Generate promo-eligible reply
    ↓
RuleCritic validates against subreddit rules
    ↓
Pass? → Update ThreadDashboard with draft, status AWAITING_REPLY
    ↓
Human team member reviews, posts, pastes URL
    ↓
Update status to THREAD_EXHAUSTED or continue monitoring
```

### Workflow 3: Thread Exhaustion Detection

```
New reply posted by team member
    ↓
LLM analyzes sentiment of parent comment
    ↓
Indicators of closure? ("thanks", "will check", "appreciate it", thumbs up emoji)
    ↓
Mark ThreadDashboard row as THREAD_EXHAUSTED
    ↓
Stop polling this thread
    ↓
Archive conversation JSON for training data
```

---

## The 80/20 Honorable Mention Framework

Hardcoded architectural rule in generation prompts:

```
The post must provide 80% of its value completely independent of the brand.

WRONG: "Are you tired of manual data entry? Try [Brand Name], it changed my life!"
RIGHT: "I finally beat the manual data entry grind. Here is my 3-step workflow:
       1. Standardize inputs using strict naming conventions
       2. Route through [Brand Name] to clean headers automatically
       3. Export to flat CSV for final review"

The brand is a tool in a broader workflow, not the hero.
```

---

## Conversation Depth States

| Depth | State | Description | Promo Allowed |
|-------|-------|-------------|---------------|
| 0 | First Comment Posted | Our initial organic comment | No |
| 1 | Reply Received | Redditor responded to us | No |
| 2 | Our Reply (Promo Eligible) | Earned pitch opportunity | Yes, if sentiment positive |
| 3+ | Deep Thread | Relationship established | Yes, natural mention |
| Exhausted | Thread Closed | Natural conclusion reached | N/A |

---

## Safety and Compliance Features

1. **Rate Limiting**: Respects Reddit API limits (60 requests/minute for read, varies for write)
2. **Duplicate Detection**: Prevents double-posting via comment ID tracking
3. **Subreddit Rule Caching**: Refreshes rules every 24 hours via PRAW
4. **Human-in-the-Loop**: All posts require manual URL confirmation before state advancement
5. **Audit Trail**: Complete conversation history preserved in JSON
6. **No Affiliate Links**: System rejects any URL containing referral parameters

---

## Installation and Setup

```bash
# Clone repository
git clone https://github.com/yourorg/reddit_conversational_crm.git
cd reddit_conversational_crm

# Install dependencies
pip install -r requirements.txt

# Copy and configure environment
cp .env.example .env
# Edit .env with your credentials

# Set up Google Sheets service account
# 1. Create project in Google Cloud Console
# 2. Enable Google Sheets API
# 3. Create service account, download JSON key
# 4. Share your sheet with service account email
# 5. Set GOOGLE_SHEETS_CREDENTIALS_PATH in .env

# Initialize team member profiles
python src/persona_profiler.py --init

# Run first-time setup
python src/main.py --setup

# Start system
python src/main.py --mode=full
```

---

## Command Line Operations

```bash
# Run specific module
python src/main.py --mode=poller          # Only poll for replies
python src/main.py --mode=extractor       # Only run gap discovery
python src/main.py --mode=sheet-sync      # Sync dashboard state

# Manual operations
python src/main.py --assign-gap=GAP_ID --to=USERNAME
python src/main.py --force-refresh-rules=SUBREDDIT_NAME
python src/main.py --archive-exhausted

# Development
python src/main.py --dry-run              # Generate but don't post
python src/main.py --verbose              # Full logging
```

---

## Monitoring and Observability

- **Structured Logging**: JSON logs to `logs/app.log` with rotation
- **Sheet-Based Alerts**: HIGH urgency rows highlighted in red
- **Metrics Dashboard**: Optional Prometheus metrics for:
  - Conversations per day
  - Average thread depth
  - Promo mention rate
  - Rule critic rejection rate

---

## Next Steps for Implementation

1. **Phase 1**: Core infrastructure (Sheet manager, Poller, Context assembler)
2. **Phase 2**: Content generation with Rule Critic
3. **Phase 3**: Pain point extraction and gap queue
4. **Phase 4**: Persona profiler and style matching
5. **Phase 5**: Full automation with human oversight

---
