# gcloud MCP in the Agent Stack

> Guide written by **Chaitanya Dhamdhere** for [Agent Stack](https://github.com/chaitu0608/agent-stack).
> Upstream project: [googleapis/gcloud-mcp](https://github.com/googleapis/gcloud-mcp) by Google Cloud · License: Apache-2.0 (see LICENSE).

**Layer:** Hands — How agents act: code, issues, deploys, cloud resources, email and docs.

## What it is

MCP servers that let agents run gcloud commands (with deny lists for dangerous ones), plus observability and storage servers. Uses your local gcloud credentials.

## Its job in a swarm

The ops hands. Inspect projects, IAM, logs and resources by asking, with guardrails on destructive commands.

## Install

```bash
npx -y @google-cloud/gcloud-mcp init --agent=gemini-cli
```

## Quick start

```json
{
  "mcpServers": {
    "gcloud": { "command": "npx", "args": ["-y", "@google-cloud/gcloud-mcp"] }
  }
}
```

## Wiring it in, step by step

1. Install and authenticate gcloud.
2. Run the init command for your agent or add the server config.
3. Review and extend the command deny list.
4. Start with read-only questions (list, describe, logs).

## Works well with

- **Cloud Run MCP** — Lets agents deploy what they build straight to Cloud Run. ([mirror](https://github.com/chaitu0608/cloud-run-mcp))
- **Langfuse** — Open-source tracing for every step, token and dollar of every run. ([mirror](https://github.com/chaitu0608/langfuse))

## Check it is connected

Run `npx github:chaitu0608/agent-stack doctor` — it runs `gcloud --version` and reports this tool on the Agent Stack dashboard.

## Official documentation

https://github.com/googleapis/gcloud-mcp
