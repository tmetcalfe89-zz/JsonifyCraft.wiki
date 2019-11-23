A `dropitem` behavior drops an item at the specified location.

## Syntax

```
{
  "type": "changeblock",
  "pos_x": String,
  "pos_y": String,
  "pos_z": String,
  "item": String,
  "count": int
}
```

* type: `changeblock`
    * Type must be set to "changeblock" for the entry to describe a changeblock behavior.
* pos_x: String
    * _Optional_ - Defaults to the event block x.
    * The x position to drop the item at.
    * For more information on equations, check out [[Equations]].
* pos_y: String
    * _Optional_ - Defaults to the event block y.
    * The y position to drop the item at.
    * For more information on equations, check out [[Equations]].
* pos_z: String
    * _Optional_ - Defaults to the event block z.
    * The z position to drop the item at.
    * For more information on equations, check out [[Equations]].
* item: String
    * The specific item to drop.
    * For more information on block/item notation, see [[Game Object ID]].
* count: int
    * _Optional_ - Defaults to `1`.
    * The number of items to drop.