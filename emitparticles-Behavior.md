An `emitparticles` behavior emits particles at the specified block location.

## Syntax

```
{
  "type": "emitparticles",
  "particle": String,
  "count": int,
  "area": enum
}
```

* type: `emitparticles`
    * Type must be set to "emitparticles" for the entry to describe an emitparticles behavior.
* particle: String
    * The type of particle to emit.
    * For more information, see [[Particles]].
* count: int
    * _Optional_ - Defaults to `15`.
    * The number of this particle to emit.
* area: enum
    * _Optional_ - Defaults to `out`.
    * For more information and valid values, see [[Particle Areas]].