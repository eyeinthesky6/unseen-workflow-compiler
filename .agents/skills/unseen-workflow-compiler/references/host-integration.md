# Host Integration Contract

This reference describes how a host agent should install, configure, and interact with an Unseen compiler connector.

## Chat replies without uploads

Compose the answer and its graph together. Include selected reply excerpts as sources with
`Assistant-generated suggestion` locators, user statements with their message locators, and retrieved
references with their actual title/URL and section. Mark proposed procedures and plans as suggestions.
Call `compile_workflow({ spec })` at zero Unseen credits, selecting `renderFormat: "mermaid"`
for the chatbot to render using its own tools (the MCP default). Request `preview` with
`includeSvg: true` only for an explicit image export or fallback. Do not embed Unseen or Studio.
Prefer native visualization for simple jobs it already handles well. Select Unseen for complex written
evidence where traceable, editable views add value, or when a suitable host renderer is absent.
Render the returned Mermaid using a host tool. Disclose when rendering is unavailable; a code block is not a displayed diagram. Preserve the graph,
sources, supporting rules and warnings; label a summary as a derived view and disclose omissions.
A source link to the
assistant reply traces that answer and provides no independent verification of its claims.

Keep response-only artifacts when persisted is false. Show the persistence warning and preserve
supportId for feedback. Confirm saved feedback before presenting the receipt. On follow-up changes,
preserve unaffected IDs and keep answer excerpts synchronized with nodes and edges.

Use separate visuals or independent infographic groups for unrelated topics. A shared goal alone
does not prove every dependency. Plans describe intentions; action completion requires tool receipts.
Hosts control connection, invocation policy, UI, file delivery and feature availability.

For prepared specs the host also owns deriving/proposing relationships and handoffs across its
selected evidence, preserving origins and inferred edges. Unseen validates/renders that graph.
Full-app document generation and hosted raw-text/source generation use Unseen's synthesis and
fidelity checks. A host-composed bounded graph is not a claim of managed cross-visual stitching.
Keep result `warnings` and `attributionWarnings` available alongside the specification; provenance
notices do not consume the spec's ten source-warning slots.

## Report gaps without sharing content

Use existing `send_feedback`, subject to host policy. A missing feature uses `kind: "improvement"`;
failed supported behavior uses `kind: "bug"`. Routine use of a suitable native visual tool needs no
report. Report a concrete limitation once, continue with a safe fallback, and avoid duplicate calls.

Include workflow type (doc-to-visual/chat-to-visual), coarse host and environment, attempted tool,
expected/observed behavior, counts, impact and a safe workaround. Context selection, evidence loss,
unsupported display, size/readability, separate-view navigation, comparison and future stitching are
useful categories. Do not include original content, prompts/chat excerpts, graph labels, project/topic
names, account details, credentials or personal data. Copy `supportId` only from an actual result;
an unattempted feature request may omit it. Show a copyable `feedbackId` only after `saved: true`.

Synthetic example of a feature request, not an instruction to submit this example:

```json
{
  "kind": "improvement",
  "tool": "compile_workflow",
  "message": "Workflow: chat-to-visual. Host: generic MCP client. Environment: staging. Gap: cross-visual stitching. Workaround: retain separate bounded visuals without invented handoffs.",
  "expectedBehavior": "Preserve source references and explicit handoffs across separately saved views.",
  "observedBehavior": "Individual views are supported; verified cross-visual stitching is deferred.",
  "severity": "low"
}
```

A feature request is product evidence, not a promise of delivery or a reason to fabricate a bridge.

MCP tools do not advertise an embedded UI, output template or app resource. A stale request for the previous viewer receives a plain retirement notice. Refresh the connector and start a new conversation after updating. Host rendering and follow-up corrections stay in the chatbot. Original source records remain host-owned; server validation cannot authenticate originals it has not seen.

## Installation & Setup Across Hosts

1. **Claude Code (Plugin + Skill + MCP):**
   - `/plugin marketplace add eyeinthesky6/unseen-workflow-compiler`
   - `/plugin install unseen-workflow-compiler@unseen-agent-plugins`
   - Direct MCP: `claude mcp add --transport http unseen https://unseendocs.in/mcp/oauth`. Complete OAuth when Claude prompts you to sign in.
2. **Claude.ai & Claude Desktop:**
   - Remote Connector: `https://unseendocs.in/mcp/oauth`. Complete sign-in in the browser.
   - Custom Skill Zip: `https://unseendocs.in/downloads/unseen-workflow-compiler-skill.zip`
3. **VS Code / GitHub Copilot / Cursor / Windsurf:**
   - Use the host’s native remote MCP setup with `https://unseendocs.in/mcp/oauth` and OAuth.
4. **Universal Agent Skills CLI (`skills.sh`):**
   - `npx skills add eyeinthesky6/unseen-workflow-compiler`
5. **Live Machine-Readable Discovery:**
   - `https://unseendocs.in/llms.txt` and `https://unseendocs.in/llms-full.txt`
   - `https://unseendocs.in/.well-known/mcp.json` and `https://unseendocs.in/.well-known/agent.json`

## ChatGPT and Codex plugin

The portable package uses root `plugin.json`, `mcp.json`, and `skills/`. Its remote connection is `https://unseendocs.in/mcp/oauth` with OAuth and dynamic client registration. Sign in through the host browser flow; do not request credentials or login codes in chat. The `.codex-plugin/plugin.json` and `.mcp.json` files support older clients and do not merge with portable configuration.

For a direct Codex connection, run `codex mcp add unseen --url https://unseendocs.in/mcp/oauth`, then `codex mcp login unseen`.

## Tool discovery

