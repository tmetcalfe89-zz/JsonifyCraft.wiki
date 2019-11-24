A `growtree` behavior generates a tree with the specified position as the bottom block.

## Syntax

All fields are required unless noted.

```
{
  "type": "growtree",
  "pos_x": String,
  "pos_y": String,
  "pos_z": String,
  "log": String,
  "leaf": String,
  "height": int,
  "vines": boolean
}
```

* type: `growtree`
    * Type must be set to "growtree" for the entry to describe a growtree behavior.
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
* log: String
    * _Optional_ - Defaults to `minecraft:log:0`.
    * The log that will be generated for this tree.
    * For more information, see [[Game Object ID]].
* leaf: String
    * _Optional_ - Defaults to `minecraft:leaves:0`.
    * The leaves that will be generated for this tree.
    * For more information, see [[Game Object ID]].
* height: int
    * _Optional_ - Defaults to `5`.
    * The minimum height of the tree.
* vines: boolean
    * _Optional_ - Defaults to false.
    * Whether or not to generate vines on the tree.