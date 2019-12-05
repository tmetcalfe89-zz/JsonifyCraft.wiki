Items are objects that the player can hold in their inventory.

## Subtypes

These subtypes have their own specific syntax. Click over to their page for that information.

* [[Food]]

## Syntax

All fields are required unless noted.

```
{
  "type": "item",
  "name": String,
  "flags": String[],
  "creativeTab": enum,
  "events": Reactor[],
  "durability": int,
  "stacksize": int,
  "colorizers": String[]
}
```

* type: "item"
    * Type must be set to "item" for the entry to describe an item.
* name: String
    * This will be the registry name of the item.
    * It will automatically be registered with the prefix `jsonifycraft:`.
* flags: String
    * _Optional_ - Defaults to no flags.
    * A list of characteristics for this block.
    * For valid values, see the Flags section below.
* creativeTab: enum
    * _Optional_ - Defaults to `MISC`.
    * The creative tab this item will be registered to.
    * For a list of valid vanilla values, see [[Creative Tabs]].
* events: Reactor[]
    * _Optional_ - Defaults to not having a reactor.
    * For more information, see [[Reactors]].
* durability: int
    * _Optional_ - Defaults to not having a durability value.
    * The amount of damage this item can take before breaking.
* stacksize: int
    * _Optional_ - Defaults to `64`.
    * The max number of this item in an item stack.
* colorizers: String[]
    * _Optional_ - Defaults to no colorizer.
    * The colorizer to use for each layer.
    * A block must use a model with a tintindex on its faces in order to utilize a colorizer.
    * Valid values are either one of the [[Vanilla Colorizers]] or a color given in hex format (#000000 - #FFFFFF).