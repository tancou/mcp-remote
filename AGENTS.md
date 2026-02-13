# AGENTS.md - mcp-remote Development Guide

This document provides a comprehensive guide for developers working on `mcp-remote`. It covers the project architecture, OAuth flow, CLI configuration, and development practices.

## Project Overview

`mcp-remote` is a proxy that allows MCP (Model Context Protocol) clients that only support local (stdio) transports to connect to remote MCP servers that use HTTP/SSE transports with OAuth authentication.

It acts as a bridge, handling the complex OAuth 2.0 flows and token management, while presenting a standard stdio interface to the MCP client (like Claude Desktop, Cursor, or Windsurf).

## Architecture

The project is built with TypeScript and follows a modular structure.

### Entry Points

- **`src/proxy.ts`**: The main entry point for the `mcp-remote` command. It sets up the stdio-to-HTTP/SSE proxy and manages the MCP session.
- **`src/client.ts`**: The entry point for `mcp-remote-client`, a standalone tool for testing remote connections and authentication flows outside of an MCP client.

### Source Structure (`src/lib/`)

- **`node-oauth-client-provider.ts`**: Implementation of the OAuth 2.0 client, handling dynamic client registration, authorization code exchange, and token refreshing.
- **`coordination.ts`**: Manages the authentication flow coordination using an `EventEmitter` pattern. It handles the lifecycle of an authentication request.
- **`mcp-auth-config.ts`**: Handles persistent storage of OAuth credentials and session information in the user's home directory.
- **`authorization-server-metadata.ts`**: Utilities for discovering and parsing OAuth authorization server metadata.
- **`protected-resource-metadata.ts`**: Utilities for discovering MCP protected resource metadata.
- **`types.ts`**: Centralized TypeScript interfaces and types.
- **`utils.ts`**: Core utility functions for logging, hashing, and network operations.

## OAuth Flow

`mcp-remote` implements the MCP Authorization specification. The flow typically involves:

1.  **Discovery**: `mcp-remote` fetches metadata from the remote server to identify the authorization server and protected resource details.
2.  **Dynamic Registration**: If required, it registers itself as a client with the authorization server.
3.  **Authorization**: It opens a local HTTP server to receive the OAuth callback and directs the user to the authorization URL in their browser.
4.  **Token Exchange**: After the user authorizes, it exchanges the authorization code for access and refresh tokens.
5.  **Session Management**: Tokens are stored securely and refreshed automatically as needed.

### Flow Diagram

```mermaid
sequenceDiagram
    participant Client as MCP Client (Stdio)
    participant Proxy as mcp-remote
    participant Server as Remote MCP Server (SSE/HTTP)
    participant Auth as Auth Server (OAuth)

    Client->>Proxy: Initialize
    Proxy->>Server: Discover Metadata
    Server-->>Proxy: Metadata (Auth URL, etc.)
    Proxy->>Proxy: Start Local Callback Server
    Proxy->>Client: Log Auth URL (User opens in browser)
    User->>Auth: Authorize Application
    Auth->>Proxy: Redirect to Callback (Code)
    Proxy->>Auth: Exchange Code for Tokens
    Auth-->>Proxy: Access & Refresh Tokens
    Proxy->>Proxy: Store Tokens
    Proxy->>Server: Establish MCP Session (with Bearer Token)
    Server-->>Proxy: Session Established
    Proxy-->>Client: Ready
```

## CLI Flags

