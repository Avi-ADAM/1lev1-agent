# PR to NousResearch/hermes-agent

**Title:** `feat(plugin-catalog): add 1lev1 (consent-based partnerships, hosted MCP)`

**File:** `plugin-catalog/1lev1.yaml` = `catalog/hermes/1lev1.yaml` without the
three comment lines. A later skill update = push here, then a new PR that bumps
only `sha` and `version` (rule 4).

---

## What does this PR do?

Adds one community-tier entry, `plugin-catalog/1lev1.yaml`, for 1lev1: a portable Agent Plugins v1 package (`plugin.json` plus one skill, configuration only) for [1lev1.com](https://1lev1.com), a platform for consent-based partnerships ("rikmas"): the hours partners log on missions, the resources they bring and the sales they make become each partner's documented share, and profit splits are signed by everyone they touch.

The skill teaches the agent to work the 1lev1 MCP server the way the platform expects: a briefing of what waits for the user (and which items silence will approve, and when), mission timers, tasks, candidacies, leads, planning, and the partnership's shop. Every act that touches another member is prepared for that member's consent; the agent never votes, signs a split or accepts a proposal for anyone.

- Repo: https://github.com/Avi-ADAM/1lev1-agent, `subdir: plugins/1lev1`, pinned to the full SHA `eef5e4fe2da86e5fdb39f667948fd1c6e2f12f3e`
- Endpoint: `https://api.1lev1.com/api/mcp` (Streamable HTTP)
- Auth: MCP OAuth 2.1 with Dynamic Client Registration and PKCE (S256), or an API key as a bearer token. No key or secret in the package.
- Surfaces used: one skill (`skills/1lev1-platform/`). No tools, hooks or middleware are registered by the package, so `capabilities` is empty.
- The same server is listed in the official MCP Registry as `io.github.Avi-ADAM/1lev1`, and the same skill ships as a Claude Code plugin from this repository and with the `1lev1-mcp` npm package.
- Submitted by the repository owner; 1lev1 is our service (rule 5).

**Why no `mcp.json`.** The portable `mcp.json` has no auth field, and an unauthenticated entry beside the user's `auth: oauth` entry would list every tool twice, one copy answering 401. So the package carries the skill only, and the connection is one `mcp_servers.1lev1` entry (in `known_issues` and the package README). The skill checks the connection first and offers that entry.

### Disclosure (rule 13)

- **Network:** the package makes no calls. The server the user adds talks only to `https://api.1lev1.com` (MCP endpoint and its OAuth endpoints), operated by 1lev1.
- **Credentials:** OAuth tokens are stored by Hermes (`hermes mcp login 1lev1`). The package stores none. Every call acts only as the signed-in person.
- **Writes:** tools that affect other members create proposals those members approve; the platform's rule is that silence approves at the partnership's own consent clock, and the skill tells the agent to say so on every such item.
- No local code, no shell commands, no background process, no telemetry, no self-update, no binaries. The remote tool list can change without a new pin.

## Related Issue

None - a new catalog entry.

## Type of Change

- [x] ✨ New feature (non-breaking change that adds functionality)

## Changes Made

- `plugin-catalog/1lev1.yaml` (new)

## How to Test

1. `hermes plugins install 1lev1` and `hermes plugins enable 1lev1`; `skills_list` shows `1lev1-platform`.
2. Add to the active profile's `config.yaml` (`~/.hermes/config.yaml` for the default profile):
   ```yaml
   mcp_servers:
     1lev1:
       url: "https://api.1lev1.com/api/mcp"
       auth: oauth
       trust: untrusted
   ```
   then `hermes mcp login 1lev1` (sign up or in at 1lev1.com) and `/reload mcp`.
3. Ask "what is waiting for me on 1lev1?" - the agent calls `getMyUpdatesTool`. Without signing in, `getPlatformInfo` answers and any account tool returns 401 with `WWW-Authenticate` pointing at `https://api.1lev1.com/.well-known/oauth-protected-resource`.

## Checklist

### Code

- [x] I've read the Contributing Guide and the plugin catalog admission policy
- [x] My commit messages follow Conventional Commits
- [x] I searched for existing PRs to make sure this isn't a duplicate
- [x] My PR contains **only** changes related to this feature
- [ ] I've run `just test` - N/A (one YAML entry; the catalog CI validates it)
- [ ] `just check` passes - left to CI
- [ ] I've added tests - N/A
- [ ] I've tested on my platform - `hermes plugins validate` not run locally; the catalog CI runs it on this PR. `plugin.json` validates against `https://agent-plugins.org/schemas/1.0.0/plugin.schema.json`.

### Documentation & Housekeeping

- [x] Documentation: the package README covers install, connection and disclosure - N/A in this repo
- [x] Config keys - N/A
- [x] Architecture/workflows - N/A
- [x] Cross-platform impact - N/A (no local code)
- [x] Tool descriptions/schemas - N/A
