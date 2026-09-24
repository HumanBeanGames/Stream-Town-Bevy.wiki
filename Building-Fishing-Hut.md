# Fishing Hut

Provides Fisher spaces and a workplace for collecting Food from fish.

[All buildings](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Buildings) · [Placement](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-and-Placement) · [Cost and level rules](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-Levels-and-Costs)

## Availability

Available at town start.

Command name: **`FishingHut`**. Inspect an existing instance with `!bid FishingHut` and `!info FishingHut <BID>`. Place an unlocked copy with `!build FishingHut`.

## Base values

| Property | Value |
| --- | --- |
| Base cost | 800 Gold, 1,200 Ore, 1,200 Wood |
| Added base cost per existing copy | 100% |
| Level 1 maximum health | 100 |
| Placement footprint | 6 × 11 base units before rotation |
| Health per further level | +20% of base health, rounded down |
| Highest level cap in current tree | 20 (requires its research) |
| Cost to upgrade to level T | 50% × (T − 1) of base cost, before discounts |

The placement footprint includes required clearance; it is not a promise that every part of that rectangle blocks walking. Rotation swaps its width and depth.

## Benefits

- [Fisher](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Role-Fisher) capacity: **3 at level 1**, plus **1 per further level**.
- Assigned-worker XP: **+5% per level after 1** while this station is completed.

At level 2, maximum health is **120**. A 1 → 2 upgrade has a base price of **400 Gold, 600 Ore, 600 Wood** before discounts. This upgrade is only available if a level 2 cap has been researched.

## Research

[Fishing Hut and Fisher](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Technology-Fishing-Hut-and-Fisher).
