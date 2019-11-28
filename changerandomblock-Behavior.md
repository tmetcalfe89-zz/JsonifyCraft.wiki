A `changerandomblock` behavior changes a block at a range around a position into a specified block. The position is tested for validity against an array of conditions, and the change is only done if a valid position is found in the given number of attempts.

## Syntax

```
{
  "type": "changeblock",
  "pos_x": String,
  "pos_y": String,
  "pos_z": String,
  "block": String,
  "range_x": int,
  "range_y": int,
  "range_z": int,
  "conditions": Condition[],
  "attempts": int,
  "allowCenter": boolean
}
```

* type: `changerandomblock`
    * Type must be set to "changerandomblock" for the entry to describe a changerandomblock behavior.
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
* range_x: int
    * The distance in blocks the random position can be away from the center position on the x axis.
* range_y: int
    * The distance in blocks the random position can be away from the center position on the y axis.
* range_z: int
    * The distance in blocks the random position can be away from the center position on the z axis.
* conditions: Condition[]
    * _Optional_ - Defaults to not having any conditions.
    * A list of conditions that must all be met in order for the random position to be valid.
    * For a list of available conditions, see [[Conditions]].
* attempts: int
    * _Optional_ - Defaults to `1`.
    * The number of times the behavior will pick a position to test and execute at.
* allowCenter: boolean
    * _Optional_ - Defaults to `false`.
    * Whether or not the random position can be the center position.
    * If this is false, at least one of the `range_*` fields must not be 0.