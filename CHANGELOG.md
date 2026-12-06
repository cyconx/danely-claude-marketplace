# Changelog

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
