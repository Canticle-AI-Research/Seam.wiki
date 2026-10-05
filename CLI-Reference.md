# CLI reference

Source review: `fe528a5375f5a189c6d5338e66345e2a526b3f71`. Examples are source-checked operator instructions, not a fresh runtime/deployment test or a new license grant.

Use `seam --help` and the named command's `--help` from your installed version.
These command groups exist in the audited source; product release qualification
is tracked separately. The global database option precedes the command.
Existing `stats` examples are not a verified diagnostic for this revision;
the source registers the name but has no dispatch handler. Use the supported
inspection commands below and keep the actual output/error.

| Command | Operator purpose | Effect |
| --- | --- | --- |
| `doctor` | Check dependencies and bounded runtime health | Smoke activity; not full durable/service verification |
| `remember TEXT` | Store a fact | Writes memory |
| `ingest FILE --persist` | Ingest authorized source text | Writes stored memory/index state |
| `memory search QUERY` | Find compact results | Current memory inspection |
| `memory get IDS` | Inspect selected results | Can disclose stored content; use real local IDs |
| `retrieve QUERY --mode mix --trace` | Inspect retrieval and reasons | May expose local operator evidence |
| `context QUERY --view prompt` | Assemble agent context | Derived context; inspect the actual output limits |
| `knowledge search QUERY` | Inspect graph-backed memory | Operator inspection; supports history/time options |
| `index` | Synchronize vectors for persisted memory | Changes derived index state |
| `reindex` | Rebuild selected index state | Maintenance write; diagnose/back up first |
| `shell` | Interactive memory shell | Commands inside may write or call providers |
| `dashboard` | Terminal operator UI | Operator actions may mutate runtime state |
| `serve` | Local REST server | Starts a service with its configured guard |
| `webui --no-open` | Serve the browser interface | Starts a service; prototype qualification limits apply |
| `mcp stdio` | Standard MCP bridge | Allows the connected agent's exposed operations |
| `benchmark` | Run/inspect benchmark evidence | Runs may write artifacts or invoke paid providers |

Example inspection:

```bash
seam --db my-memory.db memory search "release decision" --budget 5
seam --db my-memory.db retrieve "release decision" --mode mix --budget 5 --trace
seam --db my-memory.db context "release decision" --retrieval-mode mix --view prompt
```

Command availability does not establish a public format license or grant access
to proprietary internals. Detailed format/compiler/surface interfaces belong
in [MVP documentation](https://github.com/Canticle-AI-Research/Seam/wiki/MVP-and-Vault-Access). The public HTTP API has its own bounded contract
and does not return the local CLI's internal record shapes.

Use [troubleshooting](https://github.com/Canticle-AI-Research/Seam/wiki/Troubleshooting) for exact failures and
[evidence](https://github.com/Canticle-AI-Research/Seam/wiki/GlassBox-and-Evidence) before relying on benchmark output.

[Wiki home](https://github.com/Canticle-AI-Research/Seam/wiki/User-Guide)
