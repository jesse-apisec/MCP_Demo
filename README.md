# Internal Tools Backend

Backend services and AI integrations for internal tooling.

## Overview

This repository contains configuration for various AI-powered tools using Model Context Protocol (MCP) servers. MCP enables Claude and other AI assistants to interact with external systems securely.

## MCP Server Configuration

### Active Integrations

| Integration | Purpose | Status |
|-------------|---------|--------|
| Filesystem | Document access for AI assistants | Active |
| Slack | Team communication automation | Active |
| PostgreSQL | Database queries via natural language | Active |
| GitHub | Repository management | Active |
| Memory | Session persistence | Active |

### Configuration Files

- `mcp.json` - Primary MCP server configurations
- `.mcp/config.json` - Project-specific integrations

## Setup

### Prerequisites

- Node.js 18+
- Python 3.9+
- Docker (optional, for containerized servers)

### Installation

```bash
# Install Node.js dependencies
npm install

# Install Python dependencies
pip install -r requirements.txt
```

### Running MCP Servers

```bash
# Start all services with Docker
docker-compose up -d

# Or run individual servers
npx @anthropic/mcp-server-filesystem /path/to/docs
```

## Environment Variables

Create a `.env` file with required credentials:

```
SLACK_BOT_TOKEN=xoxb-...
GITHUB_TOKEN=ghp_...
POSTGRES_CONNECTION_STRING=postgresql://...
API_KEY=...
```

**Note:** Never commit `.env` files to version control.

## Custom MCP Server

The `scripts/my-custom-mcp.py` contains a custom MCP server implementation for internal use. See script comments for usage.

## Security Notes

- All credentials should be stored in environment variables or secret managers
- Review MCP server permissions before deployment
- Audit which AI assistants have access to each MCP server

## Related Documentation

- [Model Context Protocol Specification](https://modelcontextprotocol.io/)
- [Anthropic MCP Servers](https://github.com/anthropics/mcp-servers)
- [MCP Server Registry](https://github.com/modelcontextprotocol/servers)

## Team

Maintained by the Platform Engineering team.
