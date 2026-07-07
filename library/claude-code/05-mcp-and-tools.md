# MCP and tools

MCP (Model Context Protocol) is the open standard for giving Claude access to external
systems — databases, browsers, issue trackers, design tools, internal APIs. Claude Code
is both an MCP client and, via subprocesses, a capable orchestrator of them.

## Adding servers

```bash
claude mcp add github -- npx -y @modelcontextprotocol/server-github
claude mcp add --transport http linear https://mcp.linear.app/mcp
claude mcp list        # see what's connected
```

Scopes: `--scope project` writes `.mcp.json` (committed, whole team gets it),
`--scope user` is just you, default `local` is you + this repo only.

## Choosing servers wisely

- Add servers for systems Claude *acts on* routinely: your issue tracker, your database
  (read-only creds!), browser automation (Playwright) for UI verification.
- Every connected server's tool descriptions consume context. A dozen idle servers can
  eat a large slice of your window before you type a word — connect what you use, prune
  the rest (`claude mcp remove`).
- Prefer official servers where they exist; treat third-party MCP servers like npm
  dependencies: review before trusting, especially anything with write access. Malicious
  tool descriptions are an injection vector.

## Tool hygiene

- **Least privilege**: read-only tokens for read-mostly workflows; scope PATs to the one
  repo; database users with SELECT only.
- **Permissions**: Claude Code asks before using MCP tools; use `/permissions` to allow
  the safe, frequent ones (e.g. `mcp__github__get_*`) and keep writes gated.
- **Untrusted content**: tool results from external systems (issue comments, web pages)
  can contain instructions. If a tool result seems to be steering Claude oddly, stop and
  inspect — don't let "the ticket told me to" pass unexamined.

## CLI as the universal tool

Don't reach for MCP when a CLI already exists — Claude is excellent with CLIs it can call
directly (`aws`, `kubectl`, `psql`, `stripe`). A line in CLAUDE.md ("use `gh` for GitHub
operations") is often worth more than a server. MCP shines when there's no good CLI, when
you need OAuth-managed access, or when structured tool schemas beat parsing text output.

## Headless / programmatic use

`claude -p "prompt"` runs one-shot; combine with `--output-format json` in scripts and
CI. For real applications, use the Claude Agent SDK — same engine, programmable.

Official docs: [MCP in Claude Code](https://code.claude.com/docs/en/mcp) ·
[modelcontextprotocol.io](https://modelcontextprotocol.io)
