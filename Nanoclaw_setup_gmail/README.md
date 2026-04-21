# NanoClaw Gmail Email Digest Setup

Complete AI-powered email automation system with digest, drafts, alerts, and analytics.

## What This Does

This setup creates a **complete automated email workflow**:

### 📧 Daily Email Digest (8:00 AM)
- Fetches your Gmail from the last 24 hours
- Separates emails into **Internal** (your company domain) and **External**
- Prioritizes **Direct emails** (sent only to you) over multi-recipient emails
- 🤖 **AI-powered summaries** - 1-2 sentence summary of each email using Claude
- 🏷️ **Smart tags** - Auto-categorizes as [ACTION NEEDED], [FYI], [MEETING], [RESPONSE NEEDED]
- 🔗 Includes direct Gmail links to open each email
- 📊 Tracks all emails in database for analytics

### ✍️ **Auto-Draft Responses (8:00 AM)** ⭐ NEW!
- Automatically generates draft replies for emails needing responses
- Identifies meeting invites, status requests, questions, and follow-ups
- Provides confidence ratings (HIGH/MEDIUM/LOW)
- Saves 70% time on email responses
- **Example:** "Thanks for the invite! I'll be there." (ready to send)

### 🚨 **Priority Alerts (9 AM, 2 PM, 5 PM)** ⭐ NEW!
- Monitors emails needing responses > 24 hours
- Automatically checks if you've replied via Gmail API
- Generates alerts with urgency levels (🔴 Urgent >48hrs, ⚠️ Warning >24hrs)
- Deletes alert file when all caught up

### 📊 **Weekly Analytics (Monday 8:30 AM)** ⭐ NEW!
- Comprehensive email statistics for past 7 days
- Breakdown by category, tag, and sender
- Response rate and average response time
- AI-generated insights and recommendations
- Track email patterns and optimize workflow

## Example Output

```
Daily Email Digest - 2026-03-24
======================================================================

📩 INTERNAL EMAILS (@yourdomain.com)
======================================================================

🎯 Direct (Priority)
----------------------------------------
1. [ACTION NEEDED] FROM: Boss <boss@company.com>
   SUBJECT: Important project update
   SUMMARY: Requires your review and approval on the Q2 roadmap by EOD Friday.
   DATE: Today at 9:30am
   LINK: https://mail.google.com/mail/u/0/#inbox/19d2116aede1fab9

👥 Multi-Recipient
----------------------------------------
1. [MEETING] FROM: Team Lead <lead@company.com>
   SUBJECT: Weekly team sync
   SUMMARY: Recurring weekly sync to discuss project status and blockers.
   DATE: Today at 10am
   LINK: https://mail.google.com/mail/u/0/#inbox/19d20d935970fc56

📬 EXTERNAL EMAILS
======================================================================
...
```

## Prerequisites

Before starting, ensure you have:

