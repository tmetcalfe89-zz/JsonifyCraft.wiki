A reaction is a combination of conditions to evaluate, and behaviors to perform if the conditions pass.

## Syntax

```
{
  "conditions": Condition[],
  "behaviors": Behavior[]
}
```

* conditions: Condition[]
    * _Optional_ - Defaults to not having any conditions.
    * A list of conditions that must all be met in order for the behaviors in this reaction to occur.
    * For a list of available conditions, see [[Conditions]].
* behaviors: Behavior[]
    * A list of behaviors to take place.
    * For a list of available behaviors, see [[Behaviors]].