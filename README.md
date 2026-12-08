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
3. Nine HTTP MCP servers — `core` plus the eight tenant domain bundles — at demo's routes on the shared non-production gateway: `https://dnly-apim-002.azure-api.net/demo/mcp/<bundle>`. Sign-in is OAuth through the gateway (no static bearer in the config).

**Why the MCP address is not `demo.brightstone.world`.** That host is the web app, served through Azure Front Door, which cannot carry the streaming MCP uses. MCP's perimeter is the gateway, so demo's MCP routes live there, under `/demo/`. Both are the same demo environment, with the same accounts and records.

## Signing in

Each connector signs in on its own: `/mcp` lists the nine servers as needing authentication. Sign in with a **customer identity** (Entra External ID, `danely.ciamlogin.com`), not a workforce account — workforce tokens belong to the operator routes and get 401 here. After the first sign-in the others finish without a password, one click each in `/mcp`.

**Demo is not dev.** It has its own sign-in registration and its own accounts. A dev account does not carry over: you need an account in demo (see *Getting a tester in*). If you are updating from 0.4 or earlier, which pointed at dev, sign in to each connector again.

**Use one route per app, not both.** Claude Code also loads the connectors you added on claude.ai. If you added Danely connectors there and install this plugin as well, every tool appears twice. Keep one: the plugin, or the claude.ai connectors.

## The bundles

| Name in Claude | Path | What it is for |
|----------------|------|----------------|
| `danely-core` | `/demo/mcp/core` | **Always connect.** Orientation (`about`, `start_here`), search, reading records, comments, lineage, and the async command protocol (`inspect_actions`, `get_command_status`, `new_idempotency_key`) |
| `danely-content` | `/demo/mcp/content` | Editorial content |
| `danely-decision` | `/demo/mcp/decision` | Deliberation → decision → outcome |
| `danely-files` | `/demo/mcp/files` | Uploaded files: scanned, then released or withheld. **An agent cannot upload a file** — `create_fileasset` refuses and asks for a person to upload it in the web app. Agents can release or withhold what people have uploaded |
| `danely-policy` | `/demo/mcp/policy` | Policy ingestion and the control plane |
| `danely-risk` | `/demo/mcp/risk` | Financial actions and insights |
| `danely-service-management` | `/demo/mcp/service-management` | Service incidents |
| `danely-workflow` | `/demo/mcp/workflow` | Procedures and workflows |
| `danely-user-admin` | `/demo/mcp/user-admin` | Directory and access: accounts, groups, roles, invitations, grants |

For the aggregates each bundle holds today, read the `danely://bundles` resource or call `about` — the platform generates both, so they are always current.

**Not shipped, on purpose:**

- **The operator routes** (`/demo/mcp/operator/{bundle}`: `core`, `subscription`, `tenant-lifecycle`, `billing-ops`, `support`) — staff-only, workforce Entra sign-in.
- **The reserved tenant bundles** `reporting` and `tenant-config` — they hold no aggregates yet, so they list no tools.

## Claude settings — custom connectors (same nine URLs)

If you prefer (or need) to register connectors manually — Claude **Settings → Connectors → Add custom connector** — add one connector per bundle. Do this *instead of* installing the plugin, not as well:

| Bundle | URL |
|--------|-----|
| Core (always connect) | `https://dnly-apim-002.azure-api.net/demo/mcp/core` |
| Content | `https://dnly-apim-002.azure-api.net/demo/mcp/content` |
| Decision | `https://dnly-apim-002.azure-api.net/demo/mcp/decision` |
| Files | `https://dnly-apim-002.azure-api.net/demo/mcp/files` |
| Policies | `https://dnly-apim-002.azure-api.net/demo/mcp/policy` |
| Risks | `https://dnly-apim-002.azure-api.net/demo/mcp/risk` |
| Service management | `https://dnly-apim-002.azure-api.net/demo/mcp/service-management` |
| Workflow | `https://dnly-apim-002.azure-api.net/demo/mcp/workflow` |
| Users | `https://dnly-apim-002.azure-api.net/demo/mcp/user-admin` |

Do **not** paste a static API key or header for these URLs — complete the browser sign-in when prompted. After a token refresh, reconnect via `/mcp` (or re-open the connector) so the session picks up the new token. claude.ai connectors cannot be edited: if a URL changes, remove the connector and add it again.

### Getting a tester in (admin, once per tester)

The supported path is an **invitation** — no object ids anywhere:

1. An admin of the demo workspace calls `create_invitation` on `danely-user-admin` with the tester's email, the `grantedRole` and the `targetTenant`. Both references need `targetId` **and** `branchId`, and the tenant must be the admin's own acting tenant (naming another returns `TenantIsolationDenied`).
2. The tester opens the link in the email. It opens demo.brightstone.world, where they sign in or sign up with a customer identity and land in that workspace holding the invited role. The invitation expires after 14 days.
3. The tester installs the plugin and signs in to each connector with that same account.

When a connector will not sign in or refuses calls, the `connection-troubleshooting` skill covers the usual causes. Details: Cyconx repo `docs/operations/demo-environment-runbook.md` (demo's sign-in and routes), `docs/operations/mcp-claude-code-onboarding.md` (invitations, the first-call account gate) and `docs/operations/mcp-dcr-shim-configuration-guide.md` (the sign-in flow and its errors).

## Layout

```text
.claude-plugin/marketplace.json
LICENSE
plugins/
  danely-platform/
    .claude-plugin/plugin.json
    .mcp.json                          # nine demo bundle URLs on the shared gateway
    skills/platform-conventions/SKILL.md
    skills/connection-troubleshooting/SKILL.md
```

## Roadmap (experiment)

| Step | Content |
|------|---------|
| Now | `danely-platform` — conventions and troubleshooting skills, wired to demo's nine bundles |
| Next | Other AI apps (ChatGPT, Codex, Cursor, GitHub Copilot) through the shared Agent Plugins format — once those apps can sign in to the gateway. One sign-in for every bundle instead of nine (owner requirement, 2026-11-29) |
| Later | Skills and guides served by Danely itself (ADR-142 prompts, Skills over MCP), so they reach every app, and this plugin carries only the connection |

## Licence

Proprietary — Cyconx / Danely. See [LICENSE](LICENSE).
