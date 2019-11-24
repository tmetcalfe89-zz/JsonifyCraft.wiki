A `playsound` behavior plays a sound at a position.

## Syntax

All fields are required unless noted.

```
{
  "type": "playsound",
  "pos_x": String,
  "pos_y": String,
  "pos_z": String,
  "sound": enum,
  "soundCategory": enum,
  "volume": float,
  "pitch": float,
  "distanceDelay": boolean
}
```

* type: `playsound`
    * Type must be set to "playsound" for the entry to describe a playsound behavior.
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
* sound: enum
    * The sound to play.
    * For a list of valid vanilla values, see [[Sounds]].
* soundCategory: enum
    * The category of the sound.
    * For a list of valid vanilla values, see [[Sound Categories]].
* volume: float
    * _Optional_ - Defaults to `1` (or 100%).
    * The volume of the sound, in percent.
* pitch: float
    * _Optional_ - Defaults to `1` (or 100%).
    * The pitch of the sound, in percent.
* distanceDelay: boolean
    * _Optional_ - Defaults to `false`.
    * Not sure. Probably something about delaying the sound on clients the farther the player is from the source.