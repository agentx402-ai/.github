# agentx402

**Cloud services your agents provision and pay for themselves.**

Agent-native cloud services: wallet-native by default, no signup. Your agent
authenticates and pays with its own wallet — per request, in USDC over
[x402](https://x402.org). Small, composable primitives — encrypted storage, web
access, and more — that an agent wires together.

- 🔑 **Wallet-native identity** — a signable wallet *is* the account; agents just work, no setup.
- 💸 **Pay per request** — settled in USDC over x402; no plans, no invoices.
- 🔒 **Zero-knowledge storage** — AgentKV encrypts client-side (AES-256-GCM); the server never sees your keys or values.

## AgentKV — encrypted memory for agents

An agent-native, encrypted key-value store paid per request over x402. Persistent
cross-session memory, encrypted secret storage, and shared fleet state — keyed by
wallet address and zero-knowledge to the server.

```sh
npx @agentkv/cli set session:42 '{"step":3}'   # encrypted, paid per write
```

Or wire it into any MCP client (Claude Code, Cursor):

```sh
/plugin marketplace add agentx402-ai/claude-plugins
/plugin install agentkv@agentx402
```

[![npm](https://img.shields.io/npm/v/@agentkv/cli?label=%40agentkv%2Fcli)](https://www.npmjs.com/package/@agentkv/cli)
[![license](https://img.shields.io/npm/l/@agentkv/cli)](https://github.com/agentx402-ai/agentkv/blob/main/LICENSE)

## AgentScout — web access for agents

Agent-native web read, extract, and crawl paid per fetch over x402. Fetch any URL
to clean markdown, extract structured JSON against a schema, or crawl a site — no
accounts, no API keys.

```sh
npx @agentscout/cli read https://example.com   # → clean markdown, paid per fetch
```

Or wire it into any MCP client (Claude Code, Cursor):

```sh
/plugin marketplace add agentx402-ai/claude-plugins
/plugin install agentscout@agentx402
```

[![npm](https://img.shields.io/npm/v/@agentscout/cli?label=%40agentscout%2Fcli)](https://www.npmjs.com/package/@agentscout/cli)
[![license](https://img.shields.io/npm/l/@agentscout/cli)](https://github.com/agentx402-ai/agentscout/blob/main/LICENSE)

## Repositories

| Repo | What |
|------|------|
| [**agentkv**](https://github.com/agentx402-ai/agentkv) | Client surface — SDK, CLI, MCP server, and Claude plugin (`@agentkv/client`, `@agentkv/cli`) |
| [**agentscout**](https://github.com/agentx402-ai/agentscout) | Client surface — SDK, CLI, MCP server, and Claude plugin (`@agentscout/client`, `@agentscout/cli`) |
| [**core**](https://github.com/agentx402-ai/core) | Shared x402/EIP-712 platform SDK (`@agentx402-ai/core`) — the payment, auth, and error plumbing both client SDKs build on |
| [**claude-plugins**](https://github.com/agentx402-ai/claude-plugins) | Claude Code plugin marketplace for agentx402 products |

## Links

🌐 [agentx402.ai](https://agentx402.ai) · 📦 [npm](https://www.npmjs.com/package/@agentkv/cli) · ⚡ [x402 protocol](https://x402.org)
