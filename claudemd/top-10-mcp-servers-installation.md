# Top 10 GitHub MCP Servers Installation Guide

Based on research from multiple sources and the official MCP repository, here are the top 10 most popular and useful MCP servers for 2025:

## 1. **Filesystem MCP Server** ⭐ Essential
**Repository**: [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem)
**Purpose**: Secure file operations with configurable access controls

### Installation:
```bash
# Install via npm
npm install -g @modelcontextprotocol/server-filesystem

# Or use directly with npx
npx -y @modelcontextprotocol/server-filesystem /path/to/allowed/files
```

### Claude Desktop Configuration:
```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/Users/mmaxwell"]
    }
  }
}
```

## 2. **Git MCP Server** ⭐ Essential
**Repository**: [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers/tree/main/src/git)
**Purpose**: Tools to read, search, and manipulate Git repositories

### Installation:
```bash
# Install via uvx (recommended)
uvx mcp-server-git

# Or via pip
pip install mcp-server-git
```

### Claude Desktop Configuration:
```json
{
  "mcpServers": {
    "git": {
      "command": "uvx",
      "args": ["mcp-server-git", "--repository", "/Users/mmaxwell"]
    }
  }
}
```

## 3. **GitHub MCP Server** ⭐ Most Popular
**Repository**: [github/github-mcp-server](https://github.com/github/github-mcp-server)
**Purpose**: Official GitHub integration for repository management

### Installation:
```bash
# Install via npm
npm install -g @github/github-mcp-server

# Or use directly
npx @github/github-mcp-server
```

### Claude Desktop Configuration:
```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@github/github-mcp-server"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "your_token_here"
      }
    }
  }
}
```

## 4. **Memory MCP Server** ⭐ Essential
**Repository**: [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers/tree/main/src/memory)
**Purpose**: Knowledge graph-based persistent memory system

### Installation:
```bash
# Install via npm
npm install -g @modelcontextprotocol/server-memory

# Or use directly
npx -y @modelcontextprotocol/server-memory
```

### Claude Desktop Configuration:
```json
{
  "mcpServers": {
    "memory": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-memory"]
    }
  }
}
```

## 5. **Sequential Thinking MCP Server** ⭐ Top Rated
**Repository**: [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers/tree/main/src/sequentialthinking)
**Purpose**: Dynamic and reflective problem-solving through thought sequences

### Installation:
```bash
# Install via npm
npm install -g @modelcontextprotocol/server-sequentialthinking

# Or use directly
npx -y @modelcontextprotocol/server-sequentialthinking
```

### Claude Desktop Configuration:
```json
{
  "mcpServers": {
    "sequential-thinking": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-sequentialthinking"]
    }
  }
}
```

## 6. **Fetch MCP Server** ⭐ Essential
**Repository**: [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers/tree/main/src/fetch)
**Purpose**: Web content fetching and conversion for efficient LLM usage

### Installation:
```bash
# Install via npm
npm install -g @modelcontextprotocol/server-fetch

# Or use directly
npx -y @modelcontextprotocol/server-fetch
```

### Claude Desktop Configuration:
```json
{
  "mcpServers": {
    "fetch": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-fetch"]
    }
  }
}
```

## 7. **Playwright MCP Server** ⭐ Popular
**Repository**: [microsoft/playwright-mcp](https://github.com/microsoft/playwright-mcp)
**Purpose**: Browser automation and web scraping capabilities

### Installation:
```bash
# Install via npm
npm install -g @microsoft/playwright-mcp

# Install Playwright browsers
npx playwright install
```

### Claude Desktop Configuration:
```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["-y", "@microsoft/playwright-mcp"]
    }
  }
}
```

## 8. **Brave Search MCP Server** ⭐ Recommended
**Repository**: [brave/brave-search-mcp-server](https://github.com/brave/brave-search-mcp-server)
**Purpose**: Web and local search using Brave's Search API

### Installation:
```bash
# Install via npm
npm install -g @brave/brave-search-mcp-server
```

### Claude Desktop Configuration:
```json
{
  "mcpServers": {
    "brave-search": {
      "command": "npx",
      "args": ["-y", "@brave/brave-search-mcp-server"],
      "env": {
        "BRAVE_API_KEY": "your_brave_api_key_here"
      }
    }
  }
}
```

## 9. **Time MCP Server** ⭐ Utility
**Repository**: [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers/tree/main/src/time)
**Purpose**: Time and timezone conversion capabilities

### Installation:
```bash
# Install via npm
npm install -g @modelcontextprotocol/server-time

# Or use directly
npx -y @modelcontextprotocol/server-time
```

### Claude Desktop Configuration:
```json
{
  "mcpServers": {
    "time": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-time"]
    }
  }
}
```

## 10. **Everything MCP Server** ⭐ Reference
**Repository**: [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers/tree/main/src/everything)
**Purpose**: Reference/test server with prompts, resources, and tools

### Installation:
```bash
# Install via npm
npm install -g @modelcontextprotocol/server-everything

# Or use directly
npx -y @modelcontextprotocol/server-everything
```

### Claude Desktop Configuration:
```json
{
  "mcpServers": {
    "everything": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-everything"]
    }
  }
}
```

## Complete Claude Desktop Configuration

Here's how to add all 10 servers to your Claude Desktop configuration file:

### Location of config file:
- **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`

### Complete configuration:
```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/Users/mmaxwell"]
    },
    "git": {
      "command": "uvx",
      "args": ["mcp-server-git", "--repository", "/Users/mmaxwell"]
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@github/github-mcp-server"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "your_token_here"
      }
    },
    "memory": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-memory"]
    },
    "sequential-thinking": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-sequentialthinking"]
    },
    "fetch": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-fetch"]
    },
    "playwright": {
      "command": "npx",
      "args": ["-y", "@microsoft/playwright-mcp"]
    },
    "brave-search": {
      "command": "npx",
      "args": ["-y", "@brave/brave-search-mcp-server"],
      "env": {
        "BRAVE_API_KEY": "your_brave_api_key_here"
      }
    },
    "time": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-time"]
    },
    "everything": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-everything"]
    }
  }
}
```

## Prerequisites

Before installing, ensure you have:

1. **Node.js and npm** (for npm-based servers):
   ```bash
   # Install Node.js from https://nodejs.org/
   # Or via Homebrew on macOS:
   brew install node
   ```

2. **Python and uv/uvx** (for Python-based servers):
   ```bash
   # Install uv (recommended):
   curl -LsSf https://astral.sh/uv/install.sh | sh
   
   # Or install via Homebrew:
   brew install uv
   ```

3. **API Keys** (for external services):
   - GitHub Personal Access Token for GitHub MCP Server
   - Brave API Key for Brave Search MCP Server

## Installation Script

Here's a script to install all servers at once:

```bash
#!/bin/bash
echo "Installing top 10 MCP servers..."

# Install Node.js based servers
npm install -g @modelcontextprotocol/server-filesystem
npm install -g @modelcontextprotocol/server-memory
npm install -g @modelcontextprotocol/server-sequentialthinking
npm install -g @modelcontextprotocol/server-fetch
npm install -g @modelcontextprotocol/server-time
npm install -g @modelcontextprotocol/server-everything
npm install -g @github/github-mcp-server
npm install -g @microsoft/playwright-mcp
npm install -g @brave/brave-search-mcp-server

# Install Playwright browsers
npx playwright install

# Install Python based servers
uvx --install mcp-server-git

echo "Installation complete! Now configure your Claude Desktop with the provided JSON."
```

## Next Steps

1. Save the script above as `install-mcp-servers.sh`
2. Make it executable: `chmod +x install-mcp-servers.sh`
3. Run it: `./install-mcp-servers.sh`
4. Update your Claude Desktop configuration with the JSON above
5. Restart Claude Desktop
6. Start using your new MCP servers!

## Additional Resources

- [Official MCP Documentation](https://modelcontextprotocol.io/)
- [MCP Registry](https://registry.modelcontextprotocol.io/)
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers)
- [MCP Community Discord](https://discord.gg/jHEGxQu2a5)
