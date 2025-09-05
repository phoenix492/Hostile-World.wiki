Much of the mod's behavior is data-driven in an attempt to make the lives of modpack and datapack developers easier.

### `#hostileworld:fungal_infection_immune` - Entity Tag  
Entities with this tag won't tick for fungal infection checking, meaning it will never build up, drop or, or apply the corresponding Mycorrhiza effect level.

***

### `#hostileworld:builds_fungal_infection` - Biome Tag(s)  
This is actually three different tags, `#hostileworld:builds_fungal_infection_slow`, `#hostileworld:builds_fungal_infection_standard`, and `#hostileworld:builds_fungal_infection_fast`. These provide a shortcut via tags to assign values of 2, 5, and 10 (respectively) for fungal infection build-up.

***

### `/data_maps/worldgen/biome/fungal_infection_buildup.json` - Data Map
Allows you to configure specific environmental fungal infection values for different biomes and biome tags. 
```json
{
  "values": {
    "#hostileworld:builds_fungal_infection_fast": {
      "fungalInfectionBuildupQuantity": 10
    },
    "#hostileworld:builds_fungal_infection_slow": {
      "fungalInfectionBuildupQuantity": 2
    },
    "#hostileworld:builds_fungal_infection_standard": {
      "fungalInfectionBuildupQuantity": 5
    }
  }
}
```
See the [NeoForge documentation](https://docs.neoforged.net/docs/1.21.1/resources/server/datamaps/) on datamaps for more info. 
