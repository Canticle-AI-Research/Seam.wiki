# Troubleshooting

Source review: `fe528a5375f5a189c6d5338e66345e2a526b3f71`. Examples are source-checked operator instructions, not a fresh runtime/deployment test or a new license grant.

Record the exact failing command, error/status, OS, Python version, SEAM
revision/version, environment, and selected database/backend. Redact credentials
and private content. Preserve the original failing artifacts before changing
state. Verify a fix through the operation that actually failed.

## `seam` is not found

Check the chosen virtual environment and executable. Use
`./.venv/bin/seam` on POSIX or `.\.venv\Scripts\seam.exe` on Windows. For a
managed installer, reopen the terminal and check its configured shim directory.
Do not install a similarly named PyPI project as a PATH repair.

## `ModuleNotFoundError: No module named 'textual'`

The TUI needs the `dash` extra in the environment used by the command:

```bash
python -m pip install ".[dash]"
python -m pip show textual
seam dashboard --snapshot --no-clear
```

Run from the authorized checkout and chosen environment. The final command
exercises dashboard rendering; `pip show` alone does not.

## `SEAM doctor: FAIL`

Inspect the specific failing fields. Core required dependencies at this revision
are **rich and tiktoken**. Chroma, psycopg, and sentence-transformers are optional
resource checks, not interchangeable core requirements.

Install the needed declared dependencies in the correct environment, then rerun
doctor. A compile smoke, exact reconstruction check, and dependency check do not
exercise every external integration or prove durable write/read persistence.

## API server or WebUI fails to start

Check the `server` extra, the exact exception, and whether the chosen port is
already occupied. The default platform installer supplies `dash`, not
necessarily `server`. Verify `seam serve --host 127.0.0.1 --port 8765` and the
readiness endpoint before diagnosing a browser-only symptom.

## Memory is missing after restart

Compare effective database paths before and after restart. Relative paths
depend on the working directory. Confirm ingestion persisted, the same
namespace/scope is searched, the source is eligible/current, and the selected
embedding/index configuration matches. Repeat the unique-fact exercise in a
new test database, not by overwriting the original store.

## Pgvector is configured but unreachable

First verify `psycopg` is installed via the `pgvector` extra. Then check Compose
service `pgvector`, actual host port, database and user, authentication, and
server/extension readiness. Preserve the sanitized error category. See
[backends](https://github.com/Canticle-AI-Research/Seam/wiki/Vector-Backends). Do not overwrite `.env`, delete volumes, or substitute
container name `seam-pgvector` for service name `pgvector` in Compose.

## Chroma path or index error

Separate package/version conflict, missing directory, permissions, filesystem
locking, corruption, and model/collection mismatch. Back up an existing index
before a reviewed rebuild. A successful `mkdir` is not evidence that the
index is valid or that the correct adapter is loaded.

## Benchmark hash mismatch

Preserve the original bundle and expected/actual hash, manifest, source
revision, environment, and verification output. Identify corruption,
incompatible format, or wrong artifact. A rerun creates a new measurement and
does not repair the old result. Keep a rerun as a separate artifact and never
silently replace evidence attached to a published claim.

## Provider HTTP `429`

Inspect the provider response, retry timing, quota, billing, model access, and
request rate before changing credentials. A 429 does not by itself imply an
invalid key. Rotate only for an independently identified credential problem.
After correcting the cause, verify through a bounded provider request with
the necessary spending authorization; `seam doctor` alone does not exercise
the failed paid path.

## API `401`/`403`/`404`/`409`/`503`

Check credentials and entitlement for denied requests; preserve content-free
cross-boundary failures. A 409 may indicate an already completed turn or a
conflicting create. A 503 health result can reflect readiness. Do not blindly
retry a write without checking whether the first request succeeded. API
contracts and deployment availability are separate; see [API](https://github.com/Canticle-AI-Research/Seam/wiki/Public-HTTP-API).

## SQLite locked, schema mismatch, or failed recovery

Stop competing processes before reviewed maintenance. Preserve the database,
its sidecars, and backups. Do not copy a live database or manually edit schema
version markers. Unsupported/newer schemas fail closed and require a supported
migration path. See [data and recovery](https://github.com/Canticle-AI-Research/Seam/wiki/Data-and-Recovery).

## MVP documentation denied

A successful login is insufficient. Private SDK and proprietary documentation
eligibility requires active MVP status AND an explicitly approved Vault grant.
Neither alone is sufficient. Check the operator's recorded entitlement decision,
expired/revoked access and service health.
Unknown permission or authorization failure must not reveal a restricted body.
See [MVP and Vault access](https://github.com/Canticle-AI-Research/Seam/wiki/MVP-and-Vault-Access).

[Wiki home](https://github.com/Canticle-AI-Research/Seam/wiki/User-Guide)
