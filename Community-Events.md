# Community events

One community event can be active at a time. Every event stays active until a public vote replaces it, and every activation locks event switches for **one hour of active town simulation**. New towns start with Fortify under these same rules.

## Fortify: starter protection and later votes

During **Fortify**, the Town Hall shoots arrows with **3 base damage** and **17 fine (base) units of range**, measured from the nearest edge of its rotated pathfinding box using horizontal Euclidean distance. A current level 1 Tower shoots for 2 base damage, so the Town Hall's base arrow is 1.5 times a current Tower's. Fortify has no automatic expiry. Request `!event fortify` to vote it back on after another event has replaced it.

Ordinary night waves continue during Fortify. Special encounters are separately locked for a new town's first hour. Loading a town preserves its active event and remaining switch lock.

## Requesting a change

Once the active event has run for an hour, anyone can request a different event with `!event <name>`. A valid request uses a **shared one-hour cooldown**, rather than one cooldown per viewer. If another governance ballot is running, the request waits in the queue.

Vote `!vote yes` or `!vote no` during the event ballot; its two-minute timer starts after the first vote. A strict majority of cast votes must say yes. A tie, no majority, or no votes leaves the current event unchanged. An accepted event replaces the previous community event. When a vote passes, the new event starts its own one-hour switch lock. The clock starts at activation, not at the earlier request or first vote.

| Command | Effect |
| --- | --- |
| `!event fortify` | The Town Hall fires arrows while Fortify is active |
| `!event prospecting` | Prospectors work at 3× speed; Foresters and Tenders at half speed |
| `!event reforestation` | Foresters work at 3× speed; Prospectors and Tenders at half speed |
| `!event agricultural` | Tenders work at 3× speed; Prospectors and Foresters at half speed |
| `!event pacify` | Half as many monsters per wave, rounded up; half Gold per credited monster kill, rounded down |
| `!event awakening` | 20% more experience |
| `!event economic` | Gathering runs at 1.1× action rate |
| `!event invasion` | 50% larger monster waves, rounded up; double Gold per credited monster kill |
| `!event marketday` | Gathered overflow is automatically sold at 25% of the normal sale value |

MarketDay also accepts the older `!event market` command.

Use the replenishment events when a particular resource is running out, Awakening for training, and Pacify when survival matters more than monster income. Invasion increases danger as well as rewards. Economic improves the gathering action; it does not speed up every part of a worker's journey.

See [Trading](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Trading), [Combat and Enemies](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Combat-and-Enemies), and [Experience and Levels](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Experience-and-Levels).
