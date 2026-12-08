# Alerts, restarts and maintenance

![Restart alerts](../images/03-restart-alerts.png)

## Alerts

Alerts are separate Discord messages. They don't replace the status card. By default they go to the same channel as the staff card.

| Alert | When it posts | Setting |
| --- | --- | --- |
| **TPS drop** | TPS drops below `tpsAlertThreshold` (15). At most one every `alertCooldownSeconds` (300). | `tpsAlertThreshold` |
| **Critical lag scan** | The server stayed Critical for `lag.autoScanAfterChecks` (3) checks, so Nexus Ops ran a short lag scan. The top causes are attached. | `lag.autoScanOnCritical` |
| 💥 **Crashed** | The server crashed. The crash summary and the end of the log are attached (secrets removed). A normal stop never posts this. | `alerts.crashAlerts` |
| 🧊 **Frozen** | The server hasn't finished a tick for `alerts.freezeSeconds` (30). It shows where the server is stuck. | `alerts.freezeAlerts` |
| ✅ **Recovered** | The server started ticking again after a freeze. | `alerts.freezeAlerts` |
| ⚠️ **Last run didn't stop normally** | On start, if the previous run was killed, lost power or was force-stopped. | `alerts.uncleanShutdownAlerts` |
| 💾 **Disk** | Free disk space is below `watch.diskWarnFreePercent` (10%) or `watch.diskCritFreePercent` (5%). An "all good again" note follows when it recovers. | `watch.diskWatch` |
| 🗄️ **Backups** | The newest file in `watch.backupFolder` is older than `watch.backupMaxAgeHours` (26). | `watch.backupFolder` |
| 🔄 **Restart countdown** | A restart countdown starts, and again when the server is restarting. | `restart.discordCountdown` |
| 🛠️ **Maintenance** | Maintenance mode starts or ends. | `maintenance.discordNotice` |
| Join/leave feed | Players join or leave, grouped every `players.batchSeconds` (10). | `players.joinLeaveFeed` |

To ping a staff role on alerts, put the role id in `[discord] alertRoleId`.

## Send alerts to different channels

`[alertRouting]` can send some alerts to their own channels. Leave an entry empty to use the normal card channel or webhook.

| Level | Alerts | Bot mode | Webhook mode |
| --- | --- | --- | --- |
| Critical | TPS drop, critical lag scan, disk almost full | `criticalChannelId` (or `crashChannelId` if empty) | `criticalWebhookUrl` (or `crashWebhookUrl` if empty) |
| Warning | Disk getting full, old backups, load errors on startup | `warningChannelId` | `warningWebhookUrl` |
| Info | Recovered, "all good again" notes, lag scan posts, boot report, weekly digest | `infoChannelId` | `infoWebhookUrl` |

The crash alert itself and the freeze alert always go to the normal card channel.

## Quiet hours

`[quietHours]` holds **role pings** overnight. Between `start` (22:00) and `end` (08:00), in your `[time]` time zone, routed alerts are still posted but without the ping. The crash alert and the freeze alert still ping. The cards keep updating.

## Scheduled restarts

Off by default. **Nexus Ops only stops the server.** Your host's auto-restart (or your start script) must start it again.

1. Under `[restart]`, set `enabled = true`.
2. Set `times`, for example `["04:00", "16:00"]` (24-hour).
3. Set the time zone in `timezone` (for example `"America/Chicago"`), or in `[time] timezone`. Empty uses the server's clock.
4. If your host already restarts the server on a schedule, list those times in `hostRestartTimes`. Nexus Ops skips its own restart within `hostWindowMinutes` (90) of a host restart, so the server never restarts twice in a row.

Other options:

- `warnSeconds`: when players get a chat warning before the restart.
- `skipIfUptimeUnderMinutes`: skip a restart if the server only just started.
- `whenEmpty`: wait until nobody is online before starting the countdown. After `emptyWaitMinutes`, if players are still on, that restart is skipped.
- `message` and `kickMessage`: the warning text and the disconnect text.
- `showNextOnCard`: show the next planned restart on the staff and player cards.

Restart by hand: `/nexusops restart in <minutes>`, or the 🔄 **Restart** button. Cancel with `/nexusops restart cancel`, or ✋ **Cancel restart**.

## Maintenance mode

While maintenance is on, only staff can join, and the cards and the bot's profile show **Maintenance**. It stays on across restarts until you turn it off.

- Turn it on: `/nexusops maintenance on [reason]` or the 🛠️ **Maintenance on** button.
- Turn it off: `/nexusops maintenance off` or ✅ **Maintenance off**.
- Who can still join: operators, players with the `nexusops.maintenance.bypass` permission, players in `maintenance.allowedPlayers`, and (if `allowWhitelisted = true`) everyone on the whitelist.
- `kickOnlinePlayers`: also disconnect players who aren't allowed when maintenance starts. Off by default.
- `message`: what other players see when they try to join.

## Reports

All off by default, under `[reports]`:

- **Weekly digest** (`weeklyEnabled`): once a week on `weeklyDay` at `weeklyTime`, a summary of peaks, the worst TPS dips, alerts, restarts and lag trends.
- **Boot report** (`bootReport`): after each restart, how long startup took, load errors and the first health numbers. It waits `bootReportDelaySeconds` (45) so the numbers are real.
- **Load-error watch** (`modErrorWatch`): checks the startup log for mods or datapacks that failed to load.

The **daily summary** is separate, under `[summary]`: a short summary of the day posted at `summary.time` (23:55). `/nexusops summary post` posts it now.

## Lag-chunk guard

Off by default (`[lagGuard] enabled`). When one chunk has too many ticking entities (150):

1. Nexus Ops warns in chat for `warnSeconds` (15).
2. Then it clears **dropped items and XP orbs only**. Named things, tamed pets, villagers, item frames, armor stands and anything with an owner are never removed.
3. If the same chunk trips the guard `repeatTimes` (3) times in `repeatMinutes` (10), its force-loads can be released so it can unload. Spawn chunks are never touched.
4. A player who is AFK for `afkMinutes` (15) while holding a repeat-offender chunk loaded is kicked. Staff and operators are not exempt.

Review what happened with `/nexusops offenders`.

---

Next: [FAQ and troubleshooting](faq-troubleshooting.md) · [Back to the docs home](../README.md)
