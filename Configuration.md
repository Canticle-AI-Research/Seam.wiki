# Configuration

Source review: `fe528a5375f5a189c6d5338e66345e2a526b3f71`. Examples are source-checked operator instructions, not a fresh runtime/deployment test or a new license grant.

Keep configuration specific to the installation, process, and database you are
using. An exported variable in one terminal is not configuration for a server
launched elsewhere.

## Database selection

Place the global `--db` argument before the command:

```bash
seam --db /path/to/my-memory.db memory search "project decision"
```

The runtime also accepts `SEAM_DB_PATH`. Platform installer state locations are:

| Platform | Managed state database |
| --- | --- |
| Windows | `%LOCALAPPDATA%\SEAM\state\seam.db` |
| macOS | `~/Library/Application Support/SEAM/state/seam.db` |
| Linux / WSL2 | `~/.local/share/seam/state/seam.db` |

An ordinary virtual-environment source install does not promise the global
installer's directories or shims. Check the effective path before diagnosing
missing memory.

## Credentials

Provider keys, service credentials, PostgreSQL passwords, and API tokens belong
in the operator's private environment or secret store. Do not commit them,
ingest them as memory, paste them into reports, or enter them in the prototype
WebUI settings panel.

The TUI may read `~/.config/seam/seam.env`. The server and WebUI do not load that
file automatically. Export their configuration into the process launch
environment. Only source a file that you own and have reviewed as shell-safe;
sourcing runs shell commands, not merely a generic dotenv parser.

Before initializing a config file, check whether it already exists. Merge or
back up an existing file explicitly. Never use an unconditional `cp` or
`Copy-Item` as a troubleshooting recipe over operator configuration.

## Optional resources

`SEAM_PGVECTOR_DSN` selects an external PostgreSQL connection path. Its driver
requires the `pgvector` extra. The chosen host port must match the actual Docker
mapping. See [backends](https://github.com/Canticle-AI-Research/Seam/wiki/Vector-Backends).

Default deterministic embeddings require no provider credential. Optional
neural embeddings, rerankers, hosted providers, and model workers have separate
resource and artifact requirements. Record the actual model/version when
evaluating them; changing embeddings can invalidate a previously built index.

`SEAM_API_TOKEN` is a bearer guard for protected API endpoints. A shared token
is a trusted deployment gate, not sufficient user/tenant identity. See
[public API](https://github.com/Canticle-AI-Research/Seam/wiki/Public-HTTP-API).

[Wiki home](https://github.com/Canticle-AI-Research/Seam/wiki/User-Guide)
