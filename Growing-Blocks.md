## Syntax

All fields are required unless noted.

```
{
  "type": "growingblock",
  "flags": String[],
  "name": String,
  "creativeTab": enum,
  "events": Reactor[],
  "material": enum,
  "hardness": float,
  "resistance": float,
  "slipperiness": float,
  "lightLevel": float,
  "lightOpacity": int,
  "boundingBox": String,
  "harvester": String,
  "soundType": enum,
  "drop": String,
  "soils": String[],
  "stages": int
}
```

* type: "growingblock"
    * Type must be set to "block" for the entry to describe a block.
* flags: String
    * _Optional_ - Defaults to no flags.
    * A list of characteristics for this block.
    * For valid values, see the Flags section below.
* name: String
    * This will be the registry name of the block.
    * It will automatically be registered with the prefix `jsonifycraft:`.
* creativeTab: enum
    * _Optional_ - Defaults to `MISC`.
    * The creative tab this item will be registered to.
    * For a list of valid vanilla values, see [[Creative Tabs]].
* events: Reactor[]
    * _Optional_ - Defaults to not having a reactor.
    * For more information, see [[Reactors]].
* material: enum
    * _Optional_ - Defaults to `GROUND`.
    * For a list of valid vanilla values, see [[Block Materials]].
    * For more information on materials, see [[the vanilla wiki page|https://minecraft.gamepedia.com/Materials]].
* hardness: float
    * _Optional_ - Defaults to `0`.
    * The base amount of breaking time if the player hits it with his/her bare hands, in seconds.
    * If this is set to less than 0, this block becomes unbreakable.
* resistance: float
    * _Optional_ - Defaults to `0`.
    * The blast resistance.
    * For vanilla block values, check out [[the vanilla wiki page|https://minecraft.gamepedia.com/Explosion#Blast_resistance]]
    * If resistance is less than hardness * 5, resistance is automatically set to that value.
* slipperiness: float
    * _Optional_ - Defaults to `0.6`.
    * The amount of momentum that this block allows to continue when objects are on top of it, with 1 being 100%. I think.
    * For reference, typical blocks sit at `0.6`, and blocks like ice have `0.98`.
* lightLevel: int
    * _Optional_ - Defaults to `0`.
    * The amount of light this block gives, from 0 to 15.
* lightOpacity: float
    * _Optional_ - Defaults to `0`.
    * The amount of light this block allows to pass through it.
* boundingBox: String
    * _Optional_ - Defaults to a full cube.
    * The bounding box of the block, written as `x1,y1,z1,x2,y2,z2`.
    * The bounding box expands from 0,0,0 to 16,16,16 by default (the full block).
* harvester: String
    * _Optional_ - Defaults to no harvester.
    * The tool type required to harvest the block, written as `tool,toolLevel`.
    * Note that the block's material is used to determine whether or not the block requires a tool to harvest.
* soundType: enum
    * _Optional_ - Defaults to `GROUND`.
    * The sound type used for this block.
    * For valid vanilla values, see [[Sound Types]].
* drop: String
    * _Optional_ - Defaults to dropping its associated block item.
    * The item dropped when this block is broken.
    * For more information on block/item notation, see [[Game Object ID]].
* soils: String[]
    * _Optional_ - Defaults to no soils required.
    * The blocks that must be below this block in order for it to stay in the world.
    * If one of these blocks is not below this block, it will break and drop its drops.
    * As a vanilla example, wheat breaks and drops seeds/wheat if there is not a farmland/dirt block below it.
* stages: int
    * _Optional_ - Defaults to `15`.
    * The maximum number of stages this block has.
    * The maximum possible number of stages is 15.

## Flags

* itemless

    By default, every block has an associated block item that is used to place the block in the world. This flag disables the creation of that block item.

* falls

    This flag enables gravity on the block. When a block is not directly underneath this one, it will fall until it lands on top of another block, similarly to vanilla sand or gravel.

* transparent

    By default, blocks are completely opaque; that is to say that they have no transparency and any transparency in their texture is filled with black. This flag prevents that and keeps the transparency in the texture, similarly to vanilla crops or glass.

* ghost

    By default, blocks prevent player movement into them. This flag disables that, allowing players to move through the block, similarly to vanilla crops or tall grass.

* beaconbase

   Beacons require certain blocks below them in order to be powered. This flag indicates that this block is an acceptable block for such a beacon base.

* partial

   By default, blocks are assumed to cover the full surface area of all 6 of their sides. This flag indicates that this is not true, so that when this block is rendered, the blocks around it are drawn, similarly to vanilla slabs and glass. If you are having xray issues with a block, this is the most likely solution.

* unbreakable

   This flag prevents this block from being broken after it is placed, similarly to vanilla bedrock.

* leaves

   This flag indicates this block is a leaf, and should have all properties of a leaf. When raining, water drop particles will spawn underneath it. When the block isn't supported by adequately by a log or other leaf, it will break.

* sustainleaves

  This flag indicates this block should be considered a log for the purpose of calculating whether or not a nearby leaf is supported.

* playerplaced

  This flag indicates this block is a player placed leaf, that will have all properties of a leaf, but won't break when it's unsupported.

* bonemealable

   This flag enables the ability for bonemeal to grow this block.
