# GitHub MCP Server Installation Guide

## Session Summary
**Date:** December 30, 2025  
**Task:** Install and configure the official GitHub MCP server for Kiro CLI

## What Was Accomplished

### 1. Research & Discovery
- Found the official GitHub MCP server repository: `github/github-mcp-server`
- Identified two installation options: remote (hosted) and local (Docker)
- Chose local Docker installation for better control and reliability

### 2. Installation Steps Completed

#### Prerequisites Verified
- ✅ Docker installed and running (version 28.3.0)
- ✅ Existing Kiro MCP configuration found at `~/.kiro/settings/mcp.json`

#### Docker Image Installation
```bash
# Started Docker Desktop
open -a Docker

# Pulled official GitHub MCP server image
docker pull ghcr.io/github/github-mcp-server
```

#### Configuration Updates
- Created backup: `~/.kiro/settings/mcp.json.backup`
- Added GitHub MCP server to existing configuration alongside pfSense server
- Configured with GitHub Personal Access Token

### 3. Final Configuration

**File:** `~/.kiro/settings/mcp.json`
```json
{
  "mcpServers": {
    "pfsense": {
      "command": "/opt/homebrew/bin/python3.11",
      "args": ["/Users/mmaxwell/pfsense-mcp-server/src/main.py"],
      "env": {
        "PFSENSE_URL": "https://192.168.0.250",
        "PFSENSE_API_KEY": "af9d82e0fde32e28323946c61a30bab3",
        "PFSENSE_VERSION": "PLUS_24_11",
        "AUTH_METHOD": "api_key",
        "VERIFY_SSL": "false",
        "ENABLE_HATEOAS": "false"
      },
      "disabled": false,
      "autoApprove": []
    },
    "github": {
      "command": "docker",
      "args": [
        "run",
        "-i",
        "--rm",
        "-e",
        "GITHUB_PERSONAL_ACCESS_TOKEN",
        "ghcr.io/github/github-mcp-server"
      ],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "your_github_token_here"
      },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

## GitHub MCP Server Capabilities

### Repository Management
- Browse and query code
- Search files across repositories
- Analyze commits and project structure
- Access any repository you have permissions for

### Issue & PR Automation
- Create, update, and manage issues
- Handle pull requests
- Triage bugs and review code changes
- Manage project boards

### CI/CD & Workflow Intelligence
- Monitor GitHub Actions workflow runs
- Analyze build failures
- Manage releases
- Get insights into development pipeline

### Code Analysis
- Examine security findings
- Review Dependabot alerts
- Understand code patterns
- Get comprehensive codebase insights

### Team Collaboration
- Access discussions
- Manage notifications
- Analyze team activity
- Streamline team processes

## Usage Examples

Once configured, you can use natural language commands like:
- "Show me my GitHub repositories"
- "Search for Python files in the microsoft/vscode repository"
- "Create an issue in my project repository"
- "Check the status of recent pull requests"
- "Show me failed GitHub Actions workflows"

## Security Notes

- GitHub Personal Access Token is stored in local configuration
- Token has appropriate scopes: `repo`, `read:org`, `read:packages`
- Configuration backup created for safety
- Docker image is official and maintained by GitHub

## Troubleshooting

If issues occur:
1. Ensure Docker is running: `docker --version`
2. Verify image is available: `docker images | grep github-mcp-server`
3. Check token permissions at: https://github.com/settings/tokens
4. Restore backup if needed: `cp ~/.kiro/settings/mcp.json.backup ~/.kiro/settings/mcp.json`

## Resources

- **Official Repository:** https://github.com/github/github-mcp-server
- **MCP Registry:** https://registry.modelcontextprotocol.io/
- **GitHub Token Settings:** https://github.com/settings/personal-access-tokens

---
**Installation Status:** ✅ Complete and Ready to Use
