A `growtree` behavior generates a tree with the specified position as the bottom block.

## Syntax

All fields are required unless noted.

```
{
  "type": "growtree",
  "pos_x": String,
  "pos_y": String,
  "pos_z": String,
  "treeType": enum,
  "log": String,
  "leaf": String,
  "minHeight": int,
  "maxHeight": int,
  "vines": boolean,
  "growFromSapling": boolean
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
* treeType: String
    * The style of tree to generate.
    * For valid vanilla values, see [[Tree Types]].
* log: String
    * The log that will be generated for this tree.
    * For more information, see [[Game Object ID]].
* leaf: String
    * The leaves that will be generated for this tree.
    * For more information, see [[Game Object ID]].
* minHeight: int
    * _Optional_ - Defaults to `5`.
    * The minimum height of the tree.
* maxHeight: int
    * _Optional_ - Defaults to `8`.
    * The maximum height of the tree. Theoretically.
* vines: boolean
    * _Optional_ - Defaults to false.
    * Whether or not to generate vines on the tree.
* growFromSapling: boolean
    * _Optional_ - Defaults to true.
    * Whether or not this generation is happening because a block is growing into a tree.
    * If false, generates the tree one block higher than the target.
    * If true, puts the block back if generation failed.