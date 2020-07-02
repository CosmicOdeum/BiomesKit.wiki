To use BiomesKit, you must first have a BiomeDef. If you don't know what that is, [you should start here instead.](https://www.rimworldwiki.com/wiki/Modding) The first step is to set the workerClass  to BiomesKit.UniversalBiomeWorker.
The beginning of your BiomeDef should look like this:
```xml
  <BiomeDef>
    <defName>YourModName_BiomeName</defName>
    <label>biomename</label>
    <description>Biome Description.</description>
    <workerClass>BiomesKit.UniversalBiomeWorker</workerClass> <!-- This is the important bit here. -->
```
The second step is to add a modExtension. Add this just below your workerClass:

```xml
<modExtensions>
      <li Class="BiomesKit.BiomesKitControls">
      </li>
</modExtensions>
```
Your BiomeDef is now accessing BiomesKit. However, it still won't actually spawn. For that, let's start by [**Adding Your First Tag.**](https://github.com/biomes-team/BiomesKit/wiki/2:-Adding-Your-First-Tag)