## Compatibility

### `crops`

List of in-game IDs of additional crops that are not supported out of the box.  
The only crop found so far to need this is `"neapolitan:adzuki_sprouts"`.

Must be a list of valid IDs surrounded by double quotes.  
Defaults to `["neapolitan:adzuki_sprouts"]`

### `blacklist`

List of in-game IDs for crops that under no condition can be right-click harvested.

Must be a list of valid IDs surrounded by double quotes.  
Defaults to `[]`

## Game balancing

### `require hoe`

Whether holding a hoe (either hands) is required to right-click harvest.

Must be a boolean value.  
Defaults to `false`

### `damage on harvest`

If `require hoe` is set to `true`, damage the hoe of the given amount (`0` to disable).

Must be a non-negative integer.  
Defaults to `0`

### `exhaustion multiplier`

Multiplier for the exhaustion caused when right-click harvesting (0 to disable, 1 for the same exhaustion regular block breaking causes).  
Testing is advised. Follow the table below for some approximate info (note that a player has up to 20 hunger points):
| Multiplier value | Hunger points per crop harvested | Crops required to deplete 1 hunger/saturation point |
|:-----------------|:---------------------------------|:----------------------------------------------------|
| 0.0              | 0                                | -                                                   |
| 1.0              | 0.001                            | 800                                                 |
| 5.0              | 0.006                            | 160                                                 |
| 10.0             | 0.013                            | 80                                                  |
| 50.0             | 0.063                            | 16                                                  |
| 100.0            | 0.125                            | 8                                                   |
| 200.0            | 0.25                             | 4                                                   |
| 400.0            | 0.5                              | 2                                                   |

Must be a number between `0.0` and `400.0` (inclusive, decimal values allowed).  
Defaults to `1.0`

### `exp on harvest`

Amount of experience **points** to grant on harvest (`0` to disable).

Must be a non-negative integer.  
Defaults to `0`

### `gather drops`

Whether to gather drops near the player when harvesting.  
Especially useful when multi-harvesting.

Must be a boolean value.  
Defaults to `false`

## Multi-harvest

WIP

### `tiers`

### `multi-harvest starting tier`

### `starting harvest area size`

### `area increment step`

- `multi-harvest starting tier`:  
  Tool tier starting from which it is possible to harvest multiple crops at once.  
  All tiers that cannot multi-harvest will have a 1x1 square area of effect (a single crop).  
  If **`starting harvest area size`** is set to `single` and **`area increment step`** to `none` multi-harvest will be effectively disabled, regardless of this config option value.  
  When set to `none` multi-harvest will be enabled without a tool too. Note that **`require hoe`** takes precedence.
- `starting harvest area size`:  
  Starting multi-harvest area size (square side length).  
  The area is always a square centered on the right-clicked crop.  
  Setting this to `single` and **`area increment step`** to `none` will effectively disable multi-harvest.
- `area increment step`:  
  Increment step for the harvest area size with higher tool tiers.  
  Setting this to `none` and **`starting harvest area size`** to `single` will effectively disable multi-harvest.
- `tiers`: since 1.21, Minecraft removed the concept of tier levels, so you need to specify yourself the tier order. A default one is provided.
