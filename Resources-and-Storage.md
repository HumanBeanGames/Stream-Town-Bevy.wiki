# Resources and storage

The whole town shares its Food, Wood, Ore and Gold. `!townstats` shows the stockpiles. A new town starts with **5,000 of each** under the default settings.

| Resource | Main sources | Uses |
| --- | --- | --- |
| Wood | Loggers cutting trees | Buildings, upgrades and trade |
| Ore | Miners working deposits | Buildings, upgrades and trade |
| Food | Gatherers, Fishers and Farmers | Buildings, upgrades, profession regeneration bonuses and paid revival |
| Gold | Credited citizen kills, Marketplaces and trade | Buildings, upgrades and purchases |

**Stone is an alias for Ore.** For example, `!info stone` checks Ore and `!buy 10 stone` buys Ore. There is no separate Stone stockpile.

## Carrying and delivery

Gatherers put resources in their citizen's inventory first, then return to deposit them. The town cannot spend that carried stock until it arrives. This is also why a collection quest may wait for a worker's return before its progress increases.

Carry capacity grows with the gathering profession's level. Shorter routes and good station placement can help as much as more workers. Use Paths to improve travel speed.

## Storage limits

The town starts with capacity for **15,000 each of Food, Wood and Ore**. Gold has no ordinary storage cap. A completed matching storage building adds **10,000 capacity at level 1**, then **5,000 for each further level**.

Storage research increases the contribution from storage buildings; it does not multiply the original 15,000 town allowance. For example, one level 2 Wood Storage contributes 15,000. With a 10% Wood-storage bonus, it contributes 16,500, for **31,500 total town capacity**.

Workers stop gathering when their shared stockpile is full. Spend supplies, trade them or add storage to get production moving. A full-stockpile chat alert fires once; it becomes eligible to fire again after the stock drops below 90% of capacity.

## Keeping resources available

Trees, Ore and bushes can run out locally. Foresters, Prospectors and Tenders replenish them using Nurseries, Prospector Huts and Greenhouses. Farms provide a continuing food target for Farmers; Fishers work water resources from a Fishing Hut.

Marketplaces generate passive Gold: **0.5 Gold per second per building level**. This is independent of citizens carrying resources. Passive Food, Wood or Ore does not count as citizen collection for research quests.

The **MarketDay** community event keeps gathering useful at full storage by selling gathered overflow at a reduced rate. See [Trading](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Trading) and [Quests and Objectives](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Quests-and-Objectives).
