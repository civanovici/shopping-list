# Shopping List Intent Model

Use this file when refining parsing or deciding how to convert chat text into API calls.

## Intent Set

- `show`
- `list_lists`
- `create_list`
- `update_list`
- `promote_list`
- `add`
- `remove`
- `check`
- `uncheck`
- `clear_checked`
- `help`

## Visibility Vocabulary

### Private indicators

- `my`
- `mine`
- `private`
- `personal`

### Shared indicators

- `shared`
- `house`
- `household`
- `family`

## List Hint Vocabulary

Treat explicit names such as `Costco`, `Lidl`, `Trip Supplies`, or `weekly groceries` as list hints when the phrasing clearly refers to a list.

Examples:

- `show Costco list`
- `add milk to Lidl`
- `clear checked from trip supplies`

## Default Resolution

If the user does not specify a list:

- default to the actor's shared default list
- if the user explicitly asks for a private list without naming it, use the actor's private default list

## Canonical Internal Shape

```json
{
  "action": "add",
  "list": {
    "visibility": "shared",
    "hint": "household"
  },
  "items": [
    { "text": "milk" },
    { "text": "eggs" }
  ],
  "actor": {
    "channel": "whatsapp",
    "senderId": "+40745961116",
    "senderName": "Cristi Lupu",
    "messageId": "wamid.xxx"
  },
  "rawText": "add milk and eggs"
}
```

## Example Mappings

### Add

- `add milk` → `add`, default shared list, `[milk]`
- `add milk, eggs, bread` → `add`, default shared list, `[milk, eggs, bread]`
- `put shampoo on my list` → `add`, default private list, `[shampoo]`
- `add coffee to Costco` → `add`, list hint `Costco`, `[coffee]`

### Show

- `show list` → `show`, default shared list
- `show my list` → `show`, default private list
- `show Costco` → `show`, list hint `Costco`

### List lists

- `show my lists` → `list_lists`
- `what lists do I have?` → `list_lists`

### Create list

- `create Costco list` → `create_list`, title `Costco`, visibility `shared`
- `make a private pharmacy list` → `create_list`, title `pharmacy`, visibility `private`

### Update list

- `rename Costco to Costco Run` → `update_list`
- `make Costco my default list` → `update_list`

### Promote list

- `make my trip list shared` → `promote_list`
- `promote this private list to shared` → `promote_list`

### Check

- `bought milk` → `check`, default shared list, `[milk]`
- `mark eggs done on my list` → `check`, default private list, `[eggs]`

### Uncheck

- `uncheck milk` → `uncheck`, default shared list, `[milk]`
- `put eggs back on my list` → `uncheck`, default private list, `[eggs]`

### Remove

- `remove onions` → `remove`, default shared list, `[onions]`
- `delete toothpaste from my list` → `remove`, default private list, `[toothpaste]`
- `remove cheese from Costco` → `remove`, list hint `Costco`, `[cheese]`

### Clear checked

- `clear checked` → `clear_checked`, default shared list
- `remove bought items from my list` → `clear_checked`, default private list
- `clear checked from Costco` → `clear_checked`, list hint `Costco`

## Parsing Notes

- Split comma-separated lists.
- Split `x and y` only when it clearly names separate shopping items.
- Preserve user text casing only if needed for display; backend matching should be case-insensitive.
- Prefer clarification over guessing when multiple lists or items match.
- Let the backend own final list and item matching rules when possible.

## Chat Reply Patterns

Use short confirmation messages.

Examples:

- `Added to Household: milk, eggs`
- `Added to your private list: shampoo`
- `Marked bought on Costco: milk`
- `Removed from your private list: toothpaste`
- `Created shared list: Costco`
- `Promoted private list to shared: Trip Supplies`
- `Household is empty.`
