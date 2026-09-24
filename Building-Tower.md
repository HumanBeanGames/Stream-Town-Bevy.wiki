# Tower

Fires arrows automatically and provides Defender spaces. Its arrows protect the town but do not generate credited citizen kills, Gold rewards or kill-quest progress.

[All buildings](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Buildings) · [Placement](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-and-Placement) · [Cost and level rules](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-Levels-and-Costs)

## Availability

Available at town start.

Command name: **`Tower`**. Inspect an existing instance with `!bid Tower` and `!info Tower <BID>`. Place an unlocked copy with `!build Tower`.

## Base values

| Property | Value |
| --- | --- |
| Base cost | 500 Food, 800 Gold, 500 Ore, 500 Wood |
| Added base cost per existing copy | 50% |
| Level 1 maximum health | 150 |
| Placement footprint | 3 × 3 base units before rotation |
| Health per further level | +20% of base health, rounded down |
| Highest level cap in current tree | 20 (requires its research) |
| Cost to upgrade to level T | 50% × (T − 1) of base cost, before discounts |

The placement footprint includes required clearance; it is not a promise that every part of that rectangle blocks walking. Rotation swaps its width and depth.

## Benefits

- [Defender](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Role-Defender) capacity: **1 at level 1**, plus **1 per further level**.
- Assigned-worker XP: **+5% per level after 1** while this station is completed.
- Town kill-XP bonus: **+5% per level after 1**; adds to the bonuses from other completed military buildings.
- Arrows: **2 base damage**, plus 20% of base damage per further building level, rounded down; **3 seconds between shots** when a target is in range.
- Arrow range: **17 fine (base) units**, measured as horizontal Euclidean distance from the nearest edge of the rotated pathfinding box.
- Building-arrow kills do not give Gold or kill-objective progress.

At level 2, maximum health is **180**. A 1 → 2 upgrade has a base price of **250 Food, 400 Gold, 250 Ore, 250 Wood** before discounts. This upgrade is only available if a level 2 cap has been researched.

## Research

[Tower and Defender](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Technology-Tower-and-Defender).
