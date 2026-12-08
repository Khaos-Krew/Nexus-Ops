# Changelog

All notable changes to Nexus Ops. Newest first. Nexus Ops is server-side only: players don't need the mod.

## Nexus Ops 1.5.1

Server-side only. Players don't need the mod, and unmodded clients can join.

### New

- Now available for NeoForge 26.1.2, NeoForge 1.21.1, Fabric 1.21.1, Forge 1.20.1 and Fabric 1.20.1. Same features and same config file on each. On Fabric, the server also needs Fabric API.
- The player card shows a picture while the server is Restarting, in Maintenance, or Offline, and returns to the normal card when it is Online. The picture switches right before a shutdown.
- Built-in pictures, or your own through `config/nexusops/state-images/` files or image links. `stateImages = false` turns them off.

### Behind the scenes

- The code is split into a shared core plus a thin layer per loader and Minecraft version.
- The built-in secret filters work the same as before.

---

## Nexus Ops 1.5.0

A staff-card upgrade, a player-facing status board, and stronger Discord ops tools. Server-side only: players do not need the mod, and unmodded clients can join. Every new setting defaults off unless it is a bug fix or a harmless staff-card display.

### Fixes

- Today's and all-time peak player counts are trustworthy again after a restart. A good history is never overwritten with zeros, and a timezone mix-up at boot cannot wipe a known day's peak.

### Staff card

- Last-hour TPS and RAM history as a short sparkline, so a dip or a RAM climb is visible at a glance.
- A health score from 0 to 100, built from TPS, tick time, RAM, disk, and recent crashes.
- Per-mod lag trends after a few lag scans: getting worse, about the same, or better.
- The next planned restart time, including while a countdown is running.

### Public player card

- An optional, button-free Discord card for players: online / maintenance / restarting, who is on, peak, a Smooth / Busy / Laggy word for TPS, uptime, next restart, pack version, and connect info.
- No RAM, CPU, disk, chunks, entities, offenders, audit, or staff buttons.
- Each field is a toggle. Reuses the existing message, like the staff card. Off until you set a channel (bot mode) or webhook and turn it on.

### Reports and alerts

- Optional weekly digest: peaks, worst TPS dips, alerts, restarts, and lag trends.
- Optional boot report after a restart: how long start took, load errors, and the first health numbers.
- Optional watch for mods or datapacks that failed to load, surfaced instead of staying buried in the log.
- Alert routing by severity, and optional quiet hours that hold role pings overnight except for crashes. The card still updates at night.

### Maps

- An "Open live map" button when you provide your BlueMap URL. Works in webhook or bot mode. Hidden if the URL is empty.
- Optional periodic snapshot image on the staff or public card. Nexus Ops does not ship a map of its own; BlueMap must already be installed.

### Staff Discord controls

These stay staff-only. Disruptive actions still need a Confirm click and an audit row.

- Optional Backup button: save the world, then write a new timestamped zip. The previous backup is always left alone.
- Optional "restart when the server is empty": a scheduled restart can wait until nobody is on, and will skip the slot rather than kick a full server if the wait runs out.
- A Config button for everyday settings (card fields, public card, alerts, lag-guard, maintenance, map URL). Secrets stay in the file.
- Optional whitelist, ban, and unban prompts, all audited.
- Optional RCON-free console relay, off by default. Destructive commands need Confirm. Anything that looks like a secret dump is refused, and output is redacted.

Footer now reads "Nexus Ops v1.5.0 • Updated" on the staff card. The public card uses a separate "Player card" footer so the two are never mixed up.

---

## Nexus Ops 1.4.0 — Discord card controls

Currently available for NeoForge 1.21.1. Nexus Ops is server-side only: players don't need to install anything, and unmodded clients can join.

### Added

