Reactors are objects that respond to events in the world.

## Syntax

All fields are required unless noted.

```
{
  "type": "reactor",
  "event": enum,
  "reactions": Reaction[]
}
```

* type: "reactor"
    * _Optional_ - This is not required if it is created within another game object.
    * Type must be set to "reactor" for the entry to describe a reactor.
* event: enum
    * Specifies which event this reactor will react to.
    * For a list of valid values, see [[Events]].
* reactions: Reaction[]
    * This stores information about the reactions to the event.
    * For more information, see [[Reactions]].