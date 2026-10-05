# First memory

Source review: `fe528a5375f5a189c6d5338e66345e2a526b3f71`. Examples are source-checked operator instructions, not a fresh runtime/deployment test or a new license grant.

Use this after [installation](https://github.com/Canticle-AI-Research/Seam/wiki/Installation). These commands write a test fact.
Choose a new test database path; do not point the exercise at production data.
Replace the example identifier with a unique value you have not stored before.

```bash
seam doctor
seam --db wiki-smoke-new.db remember "Wiki smoke 20261003-unique-42: the review color is teal."
seam --db wiki-smoke-new.db memory search "Wiki smoke 20261003-unique-42"
```

In Windows, replace `seam` with `.\.venv\Scripts\seam.exe` if it is not on PATH.
On POSIX, use `./.venv/bin/seam` when the virtual environment is not activated.

Close the terminal, reopen the same environment, and use the same database path:
If you used a relative filename, return to the original working directory or
replace it with the absolute path of that same database. The same filename in
a different directory identifies a different store.

```bash
seam --db wiki-smoke-new.db memory search "Wiki smoke 20261003-unique-42"
seam --db wiki-smoke-new.db context "What is the review color for Wiki smoke 20261003-unique-42?" --retrieval-mode mix --view prompt
```

Success means the exact newly authored fact survives a separate process and
appears in the returned context. Finding an older matching fact is not evidence
that this write persisted. A doctor PASS alone is not a durable write/read test.

## Ingest a safe document

Choose a text file you own that contains no credentials, private sessions, or
customer information you have not authorized the product to store.

```bash
seam --db wiki-smoke-new.db ingest notes.txt --persist
seam --db wiki-smoke-new.db memory search "a distinctive phrase in notes"
seam --db wiki-smoke-new.db retrieve "a distinctive phrase in notes" --mode mix --budget 5 --trace
```

The default scope for this ingest path is `thread`. A failed search can be a
scope/database/source mismatch; it is not automatically an extraction failure.
Use [memory workflows](https://github.com/Canticle-AI-Research/Seam/wiki/Memory-Workflows) and [troubleshooting](https://github.com/Canticle-AI-Research/Seam/wiki/Troubleshooting).

Keep the smoke database separate until you decide how to retain or remove it.
This guide performs no automatic cleanup of databases or existing records.

[Wiki home](https://github.com/Canticle-AI-Research/Seam/wiki/User-Guide)
