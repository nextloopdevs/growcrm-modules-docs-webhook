---
title: Projects
description: Payload reference for project.created, project.updated, project.sundry, project.activity and project.deleted webhooks.
---

# Projects

> New to webhooks? Start with **[Getting started](/getting-started)** (envelope, delivery, retries)
> and **[Verification](/verification)** (confirming a request came from Grow CRM). Those conventions
> apply to every event below and are not repeated here.

Projects expose all five keys: `project.created`, `project.updated`, `project.deleted`,
`project.sundry`, `project.activity`.

## The project object

Every key except `.deleted` carries this shape, either flat (`.created`) or nested under `project`
(`.updated`/`.sundry`):

```json
{
  "id": 305,
  "title": "Website Redesign",
  "description": "Full site rebuild.",
  "status": "in_progress",
  "active_state": "active",
  "progress": 40,
  "client": { "id": 12, "name": "Acme Inc" },
  "category": { "id": 2, "name": "Design" },
  "dates": {
    "start": "2026-07-01",
    "due": "2026-09-01",
    "created": "2026-06-28T10:00:00.000000Z",
    "updated": "2026-07-16T08:12:00.000000Z"
  },
  "assigned": [ { "id": 34, "name": "John Smith" } ],
  "tags": ["priority"]
}
```

| Field | Type | Notes |
|---|---|---|
| `id` | integer | `project_id`. |
| `title` | string | |
| `description` | string\|null | |
| `status` | string | |
| `active_state` | string | `active` or `archived`. |
| `progress` | integer | 0–100. |
| `client` | object | `{ id, name }`. |
| `category` | object | `{ id, name }`. |
| `dates` | object | `start`, `due` are raw dates (date only); `created`, `updated` are ISO 8601 with microseconds (`Project` recasts these via `CREATED_AT`/`UPDATED_AT`). |
| `assigned` | array | `[{ id, name }]`, one per assigned user. |
| `tags` | array of strings | |

## `project.created`

Fires when a project is created, **including via clone**. `data` is the full project object above.

```json
{
  "event": "project.created",
  "id": 305,
  "created": "2026-07-16T08:00:00+00:00",
  "data": {
    "id": 305,
    "title": "Website Redesign",
    "description": null,
    "status": "not_started",
    "active_state": "active",
    "progress": 0,
    "client": { "id": 12, "name": "Acme Inc" },
    "category": { "id": 1, "name": "Default" },
    "dates": { "start": null, "due": null, "created": "2026-07-16T08:00:00.000000Z", "updated": "2026-07-16T08:00:00.000000Z" },
    "assigned": [],
    "tags": []
  }
}
```

## `project.updated`

Fires on a significant change. `data.change` tells you which; `data.project` is the full object.

| `change` | Fires when |
|---|---|
| `edited` | The main project edit form is saved. |
| `status` | The project's status changes. |
| `progress` | The project's progress percentage changes. |
| `assigned` | The project's assigned user(s) change. |
| `automation` | The project's automation settings are updated. |
| `active_state` | The project is archived or restored. |

```json
{
  "event": "project.updated",
  "id": 305,
  "created": "2026-07-16T08:05:00+00:00",
  "data": {
    "change": "progress",
    "project": { "id": 305, "progress": 40, "...": "..." }
  }
}
```

## `project.sundry`

Fires on a minor, cosmetic field edit. `data.field` names it; `data.project` is the full object (same
shape as `.updated`, just a lower-significance discriminator).

| `field` | Fires when |
|---|---|
| `description` | The project's description is edited on its own. |
| `category` | The project's category is changed. |

```json
{
  "event": "project.sundry",
  "id": 305,
  "created": "2026-07-16T08:07:00+00:00",
  "data": {
    "field": "category",
    "project": { "id": 305, "category": { "id": 2, "name": "Design" }, "...": "..." }
  }
}
```

## `project.activity`

Fires when a child record on the project changes. Projects only produce `type: "comment"` — there
are no project-level attachments or logs in this key.

| `type` | `action` | Item shape |
|---|---|---|
| `comment` | `added`, `deleted` | `{ id, text, author, created }` — `author` is the commenter's first name only. |

```json
{
  "event": "project.activity",
  "id": 305,
  "created": "2026-07-16T08:10:00+00:00",
  "data": {
    "type": "comment",
    "action": "added",
    "item": { "id": 601, "text": "Kickoff scheduled for Monday.", "author": "Jane", "created": "2026-07-16T08:10:00.000000Z" }
  }
}
```

## `project.deleted`

Fires after the project is deleted. `data` is just the id — the record no longer exists to describe.

```json
{
  "event": "project.deleted",
  "id": 305,
  "created": "2026-07-16T08:15:00+00:00",
  "data": { "id": 305 }
}
```
