A `helditemdamage` condition checks that a player is holding an item with the specified damage. This helps with things [[helditem Condition]] can't do in regards to damage checking.

## Syntax

```
{
  "type": "helditemdamage",
  "hand": enum,
  "fixed": int,
  "min": int,
  "max": int
}
```

* type: `helditem`
    * Type must be set to "helditem" for the entry to describe a helditem condition.
* hand: enum
    * _Optional_ - Defaults to the main hand.
    * Valid values are `MAIN` or `OFF`.
    * Determines which hand we're looking in.
* fixed: int
    * _Optional_ - Defaults to not checking against fixed.
    * This makes the condition only pass if the damage on the held item exactly equals this value.
* min: int
    * _Optional_ - Defaults to not checking against min.
    * This makes the condition fail if the damage on the held item is less than this value.
* max: int
    * _Optional_ - Defaults to not checking against max.
    * This makes the condition fail if the damage on the held item is greater than this value.