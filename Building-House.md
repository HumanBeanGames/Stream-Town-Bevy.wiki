# House

Adds one NPC recruit space. Further levels improve town gathering speed and building health, but do not add further recruit spaces.

[All buildings](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Buildings) · [Placement](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-and-Placement) · [Cost and level rules](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-Levels-and-Costs)

## Availability

Available at town start.

Command name: **`House`**. Inspect an existing instance with `!bid House` and `!info House <BID>`. Place an unlocked copy with `!build House`.

## Base values

| Property | Value |
| --- | --- |
| Base cost | 500 Food, 250 Gold, 500 Ore, 500 Wood |
| Added base cost per existing copy | 100% |
| Level 1 maximum health | 50 |
| Placement footprint | 6 × 7 base units before rotation |
| Health per further level | +30% of base health, rounded down |
| Highest level cap in current tree | 20 (requires its research) |
| Cost to upgrade to level T | 50% × (T − 1) of base cost, before discounts |

The placement footprint includes required clearance; it is not a promise that every part of that rectangle blocks walking. Rotation swaps its width and depth.

## Benefits

- Recruit capacity: **1 at level 1**, plus **0 per further level**, before applicable storage research.
- Town gathering rate: **+0.5% per level after 1**; adds to the bonuses from other completed Houses.

At level 2, maximum health is **65**. A 1 → 2 upgrade has a base price of **250 Food, 125 Gold, 250 Ore, 250 Wood** before discounts. This upgrade is only available if a level 2 cap has been researched.

## Research

[Housing and Citizens](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Technology-Housing-and-Citizens).
