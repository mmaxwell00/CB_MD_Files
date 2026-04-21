# GitHub Setup Instructions

## Initialize Git Repository

```bash
cd /Users/mmaxwell/LinkedIn-Agent-Team

# Initialize git
git init

# Add all files
git add .

# Create initial commit
git commit -m "Initial commit: LinkedIn agent team workflow

- Complete 6-agent sequential workflow
- Auto memory integration
- Custom skill definition
- Comprehensive documentation
- Ready for LinkedIn content creation"
```

## Connect to GitHub

### Option 1: Create New Repository on GitHub

1. Go to https://github.com/new
2. Repository name: `linkedin-agent-team` (or your choice)
3. Description: "Multi-agent workflow for creating high-quality LinkedIn posts"
4. Keep it Private (recommended) or Public
5. Do NOT initialize with README (we already have one)
6. Click "Create repository"

### Option 2: Use Existing Repository

If you already have a repository, use its URL in the next step.

## Push to GitHub

```bash
# Add remote (replace with your actual repository URL)
git remote add origin https://github.com/YOUR_USERNAME/linkedin-agent-team.git

# Push to main branch
git branch -M main
git push -u origin main
```

## GitHub CLI (Alternative Method)

If you have GitHub CLI installed:

```bash
cd /Users/mmaxwell/LinkedIn-Agent-Team

# Create and push in one command
gh repo create linkedin-agent-team --private --source=. --remote=origin --push

# Or for public repo:
# gh repo create linkedin-agent-team --public --source=. --remote=origin --push
```

## Verify Upload

After pushing, verify on GitHub:
- All files are present
- README displays correctly
- Skills directory is intact
- Examples directory exists

## Repository Settings

Recommended settings on GitHub:
- **About section**: Add description and topics
  - Topics: `linkedin`, `ai-agents`, `content-creation`, `claude`, `automation`
- **Branch protection**: Enable for `main` if desired
- **Collaborators**: Add if working with a team

## Future Updates

To push updates after making changes:

```bash
cd /Users/mmaxwell/LinkedIn-Agent-Team

# Stage changes
git add .

# Commit with descriptive message
git commit -m "Add: example posts and refinements"

# Push to GitHub
git push
```

## Clone on Another Machine

To use this workflow on another computer:

```bash
# Clone the repository
git clone https://github.com/YOUR_USERNAME/linkedin-agent-team.git

# The auto memory files are separate and persist in:
# ~/.claude/projects/-Users-mmaxwell-Claude-LinkedIn/memory/

# You'll need to invoke the workflow once to initialize auto memory
```

## Troubleshooting

### Authentication Issues

If you get authentication errors:

```bash
# Use GitHub Personal Access Token
gh auth login

# Or configure SSH keys
ssh-keygen -t ed25519 -C "your_email@example.com"
cat ~/.ssh/id_ed25519.pub
# Add the key to GitHub: Settings → SSH and GPG keys → New SSH key
```

### Large Files

If you add large example posts or images:
- Consider using Git LFS for files over 50MB
- Keep examples concise

### Private vs Public

**Private recommended** if:
- Contains your unique voice profile
- Includes draft content
- Part of your competitive advantage

**Public acceptable** if:
- You want to share the workflow
- Help others build similar systems
- Showcase your approach
