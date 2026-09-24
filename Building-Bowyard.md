# Bowyard

Provides Ranger spaces for ranged defence and a town-wide kill-XP bonus when levelled.

[All buildings](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Buildings) · [Placement](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-and-Placement) · [Cost and level rules](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-Levels-and-Costs)

## Availability

Research [Unlock Bowyard](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Technology-Bowyard-and-Ranger#unlock-bowyard).

Command name: **`Bowyard`**. Inspect an existing instance with `!bid Bowyard` and `!info Bowyard <BID>`. Place an unlocked copy with `!build Bowyard`.

## Base values

| Property | Value |
| --- | --- |
| Base cost | 2,400 Food, 1,500 Gold, 2,400 Ore, 2,400 Wood |
| Added base cost per existing copy | 100% |
| Level 1 maximum health | 150 |
| Placement footprint | 11 × 11 base units before rotation |
| Health per further level | +20% of base health, rounded down |
| Highest level cap in current tree | 20 (requires its research) |
| Cost to upgrade to level T | 50% × (T − 1) of base cost, before discounts |

The placement footprint includes required clearance; it is not a promise that every part of that rectangle blocks walking. Rotation swaps its width and depth.

## Benefits

- [Ranger](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Role-Ranger) capacity: **3 at level 1**, plus **1 per further level**.
- Town kill-XP bonus: **+5% per level after 1**; adds to the bonuses from other completed military buildings.

At level 2, maximum health is **180**. A 1 → 2 upgrade has a base price of **1,200 Food, 750 Gold, 1,200 Ore, 1,200 Wood** before discounts. This upgrade is only available if a level 2 cap has been researched.

## Research

[Bowyard and Ranger](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Technology-Bowyard-and-Ranger).
