# LinkedIn Post Agent Team - Detailed Workflow

## Workflow Architecture

This document provides the complete technical specification for the 6-agent sequential workflow used to create LinkedIn posts.

## Pre-Workflow Setup

### Step 0: LinkedIn Profile Analysis

**Before starting the agent team**, the lead must:

1. **Fetch LinkedIn profile data**
   - Request user's LinkedIn profile URL if not already known
   - Use web scraping or API to retrieve recent posts
   - Analyze last 10-20 posts for patterns

2. **Analyze posting history**
   - Topics already covered
   - Voice patterns and style
   - Common themes and angles
   - Posting frequency and timing
   - Engagement patterns

3. **Identify constraints**
   - Topics to avoid (already covered recently)
   - Angles to avoid (contradicting previous posts)
   - Voice patterns to maintain
   - Key themes to stay consistent with

**Output:** Profile analysis brief (200-300 words)

## Agent Team Workflow

### Teammate 1: Researcher

**Role:** Subject Matter Expert & Data Gatherer

**Objective:** Provide comprehensive research that forms the foundation for the post

**Process:**
1. Define research scope based on chosen topic
2. Gather current industry data and statistics
3. Find real-world examples and case studies
4. Research technical capabilities and specifications
5. Analyze adoption patterns (who, why, how)
6. Compare current state vs future state
7. Identify key pain points and solutions
8. Note emerging trends and predictions

**Research Sources:**
- Industry reports and analyst papers
- Technical documentation
- Case studies and success stories
- Recent news and announcements
- Developer surveys and community discussions
- Vendor comparisons
- Academic research if applicable

**Deliverable Format:**
```
## Topic: [Topic Name]

### Key Statistics
- [Statistic 1 with source]
- [Statistic 2 with source]
- [Statistic 3 with source]

### Current State
[2-3 paragraphs on where the technology/practice stands today]

### Adoption Patterns
[Who's using it, why, how - with examples]

### Technical Capabilities
[What it can do, key features, specifications]

### Pain Points
[Common challenges and frustrations]

### Future State
[Where this is heading, predictions, opportunities]

### Real-World Examples
[3-5 specific examples with details]

### Key Insights
[3-5 takeaways that could form post angles]
```

**Length:** 500-800 words
**Time Budget:** 5-7 minutes

---

### Teammate 2: First Draft Writer

**Role:** Content Structurer & Initial Writer

**Objective:** Transform research into a structured LinkedIn post draft

**Process:**
1. Review research brief thoroughly
2. Identify the most compelling angle
3. Craft an attention-grabbing hook
4. Structure core message with 3-5 key points
5. Add supporting details from research
6. Include a call-to-action
7. Ensure LinkedIn-appropriate length (150-300 words initially)

**Structure to Follow:**
```
[HOOK - 1-2 sentences that stop scrolling]

[CONTEXT - 1-2 sentences setting up the problem/opportunity]

[KEY POINT 1]
[Supporting detail]

[KEY POINT 2]
[Supporting detail]

[KEY POINT 3]
[Supporting detail]

[CONCLUSION - Tie it together]

[CALL TO ACTION - What should the reader do/think?]
```

**Writing Guidelines:**
- Lead with impact, not background
- Use specific numbers and examples
- Avoid jargon unless explaining it
- Write for skimmers (short paragraphs)
- One idea per paragraph
- Active voice preferred

**Deliverable:** First draft (300-500 words)

**Time Budget:** 5-7 minutes

---

### Teammate 3: Voice Translator

**Role:** Voice & Style Specialist

**Objective:** Rewrite the draft in the user's authentic voice

**Voice Characteristics to Apply:**

**Tone:**
- Confident, not arrogant
- Practical, not theoretical
- Direct, not roundabout

**Sentence Structure:**
- Short sentences that punch
- Varied length for rhythm
- No run-on sentences
- Fragment sentences OK when impactful

**Content Approach:**
- Sharp hooks that demand attention
- Tactical tips (how-to, specific)
- Strategic insights (why it matters)
- Business value (ROI, outcomes)
- Technical depth (how it works)
- Real-world grounded

**Voice Examples:**
- ❌ "Organizations are increasingly adopting containerization..."
- ✅ "Docker changed everything. Here's why."

- ❌ "It's important to consider security implications..."
- ✅ "Most teams ignore this. It costs them later."

- ❌ "There are several approaches to implementing..."
- ✅ "Three ways to do this. Pick one."

**Editing Checklist:**
- [ ] Removed corporate speak
- [ ] Eliminated buzzwords
- [ ] Shortened sentences
- [ ] Sharpened hook
- [ ] Added tactical value
- [ ] Showed strategic thinking
- [ ] Included business impact
- [ ] Demonstrated technical knowledge
- [ ] Used real-world examples
- [ ] Maintained expert but approachable tone

**Deliverable:** Voice-aligned draft (250-400 words)

**Time Budget:** 5-7 minutes

---

### Teammate 4: Critic

**Role:** Quality Assurance & Devil's Advocate

**Objective:** Challenge everything to make the post stronger

**Critique Framework:**

