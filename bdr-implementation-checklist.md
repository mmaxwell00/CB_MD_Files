# BDR Automation Implementation Checklist

**Goal:** Automated customer identification + personalized email draft generation
**Platform:** NanoClaw (running on your Mac)
**Cost:** $10-30/month (Claude API only)

---

## ✅ Pre-Implementation Checklist

### Verify Existing Setup

- [ ] NanoClaw installed at `~/Claude/nanoclaw`
- [ ] Gmail integration working (already done! ✅)
- [ ] Messaging channel configured (WhatsApp, Telegram, or Slack)
  - Run `/add-whatsapp` or `/add-telegram` if not done yet
- [ ] NanoClaw service running (`npm start` or LaunchAgent)
- [ ] Claude API key in `.env` (ANTHROPIC_API_KEY)

### Gather API Credentials

- [ ] **Salesforce:**
  - [ ] Instance URL (e.g., https://cloudbees.my.salesforce.com)
  - [ ] Access token OR OAuth refresh token
  - [ ] Confirm read access to: Accounts, Contacts, Opportunities

- [ ] **Confluence:**
  - [ ] Base URL (e.g., https://cloudbees.atlassian.net)
  - [ ] API token (Settings → Personal Access Tokens)
  - [ ] Confirm read access to Sales/Customer Success spaces

- [ ] **LinkedIn Sales Navigator (Optional):**
  - [ ] Confirm CRM Sync is enabled (check with Sales Ops)
  - [ ] Verify Salesforce fields for LinkedIn data

- [ ] **News API (Optional):**
  - [ ] Sign up at newsapi.org (free tier: 100 requests/day)
  - [ ] Get API key if you want automated news scanning

---

## 📦 Week 1: Foundation

### Day 1: Database Setup

- [ ] Create database directory:
  ```bash
  cd ~/Claude/nanoclaw
  mkdir -p data
  ```

- [ ] Create database schema file:
  - [ ] Create `.claude/skills/add-bdr-automation/database/schema.sql`
  - [ ] Copy schema from architecture document

- [ ] Initialize database:
  ```bash
  sqlite3 data/bdr-automation.db < .claude/skills/add-bdr-automation/database/schema.sql
  ```

- [ ] Verify tables created:
  ```bash
  sqlite3 data/bdr-automation.db ".tables"
  # Should show: accounts, contacts, signals, outreach_drafts, queue_entries
  ```

### Day 2: Core Library

- [ ] Create library directory:
  ```bash
  mkdir -p .claude/skills/add-bdr-automation/lib
  ```

- [ ] Build database library (`lib/database.js`):
  - [ ] `upsertAccount()`
  - [ ] `insertSignal()`
  - [ ] `getTopAccounts()`
  - [ ] `getSignals()`
  - [ ] `insertOutreachDraft()`
  - [ ] `insertQueueEntry()`

- [ ] Test database operations:
  ```bash
  node -e "import('./lib/database.js').then(async db => {
    const id = await db.upsertAccount({ name: 'Test Corp', domain: 'test.com' });
    console.log('Account ID:', id);
  });"
  ```

- [ ] Build scoring library (`lib/scoring.js`):
  - [ ] `scoreICPFit()`
  - [ ] `scoreTriggers()`
  - [ ] `scoreRelationship()`
  - [ ] `scorePlayClarity()`
  - [ ] `scoreTechnicalFit()`

### Day 3: Configuration Files

- [ ] Create config directory:
  ```bash
  mkdir -p .claude/skills/add-bdr-automation/config
  ```

- [ ] Create `config/keywords.json`:
  - [ ] Add all BDR keywords (renewal, jenkins, flaky test, etc.)
  - [ ] Map each to signal type, play, confidence

- [ ] Create `config/scoring-weights.json`:
  - [ ] Set component weights (ICP: 35%, Trigger: 25%, etc.)
  - [ ] Define ICP criteria and point values
  - [ ] Define trigger values and recency boosts

- [ ] Create keywords loader (`lib/keywords.js`):
  ```javascript
  export function loadKeywords() {
    return JSON.parse(fs.readFileSync('config/keywords.json'));
  }
  ```

### Day 4: First Agent - Salesforce Scanner

- [ ] Add Salesforce credentials to `.env`:
  ```bash
  echo "SALESFORCE_INSTANCE_URL=https://cloudbees.my.salesforce.com" >> .env
  echo "SALESFORCE_ACCESS_TOKEN=your_token_here" >> .env
  ```

- [ ] Create `agents/salesforce-scanner.js`
  - [ ] Query renewals within 180 days
  - [ ] Query CBCI footprint
  - [ ] Query closed-lost opportunities
  - [ ] Insert signals into database

- [ ] Test manually:
  ```bash
  node .claude/skills/add-bdr-automation/agents/salesforce-scanner.js
  ```

- [ ] Verify signals inserted:
  ```bash
  sqlite3 data/bdr-automation.db "SELECT * FROM signals WHERE source='salesforce';"
  ```

### Day 5: Gmail BDR Scanner

- [ ] Create `agents/gmail-bdr-scanner.js`
  - [ ] Reuse Gmail OAuth from existing setup (already working!)
  - [ ] Load BDR keywords
  - [ ] Scan last 24 hours of emails
  - [ ] Extract signals and insert into database

- [ ] Test manually:
  ```bash
  node .claude/skills/add-bdr-automation/agents/gmail-bdr-scanner.js
  ```

- [ ] Verify signals:
  ```bash
  sqlite3 data/bdr-automation.db "SELECT * FROM signals WHERE source='email';"
  ```

---

## 📦 Week 2: Signal Sources

### Day 6: Confluence Scanner

- [ ] Add Confluence credentials to `.env`:
  ```bash
  echo "CONFLUENCE_BASE_URL=https://cloudbees.atlassian.net" >> .env
  echo "CONFLUENCE_API_TOKEN=your_token_here" >> .env
  ```

- [ ] Create `agents/confluence-scanner.js`
  - [ ] Define CQL queries (account plans, champion maps, etc.)
  - [ ] Search Confluence API
  - [ ] Extract account names from page titles
  - [ ] Analyze content for pain points
  - [ ] Insert signals

- [ ] Test manually
- [ ] Verify signals inserted

### Day 7: LinkedIn Sync Adapter

- [ ] Verify LinkedIn CRM Sync is enabled (check Salesforce)

- [ ] Create `agents/linkedin-scanner.js`
  - [ ] Query Salesforce for LinkedIn-enriched fields
  - [ ] Detect job changes (Title_Changed_Date__c)
  - [ ] Detect company changes (Company_Change_Date__c)
  - [ ] Insert signals

- [ ] Test manually
- [ ] Verify signals

### Day 8: Web Crawler

- [ ] Create `agents/web-crawler.js`
  - [ ] Define signal patterns (hiring, blog keywords, etc.)
  - [ ] Fetch company pages (careers, blog, news)
  - [ ] Parse HTML with cheerio
  - [ ] Match keywords
  - [ ] Insert signals

- [ ] Test with 3-5 sample domains
- [ ] Verify signals

### Day 9: Scoring Engine

- [ ] Create `agents/scoring-engine.js`
  - [ ] Import scoring library
  - [ ] Get accounts with recent signals
  - [ ] Calculate all 5 score components
  - [ ] Apply blockers
  - [ ] Update account scores in database

- [ ] Test manually:
  ```bash
  node .claude/skills/add-bdr-automation/agents/scoring-engine.js
  ```

- [ ] Check scores:
  ```bash
  sqlite3 data/bdr-automation.db "SELECT name, current_score FROM accounts ORDER BY current_score DESC LIMIT 10;"
  ```

### Day 10: Play Classifier

- [ ] Create `agents/play-classifier.js`
  - [ ] Count signals by play
  - [ ] Calculate play clarity
  - [ ] Update account primary_play
  - [ ] Set play_confidence

- [ ] Test manually
- [ ] Verify play classifications:
  ```bash
  sqlite3 data/bdr-automation.db "SELECT name, primary_play, play_confidence FROM accounts WHERE primary_play IS NOT NULL;"
  ```

---

## 📦 Week 3: Email Draft Generation + Queue

### Day 11-12: Queue Generator with Email Drafts

- [ ] Create `agents/queue-generator.js`
  - [ ] Query top 20 accounts (score > 40)
  - [ ] For EACH account in top 20:
    - [ ] Get top 5 signals
    - [ ] Get primary contact
    - [ ] Generate "why now" summary
    - [ ] **Call Claude API to generate:**
      - [ ] **Email draft (subject + body)**
      - [ ] **Call opener**
      - [ ] **LinkedIn message**
      - [ ] **Discovery questions**
    - [ ] Save drafts to database
  - [ ] Format queue message
  - [ ] Save to file
  - [ ] Send to NanoClaw (appears on your phone)

- [ ] Test email draft generation:
  ```bash
  node .claude/skills/add-bdr-automation/agents/queue-generator.js
  ```

- [ ] Verify drafts created:
  ```bash
  sqlite3 data/bdr-automation.db "SELECT account_id, channel, subject_line FROM outreach_drafts WHERE date(generated_at) = date('now');"
  ```

- [ ] Check output file:
  ```bash
  cat .claude/skills/add-bdr-automation/output/queue-$(date +%Y-%m-%d).txt
  ```

### Day 13: LaunchAgent Scheduling

Create LaunchAgent plist files for each agent:

- [ ] `com.nanoclaw.bdr-salesforce-scanner.plist` (6:00 AM)
- [ ] `com.nanoclaw.bdr-confluence-scanner.plist` (6:10 AM)
- [ ] `com.nanoclaw.bdr-linkedin-scanner.plist` (6:20 AM)
- [ ] `com.nanoclaw.bdr-web-crawler.plist` (6:30 AM)
- [ ] `com.nanoclaw.bdr-scoring-engine.plist` (6:45 AM)
- [ ] `com.nanoclaw.bdr-play-classifier.plist` (6:45 AM)
- [ ] `com.nanoclaw.bdr-queue-generator.plist` (7:00 AM)
- [ ] Update existing `com.nanoclaw.emaildigest.plist` to call gmail-bdr-scanner.js

Load all LaunchAgents:
```bash
cd ~/Library/LaunchAgents
for plist in com.nanoclaw.bdr-*.plist; do
  launchctl load "$plist"
done
```

- [ ] Verify loaded:
  ```bash
  launchctl list | grep nanoclaw
  ```

### Day 14: NanoClaw Agent Group

- [ ] Create BDR automation group:
  ```
  @Andy create a new group called "BDR Automation"
  ```

- [ ] Add agent memory to `groups/bdr-automation/CLAUDE.md`:
  - [ ] Role description
  - [ ] Play definitions
  - [ ] Database location
  - [ ] Scoring rules
  - [ ] Commands the agent can handle

- [ ] Test agent commands:
  ```
  @Andy show me today's queue
  @Andy what signals for [account]?
  @Andy generate draft for [account]
  @Andy send email to [account]
  ```

---

## 📦 Week 4: Testing & Refinement

### Day 15-16: End-to-End Test

- [ ] Let all agents run on schedule
- [ ] Verify queue generated at 7:00 AM
- [ ] Review draft quality for all 20 accounts
- [ ] Check that drafts reference specific signals
- [ ] Verify play classifications are accurate

### Day 17-18: Refine Drafts

Based on first batch of drafts:

- [ ] Adjust prompt template in `queue-generator.js` if needed
- [ ] Update keyword mappings if signals are missed
- [ ] Tune scoring weights if queue quality is off
- [ ] Add/remove signal patterns based on results

### Day 19: Add Salesforce Writeback

- [ ] Create `lib/salesforce.js` with:
  - [ ] `logActivity()` - Create Task in Salesforce
  - [ ] `updateOpportunity()` - Update opportunity stage
  - [ ] `createLead()` - Create new lead

- [ ] Update queue-generator to log tasks:
  ```javascript
  await salesforce.logActivity({
    accountId: account.salesforceAccountId,
    subject: 'BDR Outreach - Smart Tests',
    status: 'Planned',
    priority: 'High',
    dueDate: new Date()
  });
  ```

- [ ] Test Salesforce writeback

### Day 20-21: Production Monitoring

- [ ] Set up log monitoring:
  ```bash
  # Create combined log viewer
  tail -f ~/Claude/nanoclaw/logs/bdr-*.log
  ```

- [ ] Create daily health check:
  ```
  @Andy show me BDR system stats for today
  ```

  Agent should report:
  - Signals collected (by source)
  - Accounts scored
  - Queue size
  - Drafts generated
  - Emails sent
  - Any errors

- [ ] Test error handling:
  - [ ] Salesforce API failure (agent should log error, continue)
  - [ ] Claude API rate limit (agent should retry with backoff)
  - [ ] Invalid email address (agent should skip and warn)

---

## 🚀 Going Live

### Day 22: First Production Run

Morning of Day 22:

- [ ] **7:00 AM** - Receive queue on your phone
- [ ] Review top 5 drafts
- [ ] Test sending 1-2 emails via agent
- [ ] Verify emails arrive correctly
- [ ] Check Salesforce for logged activities

### Week 4: Daily Operation

**Your new morning routine:**

1. **7:05 AM** - Queue arrives on WhatsApp/Telegram
2. **7:10-7:30 AM** - Review drafts over coffee
3. **7:30-8:00 AM** - Send approved emails:
   ```
   @Andy send email to Acme Corp
   @Andy send email to TechStart Inc
   @Andy rewrite GlobalBank email to be less formal, then send
   ```
4. **Throughout day** - Agent monitors for responses and alerts you

**Weekly:**
- [ ] Review queue quality (are the right accounts showing up?)
- [ ] Check draft acceptance rate (how many you send without edits?)
- [ ] Adjust scoring weights if needed
- [ ] Add new keywords as you discover them

---

## 📊 Success Metrics

### Week 1 Target
- [ ] 50+ accounts in database
- [ ] 100+ signals collected
- [ ] Daily queue generating successfully
- [ ] 20 email drafts per day

### Week 2 Target
- [ ] 100+ accounts in database
- [ ] All signal sources working
- [ ] Average queue score > 65
- [ ] Draft acceptance rate > 70% (you send without major edits)

### Week 4 Target
- [ ] 200+ accounts in database
- [ ] 5+ emails sent per day
- [ ] 2+ meetings booked per week
- [ ] System running without manual intervention

### Month 2 Target
- [ ] 500+ accounts in database
- [ ] 10+ emails sent per day
- [ ] 5+ meetings booked per week
- [ ] Pipeline contribution measurable

---

## 🛠️ Maintenance Tasks

### Daily (Automated)
- ✅ Signal collection (6:00-6:30 AM)
- ✅ Account scoring (6:45 AM)
- ✅ Queue generation (7:00 AM)
- ✅ Email drafts created (7:00-7:05 AM)

### Weekly (5 minutes)
- [ ] Review agent logs for errors
- [ ] Check database size:
  ```bash
  du -h ~/Claude/nanoclaw/data/bdr-automation.db
  ```
- [ ] Archive old queue files (keep last 30 days):
  ```bash
  find .claude/skills/add-bdr-automation/output -name "queue-*.txt" -mtime +30 -delete
  ```

### Monthly (15 minutes)
- [ ] Review and update keywords based on discovered patterns
- [ ] Tune scoring weights based on which accounts convert
- [ ] Check Claude API usage and costs
- [ ] Update agent memory with learned patterns

---

## 🎯 Email Draft Quality Checklist

For each email draft, the system automatically ensures:

### Content Quality
- [ ] Subject line references THEIR context (hiring, pain, renewal)
- [ ] Subject line is < 70 characters
- [ ] Body leads with signal/trigger (not CloudBees intro)
- [ ] Body mentions specific evidence (blog post, job listing, date)
- [ ] Body focuses on ONE pain point
- [ ] Body presents ONE play (not multiple products)
- [ ] Body includes ONE clear CTA
- [ ] Total length: 100-150 words
- [ ] Tone: Professional peer-to-peer (not salesy)
- [ ] No jargon or buzzwords

### Personalization
- [ ] Contact name is correct
- [ ] References specific signal (hiring, blog post, renewal date)
- [ ] Aligned with contact persona (VP Eng vs. QA Lead)
- [ ] Play matches their specific pain
- [ ] Value proposition is concrete (e.g., "40-60% faster" not "better testing")

### Compliance
- [ ] No false claims or guarantees
- [ ] No pricing (leave for sales)
- [ ] No technical commitments
- [ ] Appropriate for contact level (exec vs. IC)

---

## 📧 Email Draft Variations by Play

The system automatically generates different email styles based on the detected play:

### Control Plane Drafts
**Focus:** Visibility, governance, audit, multi-tool complexity
**Keywords used:** Unified control plane, visibility, evidence, governance
**Typical signal:** Jenkins + GitHub Actions, audit pressure, governance drift
**Example opening:** "I noticed you're using both Jenkins and GitHub Actions..."

### Release Orchestration Drafts
**Focus:** Multi-team coordination, approval automation, deployment tracking
**Keywords used:** Release coordination, approvals, deployment visibility
**Typical signal:** Release incident, manual approvals, multi-service releases
**Example opening:** "Saw the release coordination discussion in your thread..."

### Smart Tests Drafts
**Focus:** Test performance, flake reduction, CI cost optimization
**Keywords used:** Test suite performance, AI test selection, flake detection
**Typical signal:** QA hiring, "flaky tests" mention, long test suites
**Example opening:** "Congrats on the QA engineer hiring. Test suites keeping up?"

### Feature Management Drafts
**Focus:** Progressive delivery, rollback confidence, flag governance
**Keywords used:** Progressive delivery, kill switches, centralized flags
**Typical signal:** Rollback pain, homegrown flags, risky rollouts
**Example opening:** "Read about your rollback challenges..."

---

## 💡 Agent Commands Reference

Once the system is running, you can:

### View Queue & Drafts
```
@Andy show me today's queue
@Andy show the email draft for Acme Corp
@Andy show all 20 drafts
@Andy what's the highest scored account today?
```

### Manage Drafts
```
@Andy rewrite the Acme Corp email to be more technical
@Andy make the TechStart email shorter
@Andy regenerate the email for GlobalBank focusing on compliance
@Andy show me alternative angles for FastShip
```

### Send Emails
```
@Andy send the email to Acme Corp
@Andy send emails to top 5 accounts
@Andy send all approved emails (requires approval)
```

### Research & Scoring
```
@Andy what signals triggered Acme Corp today?
@Andy why is TechStart's score so high?
@Andy show me all Smart Tests opportunities
@Andy rescore GlobalBank (I just got new info)
```

### Database Queries
```
@Andy how many accounts scored above 70 this week?
@Andy show me all renewal signals from the last 7 days
@Andy what's the average score by industry?
@Andy which play has the most opportunities?
```

### System Health
```
@Andy show me errors from today's run
@Andy how many signals did we collect today by source?
@Andy what's the token usage for this month?
@Andy are all scheduled agents running?
```

---

## 🔧 Troubleshooting Email Drafts

### Draft Quality Issues

**Problem:** Drafts are too generic (not personalized)
**Fix:**
- Check that signals are being captured correctly
- Verify account enrichment (industry, size, tools)
- Add more specific keywords to config/keywords.json
- Improve signal evidence extraction

**Problem:** Drafts are too long
**Fix:**
- Update prompt in queue-generator.js:
  ```javascript
  "Write ONE concise email (75-100 words max)" // Reduced from 100-150
  ```

**Problem:** Wrong play suggested
**Fix:**
- Review signal-to-play mappings in config/keywords.json
- Check play classification logic in play-classifier.js
- May need to adjust play clarity threshold

**Problem:** Draft doesn't reference the specific signal
**Fix:**
- Improve signal evidence extraction in scanner agents
- Pass more context to LLM prompt in queue-generator.js

### Agent Communication Issues

**Problem:** Agent not sending queue to phone
**Fix:**
- Check NanoClaw service is running: `launchctl list | grep nanoclaw`
- Verify messaging channel is configured (WhatsApp/Telegram)
- Check IPC directory exists: `ls ~/Claude/nanoclaw/groups/main/store/ipc/`

**Problem:** Can't send emails via agent
**Fix:**
- Verify Gmail channel is in tool-only mode (already configured)
- Check Gmail OAuth credentials: `ls ~/.gmail-mcp/credentials.json`
- Test Gmail send manually:
  ```
  @Andy send a test email to myself
  ```

---

## 📈 Optimization Tips

### Improving Draft Acceptance Rate

**Track which drafts you edit vs. send as-is:**
```sql
-- Add to database schema
ALTER TABLE outreach_drafts ADD COLUMN edited INTEGER DEFAULT 0;
ALTER TABLE outreach_drafts ADD COLUMN sent INTEGER DEFAULT 0;
```

**After week 1, analyze:**
```sql
SELECT play,
       COUNT(*) as total,
       SUM(sent) as sent_count,
       SUM(edited) as edited_count,
       ROUND(AVG(sent * 100.0), 2) as send_rate
FROM outreach_drafts
WHERE date(generated_at) >= date('now', '-7 days')
GROUP BY play;
```

If Smart Tests drafts have 90% send rate but Control Plane has 50%, focus on improving Control Plane prompts.

### Reducing Token Costs

**Current:** ~20,000 tokens/day for 20 accounts

**Optimizations:**
1. **Generate drafts only for top 10** (not all 20)
   - Saves 10,000 tokens/day = $3/month

2. **Use template-based drafts for low-confidence accounts**
   - Only use LLM for score > 70
   - Use templates for score 40-70

3. **Batch generation with longer context**
   - Generate all 20 drafts in one API call
   - Uses caching, reduces total tokens by ~30%

4. **Use Haiku for simpler drafts**
   - Control Plane/Release Orch: Sonnet (complex)
   - Smart Tests/Feature Management: Haiku (simpler)
   - Saves ~50% on token costs

**Potential reduction:** $5/month → $2-3/month

---

## 📁 Final File Structure

```
~/Claude/nanoclaw/
├── .env (API credentials)
├── data/
│   └── bdr-automation.db (SQLite database)
│
├── .claude/skills/add-bdr-automation/
│   ├── SKILL.md (installation guide)
│   ├── README.md (user documentation)
│   │
│   ├── database/
│   │   └── schema.sql
│   │
│   ├── agents/
│   │   ├── salesforce-scanner.js ✉️
│   │   ├── gmail-bdr-scanner.js ✉️
│   │   ├── confluence-scanner.js ✉️
│   │   ├── linkedin-scanner.js ✉️
│   │   ├── web-crawler.js ✉️
│   │   ├── scoring-engine.js 📊
│   │   ├── play-classifier.js 🎯
│   │   └── queue-generator.js 📧 ← CREATES EMAIL DRAFTS
│   │
│   ├── lib/
│   │   ├── database.js (SQLite operations)
│   │   ├── scoring.js (scoring logic)
│   │   ├── keywords.js (keyword loader)
│   │   └── salesforce.js (Salesforce writeback)
│   │
│   ├── config/
│   │   ├── keywords.json (BDR keyword → signal mappings)
│   │   └── scoring-weights.json (scoring configuration)
│   │
│   └── output/ (gitignored)
│       ├── queue-2026-03-27.txt ← Daily queue with ALL DRAFTS
│       ├── queue-2026-03-28.txt
│       └── ... (one per day)
│
├── groups/
│   └── bdr-automation/
│       ├── CLAUDE.md (agent memory)
│       └── store/ (agent workspace)
│
└── ~/Library/LaunchAgents/
    ├── com.nanoclaw.bdr-salesforce-scanner.plist (6:00 AM)
    ├── com.nanoclaw.bdr-confluence-scanner.plist (6:10 AM)
    ├── com.nanoclaw.bdr-linkedin-scanner.plist (6:20 AM)
    ├── com.nanoclaw.bdr-web-crawler.plist (6:30 AM)
    ├── com.nanoclaw.bdr-scoring-engine.plist (6:45 AM)
    ├── com.nanoclaw.bdr-play-classifier.plist (6:45 AM)
    └── com.nanoclaw.bdr-queue-generator.plist (7:00 AM) ← GENERATES DRAFTS
```

---

## ⚡ Quick Start Commands

### Initial Setup (Day 1)
```bash
cd ~/Claude/nanoclaw
mkdir -p .claude/skills/add-bdr-automation/{agents,lib,config,database,output}
mkdir -p data
mkdir -p logs
```

### Add Credentials (Day 1)
```bash
# Edit .env
vim .env

# Add:
SALESFORCE_INSTANCE_URL=https://cloudbees.my.salesforce.com
SALESFORCE_ACCESS_TOKEN=your_token
CONFLUENCE_BASE_URL=https://cloudbees.atlassian.net
CONFLUENCE_API_TOKEN=your_token
```

### Create Database (Day 1)
```bash
sqlite3 data/bdr-automation.db < .claude/skills/add-bdr-automation/database/schema.sql
sqlite3 data/bdr-automation.db ".tables"
```

### Test First Agent (Day 4)
```bash
node .claude/skills/add-bdr-automation/agents/salesforce-scanner.js
sqlite3 data/bdr-automation.db "SELECT COUNT(*) FROM signals;"
```

### Schedule All Agents (Day 13)
```bash
cd ~/Library/LaunchAgents
launchctl load com.nanoclaw.bdr-*.plist
launchctl list | grep bdr
```

### View First Queue (Day 22)
```bash
cat .claude/skills/add-bdr-automation/output/queue-$(date +%Y-%m-%d).txt
```

---

## 💰 Cost Tracking

### Expected Monthly Costs

**Week 1 (Testing):**
- Claude API: ~$1 (low volume testing)

**Week 2 (Full signal collection):**
- Claude API: ~$2 (draft generation tests)

**Week 3-4 (Production):**
- Claude API: ~$5-6/month (20 drafts/day × 30 days)

**Steady State:**
- Claude API: $10-30/month depending on:
  - Number of accounts in daily queue (20-50)
  - Draft regeneration frequency
  - Additional agent interactions

**Total infrastructure cost: $0**
- No cloud servers
- No database hosting
- No message queue
- No container orchestration

---

## 🎓 Training Materials

### For the Agent

Update `groups/bdr-automation/CLAUDE.md` with examples of good/bad drafts:

```markdown
## Good Email Draft Example

Subject: QA team scaling—test suite timing

Hi Jennifer,

Saw your SDET posting. Quick question: are test runtimes keeping up with the
team's growth, or are slow suites blocking merges?

If it's the latter, worth 15 minutes on how we've helped similar teams cut
test time in half.

Best,
[Name]

✅ Why it works:
- References specific signal (SDET hiring)
- Asks a question (not a pitch)
- One pain, one solution, one CTA
- Short and scannable

## Bad Email Draft Example

Subject: CloudBees Unify Platform

Hi Jennifer,

I wanted to reach out to tell you about CloudBees Unify, our comprehensive
software delivery platform. We offer Control Plane, Release Orchestration,
Smart Tests, and Feature Management capabilities...

❌ Why it fails:
- Subject is about us, not them
- Leads with product, not their context
- Lists all features (not focused on one pain)
- Too long and not personalized
```

### For You (BDR Best Practices)

The agent will learn from your feedback:

```
You: @Andy this draft is too salesy. Make it more consultative.

Agent: Got it. I'll adjust future drafts to:
- Lead with questions, not statements
- Focus on their business problem
- Position us as advisors, not vendors

Updated your draft to:

"Hi Jennifer,

Saw the QA hiring. Quick question: as the team grows, are you seeing
test suite performance keep up?

If it's becoming a bottleneck, worth comparing notes. I've seen this
exact pattern at your scale and there are a few ways to address it.

15 minutes to discuss?"
```

---

## 🚦 Go / No-Go Checklist

Before launching Day 22 production run:

### Technical Readiness
- [ ] All 7 agents tested individually and working
- [ ] Database contains at least 50 accounts
- [ ] Database contains at least 100 signals
- [ ] Scoring engine produces scores 40-100 range
- [ ] Queue generates 20 accounts
- [ ] Email drafts being created (all 20 accounts)
- [ ] LaunchAgents loaded and scheduled
- [ ] NanoClaw service running
- [ ] Messaging channel connected (WhatsApp/Telegram)

### Data Quality
- [ ] Account names are clean (not "null" or empty)
- [ ] Contact emails are valid
- [ ] Signals have evidence text (not empty)
- [ ] Play classifications look accurate
- [ ] Queue ranks make sense (highest scores at top)

### Draft Quality
- [ ] Email subjects reference specific signals
- [ ] Email bodies are 100-150 words
- [ ] Call openers are 30 seconds or less
- [ ] LinkedIn notes are under 200 characters
- [ ] No generic "I wanted to reach out" language
- [ ] Each draft mentions specific evidence

### Approval Process
- [ ] You understand how to review drafts
- [ ] You know how to edit drafts via agent
- [ ] You know how to send emails via agent
- [ ] You know how to mark accounts as contacted
- [ ] Salesforce writeback is configured (optional for launch)

### Backup Plan
- [ ] You can stop agents if needed:
  ```bash
  launchctl unload ~/Library/LaunchAgents/com.nanoclaw.bdr-*.plist
  ```
- [ ] You can regenerate queue manually:
  ```bash
  node .claude/skills/add-bdr-automation/agents/queue-generator.js
  ```
- [ ] You have access to raw database for debugging:
  ```bash
  sqlite3 ~/Claude/nanoclaw/data/bdr-automation.db
  ```

---

## 📞 Day 22 Morning (First Production Run)

### 7:00 AM - Agents Execute

All agents run automatically:
```
✅ 6:00 AM - Salesforce scanner (12 signals found)
✅ 6:10 AM - Confluence scanner (5 signals found)
✅ 6:20 AM - LinkedIn scanner (3 signals found)
✅ 6:30 AM - Web crawler (15 signals found)
✅ 6:45 AM - Scoring engine (127 accounts scored)
✅ 6:50 AM - Play classifier (top 50 accounts classified)
✅ 7:00 AM - Queue generator (creating drafts...)
✅ 7:05 AM - Email drafts generated (20 accounts)
✅ 7:05 AM - Queue sent to your phone
```

### 7:06 AM - You Receive Notification

Your phone buzzes (WhatsApp/Telegram):

```
🎯 Daily BDR Queue - 20 accounts ready

TOP 5:
1. Acme Corp (87) - Smart Tests
   📧 "Scaling your QA team—test suite performance"

2. TechStart Inc (82) - Control Plane
   📧 "Your CBCI renewal + unified delivery visibility"

3. GlobalBank (78) - Control Plane
   📧 "RE: Audit evidence collection"

4. FastShip LLC (74) - Release Orchestration
   📧 "Release coordination across services"

5. CloudMigrate Co (71) - Feature Management
   📧 "AWS migration + delivery tooling"

Full details: [Tap here]
```

### 7:15 AM - You Review & Act

Open full queue file on your phone or computer:

```bash
cat .claude/skills/add-bdr-automation/output/queue-2026-03-27.txt
```

Read through top 5 drafts.

### 7:30 AM - Send Emails

**Option A: Via agent (recommended)**
```
@Andy send email to Acme Corp
@Andy send email to TechStart Inc
@Andy rewrite GlobalBank to mention their new security hire, then send
```

**Option B: Copy/paste into Gmail**
- Open Gmail
- Compose → paste draft
- Edit if needed → send
- Mark as contacted: `@Andy mark Acme Corp as contacted`

**Option C: Agent sends batch**
```
@Andy send emails to accounts 1, 2, 4, and 5
```

### Throughout Day - Monitor

Agent monitors Gmail for responses and alerts you:
```
🔔 Response received!

Jennifer Lee (Acme Corp) replied:
"Yes, test performance is definitely an issue. Can we set up a call next week?"

Would you like me to:
1. Draft a calendar invite
2. Prepare discovery call notes
3. Update Salesforce opportunity
```

---

## 🎉 Expected Outcomes

### After 4 Weeks
- **Accounts tracked:** 200-300
- **Daily queue size:** 20 accounts with drafts
- **Emails sent:** 10-15 per day (50-75 per week)
- **Draft acceptance rate:** 70-80% (minimal edits needed)
- **Time saved:** ~2 hours per day (no manual research)
- **Meetings booked:** 5-10 per week (from automated outreach)

### After 3 Months
- **Accounts tracked:** 1,000+
- **Pipeline generated:** Measurable contribution to team quota
- **Agent intelligence:** Learns your style, improves drafts
- **Signal coverage:** Comprehensive across all sources
- **ROI:** ~100x (cost: $30/month, value: 1-2 closed deals)

---

## ✅ I'm Ready to Build

When you say go, I will create:

1. **Database schema** (schema.sql) ✅
2. **Database library** (database.js) - All SQLite operations ✅
3. **Scoring library** (scoring.js) - All scoring logic ✅
4. **Keywords config** (keywords.json) - Signal mappings ✅
5. **Scoring config** (scoring-weights.json) - Weight configuration ✅
6. **8 agent scripts** (JavaScript files):
   - salesforce-scanner.js ✅
   - gmail-bdr-scanner.js ✅
   - confluence-scanner.js ✅
   - linkedin-scanner.js ✅
   - web-crawler.js ✅
   - scoring-engine.js ✅
   - play-classifier.js ✅
   - **queue-generator.js ✅ ← CREATES ALL EMAIL DRAFTS**
7. **8 LaunchAgent plists** (scheduled execution) ✅
8. **NanoClaw group setup** (CLAUDE.md with BDR context) ✅
9. **README** (setup instructions) ✅

**Estimated build time:** 1-2 hours
**Files to create:** ~15 files
**Lines of code:** ~2,500 lines

**Result:** Fully automated BDR workflow that:
- ✅ Scans all sources daily
- ✅ Scores and ranks accounts
- ✅ **Generates personalized email drafts for EVERY identified customer**
- ✅ Delivers queue to your phone at 7 AM
- ✅ Lets you send emails with one command
- ✅ Costs $10-30/month to run

Ready to build?