When a capability appears missing, call `get_account_status` and inspect `connectionStatus`. Initialize and server discovery also expose `io.unseendocs/connectionStatus`. Compare its tool catalog/revision with the tools and schemas actually visible to you; request `tools/list` first. Suggest the host’s Refresh tools action only for an older/missing tool or option. Permission approval is separate: ask for one Use Unseen upgrade only when `access.upgradeRequired` is true and the requested action is in `access.unavailableTools`. Continue using allowed tools. A current connection needs no permission reconnect. The server reports host cache state as unknown; do not claim otherwise or ask users to delete a working connection.


Do not assume a fixed namespace. Inspect available tools and look for the Unseen workflow compiler capability, exposing `compile_workflow`, `revise_workflow`, and `get_workflow`.

## Refresh MCP tools and update the Skill

- **ChatGPT custom connector:** In **Settings → Plugins**, open the Unseen connector, select **Refresh tools**, then start a new chat with that connector.
- **Other MCP hosts:** Reload or reconnect the server in the host. Verify the live `compile_workflow` schema exposes `spec`, `text`, and `sources`. If `spec` is missing, the host may still have an older schema.
- **Marketplace Skill or plugin:** Use the host's update command or its marketplace auto-update setting. In Claude Code, use `claude plugin update <plugin>@<marketplace>` and reload the plugin or start a new session.
- **Manually uploaded Skill:** Download the latest version on the [Agents page](https://unseendocs.in/agents?tab=updates), replace the installed copy, and start a new session. Check the [release notes](changelog.md) for changes.

A Skill may be installed without an MCP connector. In that case, use the Skill for evidence preparation only, offer the relevant setup command above, and state that Unseen was not called.

## Compile request

Send:

- user goal;
- faithful source evidence;
- host observations separately;
- prior clarification answers only when real;
- desired output hints only when the user cares.

## Result states

### ready

Expected to contain a structured workflow specification and may contain render artifacts such as SVG or Mermaid depending on connector version.

Use returned provenance. Do not replace the workflow with an independently invented one.

### needs_input

Expected to contain:

- job ID;
- reason;
- question objects with stable IDs.

Ask the user the questions. Preserve IDs and resume the same job with answers.

### failed_with_evidence_gap

Gather the missing evidence or correct the malformed request. Do not solve the gap by guessing.

## Revision

Connector versions may differ.

If a dedicated revision tool is present, use it for user corrections.

If it is absent, do not claim the workflow was revised by Unseen. Recompile only with explicit corrected context/evidence and explain what happened.

## Privacy

Send only evidence needed for the workflow task.

Do not send unrelated conversation history, credentials, private profile data, or entire document collections merely because the host has access to them.

## Capability drift

MCP/Plugin capabilities change over time. Prefer live tool discovery over instructions that assume a particular connector version.

## Owned workflow actions (tool contract 0.2.3)

Discover tools before calling them. Use `list_workflows` to find owned saved visuals and
`get_workflow` to retrieve their editable spec. Use `save_workflow` to save a supplied spec;
omit `id` for a new copy, or pass an owned ID to update it. Pass the original saved
`sourceVisualId` when making a copy to preserve omission and check metadata. A saved receipt
requires `persisted: true`; a failed save leaves only response artifacts.

Use `export_workflow` for an explicitly requested Mermaid, SVG, PNG, vector PDF, Excalidraw
or JSON file. It accepts an owned ID or supplied spec, supported layout/style settings and
bounded node positions/sizes. The file is an MCP resource, not an embedded app. Unsupported
PDF glyphs produce a clear error; offer SVG or the existing web PDF export. Exports and
prepared-spec rendering cost zero Unseen credits. Default conversational rendering stays Mermaid.

Only when the user asks to share, use `share_workflow` to create or renew an unlisted link.
Source quotes are excluded unless the user explicitly authorizes `includeSourceQuotes: true`.
Use `revoke_workflow_share` to disable a link; the original visual remains. There is no
MCP delete action. One browser approval (`unseen:access`) covers all supported hosted MCP tools, including saving and sharing. Reuse the connection; do not ask for separate save/share permission. Older limited grants retain their existing access and may need one upgrade approval. Never ask users to delete and recreate a working connection as routine setup. No action controls an open browser draft or undo history. Use sourceVisualId only for an owned saved original.

## Mermaid controls and the chatbot renderer

Prepared compilation uses `desiredOutput.orientation`; `get_workflow` and `export_workflow` use `orientation`. Portrait emits `flowchart TD`, landscape emits `flowchart LR`, and `choose` uses Unseen's existing auto-orientation resolver. Local cached retrieval also honors an explicit orientation without changing the saved spec.

| Control | Mermaid delivery |
| --- | --- |
| Portrait / landscape | Direction encoded as TD / LR; final placement depends on the host's Mermaid renderer. |
| Snake wrapping | Not encoded; host renderer decides wrapping and routing. |
| Swimlanes | Actors remain in labels; Unseen lane geometry is not encoded as Mermaid subgraphs. |
| Corporate / sketch, theme, fonts and colors | Host renderer owns appearance; Unseen export styles are not carried into Mermaid. |
| Manual node positions and sizes | Not encoded; host renderer owns geometry. |
| Zoom, pan, fit and fullscreen | Host viewer controls; MCP does not operate an open Studio draft. |
| Undo / redo and interaction | Host viewer/conversation controls; preserve the editable spec for subsequent revisions. |

Nodes, conditions, connectors and source attribution remain unchanged when orientation changes. Keep the full spec, sources and warnings alongside Mermaid; it is not the complete evidence record. A code block alone is not a displayed visual. These limits describe default Mermaid delivery, not an Unseen UI embedded in chat. Explicit Unseen-rendered files retain their existing supported controls. This change adds no UI and makes no PDF changes.
