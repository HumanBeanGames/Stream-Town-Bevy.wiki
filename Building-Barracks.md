# Barracks

Provides Soldier spaces and a town-wide kill-XP bonus when levelled.

[All buildings](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Buildings) · [Placement](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-and-Placement) · [Cost and level rules](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-Levels-and-Costs)

## Availability

Research [Unlock Barracks](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Technology-Barracks-and-Soldier#unlock-barracks).

Command name: **`Barracks`**. Inspect an existing instance with `!bid Barracks` and `!info Barracks <BID>`. Place an unlocked copy with `!build Barracks`.

## Base values

| Property | Value |
| --- | --- |
| Base cost | 1,200 Food, 800 Gold, 1,200 Ore, 1,200 Wood |
| Added base cost per existing copy | 100% |
| Level 1 maximum health | 150 |
| Placement footprint | 10 × 10 base units before rotation |
| Health per further level | +20% of base health, rounded down |
| Highest level cap in current tree | 20 (requires its research) |
| Cost to upgrade to level T | 50% × (T − 1) of base cost, before discounts |

The placement footprint includes required clearance; it is not a promise that every part of that rectangle blocks walking. Rotation swaps its width and depth.

## Benefits

- [Soldier](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Role-Soldier) capacity: **3 at level 1**, plus **1 per further level**.
- Town kill-XP bonus: **+5% per level after 1**; adds to the bonuses from other completed military buildings.

At level 2, maximum health is **180**. A 1 → 2 upgrade has a base price of **600 Food, 400 Gold, 600 Ore, 600 Wood** before discounts. This upgrade is only available if a level 2 cap has been researched.

## Research

[Barracks and Soldier](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Technology-Barracks-and-Soldier).
