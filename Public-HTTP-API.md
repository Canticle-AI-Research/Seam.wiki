# Public HTTP API

Source review: `fe528a5375f5a189c6d5338e66345e2a526b3f71`. Examples are source-checked operator instructions, not a fresh runtime/deployment test or a new license grant.

SEAM API is the owner-selected service name. The `/v1` interface below exists
in source; this wiki does not assert that a compatible hosted deployment or
paid account is available. Obtain the correct service URL and credentials from
the operator. Installing `seam-client` does not create a hosted account.

## Public contract

| Route | Purpose |
| --- | --- |
| `GET /v1/health`, `HEAD /v1/health` | Bounded readiness, including degraded status |
| `POST /v1/memories` | Remember caller text |
| `POST /v1/memories/recall` | Recall memories in the caller's partition |
| `POST /v1/context` | Assemble bounded text context |
| `POST /v1/memories/correct` | Correct a caller-owned opaque handle in principal mode |
| `POST /v1/memories/delete` | Delete a caller-owned opaque handle in principal mode |
| `POST /v1/agent/turns/begin` | Start an agent turn |
| `POST /v1/agent/turns/actions` | Record bounded action attempts |
| `POST /v1/agent/turns/complete` | Finish with a memory-admission decision |
| `POST /v1/agent/turns/fail` | Reject the turn without admitting memory |

Stateful requests use `Authorization: Bearer <operator-issued-token>`. Health
is unauthenticated and rate-limited. A shared token alone is not multi-tenant
identity. Principal mode derives the user boundary server-side and disables
legacy private data routes. Use verified principal isolation before offering
the service to different users.

## Example memory request body

```json
{
  "text": "The project review happens on Friday.",
  "namespace": "my-agent",
  "scope": "thread",
  "workspace": "my-workspace",
  "project": "my-project",
  "session_id": "review-session",
  "agent_id": "review-agent"
}
```

Keep the same partition fields when recalling the fact. Recall uses `query`
and `limit` instead of `text`; `view` defaults to `current`. Context also accepts
`max_chars`. Valid scopes are `ephemeral`, `global`, `org`, `project`, `thread`,
and `user`.

Responses contain user-facing text, timestamps, scores, and opaque identifiers.
Treat identifiers as issued handles; do not parse, synthesize, or transfer them
between principals/partitions. They are not MIRL record IDs. The public contract
does not expose proprietary schema/compiler/graph/surface internals.

In principal mode, recall/context can register derived handles in storage;
they are not necessarily storage-read-only operations even though they leave
canonical memory content unchanged.

## Local development server

In an authorized installation with the `server` extra:

```bash
seam serve --host 127.0.0.1 --port 8765
```

Keep the development listener local. Configure authentication and verified
isolation before external access; do not assume local success qualifies a
public-facing service.

## Errors

An authentication failure, permission failure, content-free `404`, lifecycle
`409`, rate-limit response, and readiness `503` have different causes. Preserve
the status and sanitized response; do not retry writes blindly when the first
request may already have succeeded. Cross-principal handles must fail without
revealing another caller's data. See [troubleshooting](https://github.com/Canticle-AI-Research/Seam/wiki/Troubleshooting).

[Wiki home](https://github.com/Canticle-AI-Research/Seam/wiki/User-Guide)
