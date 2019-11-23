A `checkblock` condition checks that a block at a target position can grow. It does this by seeing if the block is an instance of IGrowable, and then asking directly if that IGrowable can grow. Luckily there's a function for that.

## Syntax

```
{
  "type": "cangrow",
  "pos_x": String,
  "pos_y": String,
  "pos_z": String,
  "block": String,
  "includeLiquids": boolean
}
```

* type: `cangrow`
    * Type must be set to "cangrow" for the entry to describe a cangrow condition.
* pos_x: String
    * _Optional_ - Defaults to the event block x.
    * The x position of the target block.
    * For more information on equations, check out [[Equations]].
* pos_y: String
    * _Optional_ - Defaults to the event block y.
    * The y position of the target block.
    * For more information on equations, check out [[Equations]].
* pos_z: String
    * _Optional_ - Defaults to the event block z.
    * The z position of the target block.
    * For more information on equations, check out [[Equations]].
* block: String
    * The block template match to verify against.
    * For more information on block/item notation, see [[Game Object ID]].