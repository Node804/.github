# Node804

**MCP servers and utilities for real-world IT operations.**

We build [Model Context Protocol](https://modelcontextprotocol.io) servers that let AI assistants work safely inside enterprise infrastructure — firewalls, ticketing systems, monitoring, backups — with the guardrails an operations team actually needs.

## Design principles

Every project here follows the same conventions, so learning one means knowing them all:

- 🔒 **Default deny.** Permission modes (`read` / `standard` / `full` / `admin`) gate which tools even exist. A misconfigured server falls back to read-only — tools above the active mode are never registered, so the AI can't see them, let alone call them.
- 📝 **Audit everything.** Every tool call is logged as JSON-lines with timing, outcome, and sanitized arguments — sensitive keys redacted before they ever hit disk.
- 🪙 **Token-lean responses.** Tools return the fields an AI actually reasons over, with consistent `verbose`, `fields`, `limit`, `offset`, and `pattern` parameters everywhere. Less context burned, faster answers, lower cost.
- 🔐 **TLS verified by default.** With first-class support for internal PKI and custom CA bundles, because that's what enterprise networks look like.

## Projects

| Repo | What it does |
|---|---|
| [`node804-mcp-toolkit`](https://github.com/Node804/node804-mcp-toolkit) | The shared foundation — RBAC tool gating, audit logging, response shaping, and TLS config used by every MCP server in the suite |
| `node804-panos-mcp` | Palo Alto Networks firewall management (PAN-OS and Panorama) |
| `node804-freshservice-mcp` | Freshservice ITSM — tickets, changes, assets |

## What's next

The same patterns are coming to more of the IT operations stack — network monitoring, backup infrastructure, and other utilities that ops teams live in every day. Watch this space.

---

*Built by IT operators, for IT operators — tools we run against our own production infrastructure.*
