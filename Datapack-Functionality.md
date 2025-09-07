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

***

### `/data_maps/worldgen/biome/fungal_spread_transform.json` - Data Map  
Determines which Source blocks/block tags are transformed into what Target blocks when fungus spreads to them.  
```json
{
  "values": {
    "#hostileworld:becomes_brown_mushroom": "minecraft:brown_mushroom",
    "#hostileworld:becomes_brown_mushroom_block": "minecraft:brown_mushroom_block",
    "#hostileworld:becomes_mushroom_stem": "minecraft:mushroom_stem",
    "#hostileworld:becomes_mycelium": "minecraft:mycelium",
    "#hostileworld:becomes_red_mushroom": "minecraft:red_mushroom",
    "#hostileworld:becomes_red_mushroom_block": "minecraft:red_mushroom_block",
    "#hostileworld:consumed_by_fungus": "minecraft:air"
  }
}
```

***

### `#hostileworld:becomes_XXX` - Block Tags  
Blocks with these tags will turn into the corresponding block when fungus attempts to spread to them. Note this simply serves as a shortcut for an entry in the datamap above.  
`#hostileworld:becomes_mycelium`  
`#hostileworld:becomes_brown_mushroom`  
`#hostileworld:becomes_brown_mushroom_block`  
`#hostileworld:becomes_red_mushroom`  
`#hostileworld:becomes_red_mushroom_block`  
`#hostileworld:becomes_mushroom_stem`  
`#hostileworld:consumed_by_fungus` - Becomes air, meant to evoke the feeling of the fungus consuming the block in question.  
`#hostileworld:becomes_fungus` - Default tag, includes above tags. Used for checking spread eligibility. Blocks added to it and none of the others will become red_mushroom_block by default, however it is recommend you instead assign them to `#hostileworld:becomes_red_mushroom_block` directly if this is your desired result.