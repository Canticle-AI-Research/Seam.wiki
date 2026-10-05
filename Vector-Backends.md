# Vector backends

Source review: `fe528a5375f5a189c6d5338e66345e2a526b3f71`. Examples are source-checked operator instructions, not a fresh runtime/deployment test or a new license grant.

The default local vector index uses SQLite. PostgreSQL/pgvector and embedded
Chroma are optional acceleration choices. The canonical memory database remains
the authority; a populated vector store is not a separate source of truth.

## Local baseline

Use deterministic default embeddings for a provider-free setup. No PostgreSQL
container or provider key is required merely to start storing and retrieving
local memory. Verify with [first memory](https://github.com/Canticle-AI-Research/Seam/wiki/First-Memory).

## PostgreSQL/pgvector

Install the `pgvector` extra in the same environment as SEAM:

```bash
python -m pip install ".[pgvector]"
```

The audited Compose **service key is `pgvector`**. Its container name is
`seam-pgvector`; those names are not interchangeable in a Compose command.
From the checkout, with an already reviewed private env file:

```bash
docker compose --env-file /path/to/operator-owned.env up -d pgvector
docker compose --env-file /path/to/operator-owned.env ps pgvector
```

The file must supply the required PostgreSQL password. Do not overwrite an
existing environment file to initialize it. The source Compose mapping binds
to `127.0.0.1`, with default host port **55432** and container port 5432.
`SEAM_PGVECTOR_PORT` can change the host port. Use the actual host port in the
private `SEAM_PGVECTOR_DSN` exported to the SEAM process.

Then run `seam doctor` in that same configured environment. Confirm the backend
connection result; overall doctor status does not replace connection evidence.

## Diagnose before rebuilding

Separate a missing `psycopg` package from container health, hostname/port,
authentication, database existence, extension/schema, and model/index
compatibility. Do not destroy a container or volume as a generic connection fix.

## Chroma

Chroma is not required for core doctor health. This source version keeps it out
of core and the convenience extra because its selected server line has a
documented security concern. The embedded adapter and server deployment have
different exposure. Verify current package/security information before opting
in; installing Chroma is not the answer to a missing core dependency.

Keep incompatible adapter/benchmark extras in separate environments. Creating a
directory only fixes a missing directory, not a corrupt, locked, incompatible,
or inaccessible index. See [troubleshooting](https://github.com/Canticle-AI-Research/Seam/wiki/Troubleshooting).

[Wiki home](https://github.com/Canticle-AI-Research/Seam/wiki/User-Guide)
