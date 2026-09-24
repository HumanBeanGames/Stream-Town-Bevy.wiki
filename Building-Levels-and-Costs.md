# Building levels and costs

A building's **actual level** controls its current benefits. Its **researched maximum level** only determines how far you are allowed to upgrade it. Research does not automatically level existing buildings.

## Paying for an upgrade

Use `!bid Tower` to find its number, then `!upgrade Tower 1` to buy one additional level. `!upgrade Tower 1 3` requests three additional levels. `!level Tower 1 3` is also a paid upgrade, while `!levelall Tower 5` attempts to bring each Tower up to level 5. Batch upgrades can partially succeed if the town cannot afford every building.

Upgrades require resources, available research and construction work. The new level takes effect when that work finishes. `!cost Tower` shows the current researched cap.

For the current levelled buildings, upgrading **to level T** costs **50% × (T − 1)** of that building's base construction cost, separately for each resource. Add the cost of each rung when requesting several levels. Each rung rounds up before any research discount is applied.

| Upgrade | Fraction of base cost |
| --- | ---: |
| Level 1 → 2 | 50% |
| Level 2 → 3 | 100% |
| Level 3 → 4 | 150% |
| Level 1 → 4, all three rungs | 300% total |

Duplicate-building multipliers do **not** apply to upgrade costs. For example, a Tower's level 1 → 2 upgrade costs **250 Food, 400 Gold, 250 Ore and 250 Wood** before research discounts, even if other Towers already exist.

## Why another copy costs more

New construction prices rise with the number of **existing buildings of that same type**, including unfinished copies:

`new-copy cost = ceil(base cost × (1 + existing copies × copy increase))`

The increase is linear, not compounded. Completed starter-template buildings count too. Each resource is calculated separately, then effective research discounts reduce it.

| Type | Added base cost per existing copy | First / second / third copy |
| --- | ---: | --- |
| Most buildings | 100% | 1× / 2× / 3× |
| Towers, Guardhouses, Gates, storage buildings, Wizard Towers, Necromancer Towers | 50% | 1× / 1.5× / 2× |
| Walls | 5% | 1× / 1.05× / 1.10× |
| Paths and Streetlights | 0% | 1× / 1× / 1× |

Tower example: the first costs **500 Food, 800 Gold, 500 Ore and 500 Wood**; the second costs **750 / 1,200 / 750 / 750**; the third costs **1,000 / 1,600 / 1,000 / 1,000**. With four starter Towers still present, the next Tower is the fifth and costs **3× base**, before reductions.

Building-specific and town-wide cost reductions add together. The game rounds the discount to whole resources; `!cost` is the reliable final quote for the running town.

## What levels actually do

| Benefit | Current rule |
| --- | --- |
| Building maximum health | Most levelled buildings: +20% of base HP per level after 1; Houses +30%; Walls +50% |
| Profession slots | Building-specific base slots plus an increment per level after 1 |
| Station XP | Usually +5% per level after 1 for workers assigned to that completed station |
| Resource storage | Each storage building starts at 10,000 and adds 5,000 per level after 1, before storage research |
| Houses | One recruit space each, regardless of level; +0.5% town gathering rate per level after 1 |
| Military buildings | +5% town-wide kill XP bonus per level after 1 |
| Marketplace | 0.5 Gold/second at level 1, plus 0.5 Gold/second per further level |
| Paths | +5% citizen movement speed per level while on the Path |

Building health is `base HP + floor(base HP × growth × (level − 1))`. A 150-HP Tower has 180 maximum HP at level 2 and 270 at level 5. A 50-HP House has 65 at level 2. A 25-HP Wall has 37 at level 2 because the fraction rounds down.

House gathering bonuses add across completed Houses and reduce gathering action time; they do not increase every resource payout. Military kill-XP bonuses also add across their completed buildings. Neither type gives its level bonus at level 1.

Fountains, Statues, Torches and Streetlights cannot currently be levelled. The [building directory](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Buildings) lists exact prices, slots, health, footprint and upgrade effects for every type.
