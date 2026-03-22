# Shopping List API Definitions

This file defines the API contract the `shopping-list` skill expects. It is intentionally implementation-agnostic: endpoint definitions, required headers, payloads, and response shapes only.

## Base Configuration

- Base URL: `HOUSEHOLD_API_URL`
- Auth token: `HOUSEHOLD_TOKEN`
- Auth header: `Authorization: Bearer <HOUSEHOLD_TOKEN>`
- Content type for writes: `application/json`

## Identity Model

The skill is chat-facing, so every write request should carry actor metadata.

Recommended actor payload:

```json
{
  "channel": "whatsapp",
  "senderId": "+40745961116",
  "senderName": "Cristi Lupu",
  "instanceId": "ori-main"
}
```

Minimum required fields:

- `channel`
- `senderId`

Optional but useful:

- `senderName`
- `instanceId`
- `messageId`

## Core Concepts

### Visibility

```json
"shared" | "private"
```

### List reference

Every operation should target one resolved list.

```json
{
  "id": "list_abc123",
  "slug": "household",
  "title": "Household",
  "visibility": "shared"
}
```

### Shopping item

```json
{
  "id": "item_123",
  "text": "milk",
  "checked": false,
  "note": null,
  "price": null,
  "createdAt": "2026-03-22T12:00:00Z",
  "updatedAt": "2026-03-22T12:00:00Z",
  "checkedAt": null,
  "addedBy": {
    "senderId": "+40745961116",
    "senderName": "Cristi Lupu"
  }
}
```

### Shopping list

```json
{
  "id": "list_shared_household",
  "slug": "household",
  "title": "Household",
  "visibility": "shared",
  "isDefault": true,
  "owner": null,
  "items": []
}
```

For private lists, `owner` should identify the resolved user or actor.

## Resolution Rules

The backend should support deterministic list resolution for chat workflows.

Resolution order:

1. explicit `listId`
2. explicit `slug`
3. explicit `title` or list hint
4. default list for the requested visibility and actor

Expected defaults:

- if no list is specified, use the actor's default shared list
- if the user explicitly asks for a private list and does not name one, use the actor's default private list

The skill should not have to invent list IDs locally.

## 1) List Available Lists

Fetch the lists available to an actor.

### Endpoint

`GET /shopping-lists`

Query params:

- `actorId` — optional but recommended
- `visibility` — optional filter: `shared` or `private`
- `includeArchived` — optional boolean, default `false`

### Response

```json
{
  "lists": [
    {
      "id": "list_shared_household",
      "slug": "household",
      "title": "Household",
      "visibility": "shared",
      "isDefault": true,
      "owner": null,
      "itemCounts": {
        "unchecked": 8,
        "checked": 3
      }
    },
    {
      "id": "list_private_cristi",
      "slug": "cristi",
      "title": "Cristi",
      "visibility": "private",
      "isDefault": true,
      "owner": {
        "senderId": "+40745961116",
        "senderName": "Cristi Lupu"
      },
      "itemCounts": {
        "unchecked": 2,
        "checked": 0
      }
    }
  ]
}
```

## 2) Resolve Default or Named List

Resolve which list a chat request should use.

### Endpoint

`POST /shopping-lists/resolve`

### Request body

```json
{
  "visibility": "shared",
  "listHint": "household",
  "actor": {
    "channel": "whatsapp",
    "senderId": "+40745961116",
    "senderName": "Cristi Lupu"
  }
}
```

`listHint` may be a slug, title, or omitted.

### Response

```json
{
  "list": {
    "id": "list_shared_household",
    "slug": "household",
    "title": "Household",
    "visibility": "shared",
    "isDefault": true,
    "owner": null
  },
  "resolution": {
    "mode": "default",
    "matchedBy": "visibility"
  }
}
```

### Ambiguous response

Use HTTP `409` with:

```json
{
  "error": "ambiguous_list",
  "message": "Multiple lists matched.",
  "matches": [
    { "id": "list_1", "slug": "costco", "title": "Costco", "visibility": "shared" },
    { "id": "list_2", "slug": "costco-weekend", "title": "Costco Weekend", "visibility": "shared" }
  ]
}
```

## 3) Get List

Fetch the current state of a resolved list.

### Endpoint

`GET /shopping-lists/{listId}`

Query params:

- `includeChecked` — optional boolean, default `true`

### Response

