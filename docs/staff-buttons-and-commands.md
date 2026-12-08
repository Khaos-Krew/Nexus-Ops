# Staff buttons and commands

Staff can manage the server in three ways: **buttons on the Discord card**, **in-game commands**, and **Discord slash commands**.

## Staff buttons on the card (bot mode)

![Live status card with staff buttons](../images/01-status-card-with-staff-buttons.png)

Buttons only appear in **bot mode**. Webhook cards never get buttons.

### Setup

1. Set up bot mode ([Discord setup](discord-setup.md#make-a-bot)).
2. Under `[discord]`, keep `presence = true`. The buttons need this connection.
3. Under `[slashCommands]`, set `guildId` to your Discord server id. Clicks from any other Discord server are ignored.
4. Under `[cardControls]`, set `enabled = true` and list who may click:
   - `staffRoleIds`: Discord role ids, for example `["ROLE-ID-HERE"]`
   - `staffUserIds`: Discord user ids, for people without a staff role
   - If `staffRoleIds` is empty, `slashCommands.staffRoleIds` is used. **If nobody is listed, nobody can use the buttons.**
5. Save (Fabric: run `/reload`).

If the card was first posted by a webhook, the bot can't add buttons to it. The bot posts its own new card the first time, and the old webhook message is left alone.

### The buttons

| Button | What it does | Needs Confirm? |
| --- | --- | --- |
| 📢 **Broadcast** | Opens a box for your message. Everyone online sees `[Staff] your message` in gold. Colour codes and mentions are removed. Longest message: `cardControls.broadcastMaxLength` (256). | No |
| 💾 **Save world** | Saves the world and player data. | No |
| 🧹 **Item clear** | Runs the cleanup scan and shows what it found. Removes it only after Confirm. Named, tamed, leashed and ridden mobs, and anything near a player, are always kept. | Yes |
| 👢 **Kick** | Type a player name (the start of the name is enough if it's unique) and a reason, then Confirm. The player sees "Kicked by staff: your reason". | Yes |
| 🔄 **Restart** | Starts the normal restart countdown (`cardControls.restartCountdownMinutes`, default 5) with chat warnings. While it counts down, this button becomes ✋ **Cancel restart**. Your host's auto-restart must be on so the server comes back. | Yes |
| 🛠️ **Maintenance on** / ✅ **Maintenance off** | Turns maintenance mode on or off. If turning it on would kick players (`maintenance.kickOnlinePlayers`), it asks for Confirm first. | Sometimes |

### Extra buttons (each off until you turn it on)

| Button | Setting | What it does |
| --- | --- | --- |
| 📦 **Backup** | `[backup] enabled` | Saves the world, then writes a new time-stamped zip in `[backup] folder` (default `backups/nexusops`). It never overwrites or deletes an earlier backup. It's a quick extra copy, not a replacement for your host's backups. |
| ⚙️ **Config** | `[configMenu] enabled` (on by default) | Change everyday settings from Discord: card fields, the player card, quiet hours, reports, the lag-chunk guard, maintenance and the map link. Tokens and webhooks can't be set or shown here. |
| 👤 **Players** | `[playerAdmin] enabled` | Whitelist add and remove, ban and unban. |
| 💻 **Console** | `[console] enabled` | Run a server command and see the reply, with no RCON tool. Commands that could stop the server or change who can play (stop, kick, ban, op, whitelist changes, reload and similar) need Confirm. Anything that looks like it would print a secret is refused. |

All extra buttons use the same staff list as the main buttons.

### Safety

- Kick, Restart, Item clear and a kicking Maintenance on need a second **Confirm** click from the **same person**, within `cardControls.confirmSeconds` (default 60). Each Confirm works once.
- Every reply is private to the person who clicked, so the card stays a clean status board.
- Someone who isn't staff gets a private "Only staff can use this." reply, and the try is logged.

## In-game commands

All `/nexusops` commands need operator permission (level 2).

| Command | What it does |
| --- | --- |
| `/nexusops status` | Current health, TPS, tick time, players, RAM, chunks and entities |
| `/nexusops lag [seconds]` | Scan for lag for 5 to 60 seconds (default `lagSampleSeconds`, 20) and list the top causes |
| `/nexusops lag last` | Show the last scan again |
| `/nexusops lag stop` | Cancel a running scan |
| `/nexusops tp <n>` | Teleport to result *n* of the last scan (or just click it in chat) |
| `/nexusops tp chunk <n>` | Teleport to chunk *n* of the last scan |
| `/nexusops tp pile <n>` | Teleport to pile-up *n* of the last scan |
| `/nexusops restart` | Show the next planned restart |
| `/nexusops restart in <minutes>` | Restart with a countdown (1 to 120 minutes) |
| `/nexusops restart cancel` | Stop a restart countdown |
| `/nexusops maintenance on [reason]` | Turn maintenance mode on |
| `/nexusops maintenance off` | Turn maintenance mode off |
| `/nexusops summary` | Today's numbers so far |
| `/nexusops summary post` | Post the daily summary card now |
| `/nexusops cleanup scan` | List item, XP and mob piles that could be cleared |
| `/nexusops cleanup confirm` / `cancel` | Clear them, or cancel |
| `/nexusops chunks scan` | List force-loaded chunks, their owner (if known), how long they've been loaded and their cost |
| `/nexusops chunks release <number\|all-idle>` | Pick force-loaded chunks to release |
| `/nexusops chunks confirm` / `cancel` | Release them, or cancel |
| `/nexusops offenders` | Recent lag-guard events |
| `/nexusops offenders <player>` | One player's lag-guard events |
| `/nexusops audit` | Recent staff actions |
| `/nexusops audit <name>` | Staff actions for one person or target |
| `/nexusops reload` | Push a fresh card update now, keeping the same card |
| `/nexusops newcard` | Post a brand-new card on the next update (the old message is left alone) |

## Discord slash commands (bot mode)

1. Set up bot mode and keep `presence = true`.
2. Make sure the bot was invited with the **applications.commands** scope.
3. Under `[slashCommands]`, set `enabled = true`, your Discord server id in `guildId`, and staff roles in `staffRoleIds`.
4. Save (Fabric: run `/reload`).

| Command | Who can use it | What it does |
| --- | --- | --- |
| `/status` | Everyone (or staff only if `statusForEveryone = false`) | Shows the status card |
| `/lagscan` | Staff roles only | Runs a lag scan (`lagScanSeconds`, default 30) and replies with the results |

Replies are private to the person who used the command unless `privateReplies = false`.

## Audit log

Every button action, every denied click, and the matching in-game staff commands are saved to `world/data/nexusops-audit.jsonl`, with who, when, what and the result. Backups, console commands, whitelist and ban changes, and config changes are logged too. Secrets are removed from every row.

- Rows older than `[audit] retentionDays` (30) are removed automatically.
- `[audit] enabled = false` turns the log off.
- `/nexusops audit` shows recent entries.
- `[audit] channelId` (bot mode) posts a short note to a Discord channel for each staff action.

---

Next: [Alerts, restarts and maintenance](alerts-restarts-maintenance.md) · [Back to the docs home](../README.md)
