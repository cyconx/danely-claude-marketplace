---
name: platform-conventions
description: >
  Danely platform conventions shared by every danely-* MCP bundle. Use before
  any create/transition/version write — identity model, Latest vs Fixed,
  inspect_actions pre-flight, async command status, idempotency keys, and the
  one-address connection model.
---

# Danely platform conventions

You are working against **Danely** through **one MCP connection per environment**. The
plugin wires one, `danely`; a desk that also works on another environment connects it beside
this one, under a name that says which it is (`danely-dev`, `danely-demo`). Each connection
carries every tool you may use behind one sign-in: the core tools (orientation, search,
reading records, lineage, and the whole async command protocol) and the tools of every tenant
bundle - content, decision, files, policy, risk, service-management, workflow and user-admin -
trimmed to what you may do (ADR-197 Amendment 4).

**One connection per environment, one person.** Versions 0.5 and earlier connected nine
servers for an environment, `danely-core` plus one per domain bundle, and each signed in on
its own - one session once held two different people. If those per-bundle `danely-*` servers
or claude.ai connectors are still configured for an environment you have now connected once,
remove them: their tools would appear twice, each under its own sign-in. A connection to
**another environment** is not one of them: keep it.

**Telling connections apart.** The tools are the same in every environment, so the
connection's name is what says where a call goes. When unsure which one you are using, call
`start_here`: it names the person and the tenant the connection acts as, and the tenant
differs between environments. Records never cross: an id read through one environment's
connection is not found through another's, so carry ids only within the connection that gave
them.

This is the **tenant** address. The operator perimeter (its own `core`, plus
`subscription`, `tenant-lifecycle`, `billing-ops`, `support`) is a different route family
- `.../mcp/operator/{slug}`, workforce Entra rather than CIAM - and is deliberately
**not** shipped here. The bundle routes (`.../mcp/{bundle}`) also still exist, for a
developer who wants one domain; you do not need them.

Every environment has its own accounts and records, and none is Aspire. Which one a
connection reaches is determined by its address - read it from the connection's settings, or ask
`start_here` - never from this skill. Danely is the system of record - prefer MCP tools over
guessing from memory.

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

1. Call `inspect_actions` on the current version.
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
- on `pending`, poll `get_command_status` with the returned `messageStatusId` until a terminal state (or a timeout)
- on `declined` / `user_declined`, a destructive elicitation was not confirmed — the command never reached the backend; do not treat this as a domain failure
- on an `error` whose category is `unconfirmed`, the call was cut before Danely answered, so it may or may not have landed — see Idempotency below
- on timeout / hang, **stop polling** and escalate (optionally search known-issues first) — do not loop forever
- after `completed`, confirm with a read (`get_by_version` / equivalent) when the next step depends on the new head

## Idempotency

- If you received a `messageStatusId`, do **not** resend — poll `get_command_status`.
- Re-submitting the **same real-world act** after a lost response → **reuse the same `idempotencyKey`**.
- A genuinely new act → mint a new key with **`new_idempotency_key`**. Never write a GUID from memory.

The MCP host keeps one key per tool call across its own retries, so a slow command
does not land twice. When a call is cut before Danely answers, the result is an
`error` envelope with category **`unconfirmed`** (504) that carries the
`idempotencyKey` it was sent under: send the **same call with that key** — if it
landed you get its result, and if not it runs once.

**A retry of a Latest-targeted command can be refused** as "a different request body":
the server resolves the branch head into the request it compares, so if the head moved
between the two attempts the same key no longer matches (#4022, open). An identical create
replays to its original receipt (measured 2026-11-30). After such a refusal, read the
record to see whether the first attempt landed before sending anything again.

A failed command also returns its key, and a same-key retry replays that failure.
So when the error says the failure was temporary, retry with a **new** key. Do not
mint a new key for a call whose outcome you do not know until you have checked that
no record was created (`find_text` / lineage).

## Discovery tax (do this once per session, not every turn)

1. Prefer this skill + `about` / `start_here` over re-deriving conventions. `start_here` says who you are, your tenant and what is waiting for you; pass it `bundle:` for one bundle's types.
2. Use `schema://…` resources when payload shape is unclear.
3. For named graph/query templates (`query_graph`, etc.), use the curated menu — there is no arbitrary Cypher/graph free-for-all.

## Out of scope for this skill

There are no per-bundle skills yet. For what a bundle holds, read the
`danely://bundles` resource or call `about`; for what you may do to a record, call
`inspect_actions`. Platform mechanics stay here.
