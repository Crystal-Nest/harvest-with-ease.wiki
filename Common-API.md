The entire API available for the common module is encapsulated within the `HarvestUtils` utility class, which offers several useful methods for checking specific properties of crops.

Additionally, the common module includes interfaces implemented by all loader-specific events, allowing you to design logic within the common module and share it across your loader-specific modules when subscribing to these events.

## `HarvestUtils`

Below is a description of each field/method in the class. All methods are also documented with Javadoc comments in the code.

* `TagKey<Block> BLACKLIST`:  
  Block tag key for HWE blacklist tag, used in conjunction with the `blacklist` configuration option to determine which crops are excluded from right-click harvesting.

* `isBlacklisted(BlockState)`:  
  Determines if the given block is excluded from right-click harvesting because it's either in the `blacklist` block tag or in the `blacklist` configuration option.

* `isCrop(Block)`:  
  Checks whether the given block is considered as a crop for the purpose of right-click harvesting.

* `getAge(BlockState)`:  
  Retrieves the `age` property from the given block state. Note that this method may throw an exception if the `age` property is absent or if a property named `age` exists but is not an `IntegerProperty`.

* `isMature(BlockState, IntegerProperty)`:  
  Determines if the crop specified by the given block state is mature by comparing its `age` value to the maximum value of the provided `age` property.

* `isMature(BlockState)`:  
  An overload of the previous method, this version performs the same function by internally calling `getAge(BlockState)`.

* `isTallCrop(BlockGetter, BlockState, BlockPos)`:  
  Checks whether the crop specified by the given block state is a _tall crop_, defined as a crop consisting of multiple vertically connected blocks of the same type. Note that, although this is the most common and generalized implementation of a _tall crop_, other implementations may exist.

* `isTierForMultiHarvest(TieredItem)`:  
  Uses [Cobweb Tool Tiers API](https://github.com/Crystal-Nest/cobweb/wiki/Common-API#tool-tiers) to check whether the given item can perform multi-harvest.