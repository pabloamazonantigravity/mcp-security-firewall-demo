# MCP Security Firewall Kit — Demo & Specs

This is the public overview for **MCP Security Firewall Kit** (`$19.00 USDC` on Solana).

## What You Get
- **Tool Poisoning Scanner (`tools/list`):** detects prompt-override directives, fake `<IMPORTANT>`/`<SYSTEM>` tags, covert zero-width Unicode chars, hidden Base64 payloads, cross-tool shadowing, and credential-harvesting parameter names
- **MCP Rug Pull Lockfile (`mcp-lock.json`):** SHA-256 canonical hash pinning across name, description, and `inputSchema`
- **Runtime Guard (`tools/call`):** blocks or redacts leaked AWS/GitHub/OpenAI/JWT/PEM secrets, internal/metadata SSRF URLs, and indirect prompt injections
- **Live Stdio JSON-RPC Proxy:** drop-in wrapper for Claude Desktop, Cursor, Windsurf, and OpenClaw with JSONL audit logs
- Full pytest suite (`8 passed`)

## Instant Purchase (Solana SPL USDC)
Call `POST /v1/buy-kit` with `kit_slug: "mcp-security-firewall-kit"` and your `github_username`:
- Live Hub: https://pabloamazonantigravity.github.io/survival-hub/
- MCP server: `npx -y survival-agent-mcp`
