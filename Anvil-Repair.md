Used to define custom anvil repairing (which item/tag can repair which other item, how much and at what cost). This is a data pack feature, loaded and applied by ExperienceTweaks (`experiencetweaks`) itself; other mods (e.g. Insane's Survival Overhaul) may consume this data optionally if ExperienceTweaks is installed alongside them.

Path: `data/<namespace>/anvil_repairs/*.json` — the reload listener reads this folder across every namespace, so both ExperienceTweaks' own defaults ([here](https://github.com/Insane96/ExperienceTweaks/tree/1.21.1/src/main/resources/data/experiencetweaks/anvil_repairs)) and other mods'/data packs' definitions are loaded together.

### Definition
* `item_to_repair`: Item ID or item tag that can be repaired.
* `repair`: An array of Repair Data defining which and how many items repair `item_to_repair`.
  * A Repair Data entry:
    * `repair_material`: Item ID or item tag that will be used to repair `item_to_repair`.
    * `amount`: The amount of `repair_material` required to fully repair `item_to_repair`.
    * `max_repair`: (Optional, default `1`) Max percentage (0~1) that this material can repair `item_to_repair` up to. E.g. `0.5` means this material can only repair up to 50% of the item's durability.
    * `cost_multiplier`: (Optional, default `1`) A multiplier to the base cost of repairing, used to calculate the correct xp cost. E.g. this should be higher for nuggets than for ingots.

### Example
```json
{
  "item_to_repair": "minecraft:iron_sword",
  "repair": [
    { "repair_material": "minecraft:iron_ingot", "amount": 2 },
    { "repair_material": "minecraft:iron_nugget", "amount": 18, "cost_multiplier": 9 }
  ]
}
```

### [Default data](https://github.com/Insane96/ExperienceTweaks/tree/1.21.1/src/main/resources/data/experiencetweaks/anvil_repairs)
