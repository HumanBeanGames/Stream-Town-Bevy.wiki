# Monastery

Provides Priest spaces for healing and revival, and a town-wide kill-XP bonus when levelled.

[All buildings](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Buildings) · [Placement](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-and-Placement) · [Cost and level rules](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-Levels-and-Costs)

## Availability

Research [Unlock Monastery](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Technology-Monastery-and-Priest#unlock-monastery).

Command name: **`Monastery`**. Inspect an existing instance with `!bid Monastery` and `!info Monastery <BID>`. Place an unlocked copy with `!build Monastery`.

## Base values

| Property | Value |
| --- | --- |
| Base cost | 15,000 Food, 5,000 Gold, 15,000 Ore, 15,000 Wood |
| Added base cost per existing copy | 100% |
| Level 1 maximum health | 300 |
| Placement footprint | 10 × 6 base units before rotation |
| Health per further level | +20% of base health, rounded down |
| Highest level cap in current tree | 20 (requires its research) |
| Cost to upgrade to level T | 50% × (T − 1) of base cost, before discounts |

The placement footprint includes required clearance; it is not a promise that every part of that rectangle blocks walking. Rotation swaps its width and depth.

## Benefits

- [Priest](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Role-Priest) capacity: **3 at level 1**, plus **1 per further level**.
- Town kill-XP bonus: **+5% per level after 1**; adds to the bonuses from other completed military buildings.

At level 2, maximum health is **360**. A 1 → 2 upgrade has a base price of **7,500 Food, 2,500 Gold, 7,500 Ore, 7,500 Wood** before discounts. This upgrade is only available if a level 2 cap has been researched.

## Research

[Monastery and Priest](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Technology-Monastery-and-Priest).
