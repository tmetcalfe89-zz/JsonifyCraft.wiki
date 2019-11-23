A `giveplayeritem` behavior gives the specified item to the triggering player.

## Syntax

```
{
  "type": "giveplayeritem",
  "item": String,
  "count": int
}
```

* type: `giveplayeritem`
    * Type must be set to "giveplayeritem" for the entry to describe a giveplayeritem behavior.
* item: String
    * The specific item to drop.
    * For more information on block/item notation, see [[Game Object ID]].
* count: int
    * _Optional_ - Defaults to `1`.
    * The number of items to give.