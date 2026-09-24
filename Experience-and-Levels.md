# Experience and levels

Each player has separate progress in every profession. Changing from Logger to Miner starts or resumes your Miner progress and keeps your Logger progress for later. Use `!experience` or `!level` for the current profession, `!level logger` for one profession, and `!info <player>` for a citizen's profession history.

Player professions can reach **level 1,000**. Ordinary NPC recruits stay at **level 1** and do not bank XP for later.

## Earning XP

Successful gathering, farming, combat, healing, replenishment and unfinished construction work can earn profession XP. Walking, waiting and depositing do not. Repairing an already completed building does not grant construction XP.

The amount depends on the action and the profession's experience multiplier. An assigned, completed workplace normally adds **5% XP per building level after level 1**. A level 5 workplace therefore gives a 20% workplace bonus. This applies to that station's assigned worker; it is not a bonus from every workplace on the map.

Military buildings can add a separate town-wide bonus to XP on credited enemy kills when those buildings are levelled. **Awakening** adds 20% to experience gains.

## XP required for the next level

The requirement rises along a curve. Level 1 requires **20 XP** for the next level. From level 99 onward, the next-level requirement is **100,000 XP**. Excess XP carries into the following level.

For readers who want the curve, for current level `L < 99` it is approximately:

`floor(100,000 × (1 − sqrt(1 − ((L + 1) / 100)²)))`

The chat milestone announcement is every **10 levels**, rather than every level gained.

## What a level improves

Every profession contributes to your shared maximum health: one base amount plus health earned from all non-military and military levels. These health gains remain when you change jobs. Other profession statistics use that job's own level.

Growth varies by profession. Common gathering professions gain action output, carrying capacity and action speed. Combat professions gain damage and health; some professions also gain regeneration. Whole-number statistics round down, so an upgrade may accumulate fractional growth before a visible point appears.

For example, a Logger starts with output 1, carry capacity 10 and a 1-second action. Each additional level adds 0.5 output (rounded down), 2 carry capacity and reduces the action interval by 5 milliseconds, before bonuses. Action intervals cannot fall below **0.1 seconds**. Travel and deposit time still limit actual output.

The [individual role pages](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Roles) give each profession's values. Levelling a citizen, levelling a building and researching a level cap are three separate kinds of progress.

See [Health and Recovery](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Health-and-Recovery) for the unattended death penalty.
