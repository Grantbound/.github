# Grantbound

**The future of software is a permissions table.**

Agents, not just humans, are becoming the primary operators reading, writing, and delegating across software systems. Grantbound provides an open-source, deny-by-default capability and permission protocol (`@grantbound/core`) so traditional UIs, generative UIs, APIs, MCP servers, coding agents, and enterprise AI coworkers all share one deterministic authorization boundary.

---

## Repositories

| Repository | Description |
| :--- | :--- |
| [**`grantbound`**](https://github.com/Grantbound/grantbound) | **`@grantbound/core` (TypeScript) & `grantbound` (Python)**: Dependency-free capability & permission protocol runtimes (Node.js 22.5+ & Python 3.11+) with deny-by-default policy evaluation, authorized views, field redaction, cryptographically bound confirmations (`prepare()` / `execute()`), delegations, hash-chained reversible receipts, MCP 2025 JSON-RPC mapping, and shared SQLite/PostgreSQL persistence. |
| [**`agent-harness`**](https://github.com/Grantbound/agent-harness) | **Grantbound Agent Harness**: Capability-governed coding agent CLI (`grantbound` / `gb`), Ink TUI, and Studio (PWA & Electron Desktop) with hardened workspace jailing, encrypted secret vault, and cross-restart undo. |
| [**`workforce`**](https://github.com/Grantbound/workforce) | **Grantbound Workforce**: Open-source, firewall-ready AI coworker platform scaling from a single Mac mini to multi-tenant enterprise VPCs, with per-bot isolated computers, deterministic Priority-50 external-input guardrails, multiplayer rooms, and BYOM routing. |

---

## Core Principles

- **Single Authorization Boundary**: Every read, write, shell command, browser action, connector call, and bot-to-bot handoff executes through Grantbound Core (`denyByDefault()` / `deny_by_default()`).
- **Priority-50 External-Input Guardrails**: Once untrusted external content enters a run, high-risk capabilities and delegations deterministically escalate to `human_review`.
- **Cryptographic Confirmations & Reversible Receipts**: Guarded actions bind to keyed input hashes and subject-bound action tokens, emitting tamper-evident, reversible audit receipts.
- **100% Open Source & Self-Hostable**: Zero proprietary runtime dependencies. Runs locally on Node.js 22.5+ (`node:sqlite`) or Python 3.11+ (`sqlite3`), or behind your firewall on PostgreSQL, S3-compatible storage, and BYOM inference.

---

## Links

- **Website**: [grantbound.com](https://grantbound.com)
- **Technical Paper**: [grantbound.com/paper](https://grantbound.com/paper/)
- **Workforce**: [grantbound.com/workforce](https://grantbound.com/workforce/)
- **Download CLI & Studio**: [grantbound.com/download](https://grantbound.com/download/)
