A `damagehelditem` behavior consumes the specified number of held items.

## Syntax

```
{
  "type": "damagehelditem",
  "hand": enum,
  "amount": int
}
```

* type: `damagehelditem`
    * Type must be set to "damagehelditem" for the entry to describe a damagehelditem behavior.
* hand: enum
    * _Optional_ - Defaults to the main hand.
    * Valid values are `MAIN` or `OFF`.
    * Determines which hand we're damaging.
* amount: int
    * _Optional_ - Defaults to `1`.
    * The amount of damage to deal to the held item.