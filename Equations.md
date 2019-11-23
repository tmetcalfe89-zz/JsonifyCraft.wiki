JsonifyCraft comes with a calculator that can evaluate equations given as Strings. Currently, it can perform addition and subtraction calculations and insert pre-determined variables usually passed in from events.

## Example

Let's say I want dirt to move up one block when it's right-clicked. Ignoring why for the moment, it could be done like so:

```
{
  "type": "reactor",
  "event": "playerinteractblock",
  "reactions": [
    {
      "conditions": [
        {
          "type": "checkblock",
          "block": "minecraft:dirt:0"
        }
      ],
      "behaviors": [
        {
          "type": "changeblock",
          "block": "minecraft:air"
        },
        {
          "type": "changeblock",
          "pos_y": "block_y+1",
          "block": "minecraft:dirt"
        }
      ]
    }
  ]
}
```

As you can see on the `pos_y` field on the second `changeblock` behavior, the provided value is `block_y+1`. The variable `block_y` is given by the `playerinteractblock` event, and indicates the y position of the block that was interacted with, so increasing it by one in this case places a block of dirt one y unit above the original position.