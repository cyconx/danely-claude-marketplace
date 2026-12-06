# danely-claude-marketplace

Claude Code **marketplace** for the Danely agent experience (internal staff testing against the non-production Azure APIM gateway, whose MCP routes reach Danely's dev environment).

This repo is the client-side packaging layer (skills + MCP wiring).  
**Platform truth** for every MCP client remains the generated Danely MCP surface and ADR-256 conventions — this marketplace must not become a second source of truth.

**Private repo.** Staff need GitHub access to `cyconx/danely-claude-marketplace` (org membership or an explicit collaborator grant). Claude Code installs via the staff member's own git credentials — public visibility is not required.

**GitFlow-style branches:** work lands on `develop` via `feature/*` (etc.) PRs; `main` updates only when `develop` is promoted. See [docs/git-flow.md](docs/git-flow.md). Default branch for new work is `develop`.

## Install (Claude Code)

```text
/plugin marketplace add cyconx/danely-claude-marketplace
/plugin install danely-platform@danely-claude-marketplace
```

That installs:

1. The `platform-conventions` skill  
2. Nine HTTP MCP servers — `core` plus the eight tenant domain bundles — pointing at the **non-production APIM gateway** (`dnly-apim-002.azure-api.net`), whose routes reach the dev environment. Sign-in is OAuth through the gateway's DCR shim (no static bearer in the config). This is not environment-agnostic; local Aspire uses different URLs.

Each connector signs in on its own: `/mcp` lists the nine servers as needing authentication. Sign in with a **customer identity** (Entra External ID, `danely.ciamlogin.com`), not a workforce account — workforce tokens belong to the operator routes (`/mcp/operator/{bundle}`) and get 401 on these tenant routes. After the first sign-in the others finish without a password, one click each in `/mcp`.

Enable marketplace auto-update under `/plugin` → Marketplaces if you want pulls on new tags.

## The bundles

| Name in Claude | Path | What it is for |
|----------------|------|----------------|
| `danely-core` | `/mcp/core` | **Always connect.** Orientation (`about`, `start_here`), search, reading records, comments, lineage, and the async command protocol (`inspect_actions`, `get_command_status`, `new_idempotency_key`) |
| `danely-content` | `/mcp/content` | Editorial content |
| `danely-decision` | `/mcp/decision` | Deliberation → decision → outcome |
| `danely-files` | `/mcp/files` | Uploaded files: scanned, then released or withheld |
| `danely-policy` | `/mcp/policy` | Policy ingestion and the control plane |
| `danely-risk` | `/mcp/risk` | Financial actions and insights |
| `danely-service-management` | `/mcp/service-management` | Service incidents |
| `danely-workflow` | `/mcp/workflow` | Procedures and workflows |
| `danely-user-admin` | `/mcp/user-admin` | Directory and access: accounts, groups, roles, invitations, grants |

For the aggregates each bundle holds today, read the `danely://bundles` resource or call `about` — the platform generates both, so they are always current.

**Not shipped, on purpose:**

- **The operator routes** (`/mcp/operator/{bundle}`: `core`, `subscription`, `tenant-lifecycle`, `billing-ops`, `support`) — staff-only, workforce Entra sign-in.
- **The reserved tenant bundles** `reporting` and `tenant-config` — they hold no aggregates yet, so they list no tools.

## Claude settings — custom connectors (same nine URLs)

If you prefer (or need) to register connectors manually — Claude **Settings → Connectors → Add custom connector** — add one connector per bundle:

| Bundle | URL |
|--------|-----|
| Core (always connect) | `https://dnly-apim-002.azure-api.net/mcp/core` |
| Content | `https://dnly-apim-002.azure-api.net/mcp/content` |
| Decision | `https://dnly-apim-002.azure-api.net/mcp/decision` |
| Files | `https://dnly-apim-002.azure-api.net/mcp/files` |
| Policies | `https://dnly-apim-002.azure-api.net/mcp/policy` |
| Risks | `https://dnly-apim-002.azure-api.net/mcp/risk` |
| Service management | `https://dnly-apim-002.azure-api.net/mcp/service-management` |
| Workflow | `https://dnly-apim-002.azure-api.net/mcp/workflow` |
| Users | `https://dnly-apim-002.azure-api.net/mcp/user-admin` |

Do **not** paste a static API key or header for these URLs — complete the browser sign-in when prompted. After a token refresh, reconnect via `/mcp` (or re-open the connector) so the session picks up the new token.

### Getting a tester in (admin, once per tester)

The supported path is an **invitation** — no object ids anywhere:

1. An admin calls `create_invitation` on `danely-user-admin` with the tester's email, the `grantedRole` and the `targetTenant`. Both references need `targetId` **and** `branchId`, and the tenant must be the admin's own acting tenant (naming another returns `TenantIsolationDenied`).
2. The tester opens the link in the email and signs in or signs up with a customer identity. They land in that tenant holding the invited role. The invitation expires after 14 days.
3. The tester installs the plugin and signs in to each connector with that same account.

Details: Cyconx repo `docs/operations/mcp-claude-code-onboarding.md` (invitations, the first-call account gate, troubleshooting) and `docs/operations/mcp-dcr-shim-configuration-guide.md` (the sign-in flow and its errors).

## Layout

```text
.claude-plugin/marketplace.json
LICENSE
plugins/
  danely-platform/
    .claude-plugin/plugin.json
    .mcp.json                          # nine bundle URLs on the non-production gateway
    skills/platform-conventions/SKILL.md
```

## Roadmap (experiment)

| Step | Content |
|------|---------|
| Now | `danely-platform` — conventions skill + APIM MCP wiring |
| Next | Per-bundle skills |
| Later | Hooks/scripts (pre-flight, Latest/Fixed retry, wait/poll) — move instructions currently in the skill into enforced hooks |

## Licence

Proprietary — Cyconx / Danely. See [LICENSE](LICENSE).
