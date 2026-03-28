# Shopping List API Definitions

This file defines the API contract the `shopping-list` skill uses. It is the live contract,
derived from the deployed backend at `HOUSEHOLD_API_URL`.

## Base Configuration

- Base URL: `HOUSEHOLD_API_URL`
- Auth token: `HOUSEHOLD_TOKEN`
- Auth header: `Authorization: Bearer <HOUSEHOLD_TOKEN>`
- Content type for writes: `application/json`

## Identity Model

Every write request must carry actor metadata.

```json
{
  "channel": "whatsapp",
  "senderId": "+40745961116",
  "senderName": "Cristi Lupu"
}
```

Minimum required fields: `channel`, `senderId`.

## Core Concepts

### Visibility

```json
"shared" | "private"
```

### Shopping item

```json
{
  "id": "item_abc123",
  "text": "milk",
  "checked": false,
  "note": null,
  "price": null,
  "createdAt": "2026-03-23T18:19:56",
  "updatedAt": "2026-03-23T18:19:56",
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
  "id": "list_household",
  "slug": "household",
  "title": "Household",
  "visibility": "shared",
  "isDefault": true,
  "owner": null,
  "itemCounts": {
    "total": 5,
    "unchecked": 3,
    "checked": 2
  },
  "createdAt": "2026-03-23T18:19:56",
  "updatedAt": "2026-03-23T18:19:56"
}
```

For private lists, `owner` identifies the resolved user/actor.

## Resolution Rules

1. explicit `listId`
2. explicit `slug`
3. explicit `title` or list hint
4. default list for the requested visibility and actor

If no list is specified, use the actor's default shared list.
If the user explicitly asks for private without naming one, use the actor's default private list.

---

## Endpoints

### 1) List Available Lists

`GET /shopping-lists`

Returns all lists accessible to the actor.

```json
{
  "lists": [
    {
      "id": "list_household",
      "slug": "household",
      "title": "Household",
      "visibility": "shared",
      "isDefault": true,
      "owner": null,
      "itemCounts": { "total": 5, "unchecked": 3, "checked": 2 },
      "createdAt": "2026-03-23T18:19:56",
      "updatedAt": "2026-03-23T18:19:56"
    }
  ]
}
```

### 2) Resolve Default or Named List

`POST /shopping-lists/resolve`

```json
{
  "visibility": "shared",
  "listHint": "household",
  "actor": { "channel": "whatsapp", "senderId": "+40745961116" }
}
```

Response `200`:

```json
{
  "list": { "id": "list_household", "slug": "household", "title": "Household", "visibility": "shared", "isDefault": true, "owner": null },
  "resolution": { "mode": "hint", "matchedBy": "slug" }
}
```

Ambiguous → `409`:

```json
{
  "error": "ambiguous_list",
  "message": "Multiple lists matched.",
  "matches": [...]
}
```

### 3) Get List

`GET /shopping-lists/{listId}`

```json
{
  "list": {
    "id": "list_household",
    "slug": "household",
    "title": "Household",
    "visibility": "shared",
    "isDefault": true,
    "owner": null,
    "itemCounts": { "total": 3, "unchecked": 3, "checked": 0 },
    "items": [
      { "id": "item_1", "text": "milk", "checked": false, "note": null, "price": null, "addedBy": {...}, "checkedAt": null, "createdAt": "...", "updatedAt": "..." }
    ]
  }
}
```

### 4) Create List

`POST /shopping-lists`

```json
{
  "title": "Costco",
  "slug": "costco",
  "visibility": "shared",
  "makeDefault": false,
  "actor": { "channel": "whatsapp", "senderId": "+40745961116" }
}
```

Response `201`:

```json
{
  "list": {
    "id": "list_costco",
    "slug": "costco",
    "title": "Costco",
    "visibility": "shared",
    "isDefault": false,
    "owner": null
  }
}
```

### 5) Update List Metadata

`PATCH /shopping-lists/{listId}`

```json
{
  "title": "Costco Run",
  "slug": "costco-run",
  "isDefault": true,
  "actor": { "channel": "whatsapp", "senderId": "+40745961116" }
}
```

### 6) Promote Private List to Shared

`POST /shopping-lists/{listId}/promote`

