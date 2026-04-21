# BDR Automation Workflow - Technical Architecture
## CloudBees Unify Customer Outreach System

**Version:** 1.0
**Date:** 2026-03-27
**Purpose:** Automated signal ingestion, account scoring, play classification, and BDR queue generation for CloudBees Unify sales

---

## System Overview

The "Unify Opportunity Radar" is an event-driven automation system that:
1. Ingests signals from multiple sources (Salesforce, email, Confluence, LinkedIn, web)
2. Normalizes them into unified account records
3. Scores and classifies accounts into the four Unify plays
4. Generates prioritized daily BDR queues with personalized outreach drafts
5. Maintains human-in-the-loop approval for all outbound activity

---

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          SIGNAL SOURCES                                  │
├──────────────┬──────────────┬──────────────┬──────────────┬────────────┤
│  Salesforce  │    Email     │  Confluence  │   LinkedIn   │  Web/News  │
│   CDC/API    │ Push Notify  │  CQL/Webhooks│  CRM Sync    │   Crawler  │
└──────┬───────┴──────┬───────┴──────┬───────┴──────┬───────┴──────┬─────┘
       │              │              │              │              │
       └──────────────┴──────────────┴──────────────┴──────────────┘
                                    │
                        ┌───────────▼──────────┐
                        │   Event Ingestion    │
                        │   Message Queue      │
                        │   (Kafka/RabbitMQ)   │
                        └───────────┬──────────┘
                                    │
                        ┌───────────▼──────────┐
                        │  Signal Processor    │
                        │  - Extract entities  │
                        │  - Detect keywords   │
                        │  - Deduplicate       │
                        └───────────┬──────────┘
                                    │
                        ┌───────────▼──────────┐
                        │  Account Database    │
                        │  (PostgreSQL)        │
                        │  - Accounts          │
                        │  - Contacts          │
                        │  - Signals           │
                        │  - Scores            │
                        └───────────┬──────────┘
                                    │
                        ┌───────────▼──────────┐
                        │  Scoring Engine      │
                        │  - ICP fit (35pts)   │
                        │  - Trigger (25pts)   │
                        │  - Relationship (15) │
                        │  - Play clarity (15) │
                        │  - Technical (10)    │
                        └───────────┬──────────┘
                                    │
                        ┌───────────▼──────────┐
                        │ Play Classification  │
                        │ - Control Plane      │
                        │ - Release Orch.      │
                        │ - Smart Tests        │
                        │ - Feature Mgmt.      │
                        └───────────┬──────────┘
                                    │
                        ┌───────────▼──────────┐
                        │  LLM-Powered         │
                        │  Content Generator   │
                        │  - Research briefs   │
                        │  - Email drafts      │
                        │  - Call openers      │
                        │  - LinkedIn notes    │
                        └───────────┬──────────┘
                                    │
                        ┌───────────▼──────────┐
                        │   Daily BDR Queue    │
                        │   (Web Dashboard)    │
                        │   Human approval ✓   │
                        └───────────┬──────────┘
                                    │
                        ┌───────────▼──────────┐
                        │  Salesforce Writeback│
                        │  - Tasks created     │
                        │  - Activities logged │
                        │  - Outcomes tracked  │
                        └──────────────────────┘
