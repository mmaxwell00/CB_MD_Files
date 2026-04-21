# KIRO CLI Conversation - Tools and Knowledge Features

## Initial Questions

**User**: Are you able to walk through the key features of the /tools utilities with me?

**Assistant**: The `/tools` command shows you information about available tools and their permissions. Here are the key features:

### What `/tools` Shows You

**Tool Inventory**: Lists all tools available to your current agent, including:
- Built-in tools (like `fs_read`, `fs_write`, `execute_bash`)
- MCP server tools (prefixed with `@server_name/tool_name`)
- Tool permission status

**Permission Status**: For each tool, you can see:
- Whether it's trusted (runs without prompting)
- Whether it requires approval
- Any configured restrictions or allowlists

### Built-in Tools Available

**File Operations**:
- `fs_read` - Read files, directories, and images
- `fs_write` - Create and edit files

**System Operations**:
- `execute_bash` - Execute shell commands

**AI Features**:
- `introspect` - Provides KIRO CLI self-awareness and help
- `knowledge` - Store/retrieve information in knowledge base (experimental)
- `thinking` - Internal reasoning mechanism (experimental)
- `todo_list` - Create and manage TODO lists (experimental)

**Integration Tools**:
- `use_aws` - Make AWS CLI API calls
- `use_subagent` - Delegate tasks to specialized subagents
- `report_issue` - Open GitHub issue template

### Tool Configuration

Each tool can be configured with specific permissions in your agent configuration:

**Permission Levels**:
- `allowedTools` - Tools that run without prompting
- `toolsSettings` - Specific configurations per tool (allowed paths, commands, etc.)

**Default Behaviors**:
- `fs_read` and `report_issue` are trusted by default
- `execute_bash`, `fs_write`, and `use_aws` prompt for permission by default

---

## Knowledge Feature Deep Dive

**User**: tell me more about the knowledge AI feature. How can I use you and what are the advantages

**Assistant**: The Knowledge feature creates a persistent, searchable knowledge base that I can access across chat sessions. Here's how it works:

### What Knowledge Does

**Persistent Memory**: Unlike regular conversations, knowledge bases survive across sessions. Information you add stays available for future chats.

**Semantic Search**: I can search your knowledge base using natural language queries, not just keyword matching. This means I can find related concepts even without exact word matches.

**Agent-Specific**: Each agent maintains its own isolated knowledge base, so different agents don't interfere with each other.

### How to Use It

**Enable the Feature**:
```bash
kiro-cli settings chat.enableKnowledge true
```

**Add Content**:
```bash
/knowledge add --name "project-docs" --path /path/to/documentation
/knowledge add -n "config-files" -p ./config --include "*.json" --exclude "node_modules/**"
```

**Two Index Types**:
- `--index-type Fast` - Lightning-fast keyword search, perfect for logs and code
- `--index-type Best` - Intelligent semantic search, ideal for documentation

**Manage Knowledge**:
```bash
/knowledge show          # View all knowledge bases
/knowledge update /path  # Refresh existing knowledge
/knowledge remove "name" # Remove knowledge base
```

### Key Advantages

**Cross-Session Persistence**: Information persists between chat sessions, unlike regular conversation context that gets lost.

**Intelligent Search**: I can find relevant information even when you ask about concepts using different terminology than what's in the files.

**Large Content Handling**: Knowledge bases can handle much larger amounts of content than conversation context allows.

**Automatic Integration**: Once added, I automatically search your knowledge bases when relevant to your questions.

**Project Context**: Perfect for maintaining context about large codebases, documentation, or project-specific information.

### Best Use Cases

- **Documentation**: Add project docs so I can answer questions about your specific systems
- **Codebases**: Index source code for intelligent code assistance
- **Configuration**: Store config files and settings for quick reference
- **Research**: Build knowledge bases from research papers or technical documents

---

## Practical Implementation Steps

**User**: how would I save documentation, codecases, configurations and research. What are the steps. Just outline what they are for me please

**Assistant**: Here are the steps to save different types of content to your knowledge base:

### 1. Documentation
```bash
# Enable knowledge feature first
kiro-cli settings chat.enableKnowledge true

# Add documentation with semantic search
/knowledge add --name "project-docs" --path ./docs --index-type Best --include "**/*.md" --include "**/*.txt"
```

### 2. Codebases
```bash
# Add source code with fast keyword search
/knowledge add --name "source-code" --path ./src --index-type Fast --include "**/*.py" --include "**/*.js" --exclude "**/node_modules/**" --exclude "**/target/**"
```

### 3. Configurations
```bash
# Add config files with fast search for exact lookups
/knowledge add --name "configs" --path ./config --index-type Fast --include "*.json" --include "*.yaml" --include "*.toml" --include "*.env"
```

### 4. Research
```bash
# Add research materials with semantic search for concept finding
/knowledge add --name "research-papers" --path ./research --index-type Best --include "**/*.pdf" --include "**/*.md" --include "**/*.txt"
```

### General Steps:
1. **Enable**: `kiro-cli settings chat.enableKnowledge true`
2. **Choose index type**: `Fast` for exact searches, `Best` for concept searches
3. **Use patterns**: Include relevant file types, exclude build artifacts
4. **Manage**: Use `/knowledge show` to monitor, `/knowledge update` to refresh

---

## Cloud Storage Limitations

**User**: Could I extend the location of where I save my files to directly save them on my Google drive?

**Assistant**: Based on the documentation, the knowledge feature only supports local file paths that start with `file://`. There's no mention of direct Google Drive integration.

### Current Limitations

**Local Files Only**: The knowledge base requires local file paths - it cannot directly access cloud storage like Google Drive.

**File Path Format**: All paths must be local filesystem paths (e.g., `/path/to/files` or `./docs`).

### Workarounds

**Google Drive Desktop**: If you have Google Drive Desktop installed, you could add files from your local Google Drive sync folder:
```bash
/knowledge add --name "gdrive-docs" --path ~/GoogleDrive/MyProject/docs --index-type Best
```

**Manual Sync**: Download files from Google Drive to a local folder, then add that folder to your knowledge base.

**Local Copies**: Keep local copies of important Google Drive files specifically for the knowledge base.

The knowledge feature is designed to work with local filesystem access only. Direct cloud storage integration is not available in the current implementation.

---

*Conversation saved on Sunday, January 11, 2026*
