An `or` condition checks that any of its conditions evaluate to true, and evaluates to false if not.

## Syntax

```
{
  "type": "or",
  "conditions": Condition[]
}
```

* type: `or`
    * Type must be set to "or" for the entry to describe an or condition.
* conditions: Condition[]
    * One of these conditions must evaluate to true in order for this condition to return true.
    * For a list of available conditions, see [[Conditions]].