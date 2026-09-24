# Quests and objectives

The winner of a research ballot usually gives the whole town a set of objectives. Every listed objective must finish before that technology unlocks. Work from before the goal began does not automatically fill its counters.

| Objective | What advances it |
| --- | --- |
| Gather / Collect Food, Wood or Ore | Fresh resources citizens gather and deliver, including fresh overflow sold during MarketDay |
| Collect Gold | Credited monster-kill rewards and passive Gold income; trade proceeds are excluded |
| Build a named type | Completing a new building of that type |
| Build any | Completing new buildings of any matching type |
| Kill a named enemy | A credited citizen kill of that enemy type |
| Kill any | Credited citizen kills of any enemy |
| Sell a resource / Sell Resources | Actual units sold, minus applicable purchased units |
| Buy Resources | Actual units received from purchases |

Buying does not advance a gathering quest. Passive Food, Wood and Ore do not count as citizen gathering. A construction preview is not a completed building, and paying for an upgrade is not the same as finishing a new building.

## Negative selling progress is intentional

Buying a resource subtracts from a matching selling quest, even below zero. Buying 100 Ore during a Sell Ore quest and then selling that same 100 simply cancels the debt. Purchases made while the technology choices are being voted on become debt if the relevant selling goal wins.

Gold spent on resource purchases increases the amount required by a Gold collection goal. The same spending is tracked during a ballot and applies if the Gold objective wins. These adjustments persist through saves.

## Why a monster kill may not count

The final hit must be credited to a citizen. Tower and Fortify Town Hall arrows have no citizen attacker, so their kills do **not** award the town Gold or advance kill quests. They protect the town, but fighters are still useful for research and income.

## If progress seems stuck

Check whether the ballot is still waiting for a first vote, whether the goal has another unfinished objective, whether workers have delivered their inventory, and whether storage is full. Use `!townstats` and inspect the on-screen objective rather than assuming all additions to a stockpile are gathering.

See [Technology](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Technology) and [Trading](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Trading).
