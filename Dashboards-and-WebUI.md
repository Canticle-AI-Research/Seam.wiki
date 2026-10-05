# Dashboards and WebUI

Source review: `fe528a5375f5a189c6d5338e66345e2a526b3f71`. Examples are source-checked operator instructions, not a fresh runtime/deployment test or a new license grant.

The owner-defined Suite includes the TUI/CLI, graph dashboard, and benchmark
GlassBox. Those interfaces have separate acceptance conditions. A visible panel
or button is not evidence that its action reached the backend.

## Terminal dashboard

Install the `dash` extra, then:

```bash
seam --db my-memory.db dashboard
```

For a bounded render:

```bash
seam --db my-memory.db dashboard --snapshot --no-clear
```

The installed Textual dashboard is the supported local TUI input at this
revision. Other operator-authored TUI concepts are candidates, not an approved
replacement. In the inspected Textual app, `/` opens the command palette;
`Ctrl+P` is an alternative. Use commands listed by that installed interface
rather than assume a refresh command from a different dashboard version.

## Browser UI

With the `server` extra installed:

```bash
seam --db my-memory.db webui --host 127.0.0.1 --port 8765 --no-open
```

Open the local URL in your own browser. The current browser interface is a
prototype with simulated actions and browser-local state. Its settings save
or restart controls are not trusted runtime acknowledgements. Do not enter
provider credentials there.

## Graph and GlassBox inspection

Inspect sources, lifecycle state, contributing agents, and applicable time
views before treating a graph label as a fact. Missing relationships are not
permission to invent them. A historical node must retain its status.

A benchmark panel needs an actual versioned evidence bundle. Design-mock
scores, progress tables, or historical summaries cannot qualify a current
measurement. See [evidence](https://github.com/Canticle-AI-Research/Seam/wiki/GlassBox-and-Evidence) and [status](https://github.com/Canticle-AI-Research/Seam/wiki/Feature-Status).

Report the exact interface, source revision, database, action, returned error,
and observed backend effect. A useful acceptance check verifies a real action
and its persisted result, including failed and denied cases.

[Wiki home](https://github.com/Canticle-AI-Research/Seam/wiki/User-Guide)
