# Necromancer Tower

Provides Necromancer spaces and a town-wide kill-XP bonus when levelled. Its name does not mean it fires the ordinary Tower arrows.

[All buildings](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Buildings) · [Placement](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-and-Placement) · [Cost and level rules](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-Levels-and-Costs)

## Availability

Research [Unlock Necro Tower](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Technology-Necromancer-Tower-and-Necromancer#unlock-necromancer-tower).

Command name: **`NecromancerTower`**. Inspect an existing instance with `!bid NecromancerTower` and `!info NecromancerTower <BID>`. Place an unlocked copy with `!build NecromancerTower`.

## Base values

| Property | Value |
| --- | --- |
| Base cost | 60,000 Food, 40,000 Gold, 60,000 Ore, 60,000 Wood |
| Added base cost per existing copy | 50% |
| Level 1 maximum health | 300 |
| Placement footprint | 5 × 5 base units before rotation |
| Health per further level | +20% of base health, rounded down |
| Highest level cap in current tree | 20 (requires its research) |
| Cost to upgrade to level T | 50% × (T − 1) of base cost, before discounts |

The placement footprint includes required clearance; it is not a promise that every part of that rectangle blocks walking. Rotation swaps its width and depth.

## Benefits

- [Necromancer](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Role-Necromancer) capacity: **1 at level 1**, plus **1 per further level**.
- Town kill-XP bonus: **+5% per level after 1**; adds to the bonuses from other completed military buildings.

At level 2, maximum health is **360**. A 1 → 2 upgrade has a base price of **30,000 Food, 20,000 Gold, 30,000 Ore, 30,000 Wood** before discounts. This upgrade is only available if a level 2 cap has been researched.

## Research

[Necromancer Tower and Necromancer](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Technology-Necromancer-Tower-and-Necromancer).
