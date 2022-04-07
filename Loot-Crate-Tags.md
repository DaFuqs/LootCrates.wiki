All Loot Crates, be it chests, barrels or Shulker Crates share the same NBT tags.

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

