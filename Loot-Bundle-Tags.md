# Loot Bundles
Loot bundles come in all rarities. They can be used by players to get random content of a set loot table in their inventory.

https://user-images.githubusercontent.com/26429514/133820478-b6ddfea9-5b03-41af-ab50-f85598c2e4f0.mp4

## Available Item tags
Tag                       | NBT Type      | Effect
------------------------- | ------------- | ------
LootTable                 | loot table    | The loot table identifier to be used for the players loot.
LootTableSeed             | long          | Seed for generating the loot table. 0 or omitted uses a random seed. Setting a seed means that the generated loot will always be the same

## Examples

### Example: Give-Command for a Loot Bag
    /give @p lootcrates:rare_loot_bag{LootTable: "minecraft:chests/bastion_treasure", display: {Name: '{"text":"Bastion Loot Bag"}'}} 1

### Example: Loot table dropping a Loot Bag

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