- **Staff buttons on the Discord card (bot mode).** When `cardControls.enabled = true` and the server runs in bot mode, the status card gets two rows of buttons:
  - 📢 **Broadcast**: opens a box for your text and sends it to everyone online as `[Staff] your text` in gold. Formatting codes and mentions are stripped, and the length is capped (`broadcastMaxLength`, default 256).
  - 💾 **Save world**: saves the world and player data to disk.
  - 🧹 **Item clear**: runs the normal cleanup scan first, shows exactly what would be removed, and only removes it after you click Confirm. Named, tamed, leashed, and ridden mobs, and anything near a player, are always kept.
  - 👢 **Kick**: type a player name (a unique start of a name works) and a reason, then Confirm. Unclear or unknown names are refused.
  - 🔄 **Restart**: starts the normal in-game countdown (`restartCountdownMinutes`, default 5) after a Confirm click. While it runs, the button becomes ✋ **Cancel restart**.
  - 🛠️ **Maintenance on** / ✅ **Maintenance off**: flips maintenance mode. The card turns to Maintenance and the bot's Discord status changes to Idle with "🛠️ Maintenance", then back to Online when you turn it off. If turning it on would kick players, it asks you to Confirm first.
- **Confirm step for anything disruptive.** Kick, Restart, Item clear, and a kicking Maintenance on each need a second Confirm click from the same person within `confirmSeconds` (default 60). A confirm works once, and an expired one does nothing.
- **Only staff can click.** Buttons check Discord role ids (`cardControls.staffRoleIds`, or `slashCommands.staffRoleIds` when that list is empty) and user ids (`cardControls.staffUserIds`). If both are empty, nobody can use them. Everyone else gets a private "Only staff can use this." reply, and the attempt is logged.
- **All replies are private** (only the person who clicked sees them), so the card stays a clean status board.
- **Audit log.** Every button action, denied click, and the matching in-game commands (restart, restart cancel, maintenance on/off, cleanup confirm) are saved to `world/data/nexusops-audit.jsonl` with who, when, what, and the result. Rows older than `audit.retentionDays` (default 30) are removed automatically. Secrets are scrubbed from every row.
- `/nexusops audit` lists recent staff actions; `/nexusops audit <name or id>` filters to one staff member or target.
- Optional `audit.channelId`: in bot mode, a short note about each staff action is posted to that channel.

### Changed

- Footer example is now `Nexus Ops v1.4.0 • Updated`.
- A staff restart countdown now starts warning players straight away, and cancelling it from Discord or in game says "Restart cancelled."
- The bot logs one line when its Discord status changes (for example "now idle (Maintenance)"). It never logs the token.

### Unchanged

- **Webhook mode stays the default** and works exactly as before. Buttons appear only in bot mode, with the Discord connection up and `cardControls.enabled` on. If bot mode can't connect, the card simply shows no buttons. The combined network card never shows buttons.
- No extra work on the server tick: buttons are handled off the main thread, and only the action itself runs on the server thread.

### Config

New sections, all with safe defaults:

- `[cardControls]` — `enabled` (false), `staffRoleIds` ([] = use `slashCommands.staffRoleIds`), `staffUserIds` ([]), `restartCountdownMinutes` (5, 1–60), `broadcastMaxLength` (256, 16–1000), `confirmSeconds` (60, 15–300)
- `[audit]` — `enabled` (true), `retentionDays` (30, 1–365), `channelId` ("" = no Discord notes)

### Commands

- `/nexusops audit [who]`

---

## Nexus Ops 1.3.0

All new features start in a safe state. Your 1.2.x config file keeps working: new settings are added automatically with their defaults. The lag-chunk guard stays off until you turn it on. Existing card fields and wording from 1.2.1 are unchanged.

### New

- **CPU on the card.** Process CPU use is shown as `CPU: 35% (avg 20%)`, with a short rolling average. Turn the field off with `card.showCpu = false`.

- **Performance tips** (advisory only; Nexus Ops never changes settings from a tip). When something looks off, the card can show a short Tips line, for example high memory after garbage collection, repeated tick spikes, a pile of items or mobs, force-loaded chunks ticking with no players nearby, a heavy view/simulation distance for the RAM and player cap, or high CPU while the server is lagging. Each tip has its own cooldown (default 6 hours) so the same advice is not repeated every refresh. Turn the section off with `tips.enabled = false`.

- **Lag-chunk guard** (off by default: `lagGuard.enabled = false`).
  - When one chunk has too many ticking entities (default 150), Nexus Ops warns in chat, then clears **dropped items and XP orbs only**.
  - Named things, tamed pets, Cobblemon and other Pokémon entities, villagers, item frames, armor stands, players, and anything with a custom name or owner are never removed. You can add extra denylist or allowlist type ids.
  - If the same chunk trips the guard too often (default 3 times in 10 minutes), its force-loads can be released so the chunk can unload. Spawn chunks are never released.
  - A player who is AFK (no movement or action) for the configured time (default 15 minutes) and is holding a repeat-offender chunk loaded is kicked, with a message such as: `Kicked: AFK near a chunk causing lag (too many entities). Feel free to rejoin.` Staff and operators are not exempt.
  - Kicks and clears can be posted to the Discord feed (`lagGuard.discordNotice`, on by default once the guard itself is enabled).

- **Offender history.** Each lag-guard event is saved in the world folder (`world/data/nexusops-offenders.jsonl`) with the player, the cause (for example `312 items at chunk -15,-26 overworld`), the action taken, and the time. Rows older than `offenders.retentionDays` (default 30) are removed automatically. Staff can review them with `/nexusops offenders` or `/nexusops offenders <player>`. An optional short "Top offenders" line can appear on the card when there have been recent events (`offenders.showOnCard`, on by default, hidden when the list is empty).

### Changed

- The Discord card footer now shows the running jar's version, for example `Nexus Ops v1.3.0 • Updated`. Combined network cards show it too (`Nexus Ops network v1.3.0 • Updated`). The number comes from the loaded mod, so it always matches the jar that is actually running.

### Commands

- `/nexusops offenders` — recent lag-guard events and repeat counts
- `/nexusops offenders <player>` — that player's events in the retention window

### Config

New sections and keys, all with safe defaults:

- `[card] showCpu` — default `true`
- `[tips]` — `enabled` (true), `cooldownHours` (6), `ramStreak` (3), `cpuPercent` (80)
- `[lagGuard]` — `enabled` (false), `entityThreshold` (150), `warnSeconds` (15), `repeatTimes` (3), `repeatMinutes` (10), `afkMinutes` (15), `kickMessage` (the AFK kick text above), `holdRadiusChunks` (8), `denyTypes` (empty), `allowTypes` (empty), `discordNotice` (true)
- `[offenders]` — `retentionDays` (30), `showOnCard` (true)

---

## Nexus Ops 1.2.1

All new behavior is safe by default. Your 1.2.0 config file keeps working: no new keys are required, and `ramWarnPercent` / `ramCritPercent` still mean the same percentages.

### Changed

- **Chunk counts** now show ticking chunks against the loaded total, for example `37 ticking / 841 loaded`. This appears per world on the card and in `/nexusops status`. Ticking means entity-ticking chunks (the ones actually running game logic, not just sitting loaded). The count is cheap and is only taken when status is collected, not every tick.

- **RAM on the card no longer turns yellow just because used heap looks high.** Minecraft and Java often hold onto heap they can still free. The warning now uses memory still in use after the most recent garbage collection.
  - If after-GC usage stays over `ramWarnPercent` (default 85), the card shows Warning and says **High memory** (not "A bit sluggish").
  - If after-GC usage stays over `ramCritPercent` (default 95), the card shows Critical and says **Almost out of memory**.
  - High used RAM still warns when the server is already lagging (TPS or tick time at a warning), because that combination is a real problem.
  - Otherwise the card stays green and RAM is just a number. The field can also show "after last GC" when that figure differs from current used heap.