```json
{
  "targetVisibility": "shared",
  "title": "Trip Supplies",
  "slug": "trip-supplies",
  "makeDefault": false,
  "actor": { "channel": "whatsapp", "senderId": "+40745961116" }
}
```

Response `200`:

```json
{
  "sourceList": { "id": "list_private_trip", "visibility": "private" },
  "list": { "id": "list_shared_trip_supplies", "slug": "trip-supplies", "title": "Trip Supplies", "visibility": "shared", "isDefault": false, "owner": null }
}
```

### 7) Add Items

`POST /shopping-lists/{listId}/items`

```json
{
  "items": [
    { "text": "milk" },
    { "text": "eggs" },
    { "text": "bread", "note": "wholegrain", "price": "12.50 RON" }
  ],
  "actor": { "channel": "whatsapp", "senderId": "+40745961116" }
}
```

Response `201`:

```json
{
  "added": [
    { "id": "item_1", "text": "milk", "checked": false, "note": null, "price": null, "addedBy": {...}, "checkedAt": null, "createdAt": "...", "updatedAt": "..." }
  ],
  "listSummary": { "listId": "list_household", "uncheckedCount": 8, "checkedCount": 3 }
}
```

### 8) Update Item

`PATCH /shopping-lists/{listId}/items/{itemId}`

```json
{
  "text": "oat milk",
  "note": "barista",
  "price": "18.99 RON",
  "actor": { "channel": "whatsapp", "senderId": "+40745961116" }
}
```

### 9) Remove Item

`DELETE /shopping-lists/{listId}/items/{itemId}`

Response `200` (not `204` — backend returns a body):

```json
{
  "removed": { "id": "item_3", "text": "bread" },
  "listSummary": { "listId": "list_household", "uncheckedCount": 7, "checkedCount": 3 }
}
```

### 10) Remove Item by Text

`POST /shopping-lists/{listId}/items/remove-by-text`

```json
{
  "text": "bread",
  "actor": { "channel": "whatsapp", "senderId": "+40745961116" }
}
```

Ambiguous → `409`:

```json
{
  "error": "ambiguous_item",
  "matches": [ { "id": "item_7", "text": "milk" }, { "id": "item_9", "text": "oat milk" } ]
}
```

### 11) Check Item

`POST /shopping-lists/{listId}/items/check`

```json
{
  "itemId": "item_7",
  "actor": { "channel": "whatsapp", "senderId": "+40745961116" }
}
```

Text-based variant also accepted:

```json
{
  "text": "milk",
  "actor": { "channel": "whatsapp", "senderId": "+40745961116" }
}
```

Response `200`:

```json
{
  "updated": { "id": "item_7", "text": "milk", "checked": true, "checkedAt": "2026-03-23T18:21:10" }
}
```

### 12) Uncheck Item

`POST /shopping-lists/{listId}/items/uncheck`

```json
{
  "itemId": "item_7",
  "actor": { "channel": "whatsapp", "senderId": "+40745961116" }
}
```

### 13) Clear Checked Items

`POST /shopping-lists/{listId}/clear-checked`

```json
{
  "actor": { "channel": "whatsapp", "senderId": "+40745961116" }
}
```

Response `200`:

```json
{
  "clearedCount": 4,
  "listSummary": { "listId": "list_household", "uncheckedCount": 7, "checkedCount": 0 }
}
```

### 14) Capabilities

`GET /shopping-lists/capabilities`

```json
{
  "visibilities": ["shared", "private"],
  "supportsMultipleLists": true,
  "supportsDefaultLists": true,
  "supportsNotes": true,
  "supportsPrices": true,
  "supportsPromotion": true,
  "supportsIdempotency": false,
  "supportsAmbiguityResponses": true
}
```

Note: `supportsIdempotency` is `false` — do not send idempotency keys.

---

## Error Responses

| Status | Error | When |
|--------|-------|------|
| `400` | `validation_error` | Invalid request body |
| `401` | `unauthorized` | Invalid or missing token |
| `404` | `list_not_found` | No matching list |
| `404` | `item_not_found` | No matching item on list |
| `409` | `ambiguous_list` | Multiple lists matched |
| `409` | `ambiguous_item` | Multiple items matched |
| `409` | `conflict` | Concurrent update / revision mismatch |

```json
{ "error": "list_not_found", "message": "No matching shopping list was found." }
```
