A `consumehelditem` behavior consumes the specified number of held items.

## Syntax

```
{
  "type": "consumehelditem",
  "hand": enum,
  "amount": int
}
```

* type: `consumehelditem`
    * Type must be set to "consumehelditem" for the entry to describe a consumehelditem behavior.
* hand: enum
    * _Optional_ - Defaults to the main hand.
    * Valid values are `MAIN` or `OFF`.
    * Determines which hand we're taking from.
* amount: int
    * _Optional_ - Defaults to `1`.
    * The number of held items to consume.