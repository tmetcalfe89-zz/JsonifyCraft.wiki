A `helditem` condition checks that a player is holding the specified item.

## Syntax

```
{
  "type": "helditem",
  "hand": enum,
  "item": String
}
```

* type: `helditem`
    * Type must be set to "helditem" for the entry to describe a helditem condition.
* hand: enum
    * _Optional_ - Defaults to the main hand.
    * Valid values are `MAIN` or `OFF`.
    * Determines which hand we're looking in.
* item: String
    * The template to match the existing item against.
    * For more information, see [[Game Object ID]].