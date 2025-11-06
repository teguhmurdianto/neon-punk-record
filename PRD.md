# Product Requirements Document (PRD)
# Neon Punk Record MCP Server

**Version**: 1.0  
**Last Updated**: November 6, 2025  
**Status**: Planning Phase

---

## 1. Executive Summary

Neon Punk Record is an MCP (Model Context Protocol) server that provides persistent memory capabilities for AI assistants. It enables AI to store and retrieve contextual information across sessions using PostgreSQL with full-text search capabilities.

---

## 2. Problem Statement

Current AI interactions are stateless - each conversation starts from scratch. While some AI tools offer conversation history, they lack:
- Cross-session context retrieval
- Workspace-based memory isolation
- Semantic search across stored memories
- Structured knowledge organization

---

## 3. Goals & Objectives

### Primary Goals
1. Enable AI assistants to remember context across conversations
2. Provide workspace-based memory organization
3. Offer flexible search capabilities (workspace, context, full-text)
4. Maintain zero external API costs (PostgreSQL built-in features only)

### Success Metrics
- AI can retrieve relevant memories with >80% accuracy
- Sub-second search response time
- Support for 10,000+ memories per workspace
- Zero-configuration setup with connection string only

---

## 4. Target Users

- **AI Tool Users**: Developers using Claude, Cursor, Windsurf, or other MCP-compatible tools
- **Project Teams**: Need persistent context across multiple sessions
- **Knowledge Workers**: Building AI-assisted workflows with memory requirements

---

## 5. Technical Requirements

### 5.1 Database Schema

#### Workspaces Table
```sql
CREATE TABLE workspaces (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT UNIQUE NOT NULL,
  description TEXT,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);
```

#### Memories Table
```sql
CREATE TABLE memories (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  workspace_id UUID REFERENCES workspaces(id) ON DELETE CASCADE,
  context TEXT NOT NULL,
  content TEXT NOT NULL,
  search_vector tsvector GENERATED ALWAYS AS (
    to_tsvector('english', coalesce(context,'') || ' ' || coalesce(content,''))
  ) STORED,
  metadata JSONB DEFAULT '{}',
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);
```

#### Indexes
```sql
CREATE INDEX idx_memories_search ON memories USING GIN(search_vector);
CREATE INDEX idx_memories_workspace ON memories(workspace_id);
CREATE INDEX idx_memories_context ON memories(context);
CREATE INDEX idx_workspace_name ON workspaces(name);
```

### 5.2 MCP Tools

#### Tool 1: `save_memory`
**Purpose**: Store a new memory in a workspace

**Parameters**:
```typescript
{
  workspace: string;      // Workspace name (creates if not exists)
  context: string;        // Context/category for the memory
  content: string;        // Actual memory content
  metadata?: object;      // Optional metadata (tags, references, etc.)
}
```

**Returns**:
```typescript
{
  id: string;
  workspace: string;
  context: string;
  created_at: string;
}
```

#### Tool 2: `search_all`
**Purpose**: Full-text search across all workspaces

**Parameters**:
```typescript
{
  query: string;          // Search query
  limit?: number;         // Max results (default: 10)
}
```

**Returns**:
```typescript
{
  results: Array<{
    id: string;
    workspace: string;
    context: string;
    content: string;
    relevance: number;
    created_at: string;
  }>;
}
```

#### Tool 3: `search_by_workspace`
**Purpose**: Search within a specific workspace

**Parameters**:
```typescript
{
  workspace: string;      // Workspace name
  query?: string;         // Optional search query
  limit?: number;         // Max results (default: 10)
}
```

**Returns**: Same as `search_all`

#### Tool 4: `search_by_context`
**Purpose**: Search by context tag across all workspaces

**Parameters**:
```typescript
{
  context: string;        // Context to match
  workspace?: string;     // Optional workspace filter
  limit?: number;         // Max results (default: 10)
}
```

**Returns**: Same as `search_all`

#### Tool 5: `list_workspaces`
**Purpose**: Get all available workspaces

**Parameters**: None

**Returns**:
```typescript
{
  workspaces: Array<{
    name: string;
    description: string;
    memory_count: number;
    created_at: string;
  }>;
}
```

#### Tool 6: `delete_memory`
**Purpose**: Remove a specific memory

**Parameters**:
```typescript
{
  id: string;             // Memory ID
}
```

