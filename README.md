# swarm
Intelligent agent workers
Prototype 1
---

# Reddit Conversational CRM System

## Overview

A sophisticated Reddit account warming and engagement system that transforms traditional "fire and forget" comment posting into relationship-driven conversational marketing. The system uses Gemini models via OpenAI compatibility layer to generate contextually aware, persona-matched content while maintaining strict subreddit rule compliance.

**Key Design Decision:** This system operates in **manual posting mode** — team members manually post content using their own Reddit accounts, while the system handles draft generation, conversation tracking, and reply monitoring.

---

## Architecture Components

### 1. Core System Modules

| Module | Purpose | Trigger |
|--------|---------|---------|
| `DraftCreator` | Generates initial comment drafts for team members to post | Manual command or gap detection |
| `ManualWorkflowHandler` | Detects when team members paste live URLs into the sheet | Every 30 minutes |
| `CommentPoller` | Polls published comments for replies (no inbox access needed) | Every 30 minutes |
| `ContentGenerator` | Generates persona-matched, rule-compliant content | On draft creation or reply detection |
| `GoogleSheetManager` | Interface for team dashboard and state tracking | Real-time sync |
| `RuleCritic` | Validates content against subreddit rules | Pre-publication gate |
| `CRMStateManager` | SQLite backend for conversation persistence | Continuous |

---

## Technical Stack

| Component | Technology | Purpose |
|-----------|------------|---------|
| LLM | Gemini 1.5 Pro/Flash via OpenAI compatibility | Content generation |
| Reddit API | PRAW 7.7+ | Read public comments (no auth needed for polling) |
| Spreadsheet | Google Sheets API v4 | Team dashboard and state management |
| Orchestration | Python 3.11+ | Core logic |
| State Management | SQLite | Conversation persistence |
| Scheduling | APScheduler / cron | Background polling |
| Environment | python-dotenv | Configuration management |

---

## Google Sheet Structure

### Tab 1: `TeamMembers`
Column A starting at A2: Reddit usernames of team members.
- Updated manually as team grows
- Used for assignment tracking

| Column | Field | Description |
|--------|-------|-------------|
| A | Username | Reddit username |
| B | Assigned Subs | Comma-separated subreddit list |
| C | Karma Count | Engagement metric |
| D | Dossier Count | Content pieces created |
| E | OP Count | Original posts drafted |

### Tab 2: `ThreadDashboard` (Primary Interface)

| Column | Field | Description |
|--------|-------|-------------|
| A | Thread ID | Unique identifier |
| B | Team Member | Assigned Reddit username |
| C | Subreddit | Target community |
| D | Post Title | Original post title |
| E | Post URL | Full Reddit URL |
| F | Our Comment ID | Reddit comment ID (extracted from live URL) |
| G | Parent Comment ID | What we're replying to |
| H | Current Depth | 0 = reply to post, 1 = reply to their reply, etc. |
| I | Status | `PENDING`, `POSTED`, `AWAITING_REPLY`, `QUESTION_FLAGGED`, `PROMO_ELIGIBLE`, `THREAD_EXHAUSTED`, `ARCHIVED` |
| J | Last Activity | ISO timestamp |
| K | Urgency | `NORMAL` or `HIGH` (red highlight) |
| L | Draft Content | Generated text for team member to post |
| M | Live URL | URL pasted by team member after posting |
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

---

## Environment Variables

```bash
# Reddit API Credentials (main account for reading only)
REDDIT_CLIENT_ID=your_client_id
REDDIT_CLIENT_SECRET=your_client_secret
REDDIT_USER_AGENT=ConversationalCRM/1.1 by YourUsername

# Gemini/OpenAI Compatibility
GEMINI_API_KEY=your_gemini_api_key
GEMINI_BASE_URL=https://generativelanguage.googleapis.com/v1beta/openai/

# Google Sheets
GOOGLE_SHEETS_CREDENTIALS_PATH=./Credentials.json
SHEET_ID=your_sheet_id

# System Configuration
POLL_INTERVAL_MINUTES=30
CRITIC_TEMPERATURE=0.1
GENERATOR_TEMPERATURE=0.7

# Brand Configuration
BRAND_NAME=Ube Superfood
```

---

## File Structure

```
reddit_conversational_crm/
├── README.md
├── requirements.txt
├── .env.example
├── Credentials.json              # Google service account (gitignored)
├── crm_state.db                  # SQLite database (gitignored)
├── crm.log                       # Application logs
├── config/
│   ├── pain_points.json          # Brand pain point mappings
│   └── generation_prompts/       # LLM prompt templates
│       ├── depth_0_organic.txt
│       ├── depth_1_organic.txt
│       ├── depth_2_promo.txt
│       └── rule_critic.txt
├── research_output_*.json        # Brand context files (loaded dynamically)
├── src/
│   ├── __init__.py
│   ├── main.py                   # Entry point
│   ├── state_manager.py          # CRMStateManager (SQLite)
│   ├── sheet_manager.py          # GoogleSheetManager
│   ├── content_generator.py      # Gemini/OpenAI interface
│   ├── rule_critic.py            # Content validation
│   ├── comment_poller.py         # 30-minute reply polling
│   ├── manual_workflow.py        # URL detection and status updates
│   └── draft_creator.py          # Initial draft generation
└── tests/
    └── test_*.py
```

