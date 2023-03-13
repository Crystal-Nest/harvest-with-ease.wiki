## HarvestCheck event
This event is fired when checking whether the player can harvest the right-clicked block.  
When the event fires, the right-clicked block will have been already verified as a crop block (WIP: add the meaning of being verified as a crop block).  
This event is an event provided by the Forge API: PlayerEvent$HarvestCheck (WIP: this may change soon).

## BeforeHarvest event
This event is fired right before all the harvesting related actions are taken.  
WIP

## HarvestDrops event
This event is fired when collecting the harvest drops to drop.  
The default drops are calculated before dispatching the event and already have the one seed removed.  
Calling `HarvestDrops#getDrops()` will return the current list of drops, but further computations may change it.  
WIP: currently drops can only be added, not removed, this will change very soon. Thinking also of allowing to cancel the event prematurely to prevent other mods to tweak the drops further.

## AfterHarvest event
This event is fired right after all the harvesting related actions are taken.  
WIP