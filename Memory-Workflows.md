# Memory workflows

Source review: `fe528a5375f5a189c6d5338e66345e2a526b3f71`. Examples are source-checked operator instructions, not a fresh runtime/deployment test or a new license grant.

Use a known database and match the scope of the write you are inspecting.
Memory ingestion is a write; retrieval can create derived state in some API
paths. See [API](https://github.com/Canticle-AI-Research/Seam/wiki/Public-HTTP-API) and [data](https://github.com/Canticle-AI-Research/Seam/wiki/Data-and-Recovery) for those boundaries.

## Remember and ingest

```bash
seam --db my-memory.db remember "The project review happens on Friday."
seam --db my-memory.db ingest project-notes.txt --persist --ns my-project --scope project
```

The input file must exist and be authorized for storage. Never ingest secret
configuration, credential files, provider sessions, or unrelated private data.
Text extraction is not a promise that every fact or relationship will be
recognized. Compare returned memories to the original source.
The `remember` example uses that command's defaults. The file example explicitly
uses `my-project` and scope `project`; a project-filtered search refers to that
ingested file, rather than promising to find the default `remember` result.

## Search, inspect, and retrieve

```bash
seam --db my-memory.db memory search "review" --scope project --budget 5
seam --db my-memory.db retrieve "review" --mode mix --budget 5 --scope project --trace
seam --db my-memory.db context "When is the review?" --scope project --retrieval-mode mix --view prompt
```

Use actual identifiers returned by your own search when inspecting a specific
record. Example identifiers from another installation are not portable handles.
These local CLI examples filter by scope, not authenticated tenant identity.
The search/context paths do not expose a namespace selector in this parser;
use their returned sources to confirm the intended file and partition.

The CLI offers `vector`, `graph`, `hybrid`, and `mix` retrieval modes. Choose a
mode for a named task and inspect its sources. A populated index, a larger
context, or a different ranking mode does not prove an answer is correct.

## Current and historical views

Current retrieval excludes retired or ineligible evidence. Explicit history
views can expose retained historical material with its lifecycle state. A
historical fact must not silently become a current assertion.

```bash
seam --db my-memory.db knowledge search "review" --history
seam --db my-memory.db knowledge search "review" --at 2026-09-01T00:00:00Z
```

The time horizon is validity-aware; complete reconstruction of every past
canonical payload is not established. Use the limits documented for the exact installed version.

## Corrections and deletion

Use the documented interface for the installation and an exact caller-owned
handle. Do not edit the database directly or assume deleting a displayed row
removes every retained backup or artifact. The public API provides additive
correction and deletion routes in principal mode; see [API](https://github.com/Canticle-AI-Research/Seam/wiki/Public-HTTP-API).

## Empty or surprising results

First verify the database, source ingestion result, scope, lifecycle state,
selected provider, and index/model compatibility. Keep the original source and
error. Avoid a blind reingest or index rebuild before identifying which path
failed. See [troubleshooting](https://github.com/Canticle-AI-Research/Seam/wiki/Troubleshooting).

[Wiki home](https://github.com/Canticle-AI-Research/Seam/wiki/User-Guide)
