A `cangrow` condition checks that a block at a target position can grow. It does this by seeing if the block is an instance of IGrowable, and then asking directly if that IGrowable can grow. Luckily there's a function for that.

## Syntax

```
{
  "type": "cangrow",
  "pos_x": Equation,
  "pos_y": Equation,
  "pos_z": Equation
}
```

* type: `and`
    * Type must be set to "cangrow" for the entry to describe a cangrow condition.
* pos_x: Equation
    * _Optional_ - Defaults to the event x.
    * The x position of the target block.
    * For more information on equations, check out [[Equations]].
* pos_y: Equation
    * _Optional_ - Defaults to the event y.
    * The y position of the target block.
    * For more information on equations, check out [[Equations]].
* pos_z: Equation
    * _Optional_ - Defaults to the event z.
    * The z position of the target block.
    * For more information on equations, check out [[Equations]].