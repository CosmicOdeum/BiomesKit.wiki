Now that you know how to add tags and understand the different types of tags, it's time to learn about the individual tags themselves. This list assumes that you already know how to add each type of tag in general.

### list Tags:
* spawnOnBiomes
   * This tag accepts the defnames of other biomes as list items. The list will accept any biome from either vanilla or any mod. If you put the defname of another BiomesKit biome in this list, it will currently result in unpredictable behaviour. I am looking into solutions for that.
### string Tags:
* materialPath
   * This tag Accepts a filepath pointing to an image file. That image will then be used as a special graphic tile painted on top of your biome. This works similarly to the graphics for mountains, and should not be confused for the basic terrain graphic.
### int Tags
* materialLayer
   * This tag reads a number to determine what layer your image will be displayed on. If you set it to 3500 or below, your graphics will be covered by the basic terrain and be effectively invisible. If you set it to 3560 or above, your graphic will cover up the tile selection indicator and in game cursor.
* frequency
   * This tag reads a number to determine how frequently a biome shows up. If you set it to 0, the biome will never appear. if you set it to 100, the biome will appear on all eligible tiles.
* perlinCustomSeed
   * This tag sets a user-defined seed for perlin noise values. You probably don't need to use this, but here it is. This overwrites useAlternativePerlinSeedPreset.
### bool Tags:
* allowOnWater
* allowOnLand
* needRiver
* useAlternativePerlinSeedPreset
* usePerlin
### float Tags
* minTemperature
* maxTemperature
* minElevation
* maxElevation
* minNorthLatitude
* maxNorthLatitude
* minSouthLatitude
* maxouthLatitude
* minRainfall
* maxRainfall
* perlinCulling