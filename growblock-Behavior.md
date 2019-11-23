A `growblock` behavior grows a block at a specified position.

## Syntax

```
{
  "type": "growblock",
  "pos_x": String,
  "pos_y": String,
  "pos_z": String,
  "stages": int
}
```

* type: `growblock`
    * Type must be set to "growblock" for the entry to describe a growblock behavior.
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
* stages: int
    * _Optional_ - Defaults to `1`.
    * The number of stages to grow the block by.