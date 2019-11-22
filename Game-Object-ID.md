Blocks and items are referenced by IDs, similarly to how they are referenced in mods such as CraftTweaker, but not necessarily as verbosely.

## Syntax

All fields are required unless noted.

```
<mod name>:<block/item name>:<damage>
```

The `<` and `>` are left out, I'm just using them here to indicate where the individual parts go.

* mod name
    * The mod ID of the mod the item or block belongs to.
* block/item name
    * The registry name of the block or item.
* damage
    * _Optional_ - Defaults to 0 when referencing a specific game object, and any damage when referencing a template match.
    * The current damage of the block or item.

## Specific Game Objects vs Template Matches

Depending on the context, when we use a Game Object ID, we can either be referencing a specific item or block we want to create, or a template we want to match. Depending on the case, a Game Object ID has a different default value for the damage field.

### Specific Game Objects

As an example for specific game objects, if we want to create an iron sword and give it to the player, we would be referencing a specific item. As a result, `minecraft:iron_sword` would have its damage defaulted to 0 and filled out to `minecraft:iron_sword:0`.

### Template Matches

As an example for template matches, if we want to check if the player is using an iron sword, 