# Forge

Provides Blacksmith capacity if present, but has no normal research unlock in the current tree. Blacksmith currently has no production action.

[All buildings](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Buildings) · [Placement](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-and-Placement) · [Cost and level rules](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-Levels-and-Costs)

## Availability

No ordinary research unlock is currently present.

Command name: **`Forge`**. Inspect an existing instance with `!bid Forge` and `!info Forge <BID>`.

## Base values

| Property | Value |
| --- | --- |
| Base cost | 250 Food, 250 Gold, 250 Ore, 250 Wood |
| Added base cost per existing copy | 100% |
| Level 1 maximum health | 300 |
| Placement footprint | 7 × 8 base units before rotation |
| Health per further level | +20% of base health, rounded down |
| Highest level cap in current tree | 1 (requires its research) |
| Cost to upgrade to level T | 50% × (T − 1) of base cost, before discounts |

The placement footprint includes required clearance; it is not a promise that every part of that rectangle blocks walking. Rotation swaps its width and depth.

## Benefits

- [Blacksmith](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Role-Blacksmith) capacity: **1 at level 1**, plus **1 per further level**.

At level 2, maximum health is **360**. A 1 → 2 upgrade has a base price of **125 Food, 125 Gold, 125 Ore, 125 Wood** before discounts. This upgrade is only available if a level 2 cap has been researched.
