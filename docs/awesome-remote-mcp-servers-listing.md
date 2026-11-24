# Claude Code instructions: list Peeve on punkpeye/awesome-remote-mcp-servers

## Paste-in prompt

Read docs/awesome-remote-mcp-servers-listing.md and implement every item in order. Add the Glama badge to the README in the spot this brief names if it is missing. Do not open a second PR to punkpeye/awesome-remote-mcp-servers; rebase and update the existing open PR #4704 and mention the live badge URL in the PR description. Do not commit, push, or print any API keys or tokens. Leave any open [CONFIRM] as TODO comments.

## Context

Peeve's public MCP repo is https://github.com/peeveai/peeve-mcp (default branch: `main`).

[punkpeye/awesome-remote-mcp-servers](https://github.com/punkpeye/awesome-remote-mcp-servers) is for **remote** MCP servers: a provider-hosted URL that speaks Streamable HTTP or SSE. Official rules: [CONTRIBUTING.md](https://github.com/punkpeye/awesome-remote-mcp-servers/blob/main/CONTRIBUTING.md).

We list **Peeve Docs MCP**, not the per-workspace product MCP. The list requires a single public URL that answers an MCP `initialize` request and is usable by anyone. The Docs endpoint `https://docs.peeve.ai/mcp` has no auth and already passes that check. The product endpoint `https://mcp.peeve.ai/{workspace}` is per-workspace and requires a bearer token.

Peeve is an AI support agent for SaaS. Do not use company or legal-entity names in copy. Do not claim an Enterprise plan, SOC 2, or a phone or voice channel. Never print or commit API keys, tokens, or vault credentials.

## 1. Glama badge on this repo's README

Place this markdown near the top of `README.md` (already present as of 24 Nov 2026):

```markdown
[![Peeve Docs MCP connector](https://glama.ai/mcp/connectors/ai.peeve.docs/peeve-docs-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/ai.peeve.docs/peeve-docs-mcp)
```

The Glama connector is already listed and claimed:

- Listing: https://glama.ai/mcp/connectors/ai.peeve.docs/peeve-docs-mcp
- Namespace/name used in the badge: `ai.peeve.docs/peeve-docs-mcp`
- Endpoint on that listing: `https://docs.peeve.ai/mcp`

Do not create a new Glama connector unless this listing is gone (404). Glama credentials are in the vault; do not print them or commit them. A Glama browser login, if ever needed again, is an Arslan-only step.

## 2. Exact entry for awesome-remote-mcp-servers

Edit `README.md` in punkpeye/awesome-remote-mcp-servers.

- **Section:** Support & Service Management — heading `### 🎧 <a name="support--service-management"></a>Support & Service Management`
- **Order:** alphabetical, case-insensitive, by the visible name. As of 24 Nov 2026, insert **Peeve Docs** after **ORYKSA AI Employees** and before **Replai**. Re-check the neighboring entries if the section has changed; keep only one Peeve Docs entry.

```markdown
- [Peeve Docs](https://peeve.ai/mcp/) `https://docs.peeve.ai/mcp`
  [![Peeve Docs MCP connector](https://glama.ai/mcp/connectors/ai.peeve.docs/peeve-docs-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/ai.peeve.docs/peeve-docs-mcp)
  🔓 - Search and read Peeve's docs on installing its AI support agent for SaaS, its REST API, MCP and pricing.
```

Rules from CONTRIBUTING.md:

1. Link the name to the product homepage or docs — not a GitHub repo.
2. Put the endpoint in backticks, exactly as a user would paste it into a client.
3. Put the Glama connector badge on the second line. CI fails if the connector does not exist.
4. Start the third line with the auth marker, then ` - `, then one sentence ending in a period, at most 120 characters. Docs MCP is 🔓 (no authentication).
5. One server per entry.

Do not add the workspace MCP to this list unless the [CONFIRM] below is resolved.

## 3. Existing PR — do not open a second one

Open PR: https://github.com/punkpeye/awesome-remote-mcp-servers/pull/4704

- Head: `asveloper/awesome-remote-mcp-servers-1` branch `patch-1`
- Base: `punkpeye/awesome-remote-mcp-servers` branch `main`

Steps:

1. Confirm the account opening the PR (`asveloper`) has starred [punkpeye/awesome-remote-mcp-servers](https://github.com/punkpeye/awesome-remote-mcp-servers). This is required; PRs are not merged without it.
2. Fetch upstream `main`, rebase `patch-1` onto it, and resolve conflicts. Keep the single Peeve Docs entry in Support & Service Management, in the correct alphabetical position.
3. Force-push only to `asveloper/awesome-remote-mcp-servers-1` branch `patch-1` (our fork branch).
4. Update the PR description to mention that the Glama badge is live on the https://github.com/peeveai/peeve-mcp README, and include the Glama listing link https://glama.ai/mcp/connectors/ai.peeve.docs/peeve-docs-mcp.
5. Optionally leave a short comment for the maintainer saying the README backlink is live.
6. Do not put `🤖🤖🤖` in the PR title. That is their filter for agent PRs and delays a merge.
7. Do not open a new PR if #4704 is still open.

Suggested title (keep if already set): `Add Peeve Docs remote MCP server`

Suggested description:

```
Adds Peeve Docs to Support & Service Management (alphabetical).
- Endpoint: `https://docs.peeve.ai/mcp`. Streamable HTTP, no auth; answers `initialize`.
- Tools: search the docs, read the docs filesystem, submit docs feedback.
- Glama connector: https://glama.ai/mcp/connectors/ai.peeve.docs/peeve-docs-mcp
- Glama badge backlink: live on the public README at https://github.com/peeveai/peeve-mcp

Peeve is an AI customer support agent for SaaS. This server lets any MCP client answer questions about installing it, its REST API and its MCP endpoint, straight from the published docs.

**Server:** Peeve Docs
**Endpoint:** `https://docs.peeve.ai/mcp`

- [x] The endpoint is public and answers an MCP `initialize` request
- [x] Entry is in the correct category, in alphabetical order
- [x] Entry has its Glama connector badge on the second line
- [x] Auth marker matches what the endpoint actually does
- [x] Glama badge backlink is live on https://github.com/peeveai/peeve-mcp
```

## 4. [CONFIRM] and Arslan-only steps

- [CONFIRM] Do not list the product workspace MCP (`https://mcp.peeve.ai/{workspace}`) on awesome-remote-mcp-servers until there is a single public URL that passes the list CI's unauthenticated `initialize` handshake.
- The Glama connector is already claimed. Do not re-claim it. If the listing 404s, that claim step is Arslan's (vault credentials; may need a browser login).
- Do not edit the peeve.ai site repo from this brief. If the same badge should also go on the website, that needs a separate brief.
