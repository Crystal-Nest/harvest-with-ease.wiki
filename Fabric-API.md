## `HARVEST_CHECK` event
This event is fired when checking whether the player can harvest the right-clicked crop.  
When the event fires, the right-clicked block will have been already verified as a crop block, meaning it is either a subclass of `CropBlock`, `NetherWartBlock`, `CocoaBlock` or its identifier is one of the items inside the crops property of this mod configuration file.

The last parameter passed to the listeners of this event is an instance of `HarvestCheckEvent`. It allows to cancel the event, preventing further processing from other listeners, and to peek at the current value that would be returned by this event when terminating.  
The return value of your listener is what allows the player to right-click harvest and defaults to `true`. Be aware that, unless you cancel the event by calling `setCanceled(boolean)`, execution by other listeners may change the final return value.

Note that, when this event fires, the age of the crop won't have been determined yet, so even if true is returned at the end of this event, the right-click harvest may not happen.  
Note also that this is the only event that fires on both server and client, unlike all other events that fire only server-side, so make sure to return and/or cancel the event the same on both times to avoid desynchronization.

## `BEFORE_HARVEST` event
This event is fired only server-side right before all the harvesting related actions are taken.
This event only serves as a hook for other mods to execute some code before right-click harvesting.
If you wish to prevent the harvest use the [`HARVEST_CHECK` event](#harvest_check-event).

## `HARVEST_DROPS` event
WIP

## `AFTER_HARVEST` event
This event is fired only server-side right after all the harvesting related actions are taken (the right-click harvest succeeded).
This event only serves as a hook for other mods to execute some code after right-click harvesting.

## Events phases
There are 3 phases for each event:
* `HarvestWithEaseEvents#PRIORITY_PHASE` for listeners that should be executed first, taking priority over others.
* `Event#DEFAULT_PHASE` for listeners that do not need neither to be executed first or last.
* `HarvestWithEaseEvents#DEFERRED_PHASE` for listeners that should be executed last, after others.