# Path

A walkable surface that improves citizen movement by 5% per Path level, including level 1. Place individual sections or routed lines; thickpath produces a wider route.

[All buildings](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Buildings) · [Placement](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-and-Placement) · [Cost and level rules](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-Levels-and-Costs)

## Availability

Research [Unlock Paths](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Technology-Paths#unlock-paths).

Command name: **`Path`**. Inspect an existing instance with `!bid Path` and `!info Path <BID>`. Place an unlocked copy with `!build Path`.

## Base values

| Property | Value |
| --- | --- |
| Base cost | 130 Ore, 150 Wood |
| Added base cost per existing copy | 0% |
| Level 1 maximum health | 16 |
| Placement footprint | 1 × 1 base units before rotation |
| Health per further level | +20% of base health, rounded down |
| Highest level cap in current tree | 13 (requires its research) |
| Cost to upgrade to level T | 50% × (T − 1) of base cost, before discounts |

The placement footprint includes required clearance; it is not a promise that every part of that rectangle blocks walking. Rotation swaps its width and depth.

## Benefits

- Citizen movement speed on a completed section: **+5% × Path level**; 5% at level 1 and 25% at level 5.

At level 2, maximum health is **19**. A 1 → 2 upgrade has a base price of **65 Ore, 75 Wood** before discounts. This upgrade is only available if a level 2 cap has been researched.

## Research

[Paths](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Technology-Paths).
