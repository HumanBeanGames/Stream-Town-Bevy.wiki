# Guardhouse

Provides a dedicated free Defender tied to the building. The guard costs no recruit or ordinary Defender capacity, has half ordinary Defender maximum health, and prioritises nearby threats. This building does not fire arrows.

[All buildings](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Buildings) · [Placement](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-and-Placement) · [Cost and level rules](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Building-Levels-and-Costs)

## Availability

Research [Unlock Guardhouse](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Technology-Tower-and-Defender#unlock-guardhouse).

Command name: **`Guardhouse`**. Inspect an existing instance with `!bid Guardhouse` and `!info Guardhouse <BID>`. Place an unlocked copy with `!build Guardhouse`.

## Base values

| Property | Value |
| --- | --- |
| Base cost | 1,500 Food, 2,400 Gold, 1,500 Ore, 1,500 Wood |
| Added base cost per existing copy | 50% |
| Level 1 maximum health | 150 |
| Placement footprint | 3 × 3 base units before rotation |
| Health per further level | +20% of base health, rounded down |
| Highest level cap in current tree | 20 (requires its research) |
| Cost to upgrade to level T | 50% × (T − 1) of base cost, before discounts |

The placement footprint includes required clearance; it is not a promise that every part of that rectangle blocks walking. Rotation swaps its width and depth.

## Benefits

- Assigned-worker XP: **+5% per level after 1** while this station is completed.
- Town kill-XP bonus: **+5% per level after 1**; adds to the bonuses from other completed military buildings.
- One dedicated guard at every building level; upgrades do not add extra guards. Guardhouse deaths have a separate, default-off announcement category.

At level 2, maximum health is **180**. A 1 → 2 upgrade has a base price of **750 Food, 1,200 Gold, 750 Ore, 750 Wood** before discounts. This upgrade is only available if a level 2 cap has been researched.

## Research

[Tower and Defender](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Technology-Tower-and-Defender).
