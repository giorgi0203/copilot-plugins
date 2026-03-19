# My Plugin

Code review plugin that connects AI agents to code quality analysis, providing security scanning, best practice checking, and actionable review feedback.

## What it does

My Plugin grounds AI assistance in code review best practices by providing:

- Structured code review workflows
- Security vulnerability detection
- Performance issue identification
- Best practice enforcement

## Skills

### `code-reviewer`

Activated when a user asks for a code review, wants to check for bugs, or needs feedback on code quality. Provides a structured review process covering correctness, security, performance, and style.

## Agent

### `code-reviewer`

A dedicated code review agent with read-only tools that analyzes code for bugs, security issues, and quality improvements. Uses search and problem detection tools alongside the MCP server.

## MCP Server

Includes an MCP server configuration (`.mcp.json`) that provides additional tooling for code analysis.

## Getting Started

### Install from marketplace

1. Open VS Code
2. Open the Extensions view (`Ctrl+Shift+X`)
3. Search for `@agentPlugins`
4. Find and install this plugin

### Install from source

1. Run `Chat: Install Plugin From Source` from the Command Palette
2. Enter the Git repository URL

### Use locally

Add to your VS Code settings:

```json
"chat.pluginLocations": {
    "/path/to/copilot-plugins/plugins/my-plugin": true
}
```

## Prerequisites

- VS Code 1.99+
- GitHub Copilot extension
- `chat.plugins.enabled` set to `true`
