---
name: connection-troubleshooting
description: >
  What to do when a danely-* MCP server will not connect or sign in, keeps
  asking to sign in, lists tools but refuses every call, shows each tool twice,
  or answers 401, 403 or 404. Use it before concluding Danely is down or a tool
  is broken, and before retrying a write after an auth error.
---

# Connecting to Danely, and what to do when it fails

The plugin's one connector, `danely`, reaches Danely's **demo** environment at
`https://dnly-apim-002.azure-api.net/demo/mcp` - every tenant bundle on one address, behind
one sign-in. The web app for the same
environment is `https://demo.brightstone.world`. That host serves the web app only:
it never answers MCP, so never point a connector at it.

When the server cannot be reached at all, it cannot tell you why. This skill is the
client's half; once a call gets through, the platform's own errors and `start_here`
take over.

## First, ask Danely who you are

Call `start_here`. Its identity section says whether your
token resolves to a Danely account:

- **Resolved, with an account and tenant** — the connection is fine. Read the failing
  tool's own error instead.
- **"resolves to no Danely account in this tenant"** — the person has no account in
  demo yet. They need an invitation (its link opens demo.brightstone.world) or to sign
  in at demo.brightstone.world, which finishes setting up the account. A dev account
  does not carry over. Do not try to provision the account from the agent.
- **"The account probe did not complete"** — unknown, not missing. Retry in a few
  seconds; just after a deploy the account lookup can fail briefly.

If `start_here` is not available at all, the `danely` connector is not connected - or
only an old per-bundle server from 0.5 or earlier is (remove those; see below).

## Symptoms

| What you see | What it means | What to do |
|---|---|---|
| `danely` shows as needing authentication in `/mcp` | Not signed in yet, or the session expired | Authenticate it in `/mcp`. One sign-in covers every bundle |
| `401` `{"statusCode":401,"message":"Unauthorized"}` | The gateway refused the token: it expired, or it belongs to a workforce (staff) account, which these routes do not accept | Re-authenticate in `/mcp` with the customer account. Never add an `Authorization` header by hand |
| `SDK auth failed: HTTP 404 … Unexpected EOF` | An auth refusal before sign-in discovery, reported as a 404 | Treat it as a 401 |
| Tools list, but every tool that reads or writes says `Danely.Api returned 403 Forbidden` | The account gate: the token is valid but does not resolve to a usable account | Call `start_here` and follow its answer above |
| One call is refused as not permitted | The account lacks the role or grant | `inspect_actions` shows what is allowed now; an admin can grant the rest |
| A `pending` command never finishes | It is still running, or the connection dropped | Poll `get_command_status` with its `messageStatusId`; stop after a timeout and report it |
| A tool you expect is missing | The list is trimmed to what you may do, or the tool is on the operator routes, which this plugin does not ship | `inspect_actions` on the record says what you may do now; an admin can grant the rest |
| Every tool appears twice | Danely is connected twice: a hand-added claude.ai connector **and** this plugin, or the 0.5 `danely-*` servers beside `danely` | Keep one per environment: remove the hand-added connector or uninstall the plugin, and remove any 0.5 per-bundle server (`danely-core`, `danely-decision`, ...). A connection you added for another environment, such as `danely-dev`, is not a duplicate - keep it. In claude.ai, the custom connector named `danely` that the plugin adds is the plugin's own - keep that one |
| claude.ai shows the Danely platform plugin with **Finish setup** | The plugin's connector - listed in claude.ai as the custom connector `danely` - was removed | Click **Finish setup** and sign in once; that restores the plugin's one connection |
| `404` from `https://dnly-apim-002.azure-api.net/demo/mcp` itself | The gateway is not routing the one address | Report it - an operator's problem. Do not switch to the bundle routes to get past it |
| `search` or `query_graph` returns nothing | Read the hint: it says whether the store is populated and nothing matched, empty for your tenant, or unavailable (503) | Populated: find a better term with `find_text`. Empty or unavailable: an operator's problem — report it |

## What not to do

- Do not paste a token, or add headers, to `.mcp.json` or a connector.
- Do not switch a connector to dev's URLs (no `/demo/`) to get past a demo failure.
  Dev is a different environment with different accounts and records.
- Do not retry a write under a new idempotency key to get past an auth error. Fix the
  connection first, then resend with the **same** key (see `platform-conventions`).
