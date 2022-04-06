All Loot Crates, be it chests, barrels or Shulker Crates share the same NBT tags.

## Properties
* `"TrackedPerPlayer"` (boolean; default: false): When set all logic - besides the inventory - is ran on a per player basis
* `"LockMode"` (string, see below; default: none): Controls if the Crate should be locked and if it should relock when there is new loot for the player
* `"Trapped"` (boolean; default: false): When true, the Crate will output a Redstone signal when opened, similar to a Trapped Chest
* `"ReplenishMode"` (string, see below; default: never): Controls when and how often the Crate should generate new loot
* `"ReplenishTimeTicks"` (long; default: -1): Auxiliary data for ReplenishMode to specify the interval between new loot generation
* `"InventoryDeletionMode"` (string, see below; default: never): Controls when the Crate should delete its inventory (to counter people cluttering the inventory with loot they do not want to take with them - preventing new loot to be generated for new players)

### Replenish Modes
* `"never"`: The Crate will never generate new loot after the first time
* `"game_time"`:
* `"real_time"`:
* `"hourly"`:
* `"daily"`:
* `"weekly"`:
* `"monthly"`:

### Lock Modes
* `"none"`:
* `"require_key"`:
* `"require_key_relock"`:
* `"consume_key"`:
* `"consume_key_relock"`:

### Inventory Deletion Modes
* `"never"`:
* `"on_open"`:
* `"when_replenished"`:

