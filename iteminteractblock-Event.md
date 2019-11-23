A `iteminteractblock` Event is triggered whenever a player interacts with (right-clicks) a block with a target item in their hand.

## Variables

The following variables are created and passed to the event context that is used to resolve the event:

* block_x
    * The x of the target block.
* block_y
    * The y of the target block.
* block_z
    * The z of the target block.
* rt_x
    * The x of the raytraced block. Use this if you're looking for liquids.
* rt_y
    * The y of the raytraced block. Use this if you're looking for liquids.
* rt_z
    * The z of the raytraced block. Use this if you're looking for liquids.