## Adding Harvest With Ease as a dependency
Harvest With Ease mod files are hosted by CurseForge, so to add it as a dependency you can follow the tutorial on [CurseMaven](https://www.cursemaven.com/).  
In short, here's an example of the code to put in your `build.gradle` file:  
```groovy
/*
 * Other stuff
 */
repositories {
  /* 
   * Other repositories
   */
  maven {
    url "https://cursemaven.com"
    content {
      includeGroup "curse.maven"
    }
  }
}
dependencies {
  /* 
   * Other dependencies
   */
  implementation fg.deobf("curse.maven:harvestwithease-602171:xxxxxxx") // Harvest With Ease dependency, "xxxxxxx" should be replaced with the file ID of the version you need
}
```
Finally, if you're on Forge remember to add the following to your `mods.toml`:
```toml
[[dependencies.modid]]
    modId="soulfired"
    mandatory=true # Set it to false if Harvest With Ease should be an optional dependency
    versionRange="[6.0.0.0,)" # As the time of writing, 6.0.0.0 is the latest version and the first to include the API
    ordering="NONE"
    side="BOTH"
```
If you're on Fabric, add instead the following to your `fabric.mod.json`:
```json
  "depends": {
    "fabricloader": ">=loader_version",
    "fabric": "*",
    "minecraft": "minecraft_version",
    "harvestwithease": "^6.0.0.0"
    "java": ">=17"
  }
```
Alternatively, if Harvest With Ease should be an optional dependency, add:
```json
  "depends": {
    "fabricloader": ">=loader_version",
    "fabric": "*",
    "minecraft": "minecraft_version",
    "java": ">=17"
  },
  "suggests": {
    "harvestwithease": "^6.0.0.0"
  }
```