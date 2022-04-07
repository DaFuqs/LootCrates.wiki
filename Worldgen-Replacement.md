# About Worldgen Replacement
By Default, Loot Crates replaces all Chests, Barrels and Shulker Boxes that generate on worldgen and use a loot table to generate their loot with player tracked Loot Crates.

You are able to fine tune this replacement to match your use case perfectly via the `LootCratesWorldgenSettings.json5` config file.

If you do not want to replace containers on worldgen at all turn off the setting `ReplaceVanillaWorldgenChests` in the `LootCrates.json5`. If you just want to exclude single dimensions, add their identifiers to the `ReplaceVanillaWorldgenChestsDimensionsBlacklist`.

# `LootCratesWorldgenSettings.json5` format

## Crate Rarities
- `common`
- `uncommon`
- `rare`
- `epic`
- `ghost`
- `blaze`

# Examples

## Default Config
```
[
	{
		"loot_table": "",
		"entries": [
			{
				"crate_rarity": "common",
				"tracked_per_player": true,
				"lock_mode": "none",
				"inventory_deletion_mode": "never",
				"replenish_mode": "never",
				"weight": 5
			},
			{
				"crate_rarity": "epic",
				"tracked_per_player": true,
				"lock_mode": "none",
				"inventory_deletion_mode": "never",
				"replenish_mode": "never",
				"weight": 1
			}
		]
	},
	{
		"loot_table": "minecraft:chests/bastion_bridge",
		"entries": [{
			"crate_rarity": "blaze",
			"tracked_per_player": true,
			"lock_mode": "none",
			"inventory_deletion_mode": "never",
			"replenish_mode": "never"
		}]
	},
	{
		"loot_table": "minecraft:chests/bastion_hoglin_stable",
		"entries": [{
			"crate_rarity": "blaze",
			"tracked_per_player": true,
			"lock_mode": "none",
			"inventory_deletion_mode": "never",
			"replenish_mode": "never"
		}]
	},
	{
		"loot_table": "minecraft:chests/bastion_other",
		"entries": [{
			"crate_rarity": "blaze",
			"tracked_per_player": true,
			"lock_mode": "none",
			"inventory_deletion_mode": "never",
			"replenish_mode": "never"
		}]
	},
	{
		"loot_table": "minecraft:chests/bastion_treasure",
		"entries": [{
			"crate_rarity": "blaze",
			"tracked_per_player": true,
			"lock_mode": "none",
			"inventory_deletion_mode": "never",
			"replenish_mode": "never"
		}]
	},
	{
		"loot_table": "minecraft:chests/buried_treasure",
		"entries": [{
			"crate_rarity": "rare",
			"tracked_per_player": true,
			"lock_mode": "none",
			"inventory_deletion_mode": "never",
			"replenish_mode": "never"
		}]
	},
	{
		"loot_table": "minecraft:chests/end_city_treasure",
		"entries": [{
			"crate_rarity": "epic",
			"tracked_per_player": true,
			"lock_mode": "none",
			"inventory_deletion_mode": "never",
			"replenish_mode": "never"
		}]
	},
	{
		"loot_table": "minecraft:chests/simple_dungeon",
		"entries": [{
			"crate_rarity": "uncommon",
			"tracked_per_player": true,
			"lock_mode": "none",
			"inventory_deletion_mode": "never",
			"replenish_mode": "never"
		}]
	},
	{
		"loot_table": "minecraft:chests/stronghold_corridor",
		"entries": [{
			"crate_rarity": "uncommon",
			"tracked_per_player": true,
			"lock_mode": "none",
			"inventory_deletion_mode": "never",
			"replenish_mode": "never"
		}]
	},
	{
		"loot_table": "minecraft:chests/underwater_ruin_big",
		"entries": [{
			"crate_rarity": "rare",
			"tracked_per_player": true,
			"lock_mode": "none",
			"inventory_deletion_mode": "never",
			"replenish_mode": "never"
		}]
	},
	{
		"loot_table": "minecraft:chests/underwater_ruin_small",
		"entries": [{
			"crate_rarity": "rare",
			"tracked_per_player": true,
			"lock_mode": "none",
			"inventory_deletion_mode": "never",
			"replenish_mode": "never"
		}]
	},
	{
		"loot_table": "minecraft:chests/woodland_mansion",
		"entries": [{
			"crate_rarity": "ghost",
			"tracked_per_player": true,
			"lock_mode": "none",
			"inventory_deletion_mode": "never",
			"replenish_mode": "never"
		}]
	}
]
```