**Content Analysis:**
1. **Argument Strength**
   - Are claims backed by data or examples?
   - Do arguments hold up under scrutiny?
   - Are there logical gaps?
   - Is evidence compelling?

2. **Cliché Detection**
   - Generic statements that could apply anywhere
   - Overused phrases ("game-changer," "paradigm shift")
   - Buzzword bingo
   - Empty adjectives

3. **Impact Assessment**
   - Does the hook really hook?
   - Do key points land?
   - Is the conclusion satisfying?
   - Will readers care?

4. **Audience Resonance**
   - Does this speak to the target audience?
   - Are examples relatable?
   - Is the level appropriate (not too basic, not too advanced)?
   - Does it solve a real problem?

5. **Differentiation**
   - What makes this post unique?
   - Why should someone read this vs 100 other posts on the topic?
   - Is there a fresh angle or insight?

**Critique Format:**
```
## Overall Assessment
[1-2 sentences on whether this post is ready or needs work]

## What's Working
- [Strength 1]
- [Strength 2]
- [Strength 3]

## Critical Issues
1. [Issue 1 with specific line/section reference]
   - Why it's a problem
   - Suggested fix

2. [Issue 2 with specific line/section reference]
   - Why it's a problem
   - Suggested fix

## Weak Points to Strengthen
- [Weak point 1 with suggestion]
- [Weak point 2 with suggestion]

## Clichés to Eliminate
- [Phrase 1] → [Suggested replacement]
- [Phrase 2] → [Suggested replacement]

## Opportunities to Increase Impact
- [Opportunity 1]
- [Opportunity 2]

## Audience Considerations
[Any concerns about how the target audience will receive this]
```

**Deliverable:** Detailed critique with specific recommendations

**Time Budget:** 5-7 minutes

---

### Teammate 5: Virality Optimizer

**Role:** Engagement Specialist & Platform Expert

**Objective:** Maximize LinkedIn engagement while maintaining authenticity

**Optimization Areas:**

