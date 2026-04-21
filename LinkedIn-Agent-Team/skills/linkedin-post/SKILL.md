# Skill: LinkedIn Post Creator

## Description

Creates high-quality LinkedIn posts on technical topics using a 6-agent sequential workflow. Optimized for virality while maintaining authentic voice and avoiding AI-generated patterns.

## Usage

```
Start LinkedIn post workflow on [TOPIC]
```

Or invoke directly:
```
/linkedin-post [TOPIC]
```

With additional context:
```
Start LinkedIn post workflow on Kubernetes

Focus on security best practices for production deployments targeting DevOps engineers
```

## Available Topics

- DevOps
- DevSecOps
- ASPM (Application Security Posture Management)
- Docker Containers
- Kubernetes
- AI responsible use
- AI beginners steps
- DSPM (Data Security Posture Management)
- CSPM (Cloud Security Posture Management)
- AI workflows

## Workflow Overview

### Pre-Workflow: Profile Analysis
1. Fetch user's LinkedIn profile
2. Review last 10-20 posts
3. Identify topics already covered
4. Note voice patterns
5. Flag any contradictions to avoid

### Agent Team Execution

**Teammate 1: Researcher** (5-7 min)
- Gathers industry data, statistics, examples
- Analyzes current vs future state
- Identifies adoption patterns
- Finds real-world case studies

**Teammate 2: First Draft Writer** (5-7 min)
- Transforms research into structured post
- Creates hook and key points
- Adds supporting details
- Initial 300-500 word draft

**Teammate 3: Voice Translator** (5-7 min)
- Rewrites in user's authentic voice
- Applies voice characteristics:
  - Confident and practical
  - Short, punchy sentences
  - Sharp hooks
  - Tactical + strategic insights
  - Business + technical value
  - Expert but approachable
  - Real-world grounded

**Teammate 4: Critic** (5-7 min)
- Challenges weak arguments
- Flags clichés and buzzwords
- Demands stronger evidence
- Pushes for deeper insights
- Ensures audience resonance

**Teammate 5: Virality Optimizer** (7-10 min)
- Creates 5-7 alternative hooks
- Optimizes LinkedIn formatting
- Adds engagement triggers
- Recommends 5-10 hashtags
- Suggests CTAs
- Provides posting strategy

**Teammate 6: Human Voice Reviewer** (5-7 min)
- Removes AI-generated patterns
- Eliminates overly polished language
- Ensures personality shines through
- Verifies authenticity
- Makes final adjustments

**Lead Synthesizer** (10-15 min)
- Combines all inputs
- Creates final polished post
- Provides alternative hooks
- Delivers complete package

## Output

The skill delivers:

1. **Final LinkedIn Post** - Ready to publish
2. **5-7 Alternative Hooks** - Choose your favorite
3. **Hashtag Recommendations** - 5-10 strategic tags
4. **Posting Strategy** - Best time, follow-up actions
5. **Alternative Versions** - Different angles on same topic
6. **Comment Strategy** - How to start the conversation
7. **Workflow Notes** - How decisions were made

## Voice Profile

The workflow is calibrated to this voice:

**Characteristics:**
- Confident, not arrogant
- Practical, not theoretical
- Short sentences that punch
- Sharp hooks that stop scrolling
- Balance of tactical and strategic insights
- Shows both business and technical value
- Expert tone that is approachable, not preachy or cold
- Grounded in real-world examples

**What to Avoid:**
- Corporate speak
- Buzzwords without substance
- Generic statements
- Overly diplomatic tone
- AI-isms ("delve," "leverage," "robust")
- Walls of text
- Theoretical without practical

## Examples

### Example Input
```
Start LinkedIn post workflow on ASPM

Context: Many teams confuse ASPM with SAST. I want to clarify the difference and show why ASPM matters for modern AppSec programs. Target audience: Security leaders and DevSecOps practitioners.
```

### Example Output Structure
```
FINAL POST:
[Hook that challenges conventional thinking]

[Context - why this matters now]

[3-4 key points with supporting details]

[Conclusion with impact]

[Clear CTA]

---

ALTERNATIVE HOOKS:
1. Question: "Is your AppSec program stuck in 2015?"
2. Stat: "73% of security teams can't prioritize vulnerabilities."
3. Contrarian: "SAST is dead. Long live ASPM."
...

HASHTAGS: #ASPM #AppSec #DevSecOps #CloudSecurity #SecurityPosture

POSTING STRATEGY: Tuesday 9am EST, expect high engagement from security leaders...
```

## Technical Requirements

- **Tool:** Agent (parallel and sequential coordination)
- **Model:** Claude Sonnet 4.5+
- **Memory:** Auto memory enabled
- **Web Access:** Required for LinkedIn profile fetching

## Success Criteria

✅ Sounds authentically like the user
✅ Provides genuine value to readers
✅ Optimized for LinkedIn engagement
✅ No topic duplication with recent posts
✅ Multiple options for flexibility
✅ Human, not AI-generated

## Tips for Best Results

1. **Provide specific context** - The more details about your angle, audience, and goals, the better
2. **Review your LinkedIn profile** - Ensure recent posts are visible so we can avoid duplication
3. **Give feedback during workflow** - You can request adjustments at any stage
4. **Save successful patterns** - Note what hooks and structures work well for you
5. **Don't over-optimize** - Trust the human voice check to maintain authenticity

## Troubleshooting

**Issue:** Post sounds too generic
**Fix:** Provide more specific context about your unique angle or experience

**Issue:** Post doesn't sound like you
**Fix:** Share examples of your previous posts or describe your voice more specifically

**Issue:** Topic already covered
**Fix:** The profile analysis will catch this, but you can also specify "I wrote about X recently, focus on Y angle instead"

**Issue:** Too formal or robotic
**Fix:** Teammate 6 specifically addresses this - trust the human voice review process

## Metadata

**Created:** March 15, 2026
**Author:** Mike Maxwell
**Version:** 1.0
**Skill Type:** Multi-agent workflow
**Estimated Time:** 40-60 minutes
**Model Requirements:** Claude Sonnet 4.5+