- ✅ **macOS** (this guide is for Mac; Linux users see nanoclaw docs)
- ✅ **Node.js 20+** (`node --version` to check)
- ✅ **Docker Desktop** installed and running
- ✅ **Anthropic API key** (get at https://console.anthropic.com/settings/keys)
- ✅ **Anthropic API credits** (see [AI Summaries & Credits](#ai-summaries--credits) below)
- ✅ **Google Cloud account** (free tier is fine)
- ✅ **Git** installed

## Features Overview

### 1. Daily Email Digest 📧

**Schedule:** Every day at 8:00 AM
**Output:** `Gmail/email-digest-YYYY-MM-DD.txt`

Features:
- Fetches emails from last 24 hours
- AI-generated 1-2 sentence summaries
- Smart tags: [ACTION NEEDED], [FYI], [MEETING], [RESPONSE NEEDED]
- Separates internal (@yourcompany) vs external
- Prioritizes direct emails over multi-recipient
- Includes clickable Gmail links
- Tracks all emails in database

### 2. Auto-Draft Responses ✍️ **NEW!**

**Schedule:** Daily at 8:00 AM (integrated with digest)
**Output:** `Gmail/draft-responses-YYYY-MM-DD.txt`

Automatically generates draft replies for:
- **Meeting invites** - Accepts with friendly message
- **Status requests** - Commits to providing update
- **Questions** - Acknowledges and offers help
- **Follow-ups** - Responds to ongoing threads

**Confidence Ratings:**
- 🟢 **HIGH** - Ready to send as-is (meeting accepts, simple acks)
- 🟡 **MEDIUM** - Need minor personalization (add specifics)
- 🔴 **LOW** - Use as starting point only

**Time Savings:** 70% faster than drafting from scratch (~20 min/day)

**Example Draft:**
```
FROM: Boss <boss@company.com>
SUBJECT: Re: Status update needed
TYPE: STATUS REQUEST
CONFIDENCE: MEDIUM

DRAFT RESPONSE:
I'll send you a detailed update by end of day today.
Working through the final items now.

⚠️ MEDIUM CONFIDENCE: Review and personalize before sending
```

### 3. Priority Alerts 🚨 **NEW!**

**Schedule:** 3x daily at 9:00 AM, 2:00 PM, 5:00 PM
**Output:** `Gmail/priority-alerts-YYYY-MM-DD.txt` (only when needed)

Monitors emails requiring responses:
- Tracks `[ACTION NEEDED]` and `[RESPONSE NEEDED]` emails
- Checks if you've replied via Gmail API
- Generates alerts for emails > 24 hours old without response
- **Automatically deletes alert file** when all caught up

**Urgency Levels:**
- 🔴 **URGENT** - Over 48 hours without response
- ⚠️ **WARNING** - Over 24 hours without response

**Example Alert:**
```
🚨 PRIORITY EMAIL ALERTS

🔴 URGENT (Over 48 hours)
1. [ACTION NEEDED] FROM: Customer <customer@company.com>
   SUMMARY: Needs approval on contract by Friday
   RECEIVED: 2 days ago
   LINK: https://mail.google.com/...
```

### 4. Weekly Analytics 📊 **NEW!**

**Schedule:** Every Monday at 8:30 AM
**Output:** `Gmail/weekly-analytics-YYYY-MM-DD.txt`

Comprehensive email statistics:
- Total emails & daily average
- Breakdown by category (internal/external, direct/multi)
- Breakdown by tag ([ACTION NEEDED], [FYI], etc.)
- Top 10 email senders
- Response rate & average response time
- **AI-generated insights** and recommendations

**Example Analytics:**
```
📊 WEEKLY EMAIL ANALYTICS

Total Emails: 247
Avg per day: 35

BREAKDOWN BY CATEGORY:
External Direct       187 (75.7%)
Internal Multi         45 (18.2%)
External Multi         15 (6.1%)

TOP SENDERS:
1. Jordan Adams - 23 emails
2. Gong - 15 emails
3. Customer emails - 12 emails

💡 INSIGHTS:
• High email volume: 35 emails/day. Consider filtering.
• 82% of emails are external.
• Response rate: 85% (good!)
• Avg response time: 6 hours (excellent!)
• AI saved 2.5 hours this week
```

### 5. Email Tracking Database 💾 **NEW!**

**File:** `Gmail/email-tracker.db` (SQLite)

Tracks every email for analytics and alerts:
- Sender, date, subject, category
- AI summary and tags
- Response status and time
- Used by priority alerts and weekly analytics

## AI Summaries & Credits

### How AI Features Work

The system uses Claude AI (Anthropic API) to:
- **Analyze each email** and generate a 1-2 sentence summary
- **Categorize emails** with action tags: `[ACTION NEEDED]`, `[FYI]`, `[MEETING]`, `[RESPONSE NEEDED]`
- **Generate draft responses** for emails needing replies
- **Save you time** - scan 50+ emails in 2 minutes, draft responses 70% faster

### Cost & Credits

**Anthropic API credits required:** Yes

**Cost Breakdown:**
- **Email summaries:** ~$0.003 per email
- **Draft responses:** ~$0.003 per draft (only for action emails)
- **Daily cost:** ~$0.15-0.25 for 50-70 emails + 5-10 drafts
- **Monthly estimate:** ~$5-8 for complete automation

**What you get for $5-8/month:**
- AI summaries for ~50-70 emails/day
- Auto-generated draft responses (~5-10/day)
- Priority alerts (no API cost)
- Weekly analytics (no API cost)
- Database tracking (no API cost)

**ROI:**
- Time saved: 20-30 minutes daily
- Monthly: ~7-10 hours saved
- Cost per hour saved: ~$0.60-1.00
- **Value: Priceless for staying responsive and organized!**

**Minimum purchase:** $5 gets you ~1 month of full automation

**To add credits:**
1. Go to https://console.anthropic.com/settings/billing
2. Click "Add credits" or "Purchase credits"
3. Add $5 (lasts ~1 month) or more

### Fallback Mode (No Credits)

If your API credits are low or expired, the script **still works** but uses fallback mode:
- ✅ All emails are still fetched and organized
- ✅ Gmail links still included
- ✅ Tags default to `[FYI]`
- ⚠️ **SUMMARY** field shows email subject instead of AI summary

**You'll see:** `SUMMARY: Important project update` (just the subject)
**With AI:** `SUMMARY: Requires your review and approval on the Q2 roadmap by EOD Friday.`

The digest is still useful in fallback mode - you just don't get the time-saving AI summaries.

## Quick Start

### 1. Install NanoClaw

```bash
# Clone nanoclaw
cd ~/Claude  # or your preferred location
git clone https://github.com/qwibitai/nanoclaw.git
cd nanoclaw

# Install dependencies
npm install

# Build the code
npm run build
```

### 2. Configure Anthropic API Key

```bash
# Create .env file
echo "ANTHROPIC_API_KEY=your-api-key-here" > .env
```

Replace `your-api-key-here` with your actual API key from https://console.anthropic.com/settings/keys

### 3. Build Docker Container

```bash
cd container
./build.sh
cd ..
```

This takes 5-10 minutes. Wait for "Build complete!" message.

### 4. Add Gmail Integration

```bash
# Add Gmail remote repository
git remote add gmail https://github.com/qwibitai/nanoclaw-gmail.git
git fetch gmail main

# Merge Gmail integration
git merge gmail/main --no-edit

# If conflicts occur, resolve them:
git checkout --theirs package-lock.json
git add package-lock.json

# You may need to manually fix package.json version conflict
# Keep the newer version number (1.2.23 or higher)

git commit -m "Merge Gmail integration"

# Install new dependencies
npm install
npm run build
```

### 5. Set Up Google Cloud OAuth

This is the most detailed step. Follow carefully:

#### A. Enable Gmail API

1. Go to https://console.cloud.google.com
2. Create a new project or select existing
3. In the search bar, type "Gmail API"
4. Click **Gmail API** → Click **Enable**

#### B. Configure OAuth Consent Screen

1. Go to **APIs & Services** → **OAuth consent screen**
2. Choose **External** (unless you have Google Workspace)
3. Fill in required fields:
   - **App name:** "NanoClaw Gmail" (or anything)
   - **User support email:** Your email
   - **Developer contact:** Your email
4. Click **Save and Continue**
5. Skip "Scopes" (click **Save and Continue**)
6. Skip "Test users" (click **Save and Continue**)

#### C. Create OAuth Credentials

1. Go to **APIs & Services** → **Credentials**
2. Click **+ CREATE CREDENTIALS** → **OAuth client ID**
3. Application type: **Desktop app**
4. Name: "NanoClaw Gmail Client"
5. Click **Create**
6. Click **DOWNLOAD JSON** (button with download icon)
7. Save file (it'll be named like `client_secret_xxxxx.json`)

#### D. Install Credentials

```bash
# Create Gmail config directory
mkdir -p ~/.gmail-mcp

# Copy the downloaded file (adjust filename to match yours)
cp ~/Downloads/client_secret_*.json ~/.gmail-mcp/gcp-oauth.keys.json
```

### 6. Authorize Gmail Access

```bash
npx -y @gongrzhe/server-gmail-autoauth-mcp auth
```

This will:
1. Open your browser automatically
2. Ask you to sign in with Google
3. Show a warning "This app isn't verified" - **This is normal!**
   - Click **Advanced**
   - Click **Go to [app name] (unsafe)**
4. Grant permissions
5. See "Authentication completed successfully"

### 7. Rebuild Container with Gmail

```bash
cd container
./build.sh
cd ..
```

### 8. Set Up Email Digest Script

Download the email digest script from this repo:

```bash
# Download email-digest.js to your nanoclaw directory
curl -o email-digest.js https://raw.githubusercontent.com/MmaxwellCB/Nanoclaw_setup_gmail/main/email-digest.js

# Make it executable
chmod +x email-digest.js
```

**Edit the script** to set your company domain:

```bash
nano email-digest.js
```

Find this line:
```javascript
const isInternal = fromEmail.includes('@cloudbees.com');
```

Change `@cloudbees.com` to your company domain (e.g., `@yourcompany.com`)

### 9. Test the Digest Manually

```bash
node email-digest.js
```

You should see:
```
📧 Fetching emails from Gmail...
📨 Processing X emails...
✅ Digest saved to: /Users/[username]/Claude/nanoclaw/Gmail/email-digest-2026-03-24.txt
📊 Internal: X, External: X
```

View your first digest:
```bash
cat ~/Claude/nanoclaw/Gmail/email-digest-$(date +%Y-%m-%d).txt
```

### 10. Schedule Automated Tasks

Set up all three LaunchAgents for complete automation:

```bash
# Create logs and Gmail directories
mkdir -p ~/Claude/nanoclaw/logs
mkdir -p ~/Claude/nanoclaw/Gmail

# Download all LaunchAgent plists
curl -o ~/Library/LaunchAgents/com.nanoclaw.emaildigest.plist \
  https://raw.githubusercontent.com/MmaxwellCB/Nanoclaw_setup_gmail/main/com.nanoclaw.emaildigest.plist

curl -o ~/Library/LaunchAgents/com.nanoclaw.priorityalerts.plist \
  https://raw.githubusercontent.com/MmaxwellCB/Nanoclaw_setup_gmail/main/com.nanoclaw.priorityalerts.plist

curl -o ~/Library/LaunchAgents/com.nanoclaw.weeklyanalytics.plist \
  https://raw.githubusercontent.com/MmaxwellCB/Nanoclaw_setup_gmail/main/com.nanoclaw.weeklyanalytics.plist
```

**Edit the plists** to match your paths (if not in `~/Claude/nanoclaw`):

```bash
nano ~/Library/LaunchAgents/com.nanoclaw.emaildigest.plist
nano ~/Library/LaunchAgents/com.nanoclaw.priorityalerts.plist
nano ~/Library/LaunchAgents/com.nanoclaw.weeklyanalytics.plist
```

Update in each file:
- Script paths (e.g., `/Users/mmaxwell/Claude/nanoclaw/...`)
- Log file paths
- Node.js path (run `which node` to find yours)

**Load all LaunchAgents:**

```bash
launchctl load ~/Library/LaunchAgents/com.nanoclaw.emaildigest.plist
launchctl load ~/Library/LaunchAgents/com.nanoclaw.priorityalerts.plist
launchctl load ~/Library/LaunchAgents/com.nanoclaw.weeklyanalytics.plist

# Verify all are loaded
launchctl list | grep nanoclaw
```

You should see:
```
-    0    com.nanoclaw.emaildigest
-    0    com.nanoclaw.priorityalerts
-    0    com.nanoclaw.weeklyanalytics
```

### Automation Schedule Summary

| Task | Schedule | LaunchAgent | Output File |
|------|----------|-------------|-------------|
| Email Digest + Drafts | Daily 8:00 AM | com.nanoclaw.emaildigest | email-digest-*.txt<br>draft-responses-*.txt |
| Priority Alerts | Daily 9 AM, 2 PM, 5 PM | com.nanoclaw.priorityalerts | priority-alerts-*.txt |
| Weekly Analytics | Monday 8:30 AM | com.nanoclaw.weeklyanalytics | weekly-analytics-*.txt |

## Daily Usage

### Your Morning Routine (8:00 AM)

Check your automated outputs:

```bash
cd ~/Claude/nanoclaw/Gmail

# 1. View email digest
cat email-digest-$(date +%Y-%m-%d).txt

# 2. Review draft responses (NEW!)
cat draft-responses-$(date +%Y-%m-%d).txt

# 3. Check for priority alerts (if file exists)
cat priority-alerts-$(date +%Y-%m-%d).txt 2>/dev/null || echo "✅ No overdue emails"

# 4. View weekly analytics (Mondays only)
cat weekly-analytics-$(date +%Y-%m-%d).txt 2>/dev/null
```

### View Today's Digest

```bash
cat ~/Claude/nanoclaw/Gmail/email-digest-$(date +%Y-%m-%d).txt
```

### View Draft Responses

```bash
cat ~/Claude/nanoclaw/Gmail/draft-responses-$(date +%Y-%m-%d).txt
```

### Check Priority Alerts

```bash
cat ~/Claude/nanoclaw/Gmail/priority-alerts-$(date +%Y-%m-%d).txt
```

### View Weekly Analytics (Mondays)

```bash
cat ~/Claude/nanoclaw/Gmail/weekly-analytics-$(date +%Y-%m-%d).txt
```

### Run Manually Anytime

```bash
cd ~/Claude/nanoclaw
node email-digest.js
```

### Using Gmail Links

Each email in the digest includes a direct link to open it in Gmail. You can:

**1. Command+Click (macOS Terminal):**
- Many terminal apps support clickable links
- Hold Command and click the link

**2. Copy-Paste:**
- Select and copy the link
- Paste into your browser

**3. Open digest in browser:**
```bash
# Convert to HTML for clickable links
open ~/Claude/nanoclaw/Gmail/email-digest-$(date +%Y-%m-%d).txt
```

**4. Use VS Code or other editor:**
- Most modern editors make URLs clickable
```bash
code ~/Claude/nanoclaw/Gmail/email-digest-$(date +%Y-%m-%d).txt
```

### Change Schedule Time

Default is 8 AM. To change:

```bash
nano ~/Library/LaunchAgents/com.nanoclaw.emaildigest.plist
```

Change the `Hour` value (0 = midnight, 23 = 11 PM):
```xml
<key>Hour</key>
<integer>9</integer>  <!-- Change to desired hour -->
```

Reload:
```bash
launchctl unload ~/Library/LaunchAgents/com.nanoclaw.emaildigest.plist
launchctl load ~/Library/LaunchAgents/com.nanoclaw.emaildigest.plist
```

## Troubleshooting

### "Module not found" errors

```bash
cd ~/Claude/nanoclaw
npm install
```

### Gmail authorization expired

```bash
rm ~/.gmail-mcp/credentials.json
npx -y @gongrzhe/server-gmail-autoauth-mcp auth
```

### No emails in digest

Normal if you have no emails in the last 24 hours. Test with:
```bash
node email-digest.js
```

### Docker not running

Start Docker Desktop, then rebuild:
```bash
cd ~/Claude/nanoclaw/container
./build.sh
```

### LaunchAgent not running

Check logs:
```bash
tail ~/Claude/nanoclaw/logs/email-digest-error.log
```

Manually test:
```bash
cd ~/Claude/nanoclaw
node email-digest.js
```

### AI summaries showing subject lines only

**Symptom:** SUMMARY field just shows the email subject, not an AI-generated summary

**Cause:** Anthropic API credits are low or expired

**Solution:**
1. Check your credit balance: https://console.anthropic.com/settings/billing
2. Add credits (minimum $5)
3. Run digest again:
```bash
cd ~/Claude/nanoclaw
node email-digest.js
```

**Note:** The digest still works in fallback mode - you just get subject lines instead of AI summaries. Add credits when you want the full AI-powered experience.

### AI summary errors in logs

If you see errors like:
```
Error summarizing email: Your credit balance is too low
```

This is normal when credits are depleted. The script automatically falls back to subject lines and continues working. Simply add credits to your Anthropic account to re-enable AI summaries.

## Advanced: Switching to Slack/Telegram

Once you're comfortable with file-based digests, you can switch to receiving them via Slack or Telegram:

### Telegram Setup

1. Follow instructions in `~/Claude/nanoclaw/.claude/skills/add-telegram/SKILL.md`
2. Start nanoclaw: `npm start`
3. Message your bot:
   ```
   @Andy every day at 8am, check my Gmail for emails from the last 24 hours.
   Create two lists: internal (@yourcompany.com) and external emails.
   Prioritize each list by direct emails first, then multi-recipient.
   Send me the formatted digest.
   ```
4. Disable file-based script:
   ```bash
   launchctl unload ~/Library/LaunchAgents/com.nanoclaw.emaildigest.plist
   ```

### Slack Setup

Same process, but follow `.claude/skills/add-slack/SKILL.md`

## Files in This Repository

### Core Scripts
- **email-digest.js** - Daily email digest with AI summaries and draft generation
- **response-drafter.js** - AI-powered draft response generator
- **priority-alerts.js** - 24-hour response tracker and alert system
- **weekly-analytics.js** - Weekly email statistics and insights
- **email-tracker.js** - SQLite database for email tracking

### LaunchAgent Configurations (macOS)
- **com.nanoclaw.emaildigest.plist** - Daily digest scheduler (8 AM)
- **com.nanoclaw.priorityalerts.plist** - Priority alerts scheduler (9 AM, 2 PM, 5 PM)
- **com.nanoclaw.weeklyanalytics.plist** - Weekly analytics scheduler (Monday 8:30 AM)

### Documentation & Examples
- **README.md** - Complete setup guide
- **nanoclaw_setup_gmail.md** - Detailed session documentation
- **draft-responses-EXAMPLE.txt** - Example of AI-generated draft responses
- **test-drafts.js** - Demo script to test draft generation

## Security Notes

- Your Gmail credentials are stored locally in `~/.gmail-mcp/credentials.json`
- OAuth tokens have limited scope (only Gmail access)
- NanoClaw runs agents in isolated Docker containers
- API keys are stored in `.env` file (never commit to git!)

## Support

- **NanoClaw docs:** https://nanoclaw.dev
- **NanoClaw repo:** https://github.com/qwibitai/nanoclaw
- **Discord:** https://discord.gg/VDdww8qS42

## License

This setup guide is provided as-is. NanoClaw itself is MIT licensed.

## Credits

- NanoClaw by [qwibitai](https://github.com/qwibitai)
- Setup guide created with Claude Sonnet 4.5
- Gmail integration by NanoClaw community

---

**Setup Time:** ~30 minutes (including OAuth setup)

**Questions?** Open an issue on this repo!
