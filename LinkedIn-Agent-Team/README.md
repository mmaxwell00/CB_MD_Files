# LinkedIn Content Creation Agent Team

A sophisticated multi-agent workflow for creating high-quality LinkedIn posts on technical topics using Claude Code.

## Overview

This repository contains a 6-agent sequential workflow that produces authentic, engaging LinkedIn posts optimized for virality while maintaining your unique voice and avoiding AI-generated patterns.

## Quick Start

To create a LinkedIn post, invoke Claude Code with:

```
Start LinkedIn post workflow on [TOPIC]
```

### Available Topics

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

### Example

```
Start LinkedIn post workflow on Kubernetes

Additional context: Focus on security best practices for production deployments
```

## What You Get

The workflow delivers:

1. **Final LinkedIn post** - Ready to publish, in your authentic voice
2. **5-7 alternative hooks** - Choose the one that resonates most
3. **Hashtag recommendations** - 5-10 strategic tags
4. **Posting strategy notes** - Best practices for this specific post
5. **Complete workflow transcript** - See how each agent contributed

## The Agent Team

### Teammate 1: Researcher
Deep dives into your chosen topic to gather:
- Current industry data and statistics
- Real-world examples and case studies
- Technical capabilities
- Adoption patterns and trends
- Current vs future state analysis

### Teammate 2: First Draft Writer
Transforms research into a structured LinkedIn post with:
- Attention-grabbing hook
- Core message with 3-5 key points
- Supporting details
- Initial structure

### Teammate 3: Voice Translator
Rewrites in your authentic voice:
- Confident and practical tone
- Short, punchy sentences
- Sharp hooks
- Tactical and strategic insights
- Business and technical value
- Expert but approachable
- Real-world grounded

### Teammate 4: Critic
Challenges everything to strengthen impact:
- Identifies weak arguments
- Flags clichés and buzzwords
- Demands stronger evidence
- Pushes for deeper insights
- Ensures audience resonance

### Teammate 5: Virality Optimizer
Maximizes LinkedIn engagement with:
- Multiple hook options
- LinkedIn formatting best practices
- Engagement triggers
- Strategic hashtags
- Clear calls-to-action
- Optimal length analysis

### Teammate 6: Human Voice Reviewer
Final authenticity check:
- Removes AI-generated patterns
- Eliminates overly polished language
- Ensures personality shines through
- Adds "rough edges" that feel real
- Prevents over-optimization

### Lead Synthesizer
Combines all inputs into:
- Polished final post
- Alternative versions
- Complete recommendations package

## Your Writing Voice

The workflow is calibrated to your specific voice characteristics:

- **Confident**, not arrogant
- **Practical**, not theoretical
- **Short sentences** that punch
- **Sharp hooks** that stop scrolling
- **Tactical + Strategic** balance
- **Business value + Technical depth**
- **Expert but approachable** tone
- **Real-world examples**, not buzzwords
- **No corporate speak** or fluff

## Key Features

### LinkedIn Profile Integration
- Reviews your previous posts before starting
- Avoids topic duplication
- Prevents contradicting previous content
- Maintains consistency with your posting history

### Sequential Workflow
Each agent waits for the previous one to complete, ensuring:
- Thoughtful progression
- Building on insights
- Quality over speed
- Coherent final output

### Authenticity Priority
Balances virality optimization with human authenticity:
- No generic AI patterns
- Preserves your unique perspective
- Maintains credibility
- Sounds like you, not a robot

## Technical Details

**Built for:** Claude Code CLI
**Model:** Claude Sonnet 4.5+
**Agent Tool:** Uses parallel and sequential agent coordination
**Memory:** Persists across sessions via auto memory

## Files in This Repository

- `README.md` - This file
- `AGENT-TEAM-WORKFLOW.md` - Detailed workflow documentation
- `skills/linkedin-post/SKILL.md` - Custom skill definition
- `SESSION-SUMMARY.md` - Setup session details
- `examples/` - Sample outputs (to be added)

## Setup

The workflow is already configured in your Claude Code auto memory at:
```
~/.claude/projects/-Users-mmaxwell-Claude-LinkedIn/memory/
```

Files:
- `MEMORY.md` - Quick reference
- `linkedin-post-workflow.md` - Complete workflow specification

## Usage Tips

1. **Provide context** - The more specific context you give about your angle or audience, the better the output
2. **Review your LinkedIn first** - Make sure your profile is current so the team can reference it accurately
3. **Iterate if needed** - You can ask the team to revise specific sections or try different angles
4. **Save favorites** - Keep track of hooks and structures that work well for future reference

## Future Enhancements

Planned improvements:
- Example posts library
- Topic-specific templates
- A/B testing framework
- Engagement analytics integration
- Multi-platform adaptation (Twitter, Medium, etc.)

## License

Private repository - For personal use

## Author

Created for Mike Maxwell's LinkedIn content strategy
Date: March 15, 2026