```json
{
  "list": {
    "id": "list_private_cristi",
    "slug": "cristi",
    "title": "Cristi",
    "visibility": "private",
    "isDefault": true,
    "owner": {
      "senderId": "+40745961116",
      "senderName": "Cristi Lupu"
    },
    "items": [
      {
        "id": "item_1",
        "text": "shampoo",
        "checked": false,
        "note": "anti-dandruff",
        "price": null,
        "createdAt": "2026-03-22T12:00:00Z",
        "updatedAt": "2026-03-22T12:00:00Z",
        "checkedAt": null,
        "addedBy": {
          "senderId": "+40745961116",
          "senderName": "Cristi Lupu"
        }
      }
    ]
  }
}
```

## 4) Create List

Create a new shopping list.

### Endpoint

`POST /shopping-lists`

### Request body

```json
{
  "title": "Costco",
  "slug": "costco",
  "visibility": "shared",
  "makeDefault": false,
  "actor": {
    "channel": "whatsapp",
    "senderId": "+40745961116",
    "senderName": "Cristi Lupu",
    "messageId": "wamid.xxx"
  },
  "idempotencyKey": "whatsapp:wamid.xxx:create-list"
}
```

### Response

```json
{
  "list": {
    "id": "list_costco",
    "slug": "costco",
    "title": "Costco",
    "visibility": "shared",
    "isDefault": false,
    "owner": null,
    "items": []
  }
}
```

## 5) Update List Metadata

Rename a list, change slug, or set default.

### Endpoint

`PATCH /shopping-lists/{listId}`

### Request body

```json
{
  "title": "Costco Run",
  "slug": "costco-run",
  "isDefault": true,
  "actor": {
    "channel": "whatsapp",
    "senderId": "+40745961116"
  }
}
```

### Response

```json
{
  "list": {
    "id": "list_costco",
    "slug": "costco-run",
    "title": "Costco Run",
    "visibility": "shared",
    "isDefault": true,
    "owner": null
  }
}
```

## 6) Promote Private List to Shared

Promote or convert a private list into a shared list.

### Endpoint

`POST /shopping-lists/{listId}/promote`

### Request body

```json
{
  "targetVisibility": "shared",
  "title": "Trip Supplies",
  "slug": "trip-supplies",
  "makeDefault": false,
  "actor": {
    "channel": "whatsapp",
    "senderId": "+40745961116"
  },
  "idempotencyKey": "whatsapp:wamid.xxx:promote-list"
}
```

### Response

```json
{
  "sourceList": {
    "id": "list_private_trip",
    "visibility": "private"
  },
  "list": {
    "id": "list_shared_trip_supplies",
    "slug": "trip-supplies",
    "title": "Trip Supplies",
    "visibility": "shared",
    "isDefault": false,
    "owner": null
  }
}
```

## 7) Add Items

Add one or more items to a list.

### Endpoint

`POST /shopping-lists/{listId}/items`

### Request body

```json
{
  "items": [
    { "text": "milk" },
    { "text": "eggs" },
    { "text": "bread", "note": "wholegrain", "price": "12.50 RON" }
  ],
  "actor": {
    "channel": "whatsapp",
    "senderId": "+40745961116",
    "senderName": "Cristi Lupu",
    "messageId": "wamid.xxx"
  },
  "idempotencyKey": "whatsapp:wamid.xxx:add"
}
```

### Response

```json
{
  "added": [
    { "id": "item_1", "text": "milk", "checked": false, "note": null, "price": null },
    { "id": "item_2", "text": "eggs", "checked": false, "note": null, "price": null },
    { "id": "item_3", "text": "bread", "checked": false, "note": "wholegrain", "price": "12.50 RON" }
  ],
  "listSummary": {
    "listId": "list_shared_household",
    "uncheckedCount": 8,
    "checkedCount": 3
  }
}
```

## 8) Update Item

Update item text, note, or price.

### Endpoint

`PATCH /shopping-lists/{listId}/items/{itemId}`

### Request body

```json
{
  "text": "oat milk",
  "note": "barista",
  "price": "18.99 RON",
  "actor": {
    "channel": "whatsapp",
    "senderId": "+40745961116"
  }
}
```

### Response

```json
{
  "updated": {
    "id": "item_7",
    "text": "oat milk",
    "checked": false,
    "note": "barista",
    "price": "18.99 RON"
  }
}
```

## 9) Remove Item

Remove a single item by ID or by text match request.

### Endpoint

`DELETE /shopping-lists/{listId}/items/{itemId}`

Use this when the skill already has a unique item ID.

### Response

```json
{
  "removed": {
    "id": "item_3",
    "text": "bread"
  },
  "listSummary": {
    "listId": "list_shared_household",
    "uncheckedCount": 7,
    "checkedCount": 3
  }
}
```

### Fuzzy remove by text endpoint

Because chat commands often provide text instead of IDs, the backend should also expose:

`POST /shopping-lists/{listId}/items/remove-by-text`

#### Request body

