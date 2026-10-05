# Installation

Source review: `fe528a5375f5a189c6d5338e66345e2a526b3f71`. Examples are source-checked operator instructions, not a fresh runtime/deployment test or a new license grant.

This source revision declares the candidate package `seam-suite` 2.4.1rc1 and
Python 3.11 or newer. It is marked `Private :: Do Not Upload`. A general public
Suite installation from PyPI is not yet qualified. Do not substitute unrelated
PyPI package `seam`, or assume older `seam-runtime` and `seam-self-host` releases
are compatible upgrades.

The following source-development instructions are for an owner-authorized
checkout under its attached terms. A publicly readable repository is not a
general license grant. Keep an existing SEAM environment intact; use a new
directory and virtual environment for qualification or migration.

## Get an authorized source checkout

```bash
git clone https://github.com/Canticle-AI-Research/Seam.git Seam
cd Seam
git rev-parse HEAD
```

Record the revision and use the docs for that revision. These instructions do
not execute an installer fetched from an unreviewed URL.

## Linux, WSL2, and macOS

From the fresh checkout:

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install ".[dash]"
seam --help
seam doctor
```

If the OS lacks Python's `venv` support, install that prerequisite through the
OS's documented package procedure before retrying. Do not change an existing
system Python environment to work around the failure.

## Windows PowerShell

From the fresh checkout:

```powershell
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install ".[dash]"
.\.venv\Scripts\seam.exe --help
.\.venv\Scripts\seam.exe doctor
```

Using the virtual environment executables directly avoids changing PowerShell
execution policy merely to activate it. Verify that the selected Python is
3.11 or newer.

## Choose extras explicitly

| Extra | Purpose |
| --- | --- |
| `dash` | Textual terminal dashboard |
| `server` | REST server and served browser UI |
| `pgvector` | PostgreSQL driver for optional pgvector |
| `sbert` | Optional local neural embeddings |
| `rerank` | Optional reranker dependencies |
| `agent` | Reserved extra; MCP currently needs no additional package here |

For a checkout that needs both operator interfaces:

```bash
python -m pip install ".[dash,server]"
```

Do not install every benchmark/provider extra to troubleshoot basic local
memory. Those extras have separate compatibility and paid-run requirements.
Chroma is an explicit opt-in adapter, not a core dependency; consult the
version's security notes before choosing it.

## Existing platform installers

The repository also supplies Windows, macOS, and Linux installer scripts.
Their managed layout can create a user runtime, state directory, and PATH
shims. The default installer installs the dashboard extra; it does not promise
the server extra. Review its intended destinations before using it over an
existing managed installation.

The isolated environment above does not create the installer's global state
layout. Use [configuration](https://github.com/Canticle-AI-Research/Seam/wiki/Configuration) and an explicit test database
for the [first-memory verification](https://github.com/Canticle-AI-Research/Seam/wiki/First-Memory).

Installation success means the selected environment can run the documented
commands. It does not qualify hosted access or a future public release.

[Wiki home](https://github.com/Canticle-AI-Research/Seam/wiki/User-Guide)
