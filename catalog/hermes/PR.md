# PR to NousResearch/hermes-agent

**Title:** `plugin-catalog: add 1lev1`

**Steps**

1. Done for 0.2.0: `sha` is the commit that holds `plugins/1lev1`. For a later
   update, push first and put the new full SHA there.
2. Validate locally (needs Hermes):
   `hermes plugins validate ./plugins/1lev1 --install-deps` and
   `hermes plugins doctor ./plugins/1lev1 --ci`.
3. Fork `NousResearch/hermes-agent`, add exactly one file,
   `plugin-catalog/1lev1.yaml` (the content of `catalog/hermes/1lev1.yaml`
   without the comment lines), and open the PR with the body below.
4. A later skill update = push here, then a new PR that bumps only `sha` and
   `version` (rule 4).

**Body**

Adds 1lev1, a portable Agent Plugins v1 package (`plugin.json` + one skill)
for [1lev1.com](https://1lev1.com), a platform for consent-based partnerships.
The skill teaches the agent to use the 1lev1 MCP server
(`https://api.1lev1.com/api/mcp`, streamable HTTP, OAuth with dynamic client
registration): a briefing of what waits for the user, mission timers, tasks,
candidacies, leads and a shop, with every act that touches another member
prepared for that member's consent.

- Submitted by the repository owner (rule 5).
- Disclosure (rule 13): the package runs no code - no Python, no shell
  commands, no background process, no network calls of its own. It ships no
  MCP server entry and stores no credentials; the user adds the server to
  `config.yaml` with `auth: oauth` and Hermes keeps the token (rule 11). The
  server talks only to `api.1lev1.com`.
- No self-update, no core overrides, no binaries. `capabilities` are empty
  because the package registers no tools or hooks of its own.
- No `requires_hermes` floor: it needs only portable-package support. Happy to
  add one if you prefer.