```json
{
  "text": "bread",
  "actor": {
    "channel": "whatsapp",
    "senderId": "+40745961116"
  },
  "idempotencyKey": "whatsapp:wamid.xxx:remove"
}
```

#### Success response

```json
{
  "removed": {
    "id": "item_3",
    "text": "bread"
  }
}
```

#### Ambiguous response

Use HTTP `409` with:

```json
{
  "error": "ambiguous_item",
  "matches": [
    { "id": "item_7", "text": "milk" },
    { "id": "item_9", "text": "oat milk" }
  ]
}
```

## 10) Check Item

Mark an item bought/done.

### Endpoint

`POST /shopping-lists/{listId}/items/check`

### Request body

```json
{
  "itemId": "item_7",
  "actor": {
    "channel": "whatsapp",
    "senderId": "+40745961116"
  },
  "idempotencyKey": "whatsapp:wamid.xxx:check"
}
```

### Alternate text-based request body

```json
{
  "text": "milk",
  "actor": {
    "channel": "whatsapp",
    "senderId": "+40745961116"
  },
  "idempotencyKey": "whatsapp:wamid.xxx:check"
}
```

### Response

```json
{
  "updated": {
    "id": "item_7",
    "text": "milk",
    "checked": true,
    "checkedAt": "2026-03-22T12:10:00Z"
  }
}
```

## 11) Uncheck Item

Mark an item as not bought.

### Endpoint

`POST /shopping-lists/{listId}/items/uncheck`

### Request body

```json
{
  "itemId": "item_7",
  "actor": {
    "channel": "whatsapp",
    "senderId": "+40745961116"
  },
  "idempotencyKey": "whatsapp:wamid.xxx:uncheck"
}
```

### Response

```json
{
  "updated": {
    "id": "item_7",
    "text": "milk",
    "checked": false,
    "checkedAt": null
  }
}
```

## 12) Clear Checked Items

Remove all checked items from a list.

### Endpoint

`POST /shopping-lists/{listId}/clear-checked`

### Request body

```json
{
  "actor": {
    "channel": "whatsapp",
    "senderId": "+40745961116"
  },
  "idempotencyKey": "whatsapp:wamid.xxx:clear-checked"
}
```

### Response

```json
{
  "clearedCount": 4,
  "listSummary": {
    "listId": "list_shared_household",
    "uncheckedCount": 7,
    "checkedCount": 0
  }
}
```

## 13) Optional Help / Capabilities Endpoint

Not required, but useful if the backend wants to publish feature flags.

### Endpoint

`GET /shopping-lists/capabilities`

### Response

```json
{
  "visibilities": ["shared", "private"],
  "supportsMultipleLists": true,
  "supportsDefaultLists": true,
  "supportsNotes": true,
  "supportsPrices": true,
  "supportsPromotion": true,
  "supportsIdempotency": true,
  "supportsAmbiguityResponses": true
}
```

## Error Responses

Use stable machine-readable error codes.

### Item not found

HTTP `404`

```json
{
  "error": "item_not_found",
  "message": "No matching item found on this list."
}
```

### List not found

HTTP `404`

```json
{
  "error": "list_not_found",
  "message": "No matching shopping list was found."
}
```

### Ambiguous item

HTTP `409`

```json
{
  "error": "ambiguous_item",
  "message": "Multiple items matched.",
  "matches": [
    { "id": "item_7", "text": "milk" },
    { "id": "item_9", "text": "oat milk" }
  ]
}
```

### Ambiguous list

HTTP `409`

```json
{
  "error": "ambiguous_list",
  "message": "Multiple lists matched.",
  "matches": [
    { "id": "list_1", "slug": "costco", "title": "Costco", "visibility": "shared" },
    { "id": "list_2", "slug": "costco-weekend", "title": "Costco Weekend", "visibility": "shared" }
  ]
}
```

### Concurrent update / revision mismatch

HTTP `409`

```json
{
  "error": "conflict",
  "message": "The list changed while processing the request."
}
```

### Unauthorized

HTTP `401`

```json
{
  "error": "unauthorized",
  "message": "Invalid household token."
}
```

### Validation failure

HTTP `400`

```json
{
  "error": "validation_error",
  "message": "Invalid shopping list request."
}
```

## Recommended Non-Functional Requirements

These are not endpoint definitions, but they matter for the skill:

- make write operations idempotent when a message ID is supplied
- preserve stable list IDs and item IDs
- support deterministic default-list resolution per actor and visibility
- return ambiguity explicitly instead of picking a random match
- keep response payloads compact enough for chat-driven workflows
- support actor-aware audit history, even if history is not exposed yet
- support private lists tied to actor identity with an explicit path to promote them to shared
