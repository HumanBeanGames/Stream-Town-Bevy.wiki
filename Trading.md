# Trading

The **Ruler or staff** can trade shared town resources:

```
!buy 100 ore
!sell 100 wood
```

Food, Wood and Ore can be traded. `stone` also means Ore. The amount is resource units, rather than the Gold budget.

## Prices

Buying costs **ceil(amount × 5 / 12) Gold**. The received amount is limited by the town's Gold and remaining storage. Buying 100 Ore costs **42 Gold**; buying 1 Ore still costs **1 Gold**.

Selling first calculates `gross = floor(sold amount / 4)`, then pays `gross − floor(gross / 2)` Gold. Selling 100 Wood pays **13 Gold**; selling fewer than 4 units can pay nothing. You can only sell stock the town actually holds.

The buy and sell rates are different. Trading is useful for covering shortages and freeing storage, but buying stock and selling it back loses Gold.

## Research progress and trade debt

Trades never count toward **Gather/Collect** objectives, including Gold gained through sales. Buying resources subtracts the actual received amount from an active matching **Sell** objective and from **Sell Resources** objectives. Progress can go below zero and survives saving and loading.

Example: a Sell Wood quest is at 40/100. Buying 60 Wood changes it to **−20/100**. Selling those 60 Wood returns it to 40/100, rather than completing the quest.

Purchases during a technology ballot are also tracked. If a selling quest wins, it starts with the corresponding purchase debt. Spending Gold on purchases also increases the target of an active Gold collection quest; spending during the ballot follows the Gold quest if it wins.

## MarketDay event

The **MarketDay** community event automatically sells gathered overflow at **25% of normal sale value**. It is a discounted outlet for fresh production, separate from the Marketplace building's passive Gold income. The fresh resources still count as gathered, and the sold overflow counts as sold; the sale's Gold does not count as collected Gold.

See [Resources and Storage](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Resources-and-Storage) and [Community Events](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Community-Events).
