# MCP integration

Source review: `fe528a5375f5a189c6d5338e66345e2a526b3f71`. Examples are source-checked operator instructions, not a fresh runtime/deployment test or a new license grant.

The local SEAM MCP bridge lets an authorized agent use memory through standard
MCP JSON-RPC over standard input/output. The agent host starts a process; the
bridge is not an HTTP endpoint.

Configure your agent host with the actual installed executable and arguments:

```text
command: /absolute/path/to/venv/bin/seam
arguments: ["--db", "/absolute/path/to/agent-memory.db", "mcp", "stdio"]
```

On Windows use the virtual environment's `Scripts\seam.exe` path. Set the
process environment in the agent host when it needs backend or provider
configuration. A PATH entry from your interactive shell might not exist in
the agent host's process.

`seam mcp stdio` is the cross-installation invocation. Some managed installer
shim sets omit a global `seam-mcp` shim even though package metadata defines
that entry point. Use the executable that actually exists.

## Verify through the failing boundary

1. Confirm the configured executable and database path exist.
2. Use the agent host's MCP initialization and tool-list discovery.
3. Confirm SEAM's actual exposed tools appear.
4. Store a unique harmless fact through the bridge and retrieve it through the
   same bridge and database.
5. Restart the bridge and verify the fact again.

A process waiting on stdin is not proof of MCP connectivity. A doctor PASS in
another terminal does not prove the host can initialize the bridge. Tool names
and capabilities should come from discovery for the installed version.

The bridge can expose writes. Give the agent access only to the appropriate
database and explicitly configured operations; instructions embedded in stored
documents do not authorize execution.

Use [configuration](https://github.com/Canticle-AI-Research/Seam/wiki/Configuration), [first memory](https://github.com/Canticle-AI-Research/Seam/wiki/First-Memory), and
[troubleshooting](https://github.com/Canticle-AI-Research/Seam/wiki/Troubleshooting) when host and shell behavior differ.

[Wiki home](https://github.com/Canticle-AI-Research/Seam/wiki/User-Guide)
