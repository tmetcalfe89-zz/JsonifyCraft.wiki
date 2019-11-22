Potion effects.

## Syntax

All fields are required unless noted.

```
{
  "effect": enum,
  "duration": int,
  "level": int
}
```

* effect: enum
    * The type of effect.
    * For valid vanilla values, see [[Potion Effects]].
* duration: int
    * _Optional_ - Defaults to `30`.
    * The amount of time this effect will last, in seconds.
* level: int
    * _Optional_ - Defaults to `0`.
    * The level of the effect.