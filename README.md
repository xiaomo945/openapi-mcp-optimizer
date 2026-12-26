# OpenAPI to MCP Schema Optimizer & Token Bloat Minifier (`flyinghippo/openapi-mcp-optimizer`)

[![Glama MCP Server](https://glama.ai/mcp/servers/xiaomo945/openapi-mcp-optimizer/badges/score.svg)](https://glama.ai/mcp/servers/xiaomo945/openapi-mcp-optimizer)

> 🔍 **Glama MCP Listing & Inspector**: Browse tool schemas, inspect quality checks, or test live via [Glama MCP Inspector](https://glama.ai/mcp/inspector) on [https://glama.ai/mcp/servers/xiaomo945/openapi-mcp-optimizer](https://glama.ai/mcp/servers/xiaomo945/openapi-mcp-optimizer).

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-xiaomo945-openapi-mcp-optimizer-4dec14fd/badge.svg)](https://www.tensorblock.co/mcp/servers/github-xiaomo945-openapi-mcp-optimizer-4dec14fd)

Zero-Playwright **Apify Pay-Per-Event (PPE)** Actor & **Model Context Protocol (MCP)** server (`mcpReady: true`) for Cursor, Claude Code, and n8n engineers. Reduces the amount of OpenAPI 3.0/3.1 schema text sent to an agent. Savings depend on the input specification and the operations retained.

- **Run Hosted on Apify Store (Pay-Per-Event)**: [flyinghippo/openapi-mcp-optimizer](https://apify.com/flyinghippo/openapi-mcp-optimizer)
- **Free Browser Companion & Guide**: [PromptVault Token Optimizer](https://tryouraitools.com/tools/promptvault/?utm_source=github&utm_medium=readme&utm_campaign=openapi_mcp_optimizer) · [Cross-LLM Prompt Handoff Context Guide](https://tryouraitools.com/guides/prompt-ops/cross-llm-claude-chatgpt-cursor-handoff-prompt-context-format/?utm_source=github&utm_medium=readme&utm_campaign=openapi_mcp_optimizer) · [Compliance & Security Hub](https://tryouraitools.com/kit/?utm_source=github&utm_medium=readme&utm_campaign=openapi_mcp_optimizer)
- **Offline Usage Kit**: [Claude Code & Multi-Agent Token Cost Guardrail Kit ($49 Gumroad)](https://9062378722276.gumroad.com/l/claude-code-token-cost-guardrail-kit)

## Quick Install in Claude Code / Claude Desktop / Cursor (`mcp.json`)

```json
{
  "mcpServers": {
    "openapi-mcp-optimizer": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.apify.com/?actors=flyinghippo/openapi-mcp-optimizer"]
    }
  }
}
```

Or run locally via stdio without cloud dependencies:

```bash
node src/main.mjs --mcp-stdio
```

## Pay-Per-Event Pricing & MCP Tools

| Tool / PPE Event | Price (USD) | Deterministic Function |
|---|---|---|
| `actor-start` | `$0.0005` | Actor startup / MCP initialization |
| `openapi-minify` | `$0.004` | Parses and dereferences OpenAPI 3.x JSON/YAML (`$ref` resolution), strips verbose `example`/`examples`/`x-*`/`externalDocs`, filters operations, and emits lean MCP tool definitions with `tokenReductionPct` |
| `mcp-bloat-diff` | `$0.003` | Compares baseline vs candidate OpenAPI specs to flag CI/CD context token growth and per-tool token bloat |
| `generate-mcp-bundle` | `$0.006` | Generates ready-to-paste `mcpServers` JSON, stdio server preview, and minified tool schemas |

## Team Prompt-Cache & Offline Compliance Suites

Upgrade team prompt-cache & MCP security via our $49 Claude Code Token Cost Guardrail Kit or $99 Enterprise MCP Security Kit at:
- https://tryouraitools.com/kit/?utm_source=github&utm_medium=readme&utm_campaign=openapi_mcp_optimizer

## Local Verification

```bash
npm test
```

## Free 2027 AI Compliance Checklists (Gist)

- **EU AI Act Art.50 & Annex III Compliance Checklist (1-Page Gist)**: https://gist.github.com/xiaomo945/ead5d57dade794de1f6aa01ba7303e09
- **2027 B2B Micro-SaaS Security & SOC 2 Readiness Checklist (1-Page Gist)**: https://gist.github.com/xiaomo945/011611efb55320887d0dc8bdb3c17bcc
- **All 10 Free 2027 Compliance & Security Checklists (Master Index Gist)**: https://gist.github.com/xiaomo945/1f9313d6413dcced0ee33b0f5e3bfce5
- **Free 1-Page 2027 B2B MSA, DPA & Mutual NDA Redline Playbook (Gist)**: https://gist.github.com/xiaomo945/27e3193075a6d0919eeba53def9fef93

## 2027 Empirical Benchmark: MCP Schema Token Tax & Cache Invalidation (n=32 npm MCP Servers)
- **Full Interactive Report (TryOurAITools)**: [https://tryouraitools.com/research/mcp-schema-token-tax-benchmark-2027/](https://tryouraitools.com/research/mcp-schema-token-tax-benchmark-2027/?utm_source=github&utm_medium=readme&utm_campaign=reportB_mcp_tax)
- **Open Sanitized CSV & SVGs (GitHub Gist)**: [https://gist.github.com/xiaomo945/2844672bc7b16f9b1f8c8e3eaef50a71](https://gist.github.com/xiaomo945/2844672bc7b16f9b1f8c8e3eaef50a71)
