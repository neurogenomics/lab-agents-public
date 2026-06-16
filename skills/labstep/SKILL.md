---
name: labstep
description: Interact with the Labstep electronic lab notebook via the lab-mcp client. Use when the user wants to create, read, or manage experiments, protocols, resources, inventory, or other Labstep entities.
trigger: labstep, experiment, protocol, inventory, reagent, experiment identifier, custom identifier
---

# Labstep Skill

All Labstep access goes through [`neurogenomics/lab-mcp`](https://github.com/neurogenomics/lab-mcp) — one canonical Python client. You consume it as a CLI for scripting, an MCP server for agent tool-calls, or a library from Python.

## Install

```bash
pip install "lab-mcp @ git+https://github.com/neurogenomics/lab-mcp.git"
```

Credentials resolve from any of (in order):

1. `LABSTEP_API_KEY` environment variable
2. `~/.config/lab-mcp/credentials.json` → `{"api_key": "lsp_..."}`
3. A project-local `.env` file

Verify with:

```bash
labstep-preflight
```

Exit code `0` and `"stage": "ready"` means you're good to go.

## CLI (preferred for agents doing read-only lookups)

Execute immediately — these are read-only.

```bash
# List ALL experiments (auto-paginates; no silent truncation)
labstep experiments

# Search
labstep experiments --search "lysis buffer"

# Cap results
labstep experiments -n 20

# Detail by custom identifier or numeric ID
labstep experiment EXP123
labstep experiment 12345

# Reagents attached to an experiment
labstep reagents EXP123

# Protocols / resources
labstep protocols --search "buffer prep"
labstep resources --search "antibody"

# Machine-readable output
labstep --json experiments
```

## MCP server (for agent tool-calling)

Register once:

```bash
claude mcp add labstep labstep-mcp
```

Or in an MCP JSON config (Claude Desktop, OpenCode, etc.):

```json
{ "mcpServers": { "labstep": { "command": "labstep-mcp" } } }
```

Exposed tools (≈ 23): session (`whoami`, workspaces), experiments (list / get / find-by-identifier / list-reagents / create / edit / complete / lock / comment / tag / attach-protocol / add-file / list-files), protocols (list / get / create / edit / new-version), resources (list / get).

## Python library

```python
from lab_mcp.labstep import LabstepClient

client = LabstepClient()
rows = client.list_experiments(search_query="lysis", count=None)  # all
detail = client.find_experiment_by_sk("EXP123")
```

## Custom identifiers

Labstep experiments can carry a human-readable custom identifier (e.g. **EXP123**), separate from the numeric internal ID. Set the prefix to whatever convention your lab uses.

- Always display the custom identifier when listing experiments.
- When the user references an experiment by its custom identifier, use `labstep experiment EXP123` or `client.find_experiment_by_sk("EXP123")` — don't try to look it up by numeric ID.
- Custom identifiers are usually the team's primary reference — use them in conversation.

## URL format

The canonical URL is `https://app.labstep.com/experiment-workflow/{experiment_id}`. The older `/experiment/{id}` form returns 404. `lab_mcp.labstep.bodies.experiment_url()` returns the right shape.

## Write operations

By default agents should confirm with the user before invoking write tools (`labstep_create_experiment`, `labstep_edit_experiment`, `labstep_add_experiment_comment`, `labstep_add_experiment_tag`, `labstep_attach_protocol`, `labstep_add_experiment_file`, protocol create/edit, etc.). Automated pipelines may opt into writes without interactive confirmation — make that policy explicit in your own configuration.

## When to execute immediately

Run the CLI / MCP tool immediately, without asking permission, when:

- The user asks about experiments, protocols, or lab inventory.
- The user references an experiment by its custom identifier.
- The user asks about a specific protocol by name.
- The user asks "what did I do today/this week in the lab".

**Never make up experiment names or IDs.** Always fetch real data.

## Why one shared client

Earlier iterations scattered Labstep access across several ad-hoc scripts, each with its own bugs (silent pagination truncation, disabled TLS verification, wrong URL format). A single, test-covered client that every entry point (CLI, MCP, library) shares removes that class of inconsistency.
