Now that you know how to add tags and understand the different types of tags, it's time to learn about the individual tags themselves. This list assumes that you already know how to add each type of tag in general.

### list Tags:
* **spawnOnBiomes**
   * This tag accepts the defnames of other biomes as list items. The list will accept any biome from either vanilla or any mod. If you put the defname of another BiomesKit biome in this list, it will currently result in unpredictable behaviour. I am looking into solutions for that.
### string Tags:
* **materialPath**
   * This tag Accepts a filepath pointing to an image file. That image will then be used as a special graphic tile painted on top of your biome. This works similarly to the graphics for mountains, and should not be confused for the basic terrain graphic.
### int Tags
* **materialLayer**
   * This tag reads a number to determine what layer your image will be displayed on. If you set it to 3500 or below, your graphics will be covered by the basic terrain and be effectively invisible. If you set it to 3560 or above, your graphic will cover up the tile selection indicator and in game cursor.
* **frequency**
   * This tag reads a number to determine how frequently a biome shows up. If you set it to 0, the biome will never appear. If you set it to 100, the biome will appear on all eligible tiles.
* **perlinCustomSeed**
   * This tag sets a user-defined seed for perlin noise values. You probably don't need to use this, but here it is. This overwrites useAlternativePerlinSeedPreset.
### bool Tags:
* **allowOnWater**
   * This tag determines if the biome is allowed to spawn on water tiles, such as oceans and lakes. If not assigned in your BiomeDef, it will default to False.
* **allowOnLand**
   * This tag determines if the biome is allowed to spawn on land tiles. If not assigned in your BiomeDef, it will default to False.
* **needRiver**
   * This tag determines if the biome is restricted to spawning only on tiles with rivers. If set to True, the biome will spawn only on river tiles. If set to False, the biome will spawn on tiles with and without rivers. If not assigned in your BiomeDef, it will default to False.
* **usePerlin**
   * This tag determines if your biome will use perlin noise for spawning. Setting this to True results in a pseudorandom distribution over eligible tiles, resulting in holes in the biome's distribution, even if you have frequency set to 100.
* **useAlternativePerlinSeedPreset**
   * This tag determines what seed preset your perlin noise will use. Only relevant if usePerlin is set to True. If Set to False, the perlin uses the world seed. If set to True, the perlin uses the TileID for the seed. The alternative seed provides a more even distribution with less clumping.
* **randomizeHilliness**
   * This tag creates random hills on the biome's tile.
### float Tags
* **minTemperature**
   * This tag prevents the biome from spawning on tiles below the set average temperature.
* **maxTemperature**
   * This tag prevents the biome from spawning on tiles above the set average temperature.
* **minElevation**
   * This tag prevents the biome from spawning on tiles below the set elevation.
* **maxElevation**
   * This tag prevents the biome from spawning on tiles above the set elevation.
* **minRainfall**
   * This tag prevents the biome from spawning on tiles below the set rainfall.
* **maxRainfall**
   * This tag prevents the biome from spawning on tiles above the set rainfall.
* **perlinCulling**
   * This tag culls lower perlin values. Although culling is strictly needed, the tag is not. BiomesKit will interpret a lack of a tag as 0.5, which will cull the lower 50% of values. Note that setting this to 1 does not fully remove the biome. You need to use frequency for that.
### Latitude Tags:
These are all floats, but interact with each other in a somewhat complicated way. If you define only northern latitude limits, for example, and use no tags for southern latitudes, the biome will spawn only on the northern hemispshere. On the other hand, if you define both southern and northern latitude limits, the biome will spawn within the assigned limits on both hemispsheres without conflicting.
* **minNorthLatitude**
   * This tag prevents the biome from spawning on tiles below the set latitude on the northern hemisphere.
* **maxNorthLatitude**
   * This tag prevents the biome from spawning on tiles above the set latitude on the northern hemisphere.
* **minSouthLatitude**
   * This tag prevents the biome from spawning on tiles below the set latitude on the southern hemisphere.
* **maxouthLatitude**
   * This tag prevents the biome from spawning on tiles above the set latitude on the southern hemisphere.
### enum Tags:
* **minHilliness**
   * This tag prevents the biome from spawning on tiles below the set hilliness.
* **maxHilliness**
   * This tag prevents the biome from spawning on tiles above the set hilliness.
* **spawnHills**
   * This tag actually alters the hilliness of the tile the biome is spawning on. Values are: Flat, SmallHills, LargeHills, Mountainous and Impassable