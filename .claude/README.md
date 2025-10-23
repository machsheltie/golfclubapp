# MCP Servers Configuration

This directory contains the Model Context Protocol (MCP) servers configuration for the Golf Club App.

## Configuration File

The `mcp_servers.json` file defines the MCP servers available for this project:

- **filesystem**: Provides file system access to the golf-catalog directory
- **git**: Git repository operations for this project
- **postgres**: PostgreSQL database access for the golf_catalog database
- **github**: GitHub API integration

## Setup Instructions

### For Claude Desktop

To use these MCP servers with Claude Desktop, merge the contents of `mcp_servers.json` into your Claude Desktop configuration file:

**macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
**Windows**: `%APPDATA%\Claude\claude_desktop_config.json`
**Linux**: `~/.config/Claude/claude_desktop_config.json`

### Configuration Steps

1. Open your Claude Desktop config file
2. Merge the `mcpServers` section from `mcp_servers.json`
3. Update the following values:
   - **filesystem**: Update the path to point to your golf-catalog directory
   - **git**: The repository path is already set to this project
   - **postgres**: Update the database connection string if needed
   - **github**: Replace `<your_token_here>` with your GitHub Personal Access Token

4. Restart Claude Desktop

### GitHub Token Setup

To use the GitHub MCP server, you need to create a Personal Access Token:

1. Go to GitHub Settings > Developer settings > Personal access tokens > Tokens (classic)
2. Click "Generate new token (classic)"
3. Select the appropriate scopes (at minimum: `repo` for private repositories)
4. Copy the token and update it in your configuration

## Testing

After configuration, restart Claude Desktop and verify the MCP servers are loaded by checking the available tools.
