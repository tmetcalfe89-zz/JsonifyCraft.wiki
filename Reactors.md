Reactors are objects that respond to events in the world.

## Syntax

All fields are required unless noted.

```
{
  "type": "reactor",
  "reactions": Reaction[]
}
```

* type: "reactor"
    * _Optional_ - This is not required if it is created within another game object.
    * Type must be set to "reactor" for the entry to describe a reactor.
* reactions: Reaction[]
    * This stores information about the reactions to the event.
    * For more information, see [[Reaction]].