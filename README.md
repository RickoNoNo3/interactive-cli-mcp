# interactive-cli-mcp-v2

A fork of Omar Hernandez's [interactive-cli](https://github.com/ohernandezdev/interactive-cli). See the [upstream README](https://github.com/ohernandezdev/interactive-cli#readme) for the tool reference and usage examples.

## Why this fork

OpenCode uses `spawn` for both quick commands and interactive sessions. Upstream's `spawn` waits the full `waitMs` even if the command has already finished. This fork treats `waitMs` as a maximum (default: 2000 ms), so quick commands return their output and exit code as soon as they finish.

If the process is still running at the deadline, `spawn` returns `timedOut: true`, the session ID, and the current screen. The process keeps running and can still be controlled through that session.

## OpenCode setup

Add this entry to `mcp.servers` in `opencode.jsonc`:

```jsonc
{
  "mcp": {
    "servers": {
      "interactive": {
        "type": "local",
        "command": ["npx", "-y", "interactive-cli-mcp-v2"]
      }
    }
  }
}
```

Other MCP clients can use `npx -y interactive-cli-mcp-v2` as the stdio command.
