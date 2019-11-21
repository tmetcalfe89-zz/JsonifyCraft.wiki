Growing blocks are objects that are placed in the world and have stages.

* [[Growing Blocks]]

## Syntax

All fields are required unless noted.

```
{
  "type": "block",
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

* type: "block"
    * Type must be set to "block" for the entry to describe a block.
* flags: String
    * _Optional_ - Defaults to no flags.
    * A list of characteristics for this block.
    * For valid values, see [[Flags]].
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
    * For a list of valid vanilla values, see [[Materials]].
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
    * For more information on block/item notation, see [[Block/Item Notation]].
* soils: String[]
    * _Optional_ - Defaults to no soils required.
    * The blocks that must be below this block in order for it to stay in the world.
    * If one of these blocks is not below this block, it will break and drop its drops.
    * As a vanilla example, wheat breaks and drops seeds/wheat if there is not a soil/dirt block below it.
* stages: int
    * _Optional_ - Defaults to `15`.
    * The maximum number of stages this block has.
    * The maximum possible number of stages is 15.