**Returns**:
```typescript
{
  success: boolean;
  id: string;
}
```

### 5.3 Package Structure

```
neon-punk-record/
├── src/
│   ├── index.ts              # MCP server entry point
│   ├── server.ts             # MCP protocol implementation
│   ├── db/
│   │   ├── client.ts         # PostgreSQL connection
│   │   ├── schema.ts         # Schema initialization
│   │   └── migrations.ts     # Database migrations
│   ├── tools/
│   │   ├── save-memory.ts
│   │   ├── search-all.ts
│   │   ├── search-by-workspace.ts
│   │   ├── search-by-context.ts
│   │   ├── list-workspaces.ts
│   │   └── delete-memory.ts
│   ├── types.ts              # TypeScript interfaces
│   └── utils/
│       ├── logger.ts
│       └── validator.ts
├── tests/
│   ├── tools/
│   └── integration/
├── package.json
├── tsconfig.json
├── .gitignore
└── README.md
```

### 5.4 Technology Stack

- **Language**: TypeScript
- **Runtime**: Node.js 18+
- **Database**: PostgreSQL 14+ (Neon recommended)
- **MCP SDK**: @modelcontextprotocol/sdk
- **Database Client**: pg (node-postgres)
- **Package Manager**: npm

---

## 6. Development Phases

### Phase 1: Foundation (Current)
- ✅ Project setup and documentation
- ⏳ Database schema implementation
- ⏳ Basic MCP server structure

### Phase 2: Core Features
- ⏳ Implement `save_memory` tool
- ⏳ Implement `search_all` tool
- ⏳ Implement `search_by_workspace` tool
- ⏳ Implement `search_by_context` tool

### Phase 3: Enhancement
- ⏳ Add `list_workspaces` tool
- ⏳ Add `delete_memory` tool
- ⏳ Error handling and validation
- ⏳ Logging and debugging

### Phase 4: Testing & Documentation
- ⏳ Unit tests
- ⏳ Integration tests
- ⏳ Usage examples
- ⏳ API documentation

### Phase 5: Release
- ⏳ NPM package publication
- ⏳ GitHub release
- ⏳ Usage guide and tutorials

---

## 7. Non-Goals (Out of Scope)

- Vector embeddings (future iteration)
- Multi-user authentication
- Web UI for memory management
- Real-time synchronization
- Memory expiration/TTL (can be added later)

---

## 8. Dependencies

```json
{
  "dependencies": {
    "@modelcontextprotocol/sdk": "^1.0.0",
    "pg": "^8.11.0",
    "zod": "^3.22.0"
  },
  "devDependencies": {
    "@types/node": "^20.0.0",
    "@types/pg": "^8.10.0",
    "typescript": "^5.3.0",
    "tsx": "^4.7.0",
    "vitest": "^1.0.0"
  }
}
```

---

## 9. Configuration

### Environment Variables
```bash
DATABASE_URL=postgresql://user:password@host:5432/dbname
LOG_LEVEL=info  # Optional: debug, info, warn, error
```

### MCP Configuration (claude_desktop_config.json)
```json
{
  "mcpServers": {
    "neon-punk-record": {
      "command": "npx",
      "args": [
        "neon-punk-record",
        "--connection",
        "postgresql://..."
      ]
    }
  }
}
```

---

## 10. Risk Assessment

| Risk | Impact | Mitigation |
|------|--------|------------|
| Database connection failures | High | Retry logic, connection pooling |
| Schema migration conflicts | Medium | Version control, migration system |
| Search performance degradation | Medium | Proper indexing, query optimization |
| Large memory content | Low | Content size limits, pagination |

---

## 11. Future Enhancements (v2.0+)

1. **Vector Search**: Add pgvector for semantic similarity
2. **Memory Expiration**: Auto-delete old memories
3. **Tagging System**: Multi-tag support for memories
4. **Memory Links**: Reference relationships between memories
5. **Backup/Export**: Export workspace memories to JSON
6. **Web Dashboard**: Visual interface for memory management

---

## 12. Acceptance Criteria

- [ ] MCP server starts successfully with valid connection string
- [ ] Can create and retrieve memories
- [ ] Full-text search returns relevant results
- [ ] Workspace isolation works correctly
- [ ] All MCP tools respond within 1 second
- [ ] Package installs via `npx` without errors
- [ ] Documentation is complete and accurate

---

**Approval**: Pending Development Start
