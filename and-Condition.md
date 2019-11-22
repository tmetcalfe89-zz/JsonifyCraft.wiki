An `and` condition checks that all of its conditions evaluate to true, and evaluates to false if not.

## Syntax

```
{
  "type": "and",
  "conditions": Condition[]
}
```

* type: `and`
    * Type must be set to "and" for the entry to describe an and condition.
* conditions: Condition[]
    * All of these conditions must evaluate to true in order for this condition to return true.
    * For a list of available conditions, see [[Conditions]].