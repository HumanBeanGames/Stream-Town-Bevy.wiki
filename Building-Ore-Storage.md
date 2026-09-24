# Ore Storage

Increases shared Ore capacity. Stone is an alias for Ore, not a different resource.

[All buildings](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Buildings) · [Placement](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-and-Placement) · [Cost and level rules](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-Levels-and-Costs)

## Availability

Research [Unlock Ore Storage](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Technology-Ore-Storage#unlock-ore-storage).

Command name: **`OreStorage`**. Inspect an existing instance with `!bid OreStorage` and `!info OreStorage <BID>`. Place an unlocked copy with `!build OreStorage`.

## Base values

| Property | Value |
| --- | --- |
| Base cost | 500 Food, 500 Gold, 500 Ore, 500 Wood |
| Added base cost per existing copy | 50% |
| Level 1 maximum health | 25 |
| Placement footprint | 5 × 5 base units before rotation |
| Health per further level | +20% of base health, rounded down |
| Highest level cap in current tree | 20 (requires its research) |
| Cost to upgrade to level T | 50% × (T − 1) of base cost, before discounts |

The placement footprint includes required clearance; it is not a promise that every part of that rectangle blocks walking. Rotation swaps its width and depth.

## Benefits

- Ore: **10,000 at level 1**, plus **5,000 per further level**, before applicable storage research.

At level 2, maximum health is **30**. A 1 → 2 upgrade has a base price of **250 Food, 250 Gold, 250 Ore, 250 Wood** before discounts. This upgrade is only available if a level 2 cap has been researched.

## Research

[Ore Storage](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Technology-Ore-Storage).
