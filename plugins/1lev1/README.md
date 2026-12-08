# 1lev1 for your agent

[1lev1](https://1lev1.com) turns shared work into shared ownership, by consent.
A partnership is a **rikma**: the hours partners log on missions, the resources
they bring and the sales they make become each partner's documented share, and
profit splits are signed by everyone they touch.

This package gives an agent the `1lev1-platform` skill for the 1lev1 MCP server,
which teaches it to work the way the platform expects: it prepares, and people
approve. It never votes, signs a split or accepts a proposal for anyone.

What the agent can do with it: a briefing of what waits for you and what silence
will approve and when; mission timers; your share and the rikma's ledger
(read-only); tasks you take and report on; finding a rikma, an opening or a
partner, and applying with your yes; customer leads; planning and processes;
drafting a whole rikma from a repo or a business plan; and the rikma's shop -
products, variants, pictures, stock, orders and shipping.

## Hermes Agent

```bash
hermes plugins install 1lev1
hermes plugins enable 1lev1
```

That brings the skill. The connection is one block in the active profile's
`config.yaml` (`~/.hermes/config.yaml` for the default profile),
kept out of the package on purpose: a server entry inside the package would sit
beside the one you sign in with - two servers, one of them unauthenticated, and
every tool listed twice.

Add the server with OAuth:

```yaml
mcp_servers:
  1lev1:
    url: "https://api.1lev1.com/api/mcp"
    auth: oauth
    trust: untrusted
```

```bash
hermes mcp login 1lev1
```

and `/reload mcp` in chat. Hermes registers itself with 1lev1's authorization
server, opens the sign-in page once, and keeps the token in
that profile's `mcp-tokens/`. No browser (a server, a cron job)? Create an API key at
1lev1.com -> Settings -> API keys and send it as a header from an environment
variable instead of `auth: oauth`:

```yaml
mcp_servers:
  1lev1:
    url: "https://api.1lev1.com/api/mcp"
    trust: untrusted
    headers:
      Authorization: "Bearer ${ONELEV1_API_KEY}"
```

Keep `trust: untrusted` in either form: it makes Hermes ask you before each
call that acts - applying to a mission, changing an order's status, editing
the shop, posting a message.

## Claude Code and other agents

In Claude Code:

```
/plugin marketplace add Avi-ADAM/1lev1-agent
/plugin install 1lev1@1lev1
```

or `npx 1lev1-mcp@2.1.1` (not for Hermes), which signs you in and writes the server,
with your API key, into every agent you have installed. On claude.ai, add a custom connector with the URL
`https://api.1lev1.com/api/mcp`.

## What this package does on your machine

- **Network:** none from the package itself. The server you add talks only to
  `https://api.1lev1.com` (the MCP endpoint and its OAuth endpoints).
- **No code runs locally:** no Python, no shell commands, no background process.
  The package is a skill (Markdown) and its manifest.
- **Credentials:** none are stored in the package. With OAuth, Hermes stores the
  token itself. Every call acts only as the signed-in person; nobody else's data
  is reachable.
- **Writes:** tools that change something for other people prepare a link or a
  proposal that those people approve; silence approves at the rikma's own clock,
  as the platform states on every such item. Full tool reference:
  https://1lev1.com/mcp

## Files

- `plugin.json` - the Agent Plugins v1 manifest (Hermes and others).
- `.claude-plugin/plugin.json` - the Claude Code manifest.
- `skills/1lev1-platform/` - the skill (`SKILL.md`, Hebrew `SKILL_HE.md`,
  `metadata.json`, `references/`).

MIT licensed.
