# danely-claude-marketplace

Claude Code **marketplace** for the Danely agent experience. It connects Claude Code to Danely's **demo environment** — the Brightstone world, whose web app is [demo.brightstone.world](https://demo.brightstone.world).

This repo is the client-side packaging layer (skills + MCP wiring).  
**Platform truth** for every MCP client remains the generated Danely MCP surface and ADR-256 conventions — this marketplace must not become a second source of truth.

**Private repo.** Staff need GitHub access to `cyconx/danely-claude-marketplace` (org membership or an explicit collaborator grant). Claude Code installs via the staff member's own git credentials — public visibility is not required.

**GitFlow-style branches:** work lands on `develop` via `feature/*` (etc.) PRs; `main` updates only when `develop` is promoted. **`main` is the default branch, so installs and updates take releases only.** New work still branches from `develop`. See [docs/git-flow.md](docs/git-flow.md).

## Install (Claude Code)

```text
/plugin marketplace add cyconx/danely-claude-marketplace
/plugin install danely-platform@danely-claude-marketplace
```

That installs:

1. The `platform-conventions` skill — how to read and write Danely records safely.
2. The `connection-troubleshooting` skill — what to do when a connector will not sign in or refuses calls.
3. **One HTTP MCP server, `danely`**, at demo's one tenant address on the shared non-production gateway: `https://dnly-apim-002.azure-api.net/demo/mcp`. It carries every tool you may use — `core` and all eight tenant domain bundles — behind one sign-in. Sign-in is OAuth through the gateway (no static bearer in the config).

**Why the MCP address is not `demo.brightstone.world`.** That host is the web app, served through Azure Front Door, which cannot carry the streaming MCP uses. MCP's perimeter is the gateway, so demo's MCP routes live there, under `/demo/`. Both are the same demo environment, with the same accounts and records.

## Signing in

**One sign-in.** `/mcp` lists `danely` as needing authentication once; sign in with a **customer identity** (Entra External ID, `danely.ciamlogin.com`), not a workforce account — workforce tokens belong to the operator routes and get 401 here. That one sign-in covers every bundle, so every tool acts as the same person.

**Updating from 0.5 or earlier**, which wired nine servers (`danely-core` plus one per bundle), each signing in on its own: the update replaces them with `danely`. Sign in to it once. If you also added Danely connectors on claude.ai, remove them (see below).

**Demo is not dev.** It has its own sign-in registration and its own accounts. A dev account does not carry over: you need an account in demo (see *Getting a tester in*).

**Use one route per environment in each app.** Claude Code also loads the connectors you added on claude.ai. If you added a Danely connector there by hand for the same environment as this plugin, every tool can appear twice. For that environment, keep the plugin or the hand-added connector, not both. Keep connections to other environments, such as `danely-dev`; they are not duplicates.

**In claude.ai, the plugin's connection is listed as a custom connector.** When the plugin is added to claude.ai, its server shows under Connectors as a custom connector named `danely` (`dnly-apim-002.azure-api.net`), beside the plugin itself. That entry *is* the plugin's connection, not a second one: do not remove it. Removing it disconnects the plugin, which then asks you to **Finish setup** — do that, and sign in once, to get it back.

## What the one connection covers

Everything a person may use in demo's tenant bundles, trimmed to what they may do:

| Bundle | What it is for |
|--------|----------------|
| core | Orientation (`about`, `start_here`), search, reading records, comments, lineage, and the async command protocol (`inspect_actions`, `get_command_status`, `new_idempotency_key`) |
| content | Editorial content |
| decision | Deliberation → decision → outcome |
| files | Uploaded files: scanned, then released or withheld. **An agent cannot upload a file** — `create_fileasset` refuses and asks for a person to upload it in the web app. Agents can release or withhold what people have uploaded |
| policy | Policy ingestion and the control plane |
| risk | Financial actions and insights |
| service-management | Service incidents |
| workflow | Procedures and workflows |
| user-admin | Directory and access: accounts, groups, roles, invitations, grants |

For the aggregates each bundle holds today, read the `danely://bundles` resource or call `about` — the platform generates both, so they are always current. Each bundle also keeps a route of its own, `/demo/mcp/<bundle>`, for a developer who wants one domain; the plugin does not use them.

**Not shipped, on purpose:**

- **The operator routes** (`/demo/mcp/operator/{bundle}`: `core`, `subscription`, `tenant-lifecycle`, `billing-ops`, `support`) — staff-only, workforce Entra sign-in.
- **The reserved tenant bundles** `reporting` and `tenant-config` — they hold no aggregates yet, so they list no tools.

## Claude settings — a custom connector (the same one URL)

If you prefer (or need) to register Danely manually — Claude **Settings → Connectors → Add custom connector** — add **one** connector, *instead of* installing the plugin, not as well. (If the plugin is installed, the `danely` custom connector you see is the plugin's own — see *Signing in*.)

```text
https://dnly-apim-002.azure-api.net/demo/mcp
```

Nothing goes after `/mcp`: that address is exactly the one Danely's sign-in document names, which is what lets one sign-in cover every bundle. If you added the nine per-bundle connectors before (`/demo/mcp/core`, `/demo/mcp/content` and so on), remove them.

Do **not** paste a static API key or header for these URLs — complete the browser sign-in when prompted. After a token refresh, reconnect via `/mcp` (or re-open the connector) so the session picks up the new token. claude.ai connectors cannot be edited: if a URL changes, remove the connector and add it again.

### Getting a tester in (admin, once per tester)

The supported path is an **invitation** — no object ids anywhere:

1. An admin of the demo workspace calls `create_invitation` on `danely-user-admin` with the tester's email, the `grantedRole` and the `targetTenant`. Both references need `targetId` **and** `branchId`, and the tenant must be the admin's own acting tenant (naming another returns `TenantIsolationDenied`).
2. The tester opens the link in the email. It opens demo.brightstone.world, where they sign in or sign up with a customer identity and land in that workspace holding the invited role. The invitation expires after 14 days.
3. The tester installs the plugin and signs in to `danely` once, with that same account.

When a connector will not sign in or refuses calls, the `connection-troubleshooting` skill covers the usual causes. Details: Cyconx repo `docs/operations/demo-environment-runbook.md` (demo's sign-in and routes), `docs/operations/mcp-claude-code-onboarding.md` (invitations, the first-call account gate) and `docs/operations/mcp-dcr-shim-configuration-guide.md` (the sign-in flow and its errors).

## Layout

```text
.claude-plugin/marketplace.json
LICENSE
plugins/
  danely-platform/
    .claude-plugin/plugin.json
    .mcp.json                          # one server: demo's tenant address on the shared gateway
    skills/platform-conventions/SKILL.md
    skills/connection-troubleshooting/SKILL.md
```

## Roadmap (experiment)

| Step | Content |
|------|---------|
| Now | `danely-platform` — conventions and troubleshooting skills, and one connector to demo's one tenant address: one sign-in for every bundle (owner requirement, 2026-11-29) |
| Next | Other AI apps (ChatGPT, Codex, Cursor, GitHub Copilot) — through a fixed set of about ten tools on the same address, for apps that load every tool (ADR-197 Amendment 4) |
| Later | Skills and guides served by Danely itself (ADR-142 prompts, Skills over MCP), so they reach every app, and this plugin carries only the connection |

## Licence

Proprietary — Cyconx / Danely. See [LICENSE](LICENSE).
