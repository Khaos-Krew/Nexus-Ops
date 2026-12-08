# FAQ and troubleshooting

## The card doesn't show up in Discord

- **Webhook mode:** check that `webhookUrl` at the top of the config file has the full webhook link, in quotes.
- **Bot mode:** check `discord.mode = "bot"`, the `botToken`, and the `channelId`. Make sure the bot is in your Discord server and can see and post in that channel (View Channels, Send Messages, Embed Links).
- **Fabric:** run `/reload` after editing the file.
- Look in the server log (`logs/latest.log`) for lines starting with `[nexusops]`. They say if Discord refused the webhook or token. The webhook link and token are never printed.

## My config changes don't show up

- **Fabric:** Nexus Ops re-reads the file on `/reload`.
- **NeoForge and Forge:** changes are picked up by themselves. If not, run `/nexusops reload` to push a fresh card update.
- Check the file for typos. A number outside its allowed range isn't used, and the default is used instead. See the [config reference](config-reference.md).

## There are two cards in the channel

Nexus Ops keeps editing the same card. A second one can appear if you switch between a webhook and a bot, because each keeps its own card. Delete the extra one yourself. Keep `discord.reuseExistingCard = true` so Nexus Ops finds its old card when the saved id is lost.

To start fresh, run `/nexusops newcard`. It posts a new card and leaves the old message alone.

## The buttons don't show on the card

Buttons need all of these:

- bot mode (`discord.mode = "bot"` with a token and channel id),
- `discord.presence = true`,
- `[cardControls] enabled = true`.

If the card was first posted by a webhook, the bot posts its own new card with buttons. The old webhook message stays without buttons.

## I click a button and it says "Only staff can use this."

Add your Discord role id to `[cardControls] staffRoleIds` (or `[slashCommands] staffRoleIds`), or your user id to `[cardControls] staffUserIds`. If both lists are empty, nobody can use the buttons. Turn on Developer Mode in Discord to copy ids ([how](discord-setup.md#turn-on-developer-mode-for-copying-ids)).

## The slash commands don't show in Discord

- Check `[slashCommands] enabled = true` and `guildId`.
- Check the bot was invited with the **applications.commands** scope.
- Keep `discord.presence = true`.

## The server didn't come back after a restart

Nexus Ops only **stops** the server for a restart. Your host's auto-restart or start script must start it again. Turn that on in your host's panel.

## The player card is off

The player card needs `[publicCard] enabled = true` **and** a place to post: `publicCard.channelId` in bot mode, or `publicCard.webhookUrl` in webhook mode.

## The Connect line is missing on the player card

Fill in `[publicCard] connectInfo`, for example `"play.example.net"`. Nexus Ops never reads the address from the server. It's typed in by hand.

## Do players need the mod?

No. Nexus Ops is server-side only. Players don't install anything, and unmodded clients can join.

## Can I use an older config file?

Yes. Older Nexus Ops config files keep working. New settings are added automatically with safe defaults, and new features stay off until you turn them on.

## Where are the logs of staff actions?

`world/data/nexusops-audit.jsonl`, or `/nexusops audit` in game. See [the audit log](staff-buttons-and-commands.md#audit-log).

---

[Back to the docs home](../README.md)
