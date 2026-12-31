# Peeve

[![Peeve Docs MCP connector](https://glama.ai/mcp/connectors/ai.peeve.docs/peeve-docs-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/ai.peeve.docs/peeve-docs-mcp)

[Peeve](https://peeve.ai/?utm_source=mcp_readme&utm_medium=referral&utm_campaign=mcp_listing) is an AI support agent that SaaS companies add to their own product. It answers customers inside the app and hands a conversation to a person when it should.

This plugin connects your AI agent (Claude, Hermes Agent, OpenClaw or any MCP client) to your [Peeve](https://peeve.ai/?utm_source=mcp_readme&utm_medium=referral&utm_campaign=mcp_listing) workspace at **`https://mcp.peeve.ai`**, so you can run support from the agent: see which hand-offs are waiting, read the conversation behind one and reply to the customer, work your leads, check analytics and usage, and manage settings and your team.

- Product: [peeve.ai/mcp](https://peeve.ai/mcp/?utm_source=mcp_readme&utm_medium=referral&utm_campaign=mcp_listing)
- Docs: [MCP overview](https://docs.peeve.ai/mcp/overview?utm_source=mcp_readme&utm_medium=referral&utm_campaign=mcp_listing) · [every tool](https://docs.peeve.ai/mcp/tools/handoffs?utm_source=mcp_readme&utm_medium=referral&utm_campaign=mcp_listing) · [roles and plans](https://docs.peeve.ai/mcp/permissions?utm_source=mcp_readme&utm_medium=referral&utm_campaign=mcp_listing)
- Privacy: [peeve.ai/legal/privacy](https://peeve.ai/legal/privacy/?utm_source=mcp_readme&utm_medium=referral&utm_campaign=mcp_listing) · Terms: [peeve.ai/legal/terms](https://peeve.ai/legal/terms/?utm_source=mcp_readme&utm_medium=referral&utm_campaign=mcp_listing) · Support: [peeve.ai/contact](https://peeve.ai/contact/?utm_source=mcp_readme&utm_medium=referral&utm_campaign=mcp_listing)

## Install

The server is hosted: **`https://mcp.peeve.ai`** (Streamable HTTP, OAuth sign-in). Nothing runs on your machine.

- **Claude:** add the [Peeve](https://peeve.ai/?utm_source=mcp_readme&utm_medium=referral&utm_campaign=mcp_listing) connector from the Claude directory, or in Claude Code: `claude mcp add --transport http peeve https://mcp.peeve.ai`
- **Hermes Agent:** `hermes plugins install peeve`, then sign in with `hermes mcp login peeve`. Without the plugin: `hermes mcp add peeve --url https://mcp.peeve.ai --auth oauth`
- **OpenClaw:** install the [Peeve](https://peeve.ai/?utm_source=mcp_readme&utm_medium=referral&utm_campaign=mcp_listing) plugin from ClawHub, then sign in with `openclaw mcp login peeve`. Without the plugin: `openclaw mcp set peeve '{"url":"https://mcp.peeve.ai","transport":"streamable-http","auth":"oauth"}'`
- **Any other MCP client:** add `https://mcp.peeve.ai` as a remote server; the client opens the [Peeve](https://peeve.ai/?utm_source=mcp_readme&utm_medium=referral&utm_campaign=mcp_listing) sign-in.

This repository holds the package for each client: `.claude-plugin/` and `.mcp.json` (Claude), `plugin.json` and `mcp.json` (Agent Plugins, read by Hermes Agent), and `openclaw.plugin.json` (OpenClaw). All of them point at the same server and contain no code.

## How it connects

You sign in with your [Peeve](https://peeve.ai/?utm_source=mcp_readme&utm_medium=referral&utm_campaign=mcp_listing) account. There is no API key or token to paste.

- At sign-in you choose **read only**, or **read and make changes**. A read-only connection never offers a tool that changes anything.
- The agent acts **as you, with your workspace role** (owner, admin, responder, developer or viewer), and reaches only the workspace you picked. A tool your role or plan does not allow is not offered. If your role changes, the agent's reach changes on its next call; if you leave the workspace, the connection stops working.
- You can disconnect at any time, in your agent or in [Peeve](https://peeve.ai/?utm_source=mcp_readme&utm_medium=referral&utm_campaign=mcp_listing) under Settings → Personal tokens → Connected assistants.
- Every tool call is recorded in the workspace's activity log, with the tool, the outcome and who made it.
- [Peeve](https://peeve.ai/?utm_source=mcp_readme&utm_medium=referral&utm_campaign=mcp_listing) counts tool calls per workspace for its own product analytics (which tool and whether it worked), never per person and never with what the call contained. See the [privacy policy](https://peeve.ai/legal/privacy/?utm_source=mcp_readme&utm_medium=referral&utm_campaign=mcp_listing).

## What it can do in your name

These tools act on your behalf. Each is offered only to roles that can do the same in the [Peeve](https://peeve.ai/?utm_source=mcp_readme&utm_medium=referral&utm_campaign=mcp_listing) dashboard, and only on a connection allowed to make changes. Tools that change or replace existing data are marked destructive, so the agent asks you to confirm before it runs them. Hermes Agent asks before every call that can change data, and refuses those calls in unattended runs.

### Send messages to people

- `peeve_reply_handoff` sends your reply to the customer, on the channel they wrote from (in-app chat, email, WhatsApp and so on), signed with your name.
- `peeve_send_handoff_to_helpdesk` sends a hand-off to a connected channel: it opens a Zendesk ticket, posts to Slack (replies in that thread reach the customer), or sends it by email or WhatsApp.
- `peeve_open_hubspot_ticket` creates a ticket in your HubSpot account for a hand-off.
- `peeve_invite_teammate` emails an invitation to join the workspace.

### Delete data

These cannot be undone.

- `peeve_delete_session_data` deletes the workspace's conversations, sessions, hand-offs and their attachments.
- `peeve_erase_contact` permanently erases one customer and everything [Peeve](https://peeve.ai/?utm_source=mcp_readme&utm_medium=referral&utm_campaign=mcp_listing) holds about them.
- `peeve_delete_walkthrough` deletes a recorded walkthrough of your product and its transcript.

### Change who has access

- `peeve_invite_teammate`, `peeve_set_teammate_role` and `peeve_revoke_invite` add people to the workspace, change a teammate's role, or cancel an invitation.
- `peeve_create_personal_token` and `peeve_revoke_personal_token` create or revoke your own API tokens.
- `peeve_disconnect_assistant` disconnects an AI assistant from the workspace.
- `peeve_revoke_access_method` closes one way [Peeve](https://peeve.ai/?utm_source=mcp_readme&utm_medium=referral&utm_campaign=mcp_listing) can sign in to your product.
- `peeve_rotate_workspace_key` and `peeve_rotate_identity_secret` replace the workspace's keys or its identity verification secret; anything still using the old one stops working.
- `peeve_set_sso_settings` changes single sign-on for the workspace.

### Payments

None. No tool charges a card, changes a plan, starts a checkout, buys credits or approves a refund; those stay in the [Peeve](https://peeve.ai/?utm_source=mcp_readme&utm_medium=referral&utm_campaign=mcp_listing) dashboard. `peeve_open_billing_portal` only returns a link to the billing portal for the owner to open in their own browser.

### Other changes inside your workspace

Resolving, assigning and unassigning hand-offs (`peeve_resolve_handoff`, `peeve_assign_handoff`, `peeve_unassign_handoff`, `peeve_unlink_handoff_integration`); saved replies (`peeve_create_saved_reply`, `peeve_update_saved_reply`, `peeve_set_saved_reply_status`); saving a contact detail from a hand-off (`peeve_add_contact_detail`); flagging a session for review (`peeve_report_session`); leads (`peeve_set_lead_status`, `peeve_update_lead_fields`, `peeve_set_lead_research`); meeting pre-qualification (`peeve_save_prequal_setup`); the savings-estimate numbers (`peeve_set_value_assumptions`); the satisfaction survey (`peeve_set_nps_enabled`); workspace settings and product address (`peeve_update_workspace_settings`, `peeve_set_product_url`), some of which change what your customers see; walkthroughs (`peeve_start_walkthrough`, `peeve_stop_walkthrough`); notifications (`peeve_set_notification_preferences`, `peeve_set_notification_recipients`, `peeve_mark_notifications_read`); and your own profile (`peeve_update_my_profile`).

## What it only reads

Everything else reads, and changes nothing: the hand-off inbox and its conversations, sessions, contacts (including an export of one contact), leads, meetings, analytics, feedback, usage, invoices, team, notifications, settings, activity and audit logs. Exports and reads return data to your agent only.

## What it never does

- It never asks for a password, an API key or a token for another service, and never calls an address you supply. Connectors to other services are set up in the [Peeve](https://peeve.ai/?utm_source=mcp_readme&utm_medium=referral&utm_campaign=mcp_listing) dashboard only.
- It cannot delete your workspace or your [Peeve](https://peeve.ai/?utm_source=mcp_readme&utm_medium=referral&utm_campaign=mcp_listing) account.
- [Peeve](https://peeve.ai/?utm_source=mcp_readme&utm_medium=referral&utm_campaign=mcp_listing) never uses what your agent reads through it for advertising, never sells it, and never trains AI models on it. See the [privacy policy](https://peeve.ai/legal/privacy/?utm_source=mcp_readme&utm_medium=referral&utm_campaign=mcp_listing).

## Peeve Docs MCP

A separate, public server for reading [Peeve](https://peeve.ai/?utm_source=mcp_readme&utm_medium=referral&utm_campaign=mcp_listing)'s documentation (install, REST API, MCP, pricing) from any MCP client. No sign-in.

- **Endpoint:** `https://docs.peeve.ai/mcp` (Streamable HTTP, no auth)
- **Claude Code:** `claude mcp add --transport http peeve-docs https://docs.peeve.ai/mcp`
- **Cursor:** [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=peeve-docs&config=eyJ1cmwiOiJodHRwczovL2RvY3MucGVldmUuYWkvbWNwIn0%3D)
