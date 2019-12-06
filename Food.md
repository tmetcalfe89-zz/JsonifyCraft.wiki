Food are items that the player can eat.

## Syntax

All fields are required unless noted.

```
{
  "type": "food",
  "name": String,
  "creativeTab": enum,
  "hunger": int,
  "saturation": float,
  "wolfFood": boolean,
  "effect": Effect,
  "effectChance": float,
  "alwaysEdible": boolean
}
```

* type: "food"
    * Type must be set to "food" for the entry to describe a food.
* name: String
    * This will be the registry name of the item.
    * It will automatically be registered with the prefix `jsonifycraft:`.
* creativeTab: enum
    * _Optional_ - Defaults to `MISC`.
    * The creative tab this item will be registered to.
    * For a list of acceptable values, see [[Creative Tabs]].
* hunger: int
    * _Optional_ - Defaults to `1`.
    * The amount of hunger this food restores, in half-hunger units.
* saturation: float
    * _Optional_ - Defaults to `0.6`.
    * The saturation factor for this food.
    * Actual saturation given to player is `hunger * saturation * 2`.
* wolfFood: boolean
    * _Optional_ - Defaults to `false`.
    * Whether or not you can feed this food to a wolf.
* effect: Effect
    * _Optional_ - Defaults to not having an effect.
    * The effect that the player will receive when eating this food.
    * For more information, see [[Effects]].
* effectChance: float
    * _Optional_ - Defaults to `1`.
    * The chance for the effect to be applied when eaten.