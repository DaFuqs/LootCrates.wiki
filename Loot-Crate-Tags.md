All Loot Crates, be it chests, barrels or Shulker Crates share the same NBT tags.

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

## Properties
* `"TrackedPerPlayer"` (boolean; default: false): When set all logic - besides the inventory - is ran on a per player basis
* `"LockMode"` (string, see below; default: none): Controls if the Crate should be locked and if it should relock when there is new loot for the player
* `"Trapped"` (boolean; default: false): When true, the Crate will output a Redstone signal when opened, similar to a Trapped Chest
* `"ReplenishMode"` (string, see below; default: never): Controls when and how often the Crate should generate new loot
* `"ReplenishTimeTicks"` (long; default: -1): Auxiliary data for ReplenishMode to specify the interval between new loot generation
* `"InventoryDeletionMode"` (string, see below; default: never): Controls when the Crate should delete its inventory (to counter people cluttering the inventory with loot they do not want to take with them - preventing new loot to be generated for new players)

### Replenish Modes
* `"never"` (default): The Crate will never generate new loot after the first time
* `"game_time"`: Ingame-Ticks that have to have passed, as specified by `ReplenishTimeTicks`
* `"real_time"`: Real-Life Milliseconds that have to have passed, as specified by `ReplenishTimeTicks`, measured by the computer clock
* `"hourly"`: New loot each full new hour
* `"daily"`: New loot each new day (0:00)
* `"weekly"`: New loot each new week (Mondays)
* `"monthly"`: New loot the first day of the month

### Lock Modes
* `"none"` (default): Crate is not locked
* `"require_key"`: Unlocking the Crate requires a matching Key. The key will not be consumed
* `"require_key_relock"`:  Unlocking the Crate requires a matching Key. The key will not be consumed. Every time the Crate generates new loot it will require a key again
* `"consume_key"`:  Unlocking the Crate requires a matching Key. The key will be consumed
* `"consume_key_relock"`: Unlocking the Crate requires a matching Key. The key will be consumed. Every time the Crate generates new loot it will require a key again

### Inventory Deletion Modes
* `"never"` (default): The inventory will never be deleted automatically
* `"on_open"`: The inventory will always be cleared when the inventory is opened
* `"when_replenished"`: The inventory will always be cleared when new loot is able to be generated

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