| Flag                             | Description                                                                 | Default                |
| -------------------------------- | --------------------------------------------------------------------------- | ---------------------- |
| `serverUrl`                      | (Positional) The URL of the remote MCP server.                              | Required               |
| `port`                           | (Positional) The port for the local OAuth callback server.                  | `3334` (or random)     |
| `--host`                         | The host to bind the local callback server to.                              | `localhost`            |
| `--callback-url`                 | Explicit callback URL to use (useful for reverse proxies).                  | Derived from host/port |
| `--listen-host`                  | The host to listen on for the callback server (useful for reverse proxies). | Same as `--host`       |
| `--resource`                     | Resource identifier to isolate OAuth sessions.                              | None                   |
| `--header`                       | Custom headers to include in requests (e.g., `Name: Value`).                | None                   |
| `--transport`                    | Transport strategy (`http-first`, `sse-first`, `http-only`, `sse-only`).    | `http-first`           |
| `--allow-http`                   | Allow non-HTTPS connections (use with caution).                             | `false`                |
| `--debug`                        | Enable verbose debugging logs.                                              | `false`                |
| `--silent`                       | Suppress all non-debug log output.                                          | `false`                |
| `--ignore-tool`                  | Pattern of tools to ignore (supports wildcards).                            | None                   |
| `--auth-timeout`                 | Timeout for the OAuth callback in seconds.                                  | `30`                   |
| `--enable-proxy`                 | Enable outbound HTTP(S) proxy support.                                      | `false`                |
| `--static-oauth-client-metadata` | Static OAuth client metadata (JSON or @file).                               | None                   |
| `--static-oauth-client-info`     | Static OAuth client information (JSON or @file).                            | None                   |

## Reverse Proxy Usage

When running `mcp-remote` in an environment where the local callback server is not directly accessible (e.g., inside a container or behind a firewall), you can use a reverse proxy (like ngrok or Cloudflare Tunnel).

### Configuration

1.  **Set the Callback URL**: Use `--callback-url` to specify the public URL that the OAuth server should redirect to.
2.  **Set the Listen Host**: Use `--listen-host` to specify which interface the local server should bind to (e.g., `0.0.0.0` for containers).

### Example (ngrok)

```bash
# Start ngrok tunnel to port 3334
ngrok http 3334

# Run mcp-remote with the ngrok URL
npx mcp-remote https://remote.server/sse --callback-url https://your-subdomain.ngrok-free.app/callback --listen-host 0.0.0.0
```

## Code Style Conventions

- **Formatting**: Prettier is used with a 140-character line width, single quotes, and no semicolons. Run `pnpm lint-fix` to format.
- **Types**: Strict TypeScript is required. Use interfaces for public APIs and types for internal data structures.
- **Imports**: Use ES modules. When importing from local files, include the `.js` extension (required for ESM compatibility).
- **Error Handling**: Use the `EventEmitter` pattern in `coordination.ts` for managing the asynchronous auth flow.
- **Naming**:
  - Files: `kebab-case.ts`
  - Variables/Functions: `camelCase`
  - Classes/Interfaces: `PascalCase`
- **Documentation**: Use JSDoc for exported functions and classes.

## Credential Storage

Credentials and session data are stored in `~/.mcp-auth/` (or the directory specified by `MCP_REMOTE_CONFIG_DIR`).

- **File Naming**: Files are named based on a hash of the server URL and resource identifier.
- **Security**: File permissions are restricted (e.g., `600`) to protect sensitive OAuth tokens.
- **Structure**:
  - `{hash}.json`: OAuth client information and tokens.
  - `{hash}_debug.log`: Debug logs (if `--debug` is enabled).

## Debugging and Troubleshooting

### Enabling Debug Logs

Use the `--debug` flag to generate detailed logs in the config directory. These logs include timestamps and detailed traces of the OAuth flow and MCP session.

### Common Issues

- **Authentication Failures**: Often caused by stale tokens or incorrect callback URLs. Try clearing the `~/.mcp-auth/` directory.
- **Connection Timeouts**: Check your network settings and ensure the remote server is reachable.
- **Port Conflicts**: If the default port `3334` is in use, `mcp-remote` will try to find a random port unless a specific port is provided.

### Useful Commands

- **Clear Config**: `rm -rf ~/.mcp-auth`
- **Test Connection**: `npx mcp-remote-client https://remote.server/sse`
- **Check Logs**: `tail -f ~/.mcp-auth/*.log`
