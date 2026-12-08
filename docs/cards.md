# The cards

Nexus Ops keeps its Discord cards up to date by **editing the same message**, not by posting a new one each time. If the saved message is lost, it looks for its last card and reuses it, so you don't get duplicates.

## The staff status card

![Live status card with staff buttons](../images/01-status-card-with-staff-buttons.png)

This is the main card, for you and your staff. It shows how the server is doing right now.

### Colour and title

The colour of the side bar and the title follow the **worst** of TPS, tick time and RAM:

| Colour | State | What it means |
| --- | --- | --- |
| 🟢 Green | Healthy | Everything is fine. |
| 🟡 Yellow | Warning | Something is getting slow or memory is high. |
| 🔴 Red | Critical | The server is struggling. |
| ⚫ Grey | Offline | The server has stopped. |
| 🔵 Blue | Maintenance | Maintenance mode is on. |

The defaults: Warning below 19 TPS, Critical below 15 TPS; Warning at 40 ms tick time, Critical at 50 ms; Warning at 85% memory, Critical at 95% (memory still in use after garbage collection). Change them at the top of the config file.

### Fields

| Field | What it shows | Turn it off with |
| --- | --- | --- |
| Summary line | One line under the title, like `All good • 0/20 online • 20 TPS` | (modern style only) |
| **TPS** | A bar, the current TPS, and the 1-minute and 5-minute averages when there is enough data. TPS is "ticks per second": 20 is perfect. | `card.showTps` |
| **RAM** | A bar, the percent used, used / maximum GB, and the percent after the last garbage collection. | `card.showRam` |
| **Tick time** (MSPT in the classic style) | Average and peak milliseconds per tick. Each tick must finish within 50 ms. | `card.showMspt` |
| **CPU** | How busy the server process is, with a short average, like `21% (avg 18%)`. | `card.showCpu` |
| **Players** | Online / max, and the names of who is online (up to `card.maxPlayerNames`). | `card.showPlayers` |
| **Uptime** | How long the server has been running. | `card.showUptime` |
| **Worlds** | The busiest worlds, with ticking / loaded chunks, entities and tick time. | `card.showWorlds` |
| **Last lag scan** | A short summary of the last lag scan. | `card.showLagScan` |
| Peak line | Today's and all-time peak player counts (in the summary area). | `players.showPeakOnCard` |
| **Health** | A 0 to 100 score: Excellent (90+), Good (75+), Fair (50+), Poor (25+), Critical (below 25). Built from TPS, tick time, RAM, disk and recent crashes. | `health.showOnCard` |
| **Last hour** | A short TPS and RAM history for the last hour. | `history.showOnCard` |
| **Lag trends** | After a few lag scans, whether each mod's lag is getting worse, about the same, or better. | `lagTrends.showOnCard` |
| **Notice** | Extra lines when they apply: next planned restart, performance tips, top lag-guard offenders. | `restart.showNextOnCard`, `tips.enabled`, `offenders.showOnCard` |
| Footer | Your footer text, the mod version and when it was updated (shown in each reader's own time). | `card.footer` |

The buttons under the card only appear in bot mode. See [Staff buttons and commands](staff-buttons-and-commands.md).

### Changing the look

- `card.style`: `"modern"` (default) or `"classic"`.
- `card.title`: default `"{name} • {state}"`.
- `card.thumbnailUrl`: a small server icon at the top right.
- `card.colorHealthy`, `colorWarning`, `colorCritical`, `colorOffline`, `colorMaintenance`: the side-bar colours.
- `card.offlineMessage`: the text while offline.

## The player card

![Public player card](../images/02-public-player-card.png)

An optional second card made for your **players**. It has no staff numbers and no staff buttons. It's off by default.

### Turn it on

1. In `nexusops-server.toml`, under `[publicCard]`, set `enabled = true`.
2. Give it a place to post:
   - Bot mode: `channelId = "…"` (the players' channel).
   - Webhook mode: `webhookUrl = "…"` (a webhook for the players' channel).
3. Fill in `packVersion` (for example `"My Pack 1.2"`) and `connectInfo` (for example `"play.example.net"`).

The connect address is **typed in by hand**. Nexus Ops never reads or guesses it from the server.

### States

The title ends with the state: **Online**, **Restarting**, **Maintenance** or **Offline**.

With `stateImages = true` (the default), the card shows a picture while the server is Restarting, in Maintenance or Offline, and goes back to the normal card when it's Online. The picture changes just before a shutdown, so players see "Restarting" or "Offline" right away.

To use your own pictures, either:

- put PNG files named `server-restarting.png`, `server-maintenance.png` or `server-offline.png` in `config/nexusops/state-images/`, or
- paste an `https://` image link into `restartingImageUrl`, `maintenanceImageUrl` or `offlineImageUrl`.

A link wins over a file, and a file wins over the built-in picture.

### Fields

| Field | What it shows | Turn it off with |
| --- | --- | --- |
| **Players** | Online / max, and who is on | `publicCard.showOnline` |
| **Peak** | Today's and all-time peak players | `publicCard.showPeak` |
| **Performance** | **Smooth** (19 TPS or more), **Busy** (15 to 19) or **Laggy** (under 15). No raw numbers. | `publicCard.showTpsWord` |
| **Uptime** | How long the server has been running | `publicCard.showUptime` |
| **Next restart** | The next planned restart, if a schedule is set | `publicCard.showNextRestart` |
| **Pack** | Your `packVersion` text | `publicCard.showPackVersion` |
| **Connect** | Your `connectInfo` text | `publicCard.showConnect` |

## Restart alerts

![Restart alerts](../images/03-restart-alerts.png)

When a restart countdown starts, Nexus Ops posts a **Restart in 5 minutes** alert, and a **Restarting now** alert when the server stops. See [Alerts, restarts and maintenance](alerts-restarts-maintenance.md).

## Combined network card

If you run several servers, one of them can keep a single "Server network" card listing all of them. Each server writes a small status file into a shared folder. See `[dashboard]` in the [config reference](config-reference.md#dashboard).

## Map button (BlueMap)

If you already run BlueMap, put its public page in `[blueMap] url`. Nexus Ops adds an **Open live map** button to the cards. `snapshotUrl` can show a still picture of the map. Nexus Ops doesn't create a map itself.

---

Next: [Config reference](config-reference.md) · [Back to the docs home](../README.md)
