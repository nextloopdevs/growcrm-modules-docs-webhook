---
title: Event reference
description: The five-key model shared by every resource, and where to find each resource's full payload reference.
---

# Event reference

All events share the envelope described in **[Getting started](/getting-started)**:
`{ event, id, created, data }`. `id` is always the id of the resource the event is about.

This page explains the shape every resource follows. For a specific resource's exact fields, its
list of `change`/`field`/`activity` values, and full example payloads, go to its own page — linked
in the table below.

## The five keys per resource

Every resource exposes up to five subscribable keys. Instead of a long list of narrow keys, related
changes are grouped and a discriminator inside `data` tells you exactly what happened:

| Key | Fires when | Discriminator | `data` |
|---|---|---|---|
| `<resource>.created` | a record is created (including via clone/duplicate) | — | the full resource object |
| `<resource>.updated` | a **significant** change to an existing record | `data.change` | `change` + the full resource object under the resource's name |
| `<resource>.deleted` | a record is deleted | — | `{ "id": <deleted id> }` |
| `<resource>.sundry` | a **minor** field edit (cosmetic/descriptive) | `data.field` | `field` + the full resource object under the resource's name |
| `<resource>.activity` | a child record (comment / attachment / log / reply) is added, updated or deleted | `data.type` + `data.action` | `type`, `action`, `item` |

Subscribe once to `<resource>.updated` and branch on `data.change` — you do not need a separate
subscription per change type. The same is true for `.sundry` (branch on `data.field`) and
`.activity` (branch on `data.type` + `data.action`).

- **`.updated`/`.sundry`** always carry the **complete, current** resource object — not a diff.
  Whatever single thing changed, `data.<resource>` reflects the record's full state afterwards.
- **`.activity`**'s `data.item` shape depends on `data.type` (`comment`, `attachment`, `file`,
  `log`, or `reply`) — see the resource's own page for which types it produces and their exact
  fields, including which delete actions carry a full item vs. just `{ "id": ... }`.

> **Deletion events** (`*.deleted`) fire *after* the record is gone, so `data` is just
> `{ "id": <deleted id> }`.

## Dates

The envelope's top-level `created` field is ISO 8601 with a UTC offset
(`2026-07-13T10:15:00+00:00`). Inside `data`, it depends on the field: any `created`/`updated`
timestamp that names a record's own creation/update — the resource's `dates.created`/`dates.updated`,
**and** the `created` field on `.activity` items (comment/attachment/log/reply) — is ISO 8601 **with
microseconds and a literal `Z`** (`2026-07-13T10:15:00.000000Z`). Every one of these models (`Client`,
`Lead`, `Comment`, `Attachment`, `LeadLog`, `TicketReply`, etc.) recasts its create/update columns to
Carbon instances via Eloquent's `CREATED_AT`/`UPDATED_AT` constants, which is what produces this
format instead of a plain string. Every other date/time field (due dates, sent dates, expiry dates,
a ticket's `last_updated`, etc.) is a raw database value — `Y-m-d H:i:s` for timestamps, `Y-m-d` for
date-only fields — not reformatted at all. Check each resource's own page for exactly which fields
are which; don't assume from the field name alone.

## Resources

| Resource | Keys | Details |
|---|---|---|
| Clients | created, updated, deleted, sundry, activity | **[Clients →](/clients)** |
| Leads | created, updated, deleted, sundry, activity | **[Leads →](/leads)** |
| Projects | created, updated, deleted, sundry, activity | **[Projects →](/projects)** |
| Tasks | created, updated, deleted, sundry, activity | **[Tasks →](/tasks)** |
| Estimates | created, updated, deleted, sundry, activity | **[Estimates →](/estimates)** |
| Proposals | created, updated, deleted, sundry | **[Proposals →](/proposals)** |
| Contracts | created, updated, deleted, sundry | **[Contracts →](/contracts)** |
| Invoices | created, updated, deleted, sundry, activity | **[Invoices →](/invoices)** |
| Payments | created, updated, deleted, sundry | **[Payments →](/payments)** |
| Tickets | created, updated, deleted, sundry, activity | **[Tickets →](/tickets)** |
| Expenses | created, updated, deleted, sundry, activity | **[Expenses →](/expenses)** |

Proposals, Contracts and Payments have no `.activity` key — none of the three has comments,
attachments, or logs in core.