---

## Nexus Ops 1.2.0

All new features start in a safe state. Your 1.0.x and 1.1.x config files keep working: new settings are added automatically with their defaults.

### New

- **Crash and freeze alerts.**
  - If the server crashes, Discord gets an alert with the crash summary and the last log lines attached.
  - If the server stops responding for 30 seconds (`freezeSeconds`), you get a freeze alert showing where it is stuck, then a "Recovered" note if it comes back.
  - If the last run didn't shut down normally, the next start posts a short note with the old log tail.
  - A normal `/stop` never sends a crash alert.
  - Webhook links, tokens, and passwords are removed from attached logs.
- **Disk and backup watch.** Warns when free disk space runs low, and (if you set `backupFolder`) when the newest backup is too old. Sends an "all good again" note when it recovers. Also shown in `/nexusops status`.
- **Scheduled restarts with countdowns** (off by default).
  - Restarts at the times you choose, with chat and action-bar countdowns, plus optional Discord notices.
  - `hostRestartTimes` tells Nexus Ops about a restart your host already does (for example a daily panel reboot), so it never restarts twice in a row.
  - It also skips a restart if the server only just started.
  - Commands: `/nexusops restart`, `/nexusops restart in <minutes>`, `/nexusops restart cancel`.
  - Note: Nexus Ops stops the server; your host or start script brings it back up.
- **Maintenance mode.**
  - `/nexusops maintenance on [reason]` / `off`.
  - While it's on, only staff can join, and the Discord card and bot status show **Maintenance**. Both go back to normal when you turn it off.
  - Stays on across restarts.
- **Join/leave feed and peak players.**
  - Optional Discord feed of who joined and left, grouped every few seconds. It can go to its own channel.
  - The card shows today's peak and the all-time peak, saved in the world folder.
- **Daily summary card** (off by default): peak players, unique players, average TPS, lowest TPS, alerts, lag scans, crashes, and uptime, posted once a day. You can also use `/nexusops summary` and `/nexusops summary post`.
- **Cleanup helper for item and mob piles.**
  - `/nexusops cleanup scan` lists what it would remove. Nothing is removed until you run `/nexusops cleanup confirm`.
  - It never removes named, tamed, leashed, or ridden mobs, mobs set not to despawn, or anything near a player.
- **Force-loaded chunk check.**
  - `/nexusops chunks scan` lists every force-loaded chunk: chunks from `/forceload`, chunk loaders from mods, and FTB Chunks force-loads when detectable.
  - Each entry shows the owner if known, how long it has been loaded, and its tick cost from the last lag scan.
  - `/nexusops chunks release <number|all-idle>` then `/nexusops chunks confirm` frees them.
  - Optional automatic release of force-loads whose owner hasn't played for a set number of days (off by default).
  - Spawn chunks are never touched.
- **Multi-server dashboard.**
  - Give each server a `serverId`, and several servers can share one Discord channel without editing each other's cards.
  - Or point them all at one shared folder and let one server keep a combined "Server network" card.
- **Discord slash commands** (bot mode, off by default): `/status` for everyone, and `/lagscan` for the staff roles you pick.

### Changed

- The status card shows a "Peak today / all-time" line. Turn it off with `players.showPeakOnCard = false`.
- Crash, freeze, and disk alerts are on by default. Each one can be turned off in `[alerts]` and `[watch]`.

### Fixed

- Log lines and alerts now remove more kinds of secrets (any webhook link, bearer tokens, and password or token settings).

---

## Nexus Ops 1.1.1

### New

