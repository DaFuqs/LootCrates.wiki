If you are using a 2.x.x Build of Loot Crates you will find all documentation you require here. The rest of the wiki is written with the changes in 3.0.0 in mind.

# Loot Bundles
Loot bundles come in all rarities. They can be used by players to get random content of a set loot table in their inventory.

https://user-images.githubusercontent.com/26429514/133820478-b6ddfea9-5b03-41af-ab50-f85598c2e4f0.mp4

### Available Loot Bundle Item tags
Tag                       | NBT Type      | Effect
------------------------- | ------------- | ------
LootTable                 | loot table    | The loot table identifier to be used for the players loot.
LootTableSeed             | long          | Seed for generating the loot table. 0 or omitted uses a random seed. Setting a seed means that the generated loot will always be the same

## Keys & Loot Crates

## Keys
Crates may be locked, requiring a key with matching rarity to unlock.
Other than that the keys themselves are rather unspectacular.

### Chest Loot Crates & Loot Barrels

## Available Item tag data
Those have to be set under the tag "BlockEntityTag" to have an effect (analog to vanilla items).
The data is identical between loot and shulker crates.

Tag                       | NBT Type      | Effect
------------------------- | ------------- | ------
LootTable                 | loot table    | The loot table identifier to be used to fill the crate when it's interacted with
LootTableSeed             | long          | Seed for generating the loot table. 0 or omitted uses a random seed. Setting a seed means that the generated loot will always be the same
ReplenishTimeTicks        | long          | When the crate is accessed it will take that many ticks until new loot can be generated. Setting the value to <= 0 results in generating the content just once - at the time of the first opening.
Locked                    | boolean       | When true a key with matching rarity will be required to unlock the crate and access it's contents
Trapped                   | boolean       | When true the crate will output a redstone signal when opened, similar to a Trapped Chest
DoNotConsumeKeyOnUnlock   | boolean       | When true opening a locked crate will not consume the key.
OncePerPlayer             | boolean       | When true every player can only use the crate once to generate loot. "ReplenishTimeTicks" has to be set to >0.
RelocksWhenNewLoot        | boolean       | When true and the crate will be locked when new loot is generated. Superseded the "Locked" property, when true
Inventory                 | list of items | Analog vanilla shulker chests. Defines the items stored in the crate. Can be used to define items that are always present in a crate at first opening. (chest crates can have this set, too. They just don't set it when broken, because they are meant to be unbreakable outside creative)

**Warning:**

Handle some combinations with care. Or do you really want players to have portable containers that generate new loot every minute?

## Examples
Following examples use a Rare Chest Loot Crate named "Bastion Treasure Crate" containing the vanilla bastion_treasure loot table, that is locked and will be restocked every 60 ticks (3 seconds).

You can find more examples, like a documented worldgen replacement config file and demo datapack under [./example_datapacks/](https://github.com/DaFuqs/LootCrates/tree/main/example_datapacks)

### Give-Command for a Loot Crate

    /give @p lootcrates:rare_chest_loot_crate{BlockEntityTag: {LootTable: "minecraft:chests/bastion_treasure", Locked: 1b, ReplenishTimeTicks: 60L}, display: {Name: '{"text":"Bastion Treasure Crate"}'}} 1
    
### SetBlock-Command for a Loot Crate

    /setblock ~ ~ ~ lootcrates:rare_chest_loot_crate{LootTable: "minecraft:chests/bastion_treasure", Locked: 1b, ReplenishTimeTicks: 60L, CustomName: '{"text":"Bastion Treasure Crate"}'}
    
### Loot table for a Loot Crate

```json
{
  "type": "minecraft:entity",
  "pools": [{
    "rolls": 1,
    "entries": [{
      "type": "item",
      "name": "lootcrates:rare_chest_loot_crate",
      "functions": [{
        "function": "set_nbt",
        "tag": "{BlockEntityTag: {LootTable: \"minecraft:chests/bastion_treasure\", Locked: 1b, ReplenishTimeTicks: 60L}, display: {Name: '{\"text\":\"Bastion Treasure Crate\"}'}}"
      }]
    }]
  }]
}
```

### Loot table for a Loot Bag

```json
{
  "type": "minecraft:entity",
  "pools": [{
    "rolls": 1,
    "entries": [{
      "type": "minecraft:item",
      "name": "lootcrates:common_loot_bag",
      "functions": [{
        "function": "minecraft:set_nbt",
        "tag": "{ LootTable: \"minecraft:chests/bastion_treasure\", display: {Name: '{\"text\":\"Bastion Loot Bag\"}'}}"
      }]
    }]
  }]
}
```