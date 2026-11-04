# Node804

**Practical tools for IT operations and AI-assisted development.**

We build open-source software for the work we do: managing infrastructure, keeping operational context close at hand, and making coding agents easier to guide and verify.

Our projects span [Model Context Protocol](https://modelcontextprotocol.io) servers, a Windows operations workspace, and a framework for developing software with AI agents. The common thread is practical control: clear permissions, useful defaults, and evidence you can inspect.

## Projects

| Project | What it does |
|---|---|
| [Agent804](https://github.com/Node804/Agent804) | A framework and skills for reliable work with coding agents: repository instructions, acceptance criteria, runnable checks, independent review, and recorded evidence. Currently in public preview. |
| [Trapdor](https://github.com/Node804/trapdor) | A dropdown workspace for Windows that brings terminal sessions, Markdown runbooks, Git status, clipboard history, and command snippets together, one hotkey away. |
| [node804-mcp-toolkit](https://github.com/Node804/node804-mcp-toolkit) | Shared utilities for permission-based tool gating, structured audit logging, response shaping, and TLS configuration. |
| [node804-panos-mcp](https://github.com/Node804/node804-panos-mcp) | MCP server for Palo Alto Networks PAN-OS firewalls and Panorama. |
| [node804-freshservice-mcp](https://github.com/Node804/node804-freshservice-mcp) | MCP server for Freshservice ITSM, covering tickets, changes, and assets. |
| [node804-hpe-msa-mcp](https://github.com/Node804/node804-hpe-msa) | Read-only MCP server for HPE MSA Gen5 and Gen6 storage arrays, with health, capacity, hardware, and SAN visibility. |
| [node804-claude-code-mcp](https://github.com/Node804/node804-claude-code-mcp) | MCP server for exploring local Claude Code projects, sessions, and transcripts, with full-text search and usage analytics. |

## How we build

- **Permissions before actions.** Infrastructure tools should expose only the capabilities explicitly allowed. Read-only access is a useful starting point; write access should be deliberate.
- **Evidence over assurances.** Audit logs make tool activity inspectable. Runnable checks and independent review make software changes easier to assess.
- **Useful context, less noise.** Focused responses help assistants work efficiently. Runbooks and workspace tools keep the information an operator needs within reach.
- **Defaults that fit real environments.** TLS verification, internal PKI support, and configurable access controls belong in the foundation.
- **People own the decisions.** Agents can help investigate, implement, and verify. People remain responsible for permissions, review, and approval.

## Follow the work

Visit [node804.com](https://node804.com) for project details, development notes, and writing about IT operations, homelabs, and working with AI agents.

---

*Built by IT operators, for the work in front of us.*
