A `growmarbletree` behavior generates a marble tree with the specified position as the bottom block. Marble trees are so named because they use the [[Bag of Marbles]] system to choose a generated tree's leaves and logs.

## Syntax

All fields are required unless noted.

```
{
  "type": "growmarbletree",
  "pos_x": String,
  "pos_y": String,
  "pos_z": String,
  "logs": BagOfMarbles,
  "leaves": BagOfMarbles,
  "minHeight": int,
  "maxHeight": int
}
```

* type: `growmarbletree`
    * Type must be set to "growmarbletree" for the entry to describe a growmarbletree behavior.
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
* logs: BagOfMarbles
    * The logs that will be generated for this marble tree.
    * For more information, see [[Bag of Marbles]].
* leaves: BagOfMarbles
    * The leaves that will be generated for this marble tree.
    * For more information, see [[Bag of Marbles]].
* minHeight: int
    * _Optional_ - Defaults to `5`.
    * The minimum height of the tree.
* maxHeight: int
    * _Optional_ - Defaults to `8`.
    * The maximum height of the tree.