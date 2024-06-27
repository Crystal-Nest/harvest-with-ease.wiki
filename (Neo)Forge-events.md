## Events

WIP


OLD

## `HarvestWithEaseEvent` abstract class
`HarvestWithEaseEvent` is the abstract class from which all other events of this mod are derived.  
It extends `PlayerEvent`, which means that a method subscribing to `PlayerEvent` will receive also this event and all of its children.  
Like `PlayerEvent`, all children of this event are fired on the `MinecraftForge#EVENT_BUS`.  
A method subscribing to `HarvestWithEaseEvent` will receive all of its children.  

There's also a second abstract class called `HarvestWithEaseServerEvent` that extends this one and is extended by all events of this mod that only get fired server-side.  
The considerations about subscribing to the abstract events are the same as above.