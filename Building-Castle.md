# Castle

Provides Paladin spaces and a town-wide kill-XP bonus when levelled.

[All buildings](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Buildings) · [Placement](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-and-Placement) · [Cost and level rules](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-Levels-and-Costs)

## Availability

Research [Unlock Castle](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Technology-Castle-and-Paladin#unlock-castle).

Command name: **`Castle`**. Inspect an existing instance with `!bid Castle` and `!info Castle <BID>`. Place an unlocked copy with `!build Castle`.

## Base values

| Property | Value |
| --- | --- |
| Base cost | 100,000 Food, 40,000 Gold, 100,000 Ore, 100,000 Wood |
| Added base cost per existing copy | 100% |
| Level 1 maximum health | 300 |
| Placement footprint | 16 × 16 base units before rotation |
| Health per further level | +20% of base health, rounded down |
| Highest level cap in current tree | 20 (requires its research) |
| Cost to upgrade to level T | 50% × (T − 1) of base cost, before discounts |

The placement footprint includes required clearance; it is not a promise that every part of that rectangle blocks walking. Rotation swaps its width and depth.

## Benefits

- [Paladin](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Role-Paladin) capacity: **1 at level 1**, plus **1 per further level**.
- Town kill-XP bonus: **+5% per level after 1**; adds to the bonuses from other completed military buildings.

At level 2, maximum health is **360**. A 1 → 2 upgrade has a base price of **50,000 Food, 20,000 Gold, 50,000 Ore, 50,000 Wood** before discounts. This upgrade is only available if a level 2 cap has been researched.

## Research

[Castle and Paladin](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Technology-Castle-and-Paladin).
