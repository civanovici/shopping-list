---
name: shopping-list
description: Manage household shopping lists over chat using a remote household API. Use when the user wants to create, choose, show, add to, remove from, check, uncheck, clear, rename, or promote shopping lists through natural language such as "add milk", "show my Costco list", "bought eggs", or "make this private list shared". Requires HOUSEHOLD_API_URL and HOUSEHOLD_TOKEN in environment configuration.
---

# Shopping List

## Overview

Use this skill to operate a chat-first shopping list system backed by a separate household API. Interpret short natural-language shopping messages, resolve which list the user means, call the API, and reply in concise chat-friendly text.

Keep this skill thin. It is a client/orchestrator, not the source of truth. Do not implement storage, sync, auth UX, or collaboration logic locally if the backend can own it.

## Core Operating Rules

- Treat chat as the only user interface. Do not propose a web UI or separate app unless the user explicitly changes the requirement.
- Use `HOUSEHOLD_API_URL` as the API base URL.
- Use `HOUSEHOLD_TOKEN` for authenticated API requests.
- Fail clearly if either env var is missing.
- Prefer brief, human-readable replies.
- Keep behavior deterministic when the language is ambiguous.

If configuration is missing, say:

`Shopping list skill isn't configured yet: missing HOUSEHOLD_API_URL or HOUSEHOLD_TOKEN.`

## List Resolution

Resolve the target list in this order:

1. Explicit list identity: list ID, exact slug, or clearly named list such as `Costco`
2. Explicit visibility wording: `my`, `mine`, `private`, `personal` for private; `shared`, `house`, `household`, `family` for shared
3. If omitted, use the backend's default shared list for that actor

Examples:

- `add milk` → default shared list
- `add shampoo to my list` → actor's default private list
- `show Costco list` → named list `Costco`
- `remove aspirin from private list` → actor's default private list

Do not invent list IDs locally. Let the backend resolve default and named lists when possible.

## Supported Intents

Support these intents:

- show list
- list available lists
- create list
- rename list / set default list
- promote a private list to shared
- add item or multiple items
- remove item
- check / mark bought
- uncheck / put back
- clear checked items
- help / usage examples

Normalize each request into a structure like:

```json
{
  "action": "show",
  "list": {
    "visibility": "shared",
    "hint": null
  },
  "items": [],
  "actor": {
    "channel": "whatsapp",
    "senderId": "+407..."
  },
  "rawText": "show shopping list"
}
```

Use the sender metadata supplied by OpenClaw when available. Pass actor identifiers to the API instead of trying to invent local identity rules.

## Intent Parsing Guidelines

### List operations

Treat these as list-management operations:

- `show my lists`
- `create Costco list`
- `rename Costco to Costco Run`
- `make Costco my default list`
- `make this private list shared`

### Add

Treat these as add operations:

- `add milk`
- `add milk, eggs, bread`
- `put shampoo on my list`
- `buy batteries for Costco`

Split comma-separated or `and`-separated items when the phrasing is clearly a list. Keep item text otherwise intact.

### Show

Treat these as show operations:

- `show list`
- `what's on the shopping list?`
- `show my list`
- `show Costco`

### Check / Bought

Treat these as check operations:

- `bought milk`
- `check eggs`
- `mark bread done`
- `got onions`

### Uncheck

Treat these as uncheck operations:

- `uncheck milk`
- `put eggs back on the list`
- `undo bread`

### Remove

Treat these as remove operations:

- `remove onions`
- `delete toothpaste from my list`
- `take bread off Costco`

### Clear Checked

Treat these as clear-checked operations:

- `clear checked`
- `remove bought items`
- `clean up done items from Costco`

## Ambiguity Handling

When list identity or item identity is ambiguous, prefer clarification over guessing.

Examples:

- User says `show Costco` but multiple lists match.
- User says `remove apples` but multiple matching items exist.
- User says `check milk` but both `milk` and `oat milk` are present.

Reply with a short disambiguation prompt such as:

`I found multiple matches: Costco, Costco Weekend. Which list do you want?`

or:

`I found multiple item matches on Costco: milk, oat milk. Which one should I update?`

If the backend already returns a canonical ambiguity response, mirror it instead of inventing local heuristics.

## Response Style

Keep responses compact and readable.

Good patterns:

- `Added to Household: milk, eggs, bread`
- `Added to your private list: shampoo`
- `Marked bought on Costco: milk`
- `Removed from Household: onions`
- `Cleared 4 bought items from Costco`
- `Created shared list: Costco`
- `Promoted private list to shared: Trip Supplies`

For list display:

- show unchecked items first
- optionally show checked items after a divider or count summary
- use checkbox-like formatting
- avoid walls of text

Example:

```text
Household
☐ milk
☐ eggs
☐ bread

Bought
☑ onions
☑ apples
```

If the list is empty, say so directly:

- `Household is empty.`
- `Your private list is empty.`

## API Usage

Read `references/api-definitions.md` before implementing or changing API calls. Use only the defined contract unless the user explicitly says the backend changed.

Preferred request conventions:

- send bearer token auth unless the backend specifies otherwise
- send JSON for writes
- include actor metadata on write operations
- send idempotency keys when available for chat-triggered writes
- let the backend resolve named/default lists when possible

## Error Handling

Map backend failures to useful chat replies.

Examples:

- `I couldn't reach the household API right now.`
- `That list wasn't found.`
- `That item wasn't found on Costco.`
- `The list changed while I was updating it. Try again.`

Do not dump raw stack traces into chat. Log or inspect details only when actively debugging.

## Implementation Boundaries

Include:

- multiple lists
- shared and private visibility
- default-list resolution
- private lists tied to actor identity
- promotion from private to shared
- item notes and optional price information
- natural language plus deterministic fallback phrasing
- concise summaries

Do not add unless explicitly requested:

- web UI
- categories
- recurring items
- pantry inventory
- barcode scanning
- complex quantity parsing
- shopping suggestions
- multi-step conversational planners

## References

- API contract: `references/api-definitions.md`
- Intent and actor model: `references/intent-model.md`
