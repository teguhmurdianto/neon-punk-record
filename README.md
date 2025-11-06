# Neon Punk Record

> A Model Context Protocol (MCP) server inspired by "Punk Records" from One Piece manga - your AI's persistent memory system.

## 🎯 Project Vision

Neon Punk Record is an MCP server that provides AI assistants with persistent, searchable memory across conversations and workspaces. Just like Punk Records in One Piece store and retrieve information, this tool allows AI to remember context, decisions, and knowledge across sessions.

## 🧠 Core Concept

The system organizes memories using a hierarchical structure:
- **Workspace** (Rank 1): Unique project/domain identifier
- **Context**: Specific situation or topic within a workspace
- **Memory**: The actual content/knowledge to persist

## ✨ Key Features

- **Workspace-based Organization**: Isolate memories by project/domain
- **Contextual Search**: Find relevant memories based on context
- **PostgreSQL + Full-Text Search**: Leveraging PostgreSQL's built-in search capabilities
- **MCP Protocol**: Standard interface for AI tool integration
- **Granular Search**: Multiple search strategies (all, by-workspace, by-context)

## 🚀 Use Cases

1. **Cross-session Context**: AI remembers previous discussions within a project
2. **Knowledge Base**: Store project-specific decisions, patterns, and insights
3. **Multi-project Memory**: Separate memories for different workspaces
4. **Semantic Retrieval**: Find related information even with different wording

## 🏗️ Architecture

```
IDE/AI Tool (MCP Client)
    ↓
Neon Punk Record (MCP Server)
    ↓
Neon Database (PostgreSQL)
```

## 📦 Installation (Planned)

```bash
npx neon-punk-record --connection "postgresql://..."
```

## 🎭 Why "Punk Record"?

Inspired by the One Piece manga's Punk Records - a system that stores and shares knowledge across networked brains. Similarly, this tool creates a persistent knowledge layer for AI assistants.

## 📄 License

MIT

---

**Status**: 🚧 In Development

See [PRD.md](./PRD.md) for detailed product requirements and implementation plan.
