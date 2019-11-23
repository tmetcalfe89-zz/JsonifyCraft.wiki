A `changeblock` behavior changes a block at a specified position into a specified block.

## Syntax

```
{
  "type": "changeblock",
  "pos_x": String,
  "pos_y": String,
  "pos_z": String,
  "block": String
}
```

* type: `changeblock`
    * Type must be set to "changeblock" for the entry to describe a changeblock behavior.
* pos_x: String
    * _Optional_ - Defaults to the event block x.
    * The x position to place the block at.
    * For more information on equations, check out [[Equations]].
* pos_y: String
    * _Optional_ - Defaults to the event block y.
    * The y position to place the block at.
    * For more information on equations, check out [[Equations]].
* pos_z: String
    * _Optional_ - Defaults to the event block z.
    * The z position to place the block at.
    * For more information on equations, check out [[Equations]].
* block: String
    * The specific block to place at the position.
    * For more information on block/item notation, see [[Game Object ID]].