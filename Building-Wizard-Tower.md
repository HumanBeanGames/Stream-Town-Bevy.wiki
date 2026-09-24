# Wizard Tower

Provides Wizard spaces and a town-wide kill-XP bonus when levelled. It does not fire the ordinary Tower arrows.

[All buildings](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Buildings) · [Placement](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-and-Placement) · [Cost and level rules](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-Levels-and-Costs)

## Availability

Research [Unlock Wizard Tower](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Technology-Wizard-Tower-and-Wizard#unlock-wizard-tower).

Command name: **`WizardTower`**. Inspect an existing instance with `!bid WizardTower` and `!info WizardTower <BID>`. Place an unlocked copy with `!build WizardTower`.

## Base values

| Property | Value |
| --- | --- |
| Base cost | 35,000 Food, 250 Gold, 35,000 Ore, 35,000 Wood |
| Added base cost per existing copy | 50% |
| Level 1 maximum health | 300 |
| Placement footprint | 3 × 5 base units before rotation |
| Health per further level | +20% of base health, rounded down |
| Highest level cap in current tree | 20 (requires its research) |
| Cost to upgrade to level T | 50% × (T − 1) of base cost, before discounts |

The placement footprint includes required clearance; it is not a promise that every part of that rectangle blocks walking. Rotation swaps its width and depth.

## Benefits

- [Wizard](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Role-Wizard) capacity: **1 at level 1**, plus **1 per further level**.
- Town kill-XP bonus: **+5% per level after 1**; adds to the bonuses from other completed military buildings.

At level 2, maximum health is **360**. A 1 → 2 upgrade has a base price of **17,500 Food, 125 Gold, 17,500 Ore, 17,500 Wood** before discounts. This upgrade is only available if a level 2 cap has been researched.

## Research

[Wizard Tower and Wizard](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Technology-Wizard-Tower-and-Wizard).
