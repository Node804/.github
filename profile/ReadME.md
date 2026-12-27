<p align="center">
  <a href="https://node804.com"><img src="https://raw.githubusercontent.com/Node804/.github/main/profile/assets/banner.png" alt="Node804: practical tools for IT operations and AI agents" width="100%"></a>
</p>

<p align="center">
  <a href="https://node804.com"><img src="https://img.shields.io/badge/node804.com-ff6a32?style=for-the-badge" alt="Visit node804.com"></a>
  <a href="https://node804.com/projects/"><img src="https://img.shields.io/badge/Projects-0e1e1a?style=for-the-badge" alt="Projects"></a>
  <a href="https://node804.com/posts/"><img src="https://img.shields.io/badge/Writing-0e1e1a?style=for-the-badge" alt="Writing"></a>
  <a href="https://node804.com/homelab/"><img src="https://img.shields.io/badge/Homelab-0e1e1a?style=for-the-badge" alt="Homelab"></a>
</p>

We build open-source software for the work we do: managing infrastructure, keeping operational context close at hand, and making coding agents easier to guide and verify.

## Featured

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Node804/Agent804">Agent804</a></h3>
      <p><img src="https://img.shields.io/badge/status-public_preview-ff6a32?style=flat-square" alt="Status: public preview"></p>
      <p><strong>Build the harness before the app.</strong></p>
      <p>A framework and skills for reliable work with coding agents: repository instructions, acceptance criteria, runnable checks, independent review, and recorded evidence.</p>
      <p><a href="https://node804.com/agent804/">Explore Agent804 →</a></p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Node804/trapdor">Trapdor</a></h3>
      <p><img src="https://img.shields.io/badge/status-public_beta-ff6a32?style=flat-square" alt="Status: public beta"> <img src="https://img.shields.io/badge/Windows_11-0e1e1a?style=flat-square" alt="Windows 11"></p>
      <p><strong>Your operations workspace, one hotkey away.</strong></p>
      <p>A dropdown for Windows that brings terminal sessions, Markdown runbooks, Git status, clipboard history, and command snippets together.</p>
      <p><a href="https://node804.com/trapdor/">Explore Trapdor →</a></p>
    </td>
  </tr>
</table>

## MCP servers for infrastructure

[Model Context Protocol](https://modelcontextprotocol.io) servers that connect AI assistants to the systems IT teams run. Every one starts read-only; where write access exists, you turn it on.

| Server | Connects to | What it helps with | Access | Release |
|---|---|---|---|---|
| [**panos**](https://github.com/Node804/node804-panos-mcp) | Palo Alto Networks PAN-OS firewalls and Panorama | Policy, NAT, routing, VPN, and log troubleshooting | Read by default, opt-in writes | [![PyPI](https://img.shields.io/pypi/v/node804-panos-mcp?style=flat-square&label=&color=ff6a32)](https://pypi.org/project/node804-panos-mcp/) |
| [**switch**](https://github.com/Node804/node804-switch-mcp) | FSOS, ArubaOS-Switch, and AOS-CX switches | Fleet health, host tracing, LLDP topology, and port diagnostics | Read-only | [![PyPI](https://img.shields.io/pypi/v/node804-switch?style=flat-square&label=&color=ff6a32)](https://pypi.org/project/node804-switch/) |
| [**vcenter**](https://github.com/Node804/node804-vcenter-mcp) (beta) | VMware vCenter and vSphere | Health checks, snapshot audits, contention, and maintenance readiness | Read-only | [![PyPI](https://img.shields.io/pypi/v/node804-vcenter?style=flat-square&label=&color=ff6a32)](https://pypi.org/project/node804-vcenter/) |
| [**hpe-msa**](https://github.com/Node804/node804-hpe-msa) | HPE MSA Gen5 and Gen6 storage arrays | Health, capacity, hardware, and SAN visibility | Read-only | [![PyPI](https://img.shields.io/pypi/v/node804-hpe-msa?style=flat-square&label=&color=ff6a32)](https://pypi.org/project/node804-hpe-msa/) |
| [**prtg**](https://github.com/Node804/node804-prtg-mcp) | Paessler PRTG Network Monitor | Health summaries, recurring alarms, and monitoring coverage audits | Read by default, opt-in pause, resume, and acknowledge | [![PyPI](https://img.shields.io/pypi/v/node804-prtg?style=flat-square&label=&color=ff6a32)](https://pypi.org/project/node804-prtg/) |
| [**freshservice**](https://github.com/Node804/node804-freshservice-mcp) | Freshservice ITSM | Tickets, changes, and assets | Read by default, opt-in writes | [![PyPI](https://img.shields.io/pypi/v/node804-freshservice-mcp?style=flat-square&label=&color=ff6a32)](https://pypi.org/project/node804-freshservice-mcp/) |

## Developer tools

| Project | What it does | Release |
|---|---|---|
| [**node804-mcp-toolkit**](https://github.com/Node804/node804-mcp-toolkit) | Shared utilities for permission-based tool gating, structured audit logging, response shaping, and TLS configuration. | [![PyPI](https://img.shields.io/pypi/v/node804-mcp-toolkit?style=flat-square&label=&color=ff6a32)](https://pypi.org/project/node804-mcp-toolkit/) |
| [**node804-claude-code-mcp**](https://github.com/Node804/node804-claude-code-mcp) | MCP server for exploring local Claude Code projects, sessions, and transcripts, with full-text search and usage analytics. | [![PyPI](https://img.shields.io/pypi/v/node804-claude-code-mcp?style=flat-square&label=&color=ff6a32)](https://pypi.org/project/node804-claude-code-mcp/) |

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
