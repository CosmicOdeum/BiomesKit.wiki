You've got your workerClass and your modExtension. Now it's time to actually use them.
Let's start by adding the allowOnLand tag. This will allow your biome to spawn on land.
allowOnLand is a bool, meaning it must be set to either True or False. It looks like this:
```xml
<allowOnLand>True</allowOnLand>
```
Placing it inside your modExtension looks like this:
```xml
<modExtensions>
      <li Class="BiomesKit.BiomesKitControls">
      <allowOnLand>True</allowOnLand>
      </li>
</modExtensions>
```
Your biome will now spawn on land tiles. It doesn't have any other restrictions though, so it will likely cover the entire landmass of your world. You can fix that with other tags.

Next up: [**Learning More About Tags**](https://github.com/biomes-team/BiomesKit/wiki/3:-Learning-More-About-Tags)