# Community events

One community event can be active at a time. These events change the town's balance and are chosen through public votes after the first hour.

## Fortify: the first hour

A new town starts with **Fortify** for **60 minutes of active town simulation**. During it, the Town Hall shoots arrows with **3 base damage**. A current level 1 Tower shoots for 2 base damage, so the Town Hall's base arrow is 1.5 times a current Tower's. Fortify expires automatically and cannot be requested again.

Public event requests and queued special encounters are locked for this first hour. Ordinary night waves continue. Loading a town preserves its elapsed time; it does not grant another full hour of protection.

## Requesting a change

Anyone can request an event with `!event <name>`. A valid request uses a **shared one-hour cooldown**, rather than one cooldown per viewer. If another governance ballot is running, the request waits in the queue.

Vote `!vote yes` or `!vote no` during the event ballot; its two-minute timer starts after the first vote. A strict majority of cast votes must say yes. A tie, no majority, or no votes leaves the current event unchanged. An accepted event replaces the previous community event; the ordinary voted events do not have Fortify's automatic one-hour expiry.

| Command | Effect |
| --- | --- |
| `!event prospecting` | Prospectors work at 3× speed; Foresters and Tenders at half speed |
| `!event reforestation` | Foresters work at 3× speed; Prospectors and Tenders at half speed |
| `!event agricultural` | Tenders work at 3× speed; Prospectors and Foresters at half speed |
| `!event pacify` | Half as many monsters per wave, rounded up; half Gold per credited monster kill, rounded down |
| `!event awakening` | 20% more experience |
| `!event economic` | Gathering runs at 1.1× action rate |
| `!event invasion` | 50% larger monster waves, rounded up; double Gold per credited monster kill |
| `!event market` | Gathered overflow is automatically sold at 25% of the normal sale value |

Use the replenishment events when a particular resource is running out, Awakening for training, and Pacify when survival matters more than monster income. Invasion increases danger as well as rewards. Economic improves the gathering action; it does not speed up every part of a worker's journey.

See [Trading](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Trading), [Combat and Enemies](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Combat-and-Enemies), and [Experience and Levels](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Experience-and-Levels).
