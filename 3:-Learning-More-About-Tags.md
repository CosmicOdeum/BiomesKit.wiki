Here, i'll give a brief overview of tags and how they work for BiomesKit.

Firstly, tags come in a few different types.
* Boolean(bool): Boolean tags accept either True or False as inputs.
   * Example: `<allowOnLand>True</allowOnLand>` tells BiomesKit to allow the biome on land. Simple enough,
* Floats: Float tags accept a numeric value. These can accept fractions.
   * Example: `<minTemperature>15.5</minTemperature>` tells BiomesKit to only allow the biome on tile with an average temperature of 15.5 degrees Celsius or above.
* Integers(int): Integer tags accept a numeric value. Be careful, though. You can't use fractions on these!
   * Example: `<frequency>50</frequency>` tells BiomesKit to only allow your biome to spawn 50% of the time. Sort of. It's technically an exponent instead of a percent, but you don't need to worry about the difference.
* Strings: String tags accept anything you write, in theory. In practice, though, a string tag here will expect a filepath, and won't understand anything else.
   * Example: `<materialPath>World/MapGraphics/Default</materialPath>` tells BiomesKit where to look for the image you want to use as a graphic on the world map. Make sure there's actually a file where you point, or you'll get nasty errors!
* Enumeration: Enumeration tags are weird. They accept words, but act like they're numbers! This is how the game knows that mountains are bigger than hills.
   * Example: `<minHilliness>SmallHills</minHilliness>` tells BiomesKit to only allow the biome on tiles with at least small hills. It will also allow the biome on large hills and mountains, even impassable ones! Watch out, spawning biomes on impassable mountains does not automatically mean they'll be passable.
* List: List tags, as the name implies, are lists. List tags will accept specific kind of inputs, but each list tag is unique. Fun fact: the BiomesKit modExtension is actually one big list tag!
   * Example: 
```xml
<spawnOnBiomes>
      <li>
            <li>TemperateForest</li>
      </li>
</spawnOnBiomes>
``` 
tells BiomesKit to only spawn the biome on tiles already containing the temperate forest biome.

So that's the type of tags you can expect to see. Next up: [**A Full List of BiomesKit Tags**](https://github.com/biomes-team/BiomesKit/wiki/4:-A-Full-List-of-BiomesKit-Tags)