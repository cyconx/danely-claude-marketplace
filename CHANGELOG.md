# Changelog

## 0.6.2

- **The conventions fit every environment** (Cyconx #5292, found in the 17 Dec smoke
  test). `platform-conventions` names no environment's gateway: it says the plugin wires
  one connection, `danely`, that a desk may connect another environment beside it under
  its own name (`danely-dev`, `danely-demo`), and how to tell them apart - by the name, or
  by asking `start_here`, which names the person and tenant a connection acts as. Ids
  never cross environments. It no longer tells you to remove other `danely-*` servers:
  only 0.5's per-bundle servers for the same environment.
- `connection-troubleshooting`: "every tool appears twice" keeps a connection to another
  environment. No change to the address.

## 0.6.1

- **In claude.ai, the plugin's connection is listed as a custom connector** named
  `danely`. README and `connection-troubleshooting` now say so: that entry is the
  plugin's own, not a duplicate. Removing it disconnects the plugin, which then asks
  you to **Finish setup**; doing so and signing in once restores it (found
  2026-12-12, Cyconx #4944). No change to the address.

## 0.6.0

- **One connector, one sign-in.** The nine per-bundle servers (`danely-core` plus one
  per domain bundle) become one, `danely`, at demo's one tenant address:
  `https://dnly-apim-002.azure-api.net/demo/mcp`. It carries every tool a person may
  use, core included, behind one sign-in, so every tool acts as the same person
  (ADR-197 Amendment 4, Cyconx #4693). After updating, sign in to `danely` once, and
  remove any Danely connectors you added on claude.ai.
- `platform-conventions`: the connection model is one address; the "connect core as
  well" warnings go. New: a retry of a Latest-targeted command can be refused as a
  different request body (Cyconx #4022, open); an identical create replays to its
  original receipt.
- `connection-troubleshooting`: symptoms rewritten for one connector, including tools
  shown twice by a leftover 0.5 server and a 404 from the address itself.
- README: one install, one sign-in, one custom-connector URL; the bundle table says
  what the one connection covers.
- `main` is now the repository's default branch, so installs and marketplace
  updates take promoted releases only, not every merge to `develop`. No plugin
  change, so no version bump.

## 0.5.0

- **The connectors move from dev to demo**, the Brightstone world, whose web app is
  `demo.brightstone.world`. The nine URLs are now
  `https://dnly-apim-002.azure-api.net/demo/mcp/<bundle>`. Demo has its own sign-in and
  its own accounts, so after updating, sign in to each connector again, with an
  account that exists in demo. The MCP address is on the gateway, not
  `demo.brightstone.world`, because that host is the web app behind Front Door, which
  cannot carry MCP's streaming.
- New skill, `connection-troubleshooting`: what each sign-in and connection symptom
  means and what to do, starting from `start_here`'s identity answer.
- README: use one route per app (claude.ai connectors and the plugin together show
  every tool twice); an agent cannot upload to `danely-files`; the roadmap drops
  client-side hooks in favour of other AI apps and skills served by Danely itself.

## 0.4.0

- Add the `danely-files` connector (`/mcp/files` — uploaded files, scanned then
  released or withheld). The plugin now wires all nine tenant bundles: `core` plus
  the eight domain bundles.
- README: one table of every connector and what it is for, and why the operator
  routes and the reserved bundles (`reporting`, `tenant-config`) are not shipped;
  "eight" and "six prod-APIM bundle URLs" corrected to nine on the non-production
  gateway; sign-in notes for nine connectors.
- README: a tester gets access by **invitation** (`create_invitation`). The old
  steps created an account by object id with `create_account`, which was a
  dev-only fallback and is no longer a tool name.
- Skill: list `danely-files`; the idempotency section now describes the platform
  as it is (one key per tool call across retries, `unconfirmed` with its key, a
  same-key retry replays a failure) and drops the replay "sharp edge" that has been
  fixed; stop pointing at per-bundle skills that do not exist.

## 0.3.2

- The gateway is described as non-production, routing to dev — it was described
  as production.

## 0.3.1

- Connectors move to the new gateway, `dnly-apim-002.azure-api.net`.

## 0.3.0

- Connect to `danely-core` as well as your domain bundle (ADR-197 Amendment 3).
- Add the `danely-service-management` connector; say why the operator bundles are
  absent.
- GitFlow-style branch workflow: `develop` integration branch, Actions gates for
  PR topology + version lockstep (`docs/git-flow.md`).

## 0.2.1

- Skill accuracy pass from live APIM probes: nested vs top-level `branchId`,
  `inspect_actions` is necessary≠sufficient, idempotency-replay sharp edge,
  `user_declined` elicitation note
- Document prod-APIM-only wiring; private-repo install premise
- Align keywords; add `homepage`/`repository`; add LICENSE
- Bump versions in all three lockstep places; fix CLAUDE.md maintenance note

## 0.2.0

- Wire six APIM MCP bundles in `plugins/danely-platform/.mcp.json` (OAuth, no static headers)
- Document Settings → Connectors custom-connector URLs for staff testing
- Bump `danely-platform` to 0.2.0

## 0.1.0

- Initial marketplace scaffold
- `danely-platform` plugin with `platform-conventions` skill
