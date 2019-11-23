A `playerhasitem` condition checks that a player has the specified item somewhere in their inventory.

## Syntax

```
{
  "type": "playerhasitem",
  "item": String
}
```

* type: `helditem`
    * Type must be set to "helditem" for the entry to describe a helditem condition.
* item: String
    * The template to search the player's inventory for.
    * For more information, see [[Game Object ID]].