```

---

## Data Model

### Core Entities

#### Account
```sql
CREATE TABLE accounts (
  id UUID PRIMARY KEY,
  salesforce_account_id VARCHAR(18) UNIQUE,
  name VARCHAR(255) NOT NULL,
  domain VARCHAR(255),
  employee_count INTEGER,
  industry VARCHAR(100),

  -- ICP scoring fields
  is_software_company BOOLEAN DEFAULT false,
  engineer_count INTEGER,
  has_multi_team_sdlc BOOLEAN DEFAULT false,
  is_regulated BOOLEAN DEFAULT false,
  has_cbci_footprint BOOLEAN DEFAULT false,
  has_multiple_ci_tools BOOLEAN DEFAULT false,

  -- Current state
  current_score DECIMAL(5,2) DEFAULT 0,
  primary_play VARCHAR(50), -- Control_Plane, Release_Orchestration, Smart_Tests, Feature_Management
  play_confidence DECIMAL(5,2),
  queue_rank INTEGER,

  -- Technical assessment
  saas_willing BOOLEAN,
  outbound_connectivity_allowed BOOLEAN,
  data_residency_restrictions TEXT,

  -- Metadata
  last_signal_at TIMESTAMP,
  last_scored_at TIMESTAMP,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_accounts_score ON accounts(current_score DESC);
CREATE INDEX idx_accounts_play ON accounts(primary_play);
CREATE INDEX idx_accounts_queue ON accounts(queue_rank) WHERE queue_rank IS NOT NULL;
```

#### Contact
```sql
CREATE TABLE contacts (
  id UUID PRIMARY KEY,
  account_id UUID REFERENCES accounts(id),
  salesforce_contact_id VARCHAR(18) UNIQUE,
  linkedin_url VARCHAR(500),

  first_name VARCHAR(100),
  last_name VARCHAR(100),
  email VARCHAR(255),
  title VARCHAR(255),

  -- Persona classification
  persona VARCHAR(100), -- Platform_Engineering, DevOps_Lead, Engineering_VP, Security, QA_SDET, Release_Manager
  buying_center_role VARCHAR(50), -- Champion, Influencer, Decision_Maker, Blocker, Unknown

  -- Engagement
  last_contacted_at TIMESTAMP,
  last_engaged_at TIMESTAMP,
  engagement_score DECIMAL(5,2),

  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_contacts_account ON contacts(account_id);
CREATE INDEX idx_contacts_persona ON contacts(persona);
```

#### Signal
```sql
CREATE TABLE signals (
  id UUID PRIMARY KEY,
  account_id UUID REFERENCES accounts(id),
  contact_id UUID REFERENCES contacts(id),

  source VARCHAR(50) NOT NULL, -- salesforce, email, confluence, linkedin, web
  signal_type VARCHAR(100) NOT NULL, -- renewal_window, release_incident, hiring_signal, etc.
  confidence DECIMAL(5,2) NOT NULL, -- 0-100

  detected_play VARCHAR(50), -- Which play this signal suggests

  raw_content TEXT,
  extracted_entities JSONB, -- JSON array of entities found
  keywords TEXT[], -- Array of matched keywords

  signal_timestamp TIMESTAMP NOT NULL,
  processed_at TIMESTAMP DEFAULT NOW(),

  -- Evidence for BDR
  evidence_summary TEXT,
  recommended_angle TEXT
);

CREATE INDEX idx_signals_account ON signals(account_id);
CREATE INDEX idx_signals_timestamp ON signals(signal_timestamp DESC);
CREATE INDEX idx_signals_play ON signals(detected_play);
CREATE INDEX idx_signals_source ON signals(source);
```

#### OutreachDraft
```sql
CREATE TABLE outreach_drafts (
  id UUID PRIMARY KEY,
  account_id UUID REFERENCES accounts(id),
  contact_id UUID REFERENCES contacts(id),

  channel VARCHAR(50) NOT NULL, -- email, call, linkedin
  subject_line TEXT,
  body TEXT NOT NULL,
  call_opener TEXT,
  discovery_questions TEXT[],

  play VARCHAR(50) NOT NULL,
  signal_ids UUID[], -- Array of signal IDs this draft is based on

  status VARCHAR(50) DEFAULT 'draft', -- draft, approved, sent, rejected
  approved_by VARCHAR(255),
  approved_at TIMESTAMP,
  sent_at TIMESTAMP,

  generated_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_drafts_account ON outreach_drafts(account_id);
CREATE INDEX idx_drafts_status ON outreach_drafts(status);
```

#### QueueEntry
```sql
CREATE TABLE queue_entries (
  id UUID PRIMARY KEY,
  queue_date DATE NOT NULL,
  account_id UUID REFERENCES accounts(id),
  rank INTEGER NOT NULL,

  score DECIMAL(5,2) NOT NULL,
  play VARCHAR(50) NOT NULL,
  why_now TEXT NOT NULL,
  top_signals JSONB, -- Array of top 3 signal summaries
  likely_personas TEXT[],

  status VARCHAR(50) DEFAULT 'pending', -- pending, actioned, snoozed, dismissed
  actioned_at TIMESTAMP,

  created_at TIMESTAMP DEFAULT NOW()
);

CREATE INDEX idx_queue_date ON queue_entries(queue_date, rank);
CREATE UNIQUE INDEX idx_queue_account_date ON queue_entries(account_id, queue_date);
```

---

## Component Architecture

### 1. Signal Ingestion Layer

#### 1.1 Salesforce CDC Consumer
**Technology:** Node.js or Python with Salesforce Pub/Sub API client
**Trigger:** Real-time events from Salesforce Change Data Capture

```javascript
// Pseudo-code
class SalesforceCDCConsumer {
  async subscribe() {
    // Subscribe to Account, Contact, Opportunity, Task change events
    const channels = [
      '/data/AccountChangeEvent',
      '/data/ContactChangeEvent',
      '/data/OpportunityChangeEvent',
      '/data/TaskChangeEvent'
    ];

    for (const channel of channels) {
      client.subscribe(channel, this.handleEvent.bind(this));
    }
  }

  async handleEvent(event) {
    // Extract changed fields
    const signals = this.extractSignals(event);

    // Publish to message queue
    await queue.publish('signal.salesforce', {
      accountId: event.AccountId,
      signals: signals,
      timestamp: event.ChangeEventHeader.commitTimestamp
    });
  }

  extractSignals(event) {
    const signals = [];

    // Renewal signal
    if (event.Renewal_Date__c && isWithin180Days(event.Renewal_Date__c)) {
      signals.push({
        type: 'renewal_window',
        confidence: 100,
        play: 'Control_Plane', // Renewal → lead with Control Plane
        evidence: `Renewal date: ${event.Renewal_Date__c}`
      });
    }

    // Closed-lost signal
    if (event.StageName === 'Closed Lost') {
      signals.push({
        type: 'closed_lost',
        confidence: 80,
        play: determinePlayFromLostReason(event.Loss_Reason__c),
        evidence: `Lost reason: ${event.Loss_Reason__c}`
      });
    }

    // CBCI footprint signal
    if (event.Product_Footprint__c?.includes('CBCI')) {
      signals.push({
        type: 'existing_cbci',
        confidence: 100,
        play: 'Control_Plane',
        evidence: 'Existing CBCI customer - expansion opportunity'
      });
    }

    return signals;
  }
}
```

**Checkpoint persistence:** Store replay ID in PostgreSQL or Redis so missed events can be recovered within the 72-hour window.

---

#### 1.2 Email Scanner
**Technology:** Node.js with Gmail API or Microsoft Graph API
**Trigger:** Push notifications via Gmail watch or Graph webhooks

```javascript
class EmailScanner {
  // Keywords mapped to signal types and plays
  KEYWORD_MAP = {
    'renewal': { type: 'renewal_discussion', play: null, confidence: 70 },
    'jenkins': { type: 'tool_mention', play: 'Control_Plane', confidence: 60 },
    'github actions': { type: 'tool_mention', play: 'Control_Plane', confidence: 60 },
    'flaky test': { type: 'quality_pain', play: 'Smart_Tests', confidence: 80 },
    'release coordination': { type: 'process_pain', play: 'Release_Orchestration', confidence: 80 },
    'feature flag': { type: 'tool_need', play: 'Feature_Management', confidence: 70 },
    'audit': { type: 'compliance_pressure', play: 'Control_Plane', confidence: 75 },
    'security review': { type: 'security_initiative', play: 'Control_Plane', confidence: 70 }
  };

  async setupWatch(mailbox) {
    // Gmail: Set up push notification
    await gmail.users.watch({
      userId: 'me',
      requestBody: {
        topicName: 'projects/PROJECT_ID/topics/gmail-notifications',
        labelIds: ['INBOX']
      }
    });
    // Watch expires in 7 days - schedule renewal
  }

  async handleNotification(emailId) {
    const email = await this.fetchEmail(emailId);

    // Extract account/contact from sender/recipients
    const entities = await this.extractEntities(email);

    // Scan for keywords
    const signals = this.scanForSignals(email.body + ' ' + email.subject);

    // Publish signals
    for (const signal of signals) {
      await queue.publish('signal.email', {
        accountDomain: entities.accountDomain,
        contactEmail: entities.contactEmail,
        signal: signal,
        evidence: email.snippet,
        emailId: emailId
      });
    }
  }

  scanForSignals(text) {
    const signals = [];
    const lowerText = text.toLowerCase();

    for (const [keyword, signalDef] of Object.entries(this.KEYWORD_MAP)) {
      if (lowerText.includes(keyword)) {
        signals.push({
          type: signalDef.type,
          play: signalDef.play,
          confidence: signalDef.confidence,
          keyword: keyword
        });
      }
    }

    return signals;
  }

  async extractEntities(email) {
    // Use NER or simple domain extraction
    const fromDomain = email.from.match(/@(.+)$/)[1];

    return {
      accountDomain: fromDomain,
      contactEmail: email.from,
      mentionedCompanies: this.extractCompanyNames(email.body)
    };
  }
}
```

---

#### 1.3 Confluence Listener
**Technology:** Python with Confluence REST API
**Trigger:** Webhook events for page create/update or daily CQL batch

```python
class ConfluenceListener:
    SEARCH_QUERIES = [
        'label="account-plan" AND lastModified > now("-7d")',
        'label="champion-map" AND lastModified > now("-7d")',
        'label="implementation-notes" AND lastModified > now("-30d")',
        'text ~ "renewal" AND space="SALES" AND lastModified > now("-7d")',
        'text ~ "proof of value" AND lastModified > now("-14d")'
    ]

    async def scan_for_signals(self):
        for cql in self.SEARCH_QUERIES:
            results = await self.confluence.cql(cql)

            for page in results:
                # Extract account references
                account_name = self.extract_account_from_page(page)

                # Analyze content for signals
                signals = self.analyze_content(page.body)

                # Publish
                await queue.publish('signal.confluence', {
                    'accountName': account_name,
                    'signals': signals,
                    'pageUrl': page.url,
                    'timestamp': page.lastModified
                })

    def analyze_content(self, content):
        signals = []

        # Pattern: "renewal in [date]"
        if renewal_match := re.search(r'renewal.{0,20}(\d{4}-\d{2}-\d{2})', content):
            signals.append({
                'type': 'renewal_window',
                'confidence': 90,
                'evidence': renewal_match.group(0),
                'play': 'Control_Plane'
            })

        # Pattern: mentions of pain points
        pain_keywords = {
            'visibility': 'Control_Plane',
            'governance': 'Control_Plane',
            'release coordination': 'Release_Orchestration',
            'approval bottleneck': 'Release_Orchestration',
            'flaky': 'Smart_Tests',
            'test suite slow': 'Smart_Tests',
            'rollback': 'Feature_Management',
            'flag sprawl': 'Feature_Management'
        }

        for keyword, play in pain_keywords.items():
            if keyword in content.lower():
                signals.append({
                    'type': 'pain_point_mentioned',
                    'confidence': 70,
                    'evidence': keyword,
                    'play': play
                })

        return signals
```

---

#### 1.4 LinkedIn Sync Adapter
**Technology:** Salesforce-native or middleware consuming CRM Sync data
**Trigger:** Daily sync schedule (LinkedIn CRM Sync runs daily)

```python
class LinkedInSyncAdapter:
    """
    IMPORTANT: Does NOT scrape LinkedIn directly.
    Consumes data from LinkedIn Sales Navigator CRM Sync.
    All LinkedIn activity remains human-approved.
    """

    async def process_daily_sync(self):
        # CRM Sync writes data back into Salesforce
        # Query Salesforce for LinkedIn-enriched fields

        salesforce_query = """
        SELECT Id, Name, LinkedIn_Profile__c, Title_Changed_Date__c,
               Job_Change_Date__c, Company_Change_Date__c
        FROM Contact
        WHERE (Title_Changed_Date__c = LAST_N_DAYS:7
               OR Job_Change_Date__c = LAST_N_DAYS:30
               OR Company_Change_Date__c = LAST_N_DAYS:30)
        """

        contacts = await self.salesforce.query(salesforce_query)

        for contact in contacts:
            signals = []

            # Job change = re-engagement opportunity
            if contact.Job_Change_Date__c:
                signals.append({
                    'type': 'job_change',
                    'confidence': 90,
                    'evidence': f'New role as of {contact.Job_Change_Date__c}',
                    'recommended_angle': 'Congratulate and re-establish relationship'
                })

            # Title change may signal new responsibilities
            if contact.Title_Changed_Date__c:
                signals.append({
                    'type': 'title_change',
                    'confidence': 80,
                    'evidence': f'Title: {contact.Title}',
                    'play': self.detect_play_from_title(contact.Title)
                })

            await queue.publish('signal.linkedin', {
                'contactId': contact.Id,
                'accountId': contact.AccountId,
                'signals': signals
            })

    def detect_play_from_title(self, title):
        title_lower = title.lower()

        if any(word in title_lower for word in ['platform', 'devex', 'developer experience']):
            return 'Control_Plane'
        if any(word in title_lower for word in ['release', 'delivery', 'deployment']):
            return 'Release_Orchestration'
        if any(word in title_lower for word in ['qa', 'sdet', 'test', 'quality']):
            return 'Smart_Tests'
        if any(word in title_lower for word in ['product', 'growth', 'feature']):
            return 'Feature_Management'

        return None
```

---

#### 1.5 Web Signal Crawler
**Technology:** Python with Scrapy or Playwright for dynamic sites
**Trigger:** Daily scheduled job

```python
class WebSignalCrawler:
    def __init__(self):
        self.signal_patterns = {
            'platform_engineering_hiring': {
                'urls': ['{domain}/careers', '{domain}/jobs'],
                'patterns': ['platform engineer', 'devex engineer', 'developer productivity'],
                'play': 'Control_Plane',
                'confidence': 75
            },
            'qa_sdet_hiring': {
                'urls': ['{domain}/careers'],
                'patterns': ['sdet', 'qa engineer', 'test automation', 'quality engineer'],
                'play': 'Smart_Tests',
                'confidence': 75
            },
            'cloud_migration': {
                'urls': ['{domain}/blog', '{domain}/news'],
                'patterns': ['cloud migration', 'aws migration', 'azure migration', 'cloud-native'],
                'play': 'Control_Plane',
                'confidence': 70
            },
            'release_incident': {
                'urls': ['{domain}/status', '{domain}/blog'],
                'patterns': ['release issue', 'rollback', 'deployment problem', 'incident'],
                'play': 'Release_Orchestration',
                'confidence': 80
            },
            'ai_initiative': {
                'urls': ['{domain}/blog', '{domain}/about'],
                'patterns': ['ai-powered', 'machine learning', 'artificial intelligence', 'ai strategy'],
                'play': 'Feature_Management', # AI rollout benefits from gradual feature releases
                'confidence': 65
            }
        }

    async def crawl_account(self, account):
        domain = account.domain
        signals = []

        for signal_name, config in self.signal_patterns.items():
            for url_template in config['urls']:
                url = url_template.format(domain=domain)

                try:
                    content = await self.fetch_page(url)

                    for pattern in config['patterns']:
                        if pattern.lower() in content.lower():
                            signals.append({
                                'type': signal_name,
                                'confidence': config['confidence'],
                                'play': config['play'],
                                'evidence': self.extract_snippet(content, pattern),
                                'url': url
                            })
                            break # Only one signal per pattern set
                except Exception as e:
                    continue # Page not found or unreachable

        return signals

    async def enrich_from_news(self, account):
        # Use news API or web search for recent mentions
        # NewsAPI, Google News, or Bing News API

        query = f'"{account.name}" AND (release OR deployment OR jenkins OR testing OR devops)'
        articles = await self.news_api.search(query, from_date='7d')

        for article in articles:
            signals = self.analyze_article(article)
            await queue.publish('signal.web', {
                'accountId': account.id,
                'signals': signals,
                'source': 'news',
                'url': article.url
            })
```

---

### 2. Signal Processing Service

**Technology:** Python or Node.js, runs as async workers consuming from message queue

```python
class SignalProcessor:
    def __init__(self, db, llm_client):
        self.db = db
        self.llm = llm_client # Claude API for entity extraction

    async def process_signal(self, message):
        # Step 1: Resolve account
        account = await self.resolve_account(message)

        if not account:
            # New account - create and enrich
            account = await self.create_account(message)

        # Step 2: Extract and enhance signal
        enhanced_signal = await self.enhance_signal(message, account)

        # Step 3: Store signal
        signal_id = await self.db.insert_signal(
            account_id=account.id,
            source=message['source'],
            signal_type=enhanced_signal['type'],
            confidence=enhanced_signal['confidence'],
            detected_play=enhanced_signal['play'],
            raw_content=message.get('rawContent'),
            evidence_summary=enhanced_signal['evidence'],
            recommended_angle=enhanced_signal['angle']
        )

        # Step 4: Trigger account re-scoring
        await queue.publish('rescore.account', {'accountId': account.id})

    async def enhance_signal(self, message, account):
        """Use LLM to extract better context and recommended angle"""

        prompt = f"""You are analyzing a sales signal for CloudBees Unify.

Account: {account.name}
Industry: {account.industry}
Current context: {account.current_context}

Signal type: {message['signal']['type']}
Evidence: {message['signal']['evidence']}
Source: {message['source']}

Tasks:
1. Write a 1-sentence summary of why this matters for outreach
2. Recommend a specific angle for this account (what pain does this signal reveal?)
3. Suggest which Unify play this maps to: Control_Plane, Release_Orchestration, Smart_Tests, or Feature_Management

Format:
Summary: <summary>
Angle: <angle>
Play: <play>
"""

        response = await self.llm.messages.create(
            model='claude-sonnet-4-6',
            max_tokens=200,
            messages=[{'role': 'user', 'content': prompt}]
        )

        # Parse LLM response
        return self.parse_enhancement(response.content[0].text, message['signal'])
```

---

### 3. Scoring Engine

**Technology:** Python service, triggered by account update events

```python
class ScoringEngine:
    # Scoring weights (total = 100)
    WEIGHTS = {
        'icp_fit': 35,
        'trigger_strength': 25,
        'relationship': 15,
        'play_clarity': 15,
        'technical': 10
    }

    async def score_account(self, account_id):
        account = await self.db.get_account(account_id)
        signals = await self.db.get_recent_signals(account_id, days=90)
        contacts = await self.db.get_contacts(account_id)

        # Component scores
        icp_score = self.score_icp_fit(account)
        trigger_score = self.score_triggers(signals)
        relationship_score = self.score_relationship(account, contacts, signals)
        play_clarity_score = self.score_play_clarity(signals)
        technical_score = self.score_technical_fit(account)

        # Weighted total
        total_score = (
            icp_score * self.WEIGHTS['icp_fit'] +
            trigger_score * self.WEIGHTS['trigger_strength'] +
            relationship_score * self.WEIGHTS['relationship'] +
            play_clarity_score * self.WEIGHTS['play_clarity'] +
            technical_score * self.WEIGHTS['technical']
        ) / 100

        # Apply blockers (negative scoring)
        if account.saas_willing == False:
            total_score *= 0.3 # Heavy penalty
        if account.outbound_connectivity_allowed == False:
            total_score *= 0.4

        # Store score
        await self.db.update_account_score(account_id, total_score)

        return total_score

    def score_icp_fit(self, account):
        """Returns 0-100 for ICP fit component"""
        score = 0

        # Software company (required)
        if account.is_software_company:
            score += 30
        else:
            return 0 # Hard requirement

        # Team size
        if account.engineer_count >= 500:
            score += 25
        elif account.engineer_count >= 100:
            score += 20
        elif account.engineer_count >= 50:
            score += 10

        # Multi-team SDLC
        if account.has_multi_team_sdlc:
            score += 15

        # Regulated/enterprise
        if account.is_regulated:
            score += 10

        # Existing CBCI footprint (strong signal)
        if account.has_cbci_footprint:
            score += 20

        # Multiple CI/SCM tools
        if account.has_multiple_ci_tools:
            score += 10

        return min(score, 100)

    def score_triggers(self, signals):
        """Returns 0-100 for trigger strength"""
        score = 0

        # High-value triggers
        high_value_triggers = ['renewal_window', 'release_incident', 'audit_pressure',
                               'ma_activity', 'ai_initiative']
        medium_value_triggers = ['platform_hiring', 'qa_hiring', 'devops_hiring']

        for signal in signals:
            if signal.signal_type in high_value_triggers:
                score += 30 * (signal.confidence / 100)
            elif signal.signal_type in medium_value_triggers:
                score += 15 * (signal.confidence / 100)

        # Recency boost: signals from last 30 days count more
        recent_signals = [s for s in signals if (datetime.now() - s.signal_timestamp).days <= 30]
        if recent_signals:
            score *= 1.2

        return min(score, 100)

    def score_relationship(self, account, contacts, signals):
        """Returns 0-100 for relationship strength"""
        score = 0

        # Existing customer
        if account.salesforce_account_id and account.has_cbci_footprint:
            score += 50

        # Prior opportunity
        if signals and any(s.signal_type == 'prior_opportunity' for s in signals):
            score += 30

        # Engaged contacts
        engaged_contacts = [c for c in contacts if c.engagement_score > 50]
        score += len(engaged_contacts) * 10

        # Partner intro
        if signals and any(s.source == 'partner' for s in signals):
            score += 20

        return min(score, 100)

    def score_play_clarity(self, signals):
        """Returns 0-100 based on how clearly signals point to one play"""
        if not signals:
            return 0

        # Count signals by play
        play_counts = {}
        for signal in signals:
            if signal.detected_play:
                play_counts[signal.detected_play] = play_counts.get(signal.detected_play, 0) + 1

        if not play_counts:
            return 0

        # If one play dominates, high clarity
        total = sum(play_counts.values())
        max_count = max(play_counts.values())
        clarity = (max_count / total) * 100

        return clarity

    def score_technical_fit(self, account):
        """Returns 0-100 for technical readiness"""
        score = 0

        if account.saas_willing:
            score += 40

        if account.outbound_connectivity_allowed:
            score += 30

        # Cloud-native signals
        if account.has_multiple_ci_tools: # Indicates modern toolchain
            score += 20

        # Multi-repo pattern
        # (Would need to detect this from signals or enrichment)

        return min(score, 100)
```

---

### 4. Play Classification Engine

**Technology:** Rule-based with LLM fallback for ambiguous cases

```python
class PlayClassifier:
    def __init__(self, llm_client):
        self.llm = llm_client

        # Direct signal → play mappings
        self.SIGNAL_PLAY_MAP = {
            'multi_tool_visibility': 'Control_Plane',
            'audit_pain': 'Control_Plane',
            'governance_drift': 'Control_Plane',
            'jenkins_github_coexistence': 'Control_Plane',
            'ai_adoption_blocked': 'Control_Plane',

            'release_coordination_pain': 'Release_Orchestration',
            'manual_approvals': 'Release_Orchestration',
            'deployment_visibility': 'Release_Orchestration',
            'multi_service_release': 'Release_Orchestration',

            'long_test_suites': 'Smart_Tests',
            'flaky_tests': 'Smart_Tests',
            'ci_spend_rising': 'Smart_Tests',
            'manual_triage': 'Smart_Tests',

            'risky_rollouts': 'Feature_Management',
            'rollback_pain': 'Feature_Management',
            'homegrown_flags': 'Feature_Management',
            'progressive_delivery': 'Feature_Management'
        }

    async def classify_account(self, account_id):
        account = await self.db.get_account(account_id)
        signals = await self.db.get_recent_signals(account_id, days=90)

        # Count signals by play
        play_votes = {}
        for signal in signals:
            play = self.SIGNAL_PLAY_MAP.get(signal.signal_type, signal.detected_play)
            if play:
                weight = signal.confidence / 100
                play_votes[play] = play_votes.get(play, 0) + weight

        if not play_votes:
            # No clear signals - use LLM to analyze account
            return await self.llm_classify(account, signals)

        # Winner is the play with most weighted votes
        primary_play = max(play_votes, key=play_votes.get)
        total_votes = sum(play_votes.values())
        confidence = (play_votes[primary_play] / total_votes) * 100

        await self.db.update_account_play(account_id, primary_play, confidence)

        return {
            'play': primary_play,
            'confidence': confidence,
            'all_votes': play_votes
        }

    async def llm_classify(self, account, signals):
        """Fallback to LLM for ambiguous cases"""

        prompt = f"""Classify this account into ONE CloudBees Unify play.

Account: {account.name}
Industry: {account.industry}
Engineers: {account.engineer_count}
Tools: {account.tool_footprint}

Recent signals:
{self.format_signals(signals)}

Plays:
1. Control Plane - Multi-tool delivery, visibility, governance, audit
2. Release Orchestration - Multi-team releases, approvals, deployment visibility
3. Smart Tests - Long/flaky tests, CI cost, test triage
4. Feature Management - Rollout risk, flags, progressive delivery

Choose ONE play and explain why in 1 sentence.

Format:
Play: <play_name>
Reason: <reason>
"""

        response = await self.llm.messages.create(
            model='claude-sonnet-4-6',
            max_tokens=150,
            messages=[{'role': 'user', 'content': prompt}]
        )

        # Parse and return
        return self.parse_play_classification(response.content[0].text)
```

---

### 5. Content Generation Service

**Technology:** Python/Node.js with Claude API
**Purpose:** Generate personalized outreach drafts

```python
class ContentGenerator:
    def __init__(self, llm_client):
        self.llm = llm_client

    async def generate_outreach_package(self, account_id):
        # Gather context
        account = await self.db.get_account(account_id)
        contact = await self.db.get_primary_contact(account_id)
        signals = await self.db.get_top_signals(account_id, limit=5)
        play = account.primary_play

        # Get play-specific value drivers
        value_drivers = self.get_value_drivers_for_play(play)

        # Generate all three formats at once
        prompt = f"""You are a BDR at CloudBees writing outreach for {account.name}.

ACCOUNT CONTEXT:
- Industry: {account.industry}
- Size: {account.engineer_count} engineers
- Current tools: {account.tool_footprint}
- Existing relationship: {account.relationship_status}

TARGET CONTACT:
- Name: {contact.first_name} {contact.last_name}
- Title: {contact.title}
- Persona: {contact.persona}

WHY NOW (Recent signals):
{self.format_signals_for_prompt(signals)}

RECOMMENDED PLAY: {play}

Value drivers for {play}:
{value_drivers}

INSTRUCTIONS:
1. Write ONE concise email (100-150 words max)
   - Subject line focused on THEIR pain, not our product
   - Lead with the signal/trigger, not CloudBees
   - One pain point, one play, one CTA
   - Professional, peer-to-peer tone

2. Write a call opener (30 seconds max)
   - Permission-based ("Is now a good time?")
   - Reference the trigger directly
   - One question to confirm the pain

3. Write a LinkedIn connection note (200 chars max)
   - Reference shared context or trigger
   - Value-focused, not product-focused

4. List 2 discovery questions for this play

Format your response as:
===EMAIL===
Subject: <subject>

<body>

===CALL===
<opener>

===LINKEDIN===
<note>

===DISCOVERY===
1. <question 1>
2. <question 2>
"""

        response = await self.llm.messages.create(
            model='claude-sonnet-4-6',
            max_tokens=1000,
            messages=[{'role': 'user', 'content': prompt}]
        )

        # Parse into structured formats
        package = self.parse_outreach_package(response.content[0].text)

        # Store drafts
        await self.db.insert_outreach_draft(
            account_id=account_id,
            contact_id=contact.id,
            channel='email',
            subject_line=package['email_subject'],
            body=package['email_body'],
            call_opener=package['call_opener'],
            discovery_questions=package['discovery_questions'],
            play=play,
            signal_ids=[s.id for s in signals]
        )

        return package

    def get_value_drivers_for_play(self, play):
        """Return CloudBees value messaging for each play"""

        VALUE_DRIVERS = {
            'Control_Plane': """
- Single control plane across Jenkins, GitHub Actions, GitLab, etc.
- Unified visibility and governance for all delivery tools
- Automated evidence collection for audit and compliance
- AI-powered insights without vendor lock-in
""",
            'Release_Orchestration': """
- Coordinate releases across multiple teams and services
- Automated approvals with evidence trails
- Real-time release status and deployment tracking
- Roll back with confidence using immutable evidence
""",
            'Smart_Tests': """
- AI-powered test selection reduces suite runtime by 40-60%
- Predictive flake detection and auto-quarantine
- Cloud cost optimization through intelligent test execution
- Faster feedback loops without sacrificing coverage
""",
            'Feature_Management': """
- Progressive delivery with automated rollout controls
- Centralized flag governance across teams
- Kill switches and instant rollback without redeployment
- Usage analytics to inform product decisions
"""
        }

        return VALUE_DRIVERS.get(play, '')
```

---

### 6. Queue Generation Service

**Technology:** Python scheduled job (daily at 6 AM BDR local time)

```python
class QueueGenerator:
    async def generate_daily_queue(self, queue_date, bdr_territory):
        # Get all accounts in territory with score > threshold
        accounts = await self.db.get_accounts_by_territory(
            territory=bdr_territory,
            min_score=40,
            exclude_recently_contacted_days=14
        )

        # Sort by score descending
        accounts.sort(key=lambda a: a.current_score, reverse=True)

        # Take top 20 for the day
        top_accounts = accounts[:20]

        queue_entries = []

        for rank, account in enumerate(top_accounts, start=1):
            # Get context for this account
            top_signals = await self.db.get_top_signals(account.id, limit=3)
            why_now = self.generate_why_now(top_signals)
            personas = await self.db.get_likely_personas(account.id)

            # Generate outreach package
            outreach = await self.content_generator.generate_outreach_package(account.id)

            # Create queue entry
            entry = await self.db.insert_queue_entry(
                queue_date=queue_date,
                account_id=account.id,
                rank=rank,
                score=account.current_score,
                play=account.primary_play,
                why_now=why_now,
                top_signals=self.serialize_signals(top_signals),
                likely_personas=personas
            )

            queue_entries.append(entry)

        # Notify BDR
        await self.notify_bdr(bdr_territory, queue_entries)

        return queue_entries

    def generate_why_now(self, signals):
        """Create human-readable 'why now' from signals"""
        if not signals:
            return "Proactive outreach opportunity"

        # Prioritize time-sensitive signals
        trigger_priority = [
            'renewal_window',
            'release_incident',
            'audit_pressure',
            'ma_activity',
            'job_change'
        ]

        for trigger_type in trigger_priority:
            matching_signal = next((s for s in signals if s.signal_type == trigger_type), None)
            if matching_signal:
                return matching_signal.evidence_summary

        # Fallback to highest confidence signal
        return signals[0].evidence_summary
```

---

### 7. BDR Dashboard (Web Interface)

**Technology:** React + Node.js API
**Purpose:** Human review and approval interface

```typescript
// Frontend React component (pseudo-code)

interface QueueEntry {
  id: string;
  rank: number;
  account: {
    name: string;
    domain: string;
    engineerCount: number;
    industry: string;
  };
  score: number;
  play: string;
  whyNow: string;
  topSignals: Signal[];
  likelyPersonas: string[];
  draftEmail: {
    subject: string;
    body: string;
  };
  callOpener: string;
  linkedInNote: string;
  discoveryQuestions: string[];
}

function DailyQueue() {
  const [queue, setQueue] = useState<QueueEntry[]>([]);
  const [selectedEntry, setSelectedEntry] = useState<QueueEntry | null>(null);

  // Fetch today's queue
  useEffect(() => {
    fetch('/api/queue/today').then(r => r.json()).then(setQueue);
  }, []);

  const approveOutreach = async (entryId: string, channel: string) => {
    // Mark as approved and optionally send
    await fetch(`/api/queue/${entryId}/approve`, {
      method: 'POST',
      body: JSON.stringify({ channel })
    });

    // Log activity to Salesforce
    await fetch(`/api/salesforce/log-activity`, {
      method: 'POST',
      body: JSON.stringify({
        accountId: selectedEntry.account.salesforceId,
        type: 'Outreach_Sent',
        channel: channel
      })
    });
  };

  return (
    <div className="queue-container">
      <div className="queue-list">
        {queue.map(entry => (
          <QueueCard
            key={entry.id}
            entry={entry}
            onClick={() => setSelectedEntry(entry)}
            isSelected={selectedEntry?.id === entry.id}
          />
        ))}
      </div>

      {selectedEntry && (
        <div className="entry-detail">
          <AccountContext entry={selectedEntry} />
          <SignalTimeline signals={selectedEntry.topSignals} />
          <PlayRecommendation play={selectedEntry.play} />

          <OutreachDrafts
            email={selectedEntry.draftEmail}
            call={selectedEntry.callOpener}
            linkedin={selectedEntry.linkedInNote}
            questions={selectedEntry.discoveryQuestions}
            onApprove={approveOutreach}
          />
        </div>
      )}
    </div>
  );
}
```

---

## Integration Specifications

### Salesforce Change Data Capture

**Setup:**
1. Enable CDC for Account, Contact, Opportunity, Task objects in Salesforce Setup
2. Create Pub/Sub API connected app with appropriate scopes
3. Subscribe to change events via gRPC

**API:** Salesforce Pub/Sub API
**Events:** `/data/AccountChangeEvent`, `/data/ContactChangeEvent`, `/data/OpportunityChangeEvent`
**Retention:** 72 hours
**Authentication:** OAuth 2.0 with JWT bearer flow

**Sample subscription code:**
```javascript
const grpc = require('@grpc/grpc-js');
const protoLoader = require('@grpc/proto-loader');

// Load Salesforce Pub/Sub proto
const packageDefinition = protoLoader.loadSync('pubsub_api.proto');
const pubsub = grpc.loadPackageDefinition(packageDefinition).eventbus.v1;

const client = new pubsub.PubSub(
  'api.pubsub.salesforce.com:7443',
  grpc.credentials.createSsl()
);

const subscription = {
  topicName: '/data/AccountChangeEvent',
  replayPreset: 'LATEST',
  numRequested: 100
};

const stream = client.subscribe(subscription, metadata);

stream.on('data', (event) => {
  // Process change event
  processChangeEvent(event);
});
```

---

### Gmail API Push Notifications

**Setup:**
1. Create GCP project and enable Gmail API
2. Set up Pub/Sub topic for Gmail notifications
3. Call `users.watch()` to start receiving push notifications
4. Renew watch every 7 days

**API:** Gmail API v1
**Notification endpoint:** HTTPS endpoint to receive Pub/Sub messages
**Authentication:** OAuth 2.0 with gmail.readonly scope

**Sample setup:**
```javascript
const {google} = require('googleapis');
const gmail = google.gmail('v1');

async function setupWatch(auth) {
  const res = await gmail.users.watch({
    auth: auth,
    userId: 'me',
    requestBody: {
      topicName: 'projects/PROJECT_ID/topics/gmail-push',
      labelIds: ['INBOX']
    }
  });

  // Watch expires in 7 days - schedule renewal
  scheduleWatchRenewal(res.data.expiration);
}

// Handle notification from Pub/Sub
async function handleNotification(message) {
  const historyId = message.data.historyId;

  // Fetch changes since last historyId
  const history = await gmail.users.history.list({
    userId: 'me',
    startHistoryId: lastProcessedHistoryId,
    historyTypes: ['messageAdded']
  });

  for (const record of history.data.history) {
    for (const message of record.messagesAdded) {
      await processEmail(message.message.id);
    }
  }
}
```

---

### Confluence CQL Search + Webhooks

**Setup:**
1. Create Confluence API token (Cloud) or use OAuth
2. Register webhooks for page created/updated events
3. Run CQL queries for batch enrichment

**API:** Confluence REST API v1
**Authentication:** API token or OAuth 2.0
**Rate limits:** 10 requests/second (Cloud)

**CQL queries for internal account intelligence:**
```python
CQL_QUERIES = {
    'account_plans': 'label="account-plan" AND lastModified > now("-7d")',
    'champion_maps': 'label="champion-map" AND lastModified > now("-30d")',
    'renewal_notes': 'text ~ "renewal" AND space="SALES" AND lastModified > now("-14d")',
    'technical_wins': 'label="technical-win" AND lastModified > now("-90d")',
    'implementation_notes': 'label="implementation" AND lastModified > now("-60d")',
    'competitor_mentions': 'text ~ "github actions" OR text ~ "gitlab" OR text ~ "launchdarkly" AND space="SALES"'
}

async def search_confluence(cql_query):
    response = await confluence.cql(
        cql=cql_query,
        limit=50,
        expand='body.view,version'
    )

    for result in response['results']:
        page_content = result['body']['view']['value']

        # Extract account reference
        account_name = extract_account_from_title(result['title'])

        # Analyze content
        signals = analyze_confluence_content(page_content)

        yield {
            'accountName': account_name,
            'signals': signals,
            'pageUrl': result['_links']['webui'],
            'lastModified': result['version']['when']
        }
```

---

### LinkedIn Sales Navigator CRM Sync

**Setup:**
1. Enable CRM Sync in Sales Navigator admin console
2. Configure Salesforce field mapping
3. Sync runs daily automatically

**Data flow:**
- LinkedIn → Salesforce (enrichment, job changes, profile updates)
- Salesforce → Query for enriched data → Your system

**Fields to monitor:**
- `LinkedIn_Profile__c` (custom field)
- `Title_Changed_Date__c` (custom field from sync)
- `Job_Change_Date__c` (custom field from sync)
- `Current_Company__c` (enriched by LinkedIn)

**Important:** All LinkedIn outreach activity must be human-executed through Sales Navigator UI. CRM Sync only provides data enrichment, not automation of LinkedIn actions.

---

## Deployment Architecture

### Infrastructure Components

**Option A: CloudBees Unify-native (recommended for dogfooding)**

```yaml
# CloudBees Unify workflow for signal ingestion
apiVersion: cloudbees.io/v1
kind: Workflow
name: bdr-signal-ingestion

on:
  schedule:
    - cron: "0 */4 * * *" # Every 4 hours
  webhook: {}

jobs:
  ingest-salesforce:
    steps:
      - name: Subscribe to CDC events
        run: node src/salesforce-cdc-consumer.js

  ingest-email:
    steps:
      - name: Process email notifications
        run: python src/email-scanner.py

  ingest-confluence:
    steps:
      - name: Run CQL queries
        run: python src/confluence-listener.py

  ingest-web:
    steps:
      - name: Crawl public sources
        run: python src/web-crawler.py

  process-signals:
    needs: [ingest-salesforce, ingest-email, ingest-confluence, ingest-web]
    steps:
      - name: Process and deduplicate
        run: python src/signal-processor.py

      - name: Score accounts
        run: python src/scoring-engine.py

      - name: Classify plays
        run: python src/play-classifier.py

  generate-queue:
    needs: process-signals
    if: ${{ schedule == '0 6 * * *' }} # Daily at 6 AM
    steps:
      - name: Generate BDR queue
        run: python src/queue-generator.py

      - name: Generate outreach drafts
        run: python src/content-generator.py
```

**Option B: Standalone service with CloudBees CI/CD**

```
├── services/
│   ├── ingestion/
│   │   ├── salesforce-consumer/
│   │   ├── email-scanner/
│   │   ├── confluence-listener/
│   │   ├── linkedin-adapter/
│   │   └── web-crawler/
│   ├── processing/
│   │   ├── signal-processor/
│   │   ├── scoring-engine/
│   │   └── play-classifier/
│   ├── generation/
│   │   └── content-generator/
│   └── api/
│       └── bdr-dashboard-api/
├── web/
│   └── bdr-dashboard/ (React app)
├── database/
│   └── migrations/
└── infrastructure/
    ├── terraform/ (AWS/Azure/GCP resources)
    └── kubernetes/ (service deployments)
```

**Infrastructure requirements:**
- PostgreSQL 14+ (account/signal storage)
- Redis (caching and rate limiting)
- Message queue (Kafka, RabbitMQ, or AWS SQS)
- Container orchestration (Kubernetes or AWS ECS)
- Secrets management (AWS Secrets Manager, Vault)

---

## Scoring Logic - Detailed Breakdown

### ICP Fit Score (35 points total)

| Criterion | Points | Logic |
|-----------|--------|-------|
| Is software company | 30 | Required - return 0 if false |
| 500+ engineers | 25 | Tiered: 500+=25, 100-499=20, 50-99=10 |
| Multi-team SDLC | 15 | Boolean check |
| Regulated/enterprise | 10 | Healthcare, finance, gov, public company |
| Existing CBCI | 20 | Strong expansion signal |
| Multiple CI/SCM tools | 10 | Jenkins + GHA/GitLab/etc |

**Total possible:** 110 (capped at 100)

### Trigger Strength Score (25 points total)

| Trigger Type | Points | Confidence Multiplier | Recency Boost |
|--------------|--------|----------------------|---------------|
| Renewal window (90-180d) | 30 | Yes | 1.2x if <30d old |
| Release incident | 25 | Yes | 1.5x if <7d old |
| Audit pressure | 25 | Yes | 1.2x if <30d old |
| M&A activity | 25 | Yes | 1.3x if <60d old |
| AI initiative mentioned | 20 | Yes | 1.1x if <30d old |
| Platform/DevOps hiring | 15 | Yes | 1.0x |
| QA/SDET hiring | 15 | Yes | 1.0x |

**Formula:** `sum(trigger_points * (confidence/100) * recency_boost)`, capped at 100

### Relationship Strength Score (15 points total)

| Factor | Points |
|--------|--------|
| Existing customer | 50 |
| Prior opportunity (closed-lost <1yr) | 30 |
| Engaged contact (score >50) | 10 per contact (max 30) |
| Partner introduction | 20 |
| Inbound demo request | 40 |

**Total possible:** 150 (capped at 100)

### Play Clarity Score (15 points total)

**Formula:**
```
play_clarity = (dominant_play_signal_count / total_signals) * 100

Examples:
- 8 Control Plane signals, 2 Smart Tests signals → 80% clarity
- 5 Control Plane, 4 Release Orch, 3 Smart Tests → 42% clarity (ambiguous)
```

If clarity < 50%, trigger LLM-based classification.

### Technical Fit Score (10 points total)

| Factor | Points |
|--------|--------|
| SaaS willing | 40 |
| Outbound connectivity allowed | 30 |
| Cloud tooling present | 20 |
| Multi-repo pattern detected | 10 |

---

## Negative Scoring (Blockers)

Apply multipliers to total score:

| Blocker | Score Multiplier | Routing Action |
|---------|------------------|----------------|
| SaaS prohibited | 0.3 | Route to Edge Runners path |
| No outbound connectivity | 0.4 | Route to Edge Runners path |
| Code cannot leave premises | 0.2 | Route to Edge Runners path |
| Competitor installed <6mo ago | 0.5 | Lower priority |
| Contacted in last 14 days | 0.0 | Exclude from queue |

---

## LLM Integration Points

### 1. Signal Enhancement
**Purpose:** Extract better context from raw signals
**Model:** Claude Sonnet 4.6
**Token budget:** ~200 tokens per signal
**Prompt pattern:** "Summarize why this matters + recommend angle"

### 2. Play Classification (ambiguous cases)
**Purpose:** Classify when rule-based logic is unclear
**Model:** Claude Sonnet 4.6
**Token budget:** ~150 tokens per classification
**Fallback:** Only when play_clarity < 50%

### 3. Content Generation
**Purpose:** Generate personalized email/call/LinkedIn drafts
**Model:** Claude Sonnet 4.6
**Token budget:** ~1000 tokens per account (all 3 formats)
**Frequency:** Daily for top 20 queue entries

**Estimated daily token usage:**
- 20 accounts × 1000 tokens = 20,000 tokens/day
- ~$0.60/day at Claude Sonnet 4.6 pricing

### 4. Account Enrichment (optional)
**Purpose:** Fill missing ICP fields from web sources
**Model:** Claude Haiku 4.5 (cheaper for structured extraction)
**Token budget:** ~500 tokens per account

---

## Data Flow Sequence

### Daily Execution Flow

**4:00 AM - 6:00 AM:** Signal ingestion batch
1. Run web crawler on target accounts
2. Run Confluence CQL queries
3. Process LinkedIn sync data from previous day

**6:00 AM:** Queue generation
1. Score all accounts with recent signals
2. Classify plays for accounts with play_confidence < 80%
3. Rank accounts by score
4. Generate outreach packages for top 20
5. Create queue entries in database
6. Send notification to BDR

**6:00 AM - 5:00 PM:** BDR working hours
- BDR reviews queue in dashboard
- Approves/edits/rejects outreach drafts
- Executes approved outreach
- Logs outcomes in Salesforce

**Real-time (24/7):** Event-driven ingestion
- Salesforce CDC events processed immediately
- Email notifications processed within 5 minutes
- Confluence webhooks processed within 5 minutes
- Trigger account re-scoring on any new signal

---

## API Endpoints

### Backend API (for BDR Dashboard)

```
GET /api/queue/today
  → Returns today's queue entries with all context

GET /api/queue/:entryId
  → Returns detailed view of one queue entry

POST /api/queue/:entryId/approve
  Body: { channel: 'email' | 'call' | 'linkedin' }
  → Marks draft as approved

POST /api/queue/:entryId/edit
  Body: { field: string, value: string }
  → Updates draft content

POST /api/queue/:entryId/snooze
  Body: { days: number, reason: string }
  → Removes from queue temporarily

POST /api/queue/:entryId/dismiss
  Body: { reason: string }
  → Permanently removes from queue

GET /api/accounts/:accountId
  → Returns account detail with all signals and history

POST /api/accounts/:accountId/rescore
  → Triggers manual re-scoring

GET /api/signals/recent
  Query: ?source=<source>&days=<days>
  → Returns recent signals for debugging

POST /api/salesforce/log-activity
  Body: { accountId, type, channel, outcome }
  → Writes activity back to Salesforce

GET /api/admin/stats
  → System health and processing stats
```

---

## Security & Compliance

### Data Handling

1. **PII Protection:**
   - Encrypt contact data at rest (PostgreSQL TDE)
   - Encrypt in transit (TLS 1.3)
   - Limit LLM prompts to non-PII fields where possible
   - Redact sensitive data from logs

2. **API Credentials:**
   - Store in secrets manager (AWS Secrets Manager, Vault)
   - Rotate Salesforce OAuth tokens every 90 days
   - Rotate Gmail API tokens on refresh token expiry
   - Never log credentials

3. **Access Control:**
   - BDR dashboard requires SSO (SAML/OIDC)
   - Role-based access: BDR, Sales Manager, Admin
   - Audit log all outreach approvals

4. **Data Retention:**
   - Signals: 12 months
   - Outreach drafts: 12 months
   - Queue entries: 12 months
   - Account scores: Historical (full retention)

### LinkedIn Compliance

**Critical:** This system does NOT automate LinkedIn activity.

Safe automation:
✅ Consuming CRM Sync data
✅ Generating draft LinkedIn notes for human review
✅ Prioritizing accounts based on LinkedIn-sourced data

Prohibited automation:
❌ Automatically sending connection requests
❌ Scraping LinkedIn profiles
❌ Automatically sending InMail
❌ Browser automation on linkedin.com

All LinkedIn activity must be human-executed through Sales Navigator UI.

---

## Monitoring & Observability

### Key Metrics

**System health:**
- Signal ingestion lag (target: <5 minutes)
- Processing throughput (signals/hour)
- Queue generation time (target: <10 minutes)
- LLM API latency and error rate

**Business metrics:**
- Accounts scored per day
- Queue fill rate (% of days with 20+ accounts)
- Outreach approval rate (% of drafts approved vs. rejected)
- Signal source distribution
- Play distribution

**Salesforce writeback:**
- Activities logged per day
- Task creation success rate
- Opportunity conversion from queue

### Alerting

**Critical alerts:**
- Salesforce CDC subscription fails (replay backlog growing)
- Gmail watch expired (no renewal in 7 days)
- LLM API quota exceeded
- Queue generation failed (no queue for BDR)
- Database connection pool exhausted

**Warning alerts:**
- Signal processing lag >30 minutes
- Account scoring backlog >100 accounts
- Low queue fill rate (<10 accounts) for 3 consecutive days

---

## Rollout Plan

### Phase 1: Installed-Base Expansion (Weeks 1-4)

**Scope:** Existing CloudBees customers with CBCI footprint

**Data sources:**
- Salesforce only (Accounts, Contacts, Opportunities, renewal dates)
- Confluence (internal account plans)

**Features:**
- Basic scoring (ICP + renewal trigger)
- Simple play classification (default to Control Plane for renewals)
- Manual content generation (no LLM)
- Manual queue creation

**Success criteria:**
- 50+ accounts scored
- 10+ renewal-triggered queue entries per week
- BDR feedback collected

### Phase 2: Automated Content + Email (Weeks 5-8)

**Add:**
- LLM-powered content generation
- Email signal ingestion
- Automated queue generation
- BDR dashboard (MVP)

**Success criteria:**
- Daily queue delivered automatically
- 80%+ draft approval rate
- 5+ meetings booked from queue leads

### Phase 3: Full Signal Coverage (Weeks 9-12)

**Add:**
- Web crawler
- LinkedIn CRM Sync adapter
- All four plays active
- Enhanced scoring with all components

**Success criteria:**
- 20+ accounts in daily queue
- <10% ambiguous play classifications
- Measurable pipeline contribution

### Phase 4: Net-New Acquisition (Weeks 13+)

**Add:**
- Net-new account discovery
- Company enrichment APIs (ZoomInfo, Clearbit, etc.)
- Expanded web coverage
- Competitor replacement plays

---

## Cost Estimate

### Monthly operating costs (at steady state)

**Infrastructure:**
- PostgreSQL (managed): $200/month
- Redis: $50/month
- Message queue: $100/month
- Compute (containers): $400/month
- **Subtotal: $750/month**

**APIs:**
- Salesforce Pub/Sub API: Included in Enterprise license
- Gmail API: Free (within quota)
- Confluence API: Included in license
- News API: $500/month (pro tier)
- **Subtotal: $500/month**

**LLM (Claude API):**
- Signal enhancement: 5,000 signals/month × 200 tokens = 1M tokens
- Play classification: 500 accounts/month × 150 tokens = 75K tokens
- Content generation: 400 accounts/month × 1000 tokens = 400K tokens
- Total: ~1.5M tokens/month
- Cost at Sonnet 4.6 pricing: ~$45/month
- **Subtotal: $50/month** (rounded)

**Total: ~$1,300/month**

**ROI:** If this generates 2 additional opportunities per month → ~$2-5M in pipeline → ROI is 1500x+ assuming typical CloudBees deal sizes.

---

## Risk Mitigation

### Technical Risks

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| Salesforce CDC event loss | Medium | High | Checkpoint replay IDs, recover within 72hr window |
| LLM API rate limit hit | Low | Medium | Implement exponential backoff, queue LLM jobs |
| Signal duplication | High | Medium | Dedup by (account, signal_type, timestamp window) |
| Play misclassification | Medium | Medium | Human review for high-value accounts, feedback loop |
| Gmail watch expiration | High | Medium | Automated renewal check daily, alert if <1 day left |

### Compliance Risks

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| LinkedIn automation violation | High if not careful | High | Human-only LinkedIn activity, CRM Sync only |
| PII exposure in LLM prompts | Medium | High | Redact PII, use anonymous identifiers |
| GDPR/privacy violation | Low | High | Data retention policy, right-to-be-forgotten |
| Unauthorized data access | Low | High | SSO, RBAC, audit logging |

---

## Next Steps

### Immediate Actions

1. **Validate assumptions:**
   - Confirm Salesforce CDC is enabled
   - Confirm email API access and scopes
   - Confirm Confluence API token availability
   - Verify LinkedIn Sales Navigator CRM Sync is active

2. **Set up development environment:**
   - Provision PostgreSQL database
   - Set up message queue (start with Redis for simplicity)
   - Create API credentials and secrets

3. **Build Phase 1 (Salesforce-only MVP):**
   - Implement Salesforce CDC consumer
   - Build account/signal data model
   - Build basic scoring engine
   - Create simple daily query to generate list

4. **Iterate with BDR feedback:**
   - Test with 1-2 BDRs
   - Collect feedback on queue quality
   - Refine scoring weights based on actual outcomes

---

## Technical Decision Log

### Why event-driven (CDC) vs. batch polling?
- **Decision:** Event-driven for real-time signals (Salesforce, email), batch for slow-moving sources (web, Confluence)
- **Rationale:** Renewal windows and job changes are time-sensitive; web signals are not

### Why PostgreSQL vs. NoSQL?
- **Decision:** PostgreSQL
- **Rationale:** Relational model fits account→contact→signals perfectly, strong support for JSONB for flexibility, excellent SQL support for scoring queries

### Why separate signal storage from Salesforce?
- **Decision:** Store signals in dedicated database, write back outcomes to Salesforce
- **Rationale:** Salesforce is source of truth for Account/Contact/Opportunity, but signal processing/scoring needs flexible schema and high write throughput

### Why Claude API vs. open-source LLM?
- **Decision:** Claude Sonnet 4.6
- **Rationale:** Quality of content generation, reliability, speed. Cost is negligible compared to BDR salary.

---

## Appendix: Signal Type Taxonomy

### Salesforce Signals
- `renewal_window` - Renewal date within 180 days
- `closed_lost` - Lost opportunity with reason
- `existing_cbci` - CBCI product in footprint
- `prior_opportunity` - Opportunity closed in last 12 months
- `task_activity` - Recent tasks logged against account

### Email Signals
- `renewal_discussion` - Email mentions renewal
- `tool_mention` - Jenkins, GitHub Actions, etc.
- `quality_pain` - Flaky tests, slow suites
- `process_pain` - Release coordination, approvals
- `tool_need` - Feature flags, deployment tools
- `compliance_pressure` - Audit, security review
- `security_initiative` - Security projects mentioned

### Confluence Signals
- `account_plan_updated` - Account plan doc updated
- `champion_identified` - Champion map mentions contact
- `technical_win` - Technical validation documented
- `implementation_note` - Implementation details recorded
- `pain_point_documented` - Pain point explicitly noted

### LinkedIn Signals (via CRM Sync)
- `job_change` - Contact changed companies
- `title_change` - Contact title updated
- `promotion` - Contact promoted
- `engagement` - Contact engaged with CloudBees content

### Web Signals
- `platform_hiring` - Platform engineer job posting
- `qa_hiring` - QA/SDET job posting
- `cloud_migration` - Blog post about cloud migration
- `release_incident` - Public incident/status page
- `ai_initiative` - AI project announced
- `tool_migration` - Migrating off competitor tool

---

## Configuration File Structure

### config/scoring-weights.yml
```yaml
weights:
  icp_fit: 35
  trigger_strength: 25
  relationship: 15
  play_clarity: 15
  technical: 10

icp_criteria:
  software_company:
    points: 30
    required: true

  engineer_count:
    tiers:
      - threshold: 500
        points: 25
      - threshold: 100
        points: 20
      - threshold: 50
        points: 10

  multi_team_sdlc:
    points: 15

  regulated:
    points: 10

  existing_cbci:
    points: 20

  multiple_ci_tools:
    points: 10

trigger_values:
  renewal_window:
    points: 30
    recency_boost: 1.2

  release_incident:
    points: 25
    recency_boost: 1.5

  audit_pressure:
    points: 25
    recency_boost: 1.2

blockers:
  saas_prohibited:
    multiplier: 0.3
    routing: "edge_runners"

  no_outbound_connectivity:
    multiplier: 0.4
    routing: "edge_runners"
```

### config/signal-keywords.yml
```yaml
keywords:
  renewal:
    type: "renewal_discussion"
    play: null
    confidence: 70

  jenkins:
    type: "tool_mention"
    play: "Control_Plane"
    confidence: 60

  "github actions":
    type: "tool_mention"
    play: "Control_Plane"
    confidence: 60

  "flaky test":
    type: "quality_pain"
    play: "Smart_Tests"
    confidence: 80

  "release coordination":
    type: "process_pain"
    play: "Release_Orchestration"
    confidence: 80

  "feature flag":
    type: "tool_need"
    play: "Feature_Management"
    confidence: 70

# ... (expand with full keyword library)
```

---

## Summary

This architecture provides:

✅ **Event-driven ingestion** from all five signal sources
✅ **Unified data model** with account→contact→signals→drafts
✅ **Transparent scoring logic** (100-point scale, component-based)
✅ **Rule-based play classification** with LLM fallback
✅ **Automated content generation** using Claude API
✅ **Human-in-the-loop approval** for all outbound activity
✅ **Salesforce writeback** for activity tracking
✅ **LinkedIn-compliant** approach (no scraping/automation)
✅ **Phased rollout** starting with installed base

**Estimated timeline:** 12 weeks to full production with all signal sources
**Estimated cost:** ~$1,300/month operating cost
**Expected impact:** 2-5x more qualified outreach opportunities per BDR per week
