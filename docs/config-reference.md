# Config reference

Every setting in `nexusops-server.toml`, in the same order as the file. All five supported loaders use the same settings with the same defaults.

- **Default** is the value in a fresh config file.
- **Allowed** is the range or the choices the setting accepts. A number outside its range is not used; the default is used instead.
- Settings are written `section.key`, for example `card.showTps` is `showTps` under `[card]`. Settings at the top of the file have no section.

Where the file lives, and how changes are loaded, is on the [Getting started](getting-started.md) page.

## Sections

- [Top of the file](#top-of-the-file)
- [`[discord]`](#discord)
- [`[card]`](#card)
- [`[updates]`](#updates)
- [`[thresholds]`](#thresholds)
- [`[lag]`](#lag)
- [`[alerts]`](#alerts)
- [`[watch]`](#watch)
- [`[restart]`](#restart)
- [`[maintenance]`](#maintenance)
- [`[time]`](#time)
- [`[players]`](#players)
- [`[summary]`](#summary)
- [`[cleanup]`](#cleanup)
- [`[chunks]`](#chunks)
- [`[dashboard]`](#dashboard)
- [`[slashCommands]`](#slashcommands)
- [`[cardControls]`](#cardcontrols)
- [`[audit]`](#audit)
- [`[tips]`](#tips)
- [`[lagGuard]`](#lagguard)
- [`[offenders]`](#offenders)
- [`[history]`](#history)
- [`[health]`](#health)
- [`[lagTrends]`](#lagtrends)
- [`[publicCard]`](#publiccard)
- [`[reports]`](#reports)
- [`[alertRouting]`](#alertrouting)
- [`[quietHours]`](#quiethours)
- [`[blueMap]`](#bluemap)
- [`[backup]`](#backup)
- [`[console]`](#console)
- [`[playerAdmin]`](#playeradmin)
- [`[configMenu]`](#configmenu)


## Top of the file

The main settings, at the very top of the file (before any `[section]`).

| Setting | Default | Allowed | What it does |
| --- | --- | --- | --- |
| `webhookUrl` | `""` | text | The Discord webhook link for your staff status card. Used in webhook mode (the default). Leave it empty to turn Discord off. Never share a real webhook link. |
| `cardTitle` | `"Nexus Ops"` | text | A backup name for the server, used only if both `server_name` and the server's MOTD are empty. |
| `server_name` | `""` | text | The server name shown on the Discord cards and alerts. Leave it empty to use the server's MOTD (first line, colour codes removed). |
| `intervalSeconds` | `60` | 15 to 300 | How often Nexus Ops checks the server, in seconds. The card is never edited more often than this. |
| `tpsAlertThreshold` | `15.0` | 1.0 to 20.0 | Posts a Discord alert when TPS drops below this number. TPS is "ticks per second": 20 is perfect. |
| `alertCooldownSeconds` | `300` | 60 to 3600 | The shortest wait between two TPS-drop alerts, so a laggy spell doesn't spam the channel. |
| `tpsWarn` | `19.0` | 1.0 to 20.0 | The card turns yellow (Warning) when TPS drops below this (but stays at or above `tpsCrit`). |
| `tpsCrit` | `15.0` | 1.0 to 20.0 | The card turns red (Critical) when TPS drops below this. |
| `msptWarn` | `40.0` | 1.0 to 1000.0 | The card turns yellow when the average tick time reaches this many milliseconds. MSPT is "milliseconds per tick": each tick must finish within 50 ms to keep 20 TPS. |
| `msptCrit` | `50.0` | 1.0 to 1000.0 | The card turns red when the average tick time reaches this many milliseconds. |
| `ramWarnPercent` | `85` | 1 to 100 | The card turns yellow and says **High memory** when the memory still in use *after* the last garbage collection reaches this percent of the maximum. A high "used RAM" number alone won't do it, because Java often keeps memory it could free. |
| `ramCritPercent` | `95` | 1 to 100 | The card turns red and says **Almost out of memory** when memory still in use after the last garbage collection reaches this percent of the maximum. |
| `lagSampleSeconds` | `20` | 5 to 60 | How long a lag scan runs by default, in seconds (`/nexusops lag`). |
| `lagTopN` | `10` | 1 to 25 | How many of the biggest lag sources the lag scan lists in chat. |

## `[discord]`

How Nexus Ops connects to Discord: a webhook, or a bot.

| Setting | Default | Allowed | What it does |
| --- | --- | --- | --- |
| `mode` | `"webhook"` | `"webhook"` or `"bot"` | How Nexus Ops talks to Discord: `"webhook"` (simplest, just a webhook link) or `"bot"` (a Discord bot; needed for buttons, slash commands and the live bot status). |
| `botToken` | `""` | text | The bot's token, for bot mode. Keep it private. In webhook mode it is optional and only helps find the old card again. |
| `channelId` | `""` | text | The id of the channel where the bot keeps the staff card (bot mode). |
| `presence` | `true` | `true` or `false` | Bot mode: show live status in the bot's profile, with a green, yellow or red dot that follows server health. Keep this on: staff buttons and slash commands need this connection. |
| `presenceFormat` | `"{name} • {players}/{max} • TPS {tps}"` | text | The text shown after "Watching" in the bot's profile. You can use `{name}`, `{players}`, `{max}`, `{tps}`, `{mspt}` and `{state}`. |
| `alertRoleId` | `""` | text | A Discord role to ping on alerts. Empty means no ping. |
| `reuseExistingCard` | `true` | `true` or `false` | If the saved card id is lost, look for Nexus Ops' last card in the channel and keep editing it, instead of posting a duplicate. |

## `[card]`

How the staff status card looks: style, title, colours and which fields show.

| Setting | Default | Allowed | What it does |
| --- | --- | --- | --- |
| `style` | `"modern"` | `"modern"` or `"classic"` | `"modern"`: status dot, a one-line summary and bar meters. `"classic"`: the original 1.0 layout. |
| `thumbnailUrl` | `""` | text | An optional small image at the top right of the card, like your server icon. Must be an `https://` link. Empty means none. |
| `title` | `"{name} • {state}"` | text | The card title. `{name}` is the server name and `{state}` is Healthy, Warning, Critical, Maintenance or Offline. |
| `footer` | `"Nexus Ops"` | text | Footer text. The running mod version (for example v1.5.1) and "Updated" are added automatically. |
| `offlineMessage` | `"The server is offline."` | text | The text on the card while the server is offline. |
| `colorHealthy` | `"#57F287"` | text | Colour of the card's side bar when healthy, as a hex colour like `#57F287` (green). |
| `colorWarning` | `"#FEE75C"` | text | Colour of the card's side bar for a warning (yellow). |
| `colorCritical` | `"#ED4245"` | text | Colour of the card's side bar when critical (red). |
| `colorOffline` | `"#99AAB5"` | text | Colour of the card's side bar while offline (grey). |
| `colorMaintenance` | `"#5865F2"` | text | Colour of the card's side bar while maintenance mode is on (blue). |
| `showTps` | `true` | `true` or `false` | Show the TPS field. |
| `showMspt` | `true` | `true` or `false` | Show the tick time (MSPT) field. |
| `showRam` | `true` | `true` or `false` | Show the RAM field. |
| `showCpu` | `true` | `true` or `false` | Show the CPU field, with a short rolling average, like `CPU: 35% (avg 20%)`. |
| `showUptime` | `true` | `true` or `false` | Show how long the server has been running. |
| `showPlayers` | `true` | `true` or `false` | Show how many players are online and their names. |
| `showWorlds` | `true` | `true` or `false` | Show the busiest worlds. |
| `showWorldMspt` | `true` | `true` or `false` | Show each world's own tick time in the Worlds field. |
| `showLagScan` | `true` | `true` or `false` | Show a short summary of the last lag scan. |
| `maxWorlds` | `3` | 1 to 10 | How many worlds to list in the Worlds field. |
| `maxPlayerNames` | `10` | 0 to 25 | How many player names to list. 0 lists none (the count still shows). |

## `[updates]`

How often the card is checked and edited.

| Setting | Default | Allowed | What it does |
| --- | --- | --- | --- |
| `skipUnchanged` | `true` | `true` or `false` | Skip Discord edits when nothing important changed, to save Discord requests. The card is still refreshed every `refreshMinutes`. |
| `refreshMinutes` | `5` | 1 to 60 | Edit the card at least this often, even when nothing changed, so the "Updated" time stays fresh. |
| `healthyIntervalSeconds` | `0` | 0 to 300 | Seconds between checks while the server is Healthy. 0 uses `intervalSeconds`. Values 1 to 14 count as 15. |
| `warningIntervalSeconds` | `0` | 0 to 300 | Seconds between checks while the server is in Warning. 0 uses `intervalSeconds`. |
| `criticalIntervalSeconds` | `0` | 0 to 300 | Seconds between checks while the server is Critical. 0 uses `intervalSeconds`. |

## `[thresholds]`

Optional tick-time limits for single worlds.

| Setting | Default | Allowed | What it does |
| --- | --- | --- | --- |
| `worlds` | `[]` | a list | Optional tick-time limits for single worlds. Each entry is `"world=warnMs,critMs"`, for example `"minecraft:the_nether=30,45"`. A world that goes over its limit turns the card yellow or red. Worlds not listed don't change the card on their own. |

## `[lag]`

Lag scans: finding what is slowing the server down.

| Setting | Default | Allowed | What it does |
| --- | --- | --- | --- |
| `postToDiscord` | `false` | `true` or `false` | Also post the results of finished lag scans to Discord. |
| `discordTopN` | `10` | 1 to 25 | How many top sources the Discord lag post lists. |
| `autoScanOnCritical` | `true` | `true` or `false` | When the server stays Critical, run a short lag scan by itself and attach the top causes to the alert. |
| `autoScanAfterChecks` | `3` | 1 to 20 | How many Critical checks in a row before that automatic scan runs. |
| `autoScanSeconds` | `15` | 5 to 60 | How long the automatic scan runs, in seconds. |
| `autoScanCooldownMinutes` | `30` | 5 to 1440 | The shortest wait between automatic scans. |
| `pileItems` | `150` | 10 to 100000 | Flag a chunk as a pile-up when it has at least this many dropped items. |
| `pileXpOrbs` | `50` | 10 to 100000 | Flag a chunk as a pile-up when it has at least this many XP orbs. |
| `pileMobs` | `60` | 10 to 100000 | Flag a chunk as a pile-up when it has at least this many mobs. |
| `keepHistory` | `true` | `true` or `false` | Compare each scan with the one before it (old → new ms). Entries that got much better are marked fixed and drop off next time. |
| `changePercent` | `25` | 5 to 90 | How much an entry must change, in percent, before it counts as better or worse. |

## `[alerts]`

Crash, freeze and unclean-shutdown alerts.

| Setting | Default | Allowed | What it does |
| --- | --- | --- | --- |
| `crashAlerts` | `true` | `true` or `false` | Post an alert with the end of the log when the server crashes. A normal stop never posts this. |
| `freezeAlerts` | `true` | `true` or `false` | Post an alert when the server stops ticking (freezes) for `freezeSeconds`, and a "Recovered" note when it comes back. |
| `freezeSeconds` | `30` | 10 to 600 | Seconds without a tick before the freeze alert. Keep it below `max-tick-time` in `server.properties` (default 60). |
| `uncleanShutdownAlerts` | `true` | `true` or `false` | On start, post a note if the last run ended without a normal stop (killed, power loss or force-stopped). |
| `logTailLines` | `40` | 0 to 200 | How many log lines to attach to crash and freeze alerts. Secrets like webhook links and tokens are removed. 0 attaches none. |

## `[watch]`

Disk space and backup-age warnings. Read-only: it never deletes anything.

| Setting | Default | Allowed | What it does |
| --- | --- | --- | --- |
| `diskWatch` | `true` | `true` or `false` | Warn when free disk space gets low on the disk where the server (or the backup folder) lives. Read-only: nothing is ever deleted. |
| `diskWarnFreePercent` | `10` | 1 to 90 | Warning when free space drops below this percent. |
| `diskCritFreePercent` | `5` | 1 to 90 | Critical alert when free space drops below this percent. |
| `diskMinFreeGb` | `0` | 0 to 100000 | Also warn when less than this many GB are free. 0 turns this off. |
| `backupFolder` | `""` | text | A backup folder to watch, relative to the server folder (for example `"backups"`) or a full path. Empty means don't watch backups. |
| `backupMaxAgeHours` | `26` | 1 to 2160 | Alert when the newest file in the backup folder is older than this many hours. |
| `checkMinutes` | `10` | 1 to 1440 | Minutes between disk and backup checks. |
| `alertCooldownHours` | `6` | 1 to 168 | While a problem continues, repeat the alert at most this often (hours). |

## `[restart]`

Scheduled restarts. Off by default. Nexus Ops only stops the server; your host's auto-restart must bring it back.

| Setting | Default | Allowed | What it does |
| --- | --- | --- | --- |
| `enabled` | `false` | `true` or `false` | Turn scheduled restarts on. Nexus Ops only **stops** the server at these times; your host's auto-restart must start it again. |
| `times` | `["04:00"]` | a list | Restart times in 24-hour `"HH:mm"`, for example `["04:00", "16:00"]`. |
| `timezone` | `""` | text | Time zone for the restart times, like `"America/Chicago"`. Empty uses `time.timezone`, or the server's clock if that is empty too. |
| `warnSeconds` | `[900, 600, 300, 60, 30, 10, 5, 4, 3, 2, 1]` | a list | When to warn players in chat, in seconds before the restart. |
| `skipIfUptimeUnderMinutes` | `60` | 0 to 1440 | Skip a scheduled restart if the server has been up for less than this many minutes (it just restarted). |
| `hostRestartTimes` | `[]` | a list | Times your host already restarts the server (same format and zone). Scheduled restarts near these times are skipped, so the server never restarts twice in a row. |
| `hostWindowMinutes` | `90` | 0 to 720 | How close (minutes, before or after) to a host restart counts as "near". |
| `discordCountdown` | `true` | `true` or `false` | Post the start of the countdown and "Restarting now" to Discord, and show the countdown on the card. |
| `message` | `"Server restart in {time}. It'll be back in a minute or two."` | text | The in-game warning text. `{time}` becomes "5 minutes", "30 seconds" and so on. |
| `kickMessage` | `"The server is restarting. It'll be back in a minute or two."` | text | The message players see when they are disconnected for the restart. |
| `showNextOnCard` | `true` | `true` or `false` | Show the next planned restart time on the staff and player cards once a schedule is set. |
| `whenEmpty` | `false` | `true` or `false` | When a scheduled restart is due, wait until nobody is online instead of counting down on a busy server. |
| `emptyWaitMinutes` | `60` | 5 to 720 | How long to wait for the server to empty. If players are still on after this, that restart is skipped. |

## `[maintenance]`

Maintenance mode: only staff can join, and the cards show Maintenance.

| Setting | Default | Allowed | What it does |
| --- | --- | --- | --- |
| `message` | `"The server is down for maintenance. Please check back soon!"` | text | What other players see when they try to join during maintenance. |
| `allowedPlayers` | `[]` | a list | Extra players (names or UUIDs) who may join during maintenance. |
| `allowWhitelisted` | `false` | `true` or `false` | Also let everyone on the server whitelist join during maintenance. |
| `kickOnlinePlayers` | `false` | `true` or `false` | When maintenance turns on, disconnect players who aren't allowed. Off means they can keep playing. |
| `discordNotice` | `true` | `true` or `false` | Post a short note to Discord when maintenance starts and ends. |

## `[time]`

The time zone used for days and for restart times.

| Setting | Default | Allowed | What it does |
| --- | --- | --- | --- |
| `timezone` | `""` | text | Time zone used for days (peak players, daily summary) and as the default for restart times. Like `"America/Chicago"`. Empty uses the server's clock. |

## `[players]`

Join/leave feed and peak player counts.

| Setting | Default | Allowed | What it does |
| --- | --- | --- | --- |
| `joinLeaveFeed` | `false` | `true` or `false` | Post who joined and left to Discord. Joins and leaves are grouped into one message every few seconds. |
| `feedWebhookUrl` | `""` | text | Optional separate webhook for the join/leave feed (keep it private). Empty uses the same place as the card. |
| `feedChannelId` | `""` | text | Bot mode: optional separate channel for the join/leave feed. Empty uses the same channel as the card. |
| `batchSeconds` | `10` | 2 to 300 | Group joins and leaves for this many seconds before posting. |
| `showPeakOnCard` | `true` | `true` or `false` | Show today's and the all-time peak player count on the card. |

## `[summary]`

The daily summary card.

| Setting | Default | Allowed | What it does |
| --- | --- | --- | --- |
| `enabled` | `false` | `true` or `false` | Post a short summary of the day to Discord once a day. |
| `time` | `"23:55"` | text | When to post the daily summary, 24-hour `"HH:mm"`, in `time.timezone`. |

## `[cleanup]`

The cleanup helper for item, XP and mob piles. Nothing is removed until staff confirm.

| Setting | Default | Allowed | What it does |
| --- | --- | --- | --- |
| `includeHostileMobs` | `false` | `true` or `false` | Also offer to remove piles of hostile mobs. Named, tamed, leashed, ridden and persistent mobs are always kept. |
| `protectRadius` | `16` | 0 to 256 | Never remove anything within this many blocks of a player, so their drops stay safe. |

## `[chunks]`

The force-loaded chunk check. Spawn chunks are never touched.

| Setting | Default | Allowed | What it does |
| --- | --- | --- | --- |
| `autoReleaseIdle` | `false` | `true` or `false` | Once an hour, release mod force-loads (like FTB Chunks or chunk loader blocks) whose owner has been offline for `idleOwnerDays`. Plain `/forceload` chunks have no owner and are never released automatically. |
| `idleOwnerDays` | `14` | 1 to 365 | Days an owner must be offline before their force-loads count as idle. |

## `[dashboard]`

Several servers in one Discord channel, or one combined network card.

| Setting | Default | Allowed | What it does |
| --- | --- | --- | --- |
| `serverId` | `""` | text | A short unique name for this server, like `"survival"` or `"skyblock"`. Use one when several servers share a Discord channel, so each edits only its own card. Shown small in the card footer. |
| `sharedFolder` | `""` | text | A folder all your servers can reach (full path, or relative to this server folder), for the combined network card. Empty turns it off. |
| `combinedCard` | `false` | `true` or `false` | This server posts and keeps the one combined card listing every server in `sharedFolder`. Turn it on for only one server. |
| `offlineAfterSeconds` | `180` | 60 to 3600 | A server that hasn't updated its file for this long is shown as offline on the combined card. |
| `title` | `"Server network"` | text | Title of the combined card. |

## `[slashCommands]`

Discord slash commands (`/status`, `/lagscan`). Bot mode only.

| Setting | Default | Allowed | What it does |
| --- | --- | --- | --- |
| `enabled` | `false` | `true` or `false` | Turn the Discord slash commands `/status` and `/lagscan` on. Bot mode only. |
| `guildId` | `""` | text | Your Discord server id. The slash commands are added to this one Discord server, and card button clicks from any other Discord server are ignored. |
| `staffRoleIds` | `[]` | a list | Discord roles allowed to use `/lagscan`. Empty means nobody can. |
| `statusForEveryone` | `true` | `true` or `false` | Let everyone use `/status`. Set `false` for staff roles only. |
| `lagScanSeconds` | `30` | 5 to 120 | How long a `/lagscan` from Discord samples for. |
| `privateReplies` | `true` | `true` or `false` | Only the person who used the command sees the reply. |

## `[cardControls]`

Staff buttons on the card. Bot mode only.

| Setting | Default | Allowed | What it does |
| --- | --- | --- | --- |
| `enabled` | `false` | `true` or `false` | Show the staff buttons on the card. Bot mode only; webhook cards never get buttons. |
| `staffRoleIds` | `[]` | a list | Discord roles allowed to press the buttons. Empty uses `slashCommands.staffRoleIds`. If no role and no user is listed, nobody can use the buttons. |
| `staffUserIds` | `[]` | a list | Discord users allowed to press the buttons, for staff without a role (for example the server owner). |
| `restartCountdownMinutes` | `5` | 1 to 60 | Countdown length for the Restart button, in minutes. |
| `broadcastMaxLength` | `256` | 16 to 1000 | Longest broadcast message, in characters. |
| `confirmSeconds` | `60` | 15 to 300 | How long a Confirm button stays valid, in seconds. |

## `[audit]`

The staff action log.

| Setting | Default | Allowed | What it does |
| --- | --- | --- | --- |
| `enabled` | `true` | `true` or `false` | Keep the staff action log (`world/data/nexusops-audit.jsonl`). |
| `retentionDays` | `30` | 1 to 365 | Days to keep each row. Older rows are removed automatically. |
| `channelId` | `""` | text | Optional Discord channel for a short note about each staff action (bot mode). Empty means file only. |

## `[tips]`

Performance tips on the card. They never change the server.

| Setting | Default | Allowed | What it does |
| --- | --- | --- | --- |
| `enabled` | `true` | `true` or `false` | Show a short Tips line on the card when something looks off. Tips never change the server. |
| `cooldownHours` | `6` | 1 to 168 | Hours to wait before showing the same tip again. |
| `ramStreak` | `3` | 1 to 20 | How many status checks in a row memory must stay high after garbage collection before the RAM tip is shown. |
| `cpuPercent` | `80` | 40 to 100 | CPU percent that counts as high when the server is also lagging (for the CPU tip). |

## `[lagGuard]`

The lag-chunk guard. Off by default. It only ever clears dropped items and XP orbs, and can kick players who are AFK on a repeat-offender chunk.

| Setting | Default | Allowed | What it does |
| --- | --- | --- | --- |
| `enabled` | `false` | `true` or `false` | Turn the lag-chunk guard on. When a chunk has too many ticking entities, Nexus Ops warns in chat, then clears dropped items and XP orbs only. |
| `entityThreshold` | `150` | 20 to 10000 | Number of ticking entities in one chunk that starts a warning. |
| `warnSeconds` | `15` | 0 to 120 | Seconds to warn in chat before clearing dropped items and XP orbs. |
| `repeatTimes` | `3` | 2 to 20 | How many times the same chunk can trip the guard within `repeatMinutes` before it counts as a repeat offender. |
| `repeatMinutes` | `10` | 1 to 120 | Length of the repeat-offender window, in minutes. |
| `afkMinutes` | `15` | 1 to 240 | Minutes a player can be idle (no movement or action) while holding a repeat-offender chunk loaded before they are kicked. Staff and operators are not exempt. |
| `kickMessage` | `"Kicked: AFK near a chunk causing lag (too many entities). Feel free to rejoin."` | text | The message shown to a player kicked by the lag-chunk guard. |
| `holdRadiusChunks` | `8` | 0 to 32 | How many chunks away a player can be and still count as holding the lagging chunk loaded. |
| `denyTypes` | `[]` | a list | Extra entity type ids that must never be cleared, for example `"minecraft:item"` to leave dropped items alone. |
| `allowTypes` | `[]` | a list | If this list isn't empty, only these entity type ids may be cleared (still only dropped items and XP orbs). |
| `discordNotice` | `true` | `true` or `false` | Post lag-guard kicks and clears to Discord. |

## `[offenders]`

History of lag-guard events.

| Setting | Default | Allowed | What it does |
| --- | --- | --- | --- |
| `retentionDays` | `30` | 1 to 365 | Days to keep each lag-guard event. Older rows are removed automatically. |
| `showOnCard` | `true` | `true` or `false` | Show a short "Top offenders" line on the card when there were recent lag-guard events. |

## `[history]`

Last-hour TPS and RAM history on the staff card.

| Setting | Default | Allowed | What it does |
| --- | --- | --- | --- |
| `showOnCard` | `true` | `true` or `false` | Show a short last-hour TPS and RAM history (a sparkline) on the staff card. |

## `[health]`

The 0 to 100 health score on the staff card.

| Setting | Default | Allowed | What it does |
| --- | --- | --- | --- |
| `showOnCard` | `true` | `true` or `false` | Show the 0 to 100 health score on the staff card, built from TPS, tick time, RAM, disk and recent crashes. |

## `[lagTrends]`

Per-mod lag trends on the staff card.

| Setting | Default | Allowed | What it does |
| --- | --- | --- | --- |
| `showOnCard` | `true` | `true` or `false` | After a few lag scans, show whether each mod's lag is getting worse, staying about the same, or getting better. |

## `[publicCard]`

The public player card: a second, button-free card for your players.

| Setting | Default | Allowed | What it does |
| --- | --- | --- | --- |
| `enabled` | `false` | `true` or `false` | Post a second, button-free status card for your players. Needs a channel (bot mode) or webhook (webhook mode). |
| `channelId` | `""` | text | Bot mode: channel for the player card. Empty means the player card stays off, even if `enabled` is true. |
| `webhookUrl` | `""` | text | Webhook mode: webhook for the player card. Empty means the player card stays off in webhook mode. Never share a real webhook link. |
| `refreshSeconds` | `60` | 15 to 300 | Seconds between player card updates. |
| `reuseExistingCard` | `true` | `true` or `false` | Keep editing the same player card message instead of posting a new one. |
| `showOnline` | `true` | `true` or `false` | Show the Players field (online count and names) on the player card. |
| `showPeak` | `true` | `true` or `false` | Show today's and all-time peak players on the player card. |
| `showTpsWord` | `true` | `true` or `false` | Show a Performance word instead of numbers: **Smooth** (19 TPS or more), **Busy** (15 to 19) or **Laggy** (under 15). Players never see raw TPS or RAM. |
| `showUptime` | `true` | `true` or `false` | Show uptime on the player card. |
| `showNextRestart` | `true` | `true` or `false` | Show the next planned restart on the player card. |
| `showPackVersion` | `true` | `true` or `false` | Show the Pack field on the player card (only if `packVersion` is filled in). |
| `showConnect` | `true` | `true` or `false` | Show the Connect field on the player card (only if `connectInfo` is filled in). |
| `showMapSnapshot` | `false` | `true` or `false` | Show the BlueMap snapshot image on the player card when `blueMap.snapshotUrl` is set. |
| `packVersion` | `""` | text | Pack version text for the player card, for example `"My Pack 1.2"`. Empty hides the field. |
| `connectInfo` | `""` | text | How players connect, shown on the player card, for example `"play.example.net"`. It is typed in by hand and never read from the server. Empty hides the field. |
| `stateImages` | `true` | `true` or `false` | Show a picture on the player card while the server is Restarting, in Maintenance or Offline. When the server is Online, the normal card shows with no picture. |
| `restartingImageUrl` | `""` | text | Optional `https://` image link for the Restarting picture. Empty uses `config/nexusops/state-images/server-restarting.png` if that file exists, otherwise the built-in picture. |
| `maintenanceImageUrl` | `""` | text | Optional `https://` image link for the Maintenance picture. Empty uses `config/nexusops/state-images/server-maintenance.png` if that file exists, otherwise the built-in picture. |
| `offlineImageUrl` | `""` | text | Optional `https://` image link for the Offline picture. Empty uses `config/nexusops/state-images/server-offline.png` if that file exists, otherwise the built-in picture. |

## `[reports]`

Weekly digest, boot report and the load-error watch.

| Setting | Default | Allowed | What it does |
| --- | --- | --- | --- |
| `weeklyEnabled` | `false` | `true` or `false` | Post a weekly Discord digest of peaks, the worst TPS dips, alerts, restarts and lag trends. |
| `weeklyDay` | `"Mon"` | `Mon` to `Sun` | Day of the week for the weekly digest: `Mon`, `Tue`, `Wed`, `Thu`, `Fri`, `Sat` or `Sun`. |
| `weeklyTime` | `"09:00"` | text | Time of day for the weekly digest, 24-hour `"HH:mm"`, in `time.timezone`. |
| `bootReport` | `false` | `true` or `false` | Post a short report after every restart: how long startup took, load errors and the first health numbers. |
| `bootReportDelaySeconds` | `45` | 10 to 300 | Seconds to wait after start before posting the boot report, so the first TPS and RAM numbers are real. |
| `modErrorWatch` | `false` | `true` or `false` | Check the startup log for mods or datapacks that failed to load, and include them in the boot report (or post a short warning if the boot report is off). |

## `[alertRouting]`

Send different kinds of alerts to different channels.

| Setting | Default | Allowed | What it does |
| --- | --- | --- | --- |
| `crashChannelId` | `""` | text | Bot mode: a backup channel for critical alerts. Critical alerts go here only when `criticalChannelId` is empty. The crash alert itself is sent to the staff card channel. Empty uses the staff card channel. |
| `criticalChannelId` | `""` | text | Bot mode: channel for critical alerts: TPS drop, the automatic lag scan when the server stays Critical, and disk almost full. Empty uses `crashChannelId`, then the staff card channel. |
| `warningChannelId` | `""` | text | Bot mode: channel for warnings (disk getting full, old backups, load errors). Empty uses the staff card channel. |
| `infoChannelId` | `""` | text | Bot mode: channel for info notes (Recovered, "all good again", lag scan posts, boot and weekly reports). Empty uses the staff card channel. |
| `crashWebhookUrl` | `""` | text | Webhook mode: a backup webhook for critical alerts. Critical alerts use it only when `criticalWebhookUrl` is empty. The crash alert itself uses the normal webhook. Empty uses the normal webhook. |
| `criticalWebhookUrl` | `""` | text | Webhook mode: webhook for critical alerts. Empty uses `crashWebhookUrl`, then the normal webhook. |
| `warningWebhookUrl` | `""` | text | Webhook mode: webhook for warnings. Empty uses the normal webhook. |
| `infoWebhookUrl` | `""` | text | Webhook mode: webhook for info notes. Empty uses the normal webhook. |

## `[quietHours]`

Hold role pings overnight.

| Setting | Default | Allowed | What it does |
| --- | --- | --- | --- |
| `enabled` | `false` | `true` or `false` | Turn quiet hours on: role pings on routed alerts wait until quiet hours end. The crash alert still pings, and so does the freeze alert. |
| `start` | `"22:00"` | text | When quiet hours begin, like `"22:00"`, in `time.timezone`. |
| `end` | `"08:00"` | text | When quiet hours end, like `"08:00"`. |

## `[blueMap]`

A BlueMap link and snapshot on the cards. BlueMap must already be installed.

| Setting | Default | Allowed | What it does |
| --- | --- | --- | --- |
| `url` | `""` | text | The public page of your BlueMap, used for the **Open live map** button. Empty hides the button. BlueMap must already be installed; Nexus Ops doesn't add a map. |
| `snapshotUrl` | `""` | text | Optional link to a still image (or a BlueMap tile) shown on the staff card. Empty hides the snapshot. |
| `snapshotMinutes` | `30` | 5 to 1440 | Minutes between snapshot refreshes. |
| `showOnStaffCard` | `true` | `true` or `false` | Show the snapshot image on the staff card when `snapshotUrl` is set. |
| `showLinkOnStaffCard` | `true` | `true` or `false` | Show the Open live map button on the staff card when `url` is set. |

## `[backup]`

The Backup button (bot mode).

| Setting | Default | Allowed | What it does |
| --- | --- | --- | --- |
| `enabled` | `false` | `true` or `false` | Show a Backup button on the staff card (bot mode). It saves the world, then writes a new, time-stamped zip. It never overwrites or deletes earlier backups. |
| `folder` | `""` | text | Folder for new backups, relative to the server folder unless it is a full path. Empty uses `backups/nexusops`. |

## `[console]`

The Console button (bot mode).

| Setting | Default | Allowed | What it does |
| --- | --- | --- | --- |
| `enabled` | `false` | `true` or `false` | Show a Console button on the staff card (bot mode) to run server commands from Discord. Commands that could stop the server or change who can play need Confirm, and anything that looks like it would print a secret is refused. |

## `[playerAdmin]`

Whitelist and ban buttons (bot mode).

| Setting | Default | Allowed | What it does |
| --- | --- | --- | --- |
| `enabled` | `false` | `true` or `false` | Show a Players button on the staff card (bot mode) for whitelist add and remove, ban and unban. |

## `[configMenu]`

The Config button (bot mode).

| Setting | Default | Allowed | What it does |
| --- | --- | --- | --- |
| `enabled` | `true` | `true` or `false` | Show a Config button on the staff card (bot mode) to change everyday settings from Discord. Only appears when `cardControls.enabled` is also on. Secrets like tokens and webhooks stay in the file. |

---

[Back to the docs home](../README.md)
