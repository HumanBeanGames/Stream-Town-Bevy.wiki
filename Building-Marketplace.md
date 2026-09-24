# Marketplace

Generates passive Gold without assigning a worker. It is separate from the MarketDay community event.

[All buildings](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Buildings) · [Placement](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-and-Placement) · [Cost and level rules](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-Levels-and-Costs)

## Availability

Research [Unlock Marketplace](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Technology-Marketplace#unlock-marketplace).

Command name: **`Marketplace`**. Inspect an existing instance with `!bid Marketplace` and `!info Marketplace <BID>`. Place an unlocked copy with `!build Marketplace`.

## Base values

| Property | Value |
| --- | --- |
| Base cost | 40,000 Food, 20,000 Gold, 40,000 Ore, 40,000 Wood |
| Added base cost per existing copy | 100% |
| Level 1 maximum health | 300 |
| Placement footprint | 12 × 12 base units before rotation |
| Health per further level | +20% of base health, rounded down |
| Highest level cap in current tree | 20 (requires its research) |
| Cost to upgrade to level T | 50% × (T − 1) of base cost, before discounts |

The placement footprint includes required clearance; it is not a promise that every part of that rectangle blocks walking. Rotation swaps its width and depth.

## Benefits

- Passive Gold: **0.5/second at level 1**, plus **0.5/second per further level**.

At level 2, maximum health is **360**. A 1 → 2 upgrade has a base price of **20,000 Food, 10,000 Gold, 20,000 Ore, 20,000 Wood** before discounts. This upgrade is only available if a level 2 cap has been researched.

## Research

[Marketplace](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Technology-Marketplace).