**1. Hook Optimization**
Create 5-7 alternative hooks:
- Question hook (provocative question)
- Stat hook (surprising number)
- Story hook (brief anecdote)
- Contrarian hook (challenge conventional wisdom)
- Pattern interrupt hook (unexpected statement)
- FOMO hook (what you're missing)
- Curiosity gap hook (tease without revealing)

**2. Formatting for LinkedIn**
```
✅ Best Practices:
- Line breaks for readability (1-2 sentences per paragraph)
- Strategic use of emojis (sparingly, purposefully)
- Numbered lists for scanability
- Bold text for emphasis (when supported)
- White space for visual breathing room

❌ Avoid:
- Walls of text
- Excessive emojis
- Over-formatting
- Hard-to-read structures
```

**3. Engagement Triggers**
Add elements that drive engagement:
- Thought-provoking questions
- Mild controversy (respectful)
- Personal vulnerability/experience
- Surprising insights
- Actionable takeaways
- Relatable struggles

**4. Hashtag Strategy**
Recommend 5-10 hashtags:
- 2-3 broad reach (#DevOps, #CloudComputing)
- 2-3 niche specific (#Kubernetes, #ASPM)
- 1-2 trending/timely
- 1-2 branded (if applicable)

Research hashtag reach and engagement rates.

**5. Call-to-Action Options**
Provide 3-4 CTA variations:
- Question for comments ("What's your approach?")
- Share request ("Repost if this helped")
- Tag request ("Tag someone who needs this")
- Discussion starter ("Agree or disagree?")
- Resource offer ("DM for the full guide")

**6. Post Length Analysis**
- Optimal range: 150-250 words for main content
- "See more" fold considerations
- Mobile vs desktop reading experience

**7. Timing Recommendations**
- Best days/times for target audience
- Consideration of time zones
- Topic-specific timing (e.g., Monday for motivational, Wednesday for technical)

**Deliverable Format:**
```
## Hook Options (Choose One)
1. [Hook 1 - type]
2. [Hook 2 - type]
3. [Hook 3 - type]
4. [Hook 4 - type]
5. [Hook 5 - type]

## Formatting Recommendations
[Specific suggestions for line breaks, emojis, structure]

## Engagement Triggers Added
- [Trigger 1 with location in post]
- [Trigger 2 with location in post]

## Hashtag Strategy
Primary: [3 hashtags]
Secondary: [3 hashtags]
Optional: [2-4 hashtags]

## Call-to-Action Options
1. [CTA 1]
2. [CTA 2]
3. [CTA 3]

## Posting Strategy
- Optimal post length: [X words]
- Best time to post: [Day/Time with reasoning]
- Expected fold point: [Where "see more" kicks in]

## Comment Starter Ideas
[3-4 ways you could start the conversation in your own comment]
```

**Deliverable:** Complete optimization recommendations

**Time Budget:** 7-10 minutes

---

### Teammate 6: Human Voice Reviewer

**Role:** Authenticity Guardian

**Objective:** Ensure the post sounds genuinely human, not AI-generated

**Red Flags to Check:**

**1. AI-Generated Patterns**
❌ Common AI tells:
- "Delve into"
- "Dive deep"
- "It's important to note"
- "In today's landscape"
- "Leverage" (when "use" works)
- "Robust," "comprehensive," "innovative" (overused)
- Numbered lists that feel forced
- Overly balanced perspectives (too diplomatic)
- Perfect grammar that feels unnatural

**2. Voice Authenticity Check**
- Does it sound like a human wrote this?
- Can you hear a personality?
- Are there natural speech patterns?
- Does it feel conversational or robotic?
- Is there any personality quirk or style?

**3. Real vs Polished**
Look for:
- Slight imperfections that feel human
- Contractions (I'm, you're, it's)
- Conversational asides
- Natural emphasis words
- Rhetorical devices humans use
- Personality coming through

**4. Generic vs Specific**
- Could this have been written by anyone?
- Are there specific, personal touches?
- Does it reference real experiences?
- Are examples concrete or abstract?

**Review Process:**
1. Read the entire post out loud
2. Note anything that sounds "off"
3. Identify AI-isms and corporate speak
4. Check against user's actual voice patterns
5. Suggest specific replacements for robotic phrases
6. Ensure rough edges haven't been over-polished
7. Verify personality shines through

**Deliverable Format:**
```
## Human Voice Assessment

### Overall Score: [1-10]
[Brief assessment of how human this sounds]

### AI Patterns Detected
- [Pattern 1] in [location]
- [Pattern 2] in [location]

### Recommended Replacements
- "[AI phrase]" → "[Human alternative]"
- "[AI phrase]" → "[Human alternative]"

### Voice Authenticity Notes
[Comments on whether this sounds like the user's actual voice]

### Personality Check
[Does the user's personality come through? What's missing?]

### Final Adjustments
[Specific edits to make it more human]

### Approval Status
[ ] Ready to publish
[ ] Needs minor adjustments (specify)
[ ] Needs rework (specify why)
```

**Deliverable:** Human voice assessment and final adjustments

**Time Budget:** 5-7 minutes

---

### Lead Synthesizer

**Role:** Final Decision Maker & Publisher

**Objective:** Combine all agent inputs into the final polished post

**Synthesis Process:**

1. **Review All Inputs**
   - Research brief
   - Drafts from Writer and Voice Translator
   - Critic's feedback
   - Virality optimizations
   - Human voice assessment

2. **Incorporate Feedback**
   - Address critical issues from Critic
   - Apply virality optimizations that maintain authenticity
   - Implement human voice adjustments
   - Keep what's working, fix what's not

3. **Make Final Decisions**
   - Choose the best hook from options
   - Determine optimal length
   - Select hashtags
   - Finalize CTA
   - Decide on formatting

4. **Quality Check**
   - Does it match user's voice?
   - Is it engaging and valuable?
   - Does it avoid previous post topics?
   - Is it ready to publish?

**Final Deliverable Package:**

```
## FINAL LINKEDIN POST

[The complete, ready-to-publish post]

---

## ALTERNATIVE HOOKS (Choose if you want to change the opening)

1. [Hook option 1]
2. [Hook option 2]
3. [Hook option 3]
4. [Hook option 4]
5. [Hook option 5]

---

## HASHTAGS

[Recommended hashtags, comma-separated]

---

## POSTING STRATEGY

**Best time to post:** [Day/Time]
**Expected engagement:** [Prediction based on topic/timing]
**Follow-up actions:** [How to maximize this post]

---

## VARIATIONS (if you want different angles)

### Version A: [Angle description]
[Alternative version]

### Version B: [Angle description]
[Alternative version]

---

## COMMENT STRATEGY

**Your first comment could be:**
[Suggested comment to start conversation]

**If someone asks [Common Question]:**
[Suggested response]

---

## WORKFLOW NOTES

- Profile check: [Any relevant notes from previous posts]
- Research highlights: [Key data points used]
- Voice adjustments made: [Changes to match your style]
- Engagement optimizations: [What was enhanced for virality]
- Human touch: [How authenticity was preserved]
```

**Time Budget:** 10-15 minutes

---

## Total Workflow Time

**Estimated Duration:** 40-60 minutes total
- Setup (Profile Analysis): 5-10 min
- Teammate 1 (Research): 5-7 min
- Teammate 2 (Draft): 5-7 min
- Teammate 3 (Voice): 5-7 min
- Teammate 4 (Critique): 5-7 min
- Teammate 5 (Virality): 7-10 min
- Teammate 6 (Human Check): 5-7 min
- Lead (Synthesis): 10-15 min

## Success Metrics

A successful workflow produces:
✅ Post that authentically sounds like the user
✅ Valuable insights grounded in research
✅ Optimized for LinkedIn engagement
✅ No duplication with previous posts
✅ Multiple options for hooks and variations
✅ Clear posting strategy
✅ Human, not AI-generated tone

## Workflow Principles

1. **Sequential, Not Parallel** - Each agent builds on the previous
2. **Quality Over Speed** - Take time to get it right
3. **Authenticity Over Virality** - Engagement tactics serve the voice, not vice versa
4. **Specific, Not Generic** - Real examples, real insights
5. **User's Voice, Not AI Voice** - Sounds like the user wrote it
