A `not` condition checks that none of its conditions evaluate to true, and evaluates to false if not.

## Syntax

```
{
  "type": "not",
  "conditions": Condition[]
}
```

* type: `not`
    * Type must be set to "not" for the entry to describe a not condition.
* conditions: Condition[]
    * None of these conditions must evaluate to true in order for this condition to return true.
    * For a list of available conditions, see [[Conditions]].