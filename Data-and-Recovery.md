# Data, upgrades, and recovery

Source review: `fe528a5375f5a189c6d5338e66345e2a526b3f71`. Examples are source-checked operator instructions, not a fresh runtime/deployment test or a new license grant.

The canonical memory store and its derived indexes have different roles.
Preserve the canonical store, source material, configuration, and provenance
needed to recover it. A regenerated index cannot reconstruct lost canonical
content.

## Backups

Use a supported consistent backup path. Copying only a live `.db` file can omit
committed WAL state. Quiesce the actual owners or use the supported database
backup facility; preserve the required sidecars and file permissions according
to the version's recovery contract. Do not publish backups as benchmark or
documentation artifacts.

Protect backups and retained history with the same access boundary as the live
data. A soft-deleted record can remain in historical views or backups. Soft
deletion is not physical erasure from every location.

## Upgrades

Keep the old environment and database recoverable. Record source version,
target version, database schema state, backup identity, and supported migration
path before upgrade. Earlier package names are not an automatic compatible
`pip install --upgrade` path.

The audited runtime has explicit registered database upgrades and rejects
unknown/newer states. Supported upgrades retain private backups and verify
integrity. Do not repair a refused state by changing version markers or running
ad hoc DDL.

## Restore

Restore is a deliberate replacement operation. Confirm the exact target and
backup, stop or exclude live owners through the supported workflow, validate
the backup, and retain a recovery point. An old journal or WAL must not be
attached to newly restored bytes. Verify integrity and a unique known fact
after restore before restarting dependent services.

This wiki deliberately does not invent a universal restore command across
versions. Use the reviewed recovery procedure for the exact installed artifact;
detailed recovery implementation is outside this public guide.

## Private information

User inputs, indexes, embeddings, graph exports, reports, PDFs, backup files,
and generated snapshots can contain private information. Review all export
paths. A documentation access gate does not retroactively remove data already
published in a repository or cached response.

[Wiki home](https://github.com/Canticle-AI-Research/Seam/wiki/User-Guide)