- **Modern card style** (now the default):
  - A status dot in the title: 🟢 Healthy, 🟡 Warning, 🔴 Critical, ⚫ Offline.
  - A one-line summary at the top, like "All good • 0/20 online • 20 TPS".
  - Bar meters for TPS and RAM, like "▰▰▰▰▰▰▰▱▱▱ 69%".
  - Tidy three-column layout for TPS, RAM, and tick time, with players and uptime below.
- **Optional thumbnail.** Set `thumbnailUrl` under `[card]` to show your server icon at the top right of the card (https:// link; empty = none).
- **`style` setting** under `[card]`: `"modern"` or `"classic"`. Upgraded configs switch to modern unless you set `style = "classic"`, which keeps the original layout.

### Fixed

- Fixed a startup crash when upgrading from a 1.0.0 config file.

---

## Nexus Ops 1.1.0

### New

- **Bot mode.** You can now use a Discord bot token and a channel id instead of a webhook. The bot keeps the same status card, and its profile shows live status like "Watching My Server • 3/20 • TPS 20". The dot next to the bot's name follows server health: green when healthy, yellow for a warning, red when critical. Webhook mode still works exactly as before.
- **Smarter lag scans.**
  - Results show readable names and which mod each one comes from.
  - Cost is shown in ms per tick and as a percent of the 50 ms tick budget.
  - Totals by mod and by chunk, with counts per type (for example "32 Hopper, 12 Item").
  - Every kind of entity is timed, not only mobs. Entities are grouped per chunk, so a herd of cows shows as one line ("Cow ×40").
  - Flags pile-ups of dropped items, XP orbs, and crowded mobs.
  - Click a result in chat to teleport there. Chunks and pile-ups can be teleported to as well.
  - Each scan is compared with the last one, showing old → new ms. Entries that got much better are marked fixed and drop off next time, and ones that got worse are flagged.
  - Optional Discord post of each scan's top results.
  - If the server stays Critical, Nexus Ops runs a short scan by itself and attaches the top causes to the alert (with a cooldown).
- **More ways to customize the card:** pick which fields show, change the title, footer, offline text, and colors, ping a role on alerts, and set separate check intervals for Healthy, Warning, and Critical.
- **Per-world thresholds.** Optionally give any world its own tick-time warning and critical limits. The Worlds field can show each world's own tick time.
- New commands: `/nexusops lag last`, `/nexusops lag stop`, `/nexusops tp chunk <n>`, `/nexusops tp pile <n>`, and `/nexusops newcard`.

### Improved

- The card is no longer replaced with a new one when the saved message id goes missing. Nexus Ops now remembers its card per webhook or channel, keeps a backup copy in the world folder, and in bot mode (or webhook mode with a bot token) finds its own last card in the channel and reuses it. An Offline card is edited back to live on startup.
- Fewer Discord edits: if nothing important changed, the edit is skipped. The card is still refreshed every few minutes (`refreshMinutes`) so the update time stays fresh.
- The card's update time now uses Discord's built-in timestamp, so it shows in each reader's own time.
- Chat replies are plain text now, so players without the mod see real words instead of translation keys.
- `/nexusops reload` keeps the same card instead of starting a new one. Config file changes are picked up by themselves.
- All Discord traffic runs on its own background thread, in order, and never on the server thread.

### Compatibility

- 1.0.0 config files keep working. New settings are added with safe defaults on first start.
- Server-side only. Players don't need to install anything.

---

## Nexus Ops 1.0.0

Initial release.

- Live Discord status card with configurable update interval, created once and then edited in place
- Card color and title follow server health: green Healthy, yellow Warning, red Critical, and gray Offline
- Plain-language fields for TPS (current plus 1-minute and 5-minute averages when available), MSPT average and peak, RAM, uptime, online players, busiest worlds, and the last lag scan
- Optional TPS-drop alerts with a cooldown
- On-demand lag sampling for block entities, living entities, and chunks, plus operator teleport to a result
- Works on vanilla servers and servers running mods
- Server-side only; players don't need to install it, and vanilla clients can join

Made with help from AI tools.
