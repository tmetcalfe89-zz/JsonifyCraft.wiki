A `rolldice` condition rolls a dice with the specified sides, and checks if that value is less than or equal to the specified value.

## Syntax

```
{
  "type": "rolldice",
  "sides": int,
  "target": int
}
```

* type: `rolldice`
    * Type must be set to "rolldice" for the entry to describe a rolldice condition.
* sides: int
    * _Optional_ - Defaults to a 6-sided dice.
    * The number of sides on the given dice.
* target: int
    * _Optional_ - Defaults to 1.
    * The target number to be less than or equal to.