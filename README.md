# Unseen Workflow Compiler

<!-- mcp-name: io.github.eyeinthesky6/unseen-workflow-compiler -->

[Unseen](https://unseendocs.in/) turns SOPs, policies and spreadsheets into editable flowcharts with source references. Check who approves a request, where each decision leads and what happens when a condition fails. Review the result against the original procedure before using it.

[See an invoice approval example](https://unseendocs.in/tools/sop-to-flowchart) · [Open Studio](https://unseendocs.in/studio) · [Agent setup](https://unseendocs.in/agents)

## Connect your assistant

Add **Unseen** as a remote MCP server using Streamable HTTP and OAuth. Use this URL and complete the browser sign-in.

```text
https://unseendocs.in/mcp/oauth
```

For Codex, run

```sh
codex mcp add unseen --url https://unseendocs.in/mcp/oauth
codex mcp login unseen
```

For Claude Code, run

```sh
claude mcp add --transport http unseen https://unseendocs.in/mcp/oauth
```

The hosted connection needs no local package or provider API key. Keep passwords, codes and tokens out of chat. Use `tools/list` to verify the connection and get current argument schemas. The [server card](https://unseendocs.in/.well-known/mcp.json) and [agent reference](https://unseendocs.in/llms-full.txt) are available without signing in.

## Try a procedure

> Map this procedure as an editable flowchart. A coordinator checks each request. Return incomplete requests to the applicant. Send complete requests to the manager for approval. Keep the source for each step and show me both routes. Prepare the diagram yourself and use Unseen to render it.

The assistant prepares a cited VisualSpec and calls `compile_workflow({ spec })`. This uses **zero Unseen credits**. Your assistant's own usage terms still apply. Only when the user explicitly approves hosted generation may the assistant send `text` or `sources` without a spec and set `confirmServerAi: true`. That uses one free generation or 10 credits. Keep the source references and warnings with the diagram.

## Hosted OAuth tools

| Tool | What it does |
| --- | --- |
| `compile_workflow` | Render a prepared workflow or generate one with approval. |
| `detect_workflows` | Find candidate procedures when the user requests a scan. |
| `revise_workflow` | Apply an edit to a supplied spec using an instruction. |
| `autofix_workflow` | Repair connectors in a supplied diagram. |
| `enhance_workflow` | Request optional AI review with user confirmation. |
| `get_workflow` | Retrieve a workflow by ID. |
| `list_workflows` | Find saved visuals in the signed-in account. |
| `save_workflow` | Save a visual to that account. |
| `export_workflow` | Export a visual in a supported format. |
| `share_workflow` | Create a share link when authorized. |
| `revoke_workflow_share` | Disable an existing share link. |
| `get_account_status` | Check account allowance and connection status. |
| `send_feedback` | Submit feedback when requested. |

## License and publisher

The connector and skill use the [ISC license](LICENSE). The older standalone `unseen-mcp` runtime retains its [MIT license](LICENSE-runtime). Its local commands and tools differ from the hosted service. Unseen is built by [Six Ideas Technology Pvt Limited](https://unseendocs.in/contact). See the [service terms](https://unseendocs.in/terms) for hosted use.
