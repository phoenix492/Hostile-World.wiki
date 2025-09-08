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
Determines which Source blocks/block tags are transformed into what Target blocks when fungus spreads to them, and under what conditions.  
Each entry is made up of a block or block tag, followed by an object containing a list of configuration options.  
`target` - What this block/block tag will turn into.  
`failChance` - Percentage chance as a decimal of spreading to this block failing early. Can be used to "slow down" spread to specific blocks.  
`consumeChance` - Percentage chance as a decimal that instead of being replaced with the `target` block, this block will instead be replaced by air. Used for grass -> mushrooms by default, since otherwise the density in plains is too high.  
`myceliumCheck` - Whether to check for the presence of Mycelium under this block before transforming. Used for mushrooms to avoid pop-off and subsequent item drop spam.  
`propagationCheck` - Whether to perform the same check used when determining if grass like blocks (podzol, mycelium, grass) are able to spread. Used for Mycelium to preserve behavior of not spreading to blocks where it would just be destroyed. 
```json
{
  "values": {
    "#hostileworld:becomes_brown_mushroom": {
      "consumeChance": 0.75,
      "myceliumCheck": true,
      "target": "minecraft:brown_mushroom"
    },
    "#hostileworld:becomes_brown_mushroom_block": {
      "target": "minecraft:brown_mushroom_block"
    },
    "#hostileworld:becomes_mushroom_stem": {
      "target": "minecraft:mushroom_stem"
    },
    "#hostileworld:becomes_mycelium": {
      "propagationCheck": true,
      "target": "minecraft:mycelium"
    },
    "#hostileworld:becomes_red_mushroom": {
      "consumeChance": 0.25,
      "myceliumCheck": true,
      "target": "minecraft:red_mushroom"
    },
    "#hostileworld:becomes_red_mushroom_block": {
      "target": "minecraft:red_mushroom_block"
    },
    "#hostileworld:consumed_by_fungus": {
      "target": "minecraft:air"
    }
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