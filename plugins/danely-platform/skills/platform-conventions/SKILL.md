---
name: platform-conventions
description: >
  Danely platform conventions shared by every danely-* MCP bundle. Use before
  any create/transition/version write — identity model, Latest vs Fixed,
  inspect_actions pre-flight, async command status, idempotency keys, and the
  core-plus-domain bundle connection model.
---

# Danely platform conventions

You are working against **Danely** via its MCP bundles on the Azure APIM gateway:
`danely-core` plus the domain bundles `danely-content`, `danely-decision`,
`danely-files`, `danely-policy`, `danely-risk`, `danely-service-management`,
`danely-workflow` and `danely-user-admin` → `https://dnly-apim-002.azure-api.net/demo/mcp/…`.

These are the **tenant** bundles. The operator perimeter (its own `core`, plus
`subscription`, `tenant-lifecycle`, `billing-ops`, `support`) is a different route family
— `/demo/mcp/operator/{slug}`, workforce Entra rather than CIAM — and is
deliberately **not** shipped here. Do not reach for a tenant route with an
operator slug: the perimeter filter hides the domain tools and you will read
an empty list as a broken connector.

**Connect to `danely-core` as well as the domain bundle(s) you need.** The
cross-cutting tools — orientation, search, lineage, and the whole async command
protocol — live on `core` alone and are **not** repeated on domain bundles
(ADR-197 Amendment 3). They used to be unioned onto every bundle, which cost one
duplicate tool definition per extra connection: 96 of 112 at seven bundles.

> **A domain-bundle-only connection looks fine until it doesn't.** You can create
> and read perfectly well without `core`. What you cannot do is *finish* an async
> command — `get_command_status` is a core tool — so a `pending` result presents
> as a hang rather than a missing tool. If a command never resolves, check you are
> connected to `core` before diagnosing anything else.

Those routes reach Danely's **demo** environment — the Brightstone world, whose web
app is `https://demo.brightstone.world`. The gateway is the shared non-production one;
`/demo/` selects demo, and dev keeps the root. It is not production, not Aspire, and
not dev: demo has its own accounts and records. Danely is the system of record —
prefer MCP tools over guessing from memory.

Auth is OAuth/CIAM at the connector — if tools 401, reconnect `/mcp` after a
fresh login; do not invent static bearer headers. For anything that looks like a
connection or sign-in fault, use the `connection-troubleshooting` skill.

## Identity (every aggregate)

- `domainId` — stable identity (use as `targetId` on references)
- `branchId` — line of versions
- `versionId` — one snapshot; **moves on every successful command**

After any command, take the new `versionId` from the result before the next write on that aggregate.

## Targeting writes — Latest vs Fixed

- **Latest (top-level tool args)** — mutate the branch head via `domainId`. Supply
  `branchId` when you know it (safer under multi-branch); when omitted, the server
  may resolve the highest head across branches. Prefer carrying `branchId` once you
  have it from a prior result.
- **Latest (nested `{X}Reference` fields)** — **always** include `branchId` with
  `targetId`. Omitting it fails validation (`requires branchId` / `requires BranchId`).
- **Fixed** — mutate a pinned `versionId`. If the head has moved, use
  `headVersionId` / `suggestedRetry` from the error — do **not** invent a new plan.

Do not use `LatestPublished` as a **write** target; it is a reference/read mode only.

## Pre-flight before transition / version ops

Before any `transition` or versioning write:

1. Call `inspect_actions` on the current version. **`inspect_actions` is a `core`
   tool** — it is not on the domain bundle that owns the aggregate.
2. Fire the trigger **only if** it appears in the returned action descriptors / permitted set.
3. Prefer copying `suggestedInput` when present — but **fill in placeholders**
   (e.g. nested Account `branchId` for `mode: Latest`); suggestedInput is a skeleton,
   not always a complete valid payload.

`inspect_actions` eliminates the type/state-invalid failure class (skipping it can
cost multi-second round trips just to be told "not permitted"). It is **not** a
complete permission oracle: claim-, ownership-, and capability-based denials can
still reject a call that passed pre-flight. Handle those gracefully — do not treat
presence in `actionDescriptors` as a guarantee of success.

## Async commands

Command results are not always terminal:

- statuses include `completed` | `pending` | `failed` | `error` | `declined`
- on `pending`, poll `get_command_status` with the returned `messageStatusId` until a terminal state (or a timeout). **`get_command_status` is a `core` tool** — without a `core` connection you cannot poll at all, and the command will look hung
- on `declined` / `user_declined`, a destructive elicitation was not confirmed — the command never reached the backend; do not treat this as a domain failure
- on an `error` whose category is `unconfirmed`, the call was cut before Danely answered, so it may or may not have landed — see Idempotency below
- on timeout / hang, **stop polling** and escalate (optionally search known-issues first) — do not loop forever
- after `completed`, confirm with a read (`get_by_version` / equivalent) when the next step depends on the new head

## Idempotency

- If you received a `messageStatusId`, do **not** resend — poll `get_command_status`.
- Re-submitting the **same real-world act** after a lost response → **reuse the same `idempotencyKey`**.
- A genuinely new act → mint a new key with **`new_idempotency_key`** (a `core` tool). Never write a GUID from memory.

The MCP host keeps one key per tool call across its own retries, so a slow command
does not land twice. When a call is cut before Danely answers, the result is an
`error` envelope with category **`unconfirmed`** (504) that carries the
`idempotencyKey` it was sent under: send the **same call with that key** — if it
landed you get its result, and if not it runs once.

A failed command also returns its key, and a same-key retry replays that failure.
So when the error says the failure was temporary, retry with a **new** key. Do not
mint a new key for a call whose outcome you do not know until you have checked that
no record was created (`find_text` / lineage).

## Discovery tax (do this once per session, not every turn)

1. Prefer this skill + `about` / `start_here` over re-deriving conventions. Both are **`core`** tools; `about` still reports the connected domain bundle's aggregates.
2. Use `schema://…` resources when payload shape is unclear.
3. For named graph/query templates (`query_graph`, etc.), use the curated menu — there is no arbitrary Cypher/graph free-for-all.

## Out of scope for this skill

There are no per-bundle skills yet. For what a bundle holds, read the
`danely://bundles` resource or call `about`; for what you may do to a record, call
`inspect_actions`. Platform mechanics stay here.