---

## Key Workflows

### Workflow 1: Initial Draft Creation to Sheet

```
DraftCreator (manual command or gap detection)
    ↓
Generate organic comment (depth 0, no brand mention)
    ↓
RuleCritic validates content
    ↓
Save to ThreadDashboard with status PENDING
    ↓
Team member sees draft in sheet
```

### Workflow 2: Manual Posting and URL Entry

```
Team member copies draft from sheet
    ↓
Logs into their own Reddit account
    ↓
Posts comment manually
    ↓
Copies live comment URL
    ↓
Pastes URL into ThreadDashboard (column M)
    ↓
ManualWorkflowHandler detects URL (next 30-min cycle)
    ↓
Extracts comment ID from URL
    ↓
Updates status to POSTED
    ↓
CommentPoller starts monitoring this comment
```

### Workflow 3: Reply Detection and Follow-up Draft

```
CommentPoller (every 30 minutes)
    ↓
Fetch all comments with status POSTED/AWAITING_REPLY/PROMO_ELIGIBLE
    ↓
For each comment, fetch from Reddit API (public read)
    ↓
Check for new replies not in database
    ↓
New reply found?
    ↓
Save reply to database
    ↓
Analyze: Question? Closure? Continue?
    ↓
Generate follow-up draft (organic or promo based on depth)
    ↓
Update ThreadDashboard with new draft and status
    ↓
Team member posts reply, pastes URL, cycle continues
```

### Workflow 4: Conversation Closure

```
New reply analyzed
    ↓
Closure indicators detected? ("thanks", "will try", "👍")
    ↓
Depth >= 2?
    ↓
Mark THREAD_EXHAUSTED
    ↓
Stop polling
    ↓
Archive conversation JSON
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

| Depth | State | Description | Brand Mention Allowed |
|-------|-------|-------------|---------------------|
| 0 | First Comment | Reply to original post | No |
| 1 | Reply to Them | They replied, we respond | No |
| 2+ | Earned Pitch | Relationship established | Yes, if sentiment positive |
| Exhausted | Thread Closed | Natural conclusion | N/A |

---

## Safety and Compliance Features

1. **No Team Member Credentials Required** — System only needs main Reddit account for reading public comments
2. **Human-in-the-Loop** — All posts require manual action by team member
3. **Rate Limiting** — Respects Reddit API limits (30-minute polling intervals)
4. **Duplicate Detection** — Prevents double-posting via comment ID tracking
5. **Subreddit Rule Caching** — Refreshes rules every 24 hours
6. **Audit Trail** — Complete conversation history preserved in SQLite
7. **No Affiliate Links** — System rejects any URL containing referral parameters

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
# 3. Create service account, download JSON key as Credentials.json
# 4. Share your sheet with service account email
# 5. Set SHEET_ID in .env

# Initialize database
python -c "from src.state_manager import CRMStateManager; CRMStateManager()"

# Add team members to TeamMembers tab manually, or:
python src/main.py --sync-team

# Run system
python src/main.py
```

---

## Command Line Operations

```bash
# Run main polling loop
python src/main.py

# Create draft for specific post
python src/main.py --create-draft --url="https://reddit.com/r/..." --team-member="username" --subreddit="subreddit"

# Force poll now (don't wait 30 minutes)
python src/main.py --poll-now

# Sync team members from sheet to database
python src/main.py --sync-team

# Archive exhausted threads
python src/main.py --archive

# Development mode (no sheet writes)
python src/main.py --dry-run

# Verbose logging
python src/main.py --verbose
```

---

## Monitoring and Observability

- **Structured Logging**: JSON logs to `crm.log` with rotation
- **Sheet-Based Alerts**: HIGH urgency rows highlighted in red
- **Manual Dashboard**: Team members see all assignments in Google Sheet

---

## Critical Design Notes

### Why Manual Posting?

The system does **not** store Reddit credentials for team members. This is intentional:

1. **Security** — No password storage or OAuth tokens for multiple accounts
2. **Authenticity** — Team members use their own accounts with established history
3. **Compliance** — Reddit TOS prohibits automated posting; manual posting keeps us compliant
4. **Flexibility** — Team members can edit drafts before posting for personal voice matching

### How Comment Polling Works

Without inbox access, the system polls public comments:

1. When team member posts and pastes URL, we extract the comment ID
2. Every 30 minutes, we fetch that comment via Reddit API (public endpoint)
3. We check the `.replies` attribute for new responses
4. New replies trigger draft generation for follow-up

This works because:
- Reddit comment IDs are public
- Comment replies are public data
- No authentication needed to read public comments
- We only need to track which comments we've already seen

---

## Next Steps for Implementation

1. **Phase 1**: Core infrastructure (Sheet manager, State manager, Draft creator)
2. **Phase 2**: Comment poller and manual workflow handler
3. **Phase 3**: Content generation with Rule Critic
4. **Phase 4**: Gap discovery engine (optional enhancement)
5. **Phase 5**: Persona profiler for style matching (optional enhancement)

---

