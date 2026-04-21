# Gmail Integration for NanoClaw

Complete Gmail integration with two modes: **Agent Tools** (on-demand email access) and **Email Digest** (automated daily summaries and analytics).

## Quick Start

Run the Gmail skill from NanoClaw:
```
/add-gmail
```

This will guide you through:
1. Setting up Google Cloud OAuth credentials
2. Authorizing Gmail access
3. Choosing between tool-only or full channel mode
4. Optionally setting up daily email digests

## What's Included

### 1. Agent Tools (via MCP)
Your NanoClaw agent can:
- Read emails from any label/folder
- Send emails and replies
- Search Gmail
- Draft responses
- Manage labels
- Check unread counts

### 2. Email Digest System
Automated scripts that run on a schedule (via cron/LaunchAgent):

**Daily Digest** (`email-digest.js`)
- Fetches last 24 hours of emails
- Categorizes: Internal vs External, Direct vs Multi-recipient
- AI summaries (Claude API)
- Action tags: [ACTION NEEDED], [RESPONSE NEEDED], [FYI], [MEETING]
- Auto-generates draft responses for priority emails

**Priority Alerts** (`priority-alerts.js`)
- Alerts for emails awaiting response > 24 hours
- Checks if you've actually replied (searches sent folder)
- Categorizes by urgency (24h vs 48h+)

**Weekly Analytics** (`weekly-analytics.js`)
- Email volume trends
- Top senders
- Response time metrics
- Breakdown by category and action tags

**Response Drafter** (`response-drafter.js`)
- Auto-generates draft responses for common email types:
  - Meeting invites → Accept/decline
  - Status requests → Acknowledgment
  - Questions → Helpful response
  - Follow-ups → Confirmation
- Confidence scoring (high/medium/low)

## Directory Structure

```
.claude/skills/add-gmail/
├── SKILL.md              # Installation guide (for Claude)
├── README.md             # This file (for humans)
├── scripts/              # Email automation scripts
│   ├── email-digest.js
│   ├── email-tracker.js
│   ├── priority-alerts.js
│   ├── response-drafter.js
│   ├── weekly-analytics.js
│   └── test-drafts.js
├── output/               # Generated digests, drafts, analytics
│   ├── email-digest-YYYY-MM-DD.txt
│   ├── draft-responses-YYYY-MM-DD.txt
│   ├── priority-alerts-YYYY-MM-DD.txt
│   ├── weekly-analytics-YYYY-MM-DD.txt
│   └── email-tracker.db  # SQLite database for analytics
└── docs/                 # Additional documentation
```

## Usage

### Manual Execution

Run any script from the project root:

```bash
# Daily digest
node .claude/skills/add-gmail/scripts/email-digest.js

# Priority alerts
node .claude/skills/add-gmail/scripts/priority-alerts.js

# Weekly analytics
node .claude/skills/add-gmail/scripts/weekly-analytics.js

# Test draft responses
node .claude/skills/add-gmail/scripts/test-drafts.js
```

### Scheduled Execution

#### macOS (LaunchAgent)

Create `~/Library/LaunchAgents/com.nanoclaw.emaildigest.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.nanoclaw.emaildigest</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/local/bin/node</string>
        <string>/Users/YOUR_USERNAME/Claude/nanoclaw/.claude/skills/add-gmail/scripts/email-digest.js</string>
    </array>
    <key>StartCalendarInterval</key>
    <dict>
        <key>Hour</key>
        <integer>8</integer>
        <key>Minute</key>
        <integer>0</integer>
    </dict>
    <key>StandardOutPath</key>
    <string>/Users/YOUR_USERNAME/Claude/nanoclaw/logs/email-digest.log</string>
    <key>StandardErrorPath</key>
    <string>/Users/YOUR_USERNAME/Claude/nanoclaw/logs/email-digest-error.log</string>
</dict>
</plist>
```

Load it:
```bash
launchctl load ~/Library/LaunchAgents/com.nanoclaw.emaildigest.plist
```

#### Linux (systemd timer)

Create `~/.config/systemd/user/nanoclaw-email-digest.service`:

```ini
[Unit]
Description=NanoClaw Email Digest

[Service]
Type=oneshot
ExecStart=/usr/bin/node /home/YOUR_USERNAME/nanoclaw/.claude/skills/add-gmail/scripts/email-digest.js
```

Create `~/.config/systemd/user/nanoclaw-email-digest.timer`:

```ini
[Unit]
Description=Run NanoClaw Email Digest daily

[Timer]
OnCalendar=daily
OnCalendarTime=08:00
Persistent=true

[Install]
WantedBy=timers.target
```

Enable:
```bash
systemctl --user enable --now nanoclaw-email-digest.timer
```

## Configuration

### Email Categorization

Edit the scripts to customize:
- Internal domain (default: `@cloudbees.com`)
- Query filters (default: last 24 hours, primary inbox only)
- Action tag logic
- Response draft templates

### AI Model

Scripts use `claude-sonnet-4-20250514` by default. Edit to use different models or adjust max_tokens.

## Output Examples

### Daily Digest
```
Daily Email Digest - 2026-03-26
======================================================================

📩 INTERNAL EMAILS (@cloudbees.com)
======================================================================

🎯 Direct (Priority)
----------------------------------------
1. [ACTION NEEDED] FROM: Sarah Johnson <sjohnson@cloudbees.com>
   SUBJECT: Q2 Planning Meeting
   SUMMARY: Meeting invitation for Q2 planning. Needs acceptance.
   ...
```

### Draft Response
```
📝 DRAFT RESPONSES - 2026-03-26
======================================================================

DRAFT #1
FROM: Sarah Johnson <sjohnson@cloudbees.com>
SUBJECT: Re: Q2 Planning Meeting
TYPE: MEETING INVITE
CONFIDENCE: HIGH
LINK: https://mail.google.com/mail/u/0/#inbox/abc123

DRAFT RESPONSE:
--------------------------------------------------
Thanks for the invite! I'll be there.
--------------------------------------------------

✅ HIGH CONFIDENCE: Ready to send with minimal review
```

## Dependencies

- `googleapis` - Gmail API client
- `@anthropic-ai/sdk` - Claude API for summaries and drafts
- `better-sqlite3` - Email tracking database

All dependencies are installed when you run `/add-gmail`.

## Troubleshooting

### Gmail Authorization Expired

```bash
rm ~/.gmail-mcp/credentials.json
npx -y @gongrzhe/server-gmail-autoauth-mcp auth
```

### Scripts Can't Find .env

Make sure scripts run from project root, or set `ANTHROPIC_API_KEY` environment variable.

### Database Locked

Close any other processes accessing `output/email-tracker.db`.

## Architecture

- **Channel Integration**: `src/channels/gmail.ts` - Self-registers with NanoClaw's channel system
- **MCP Server**: Gmail MCP server provides tools to container agents
- **Digest Scripts**: Standalone Node.js scripts that run via cron, use Gmail API directly
- **Database**: SQLite for tracking emails, responses, and analytics
- **AI Integration**: Claude API for summaries, action detection, and draft generation

## Credits

Developed for NanoClaw personal AI assistant framework.
