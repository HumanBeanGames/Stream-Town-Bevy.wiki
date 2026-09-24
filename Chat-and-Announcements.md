# Chat and announcements

Gameplay commands and their replies live in **Twitch chat**. Commands begin with `!` and are case-insensitive. Use `!help` to get the [Command Reference](https://github.com/HumanBeanGames/Stream-Town-Bevy/wiki/Command-Reference).

## Pro Tips

The Twitch bot posts a short **Pro Tip about once a minute during active gameplay**. Tips rotate through useful commands and mechanics, including professions, stations, voting, building costs, upgrades and quest rules.

Tips wait a minute before the first message. They require a connected Twitch bot, pause with gameplay and do not send catch-up bursts after long delays. **Pro Tips are Twitch-only and are never sent to Discord.**

## Automatic town messages

The game can announce level milestones, deaths, technology choices, election results, community votes, full stockpiles and destroyed buildings. Level messages occur at multiples of ten. Full-stockpile messages do not repeat on every deposit: the stock must fall below 90% before another full alert can occur.

The host can enable an optional Discord announcement bot and choose its categories in **Settings → Discord**. Requested command replies and Pro Tips stay in Twitch chat.

## Death-message filters

**NPC deaths** is a master filter for NPC death messages in both Twitch and Discord. **Guardhouse defender deaths** is a separate category, **off by default**. Announcing a Guardhouse death requires both that category and the NPC master filter to be enabled.

Viewer deaths remain in the Citizen deaths category. These NPC filters still apply when Discord delivery itself is disabled. Most other category preferences affect Discord delivery only.

`!stdiscord` prints the community invite; it does not configure the bot or expose the host's private settings.
