A `repairhelditem` behavior repairs the held item.

## Syntax

```
{
  "type": "repairhelditem",
  "hand": enum,
  "amount": int
}
```

* type: `repairhelditem`
    * Type must be set to "repairhelditem" for the entry to describe a repairhelditem behavior.
* hand: enum
    * _Optional_ - Defaults to the main hand.
    * Valid values are `MAIN` or `OFF`.
    * Determines which hand we're healing.
* amount: int
    * _Optional_ - Defaults to `1`.
    * The amount of damage to heal to the held item.