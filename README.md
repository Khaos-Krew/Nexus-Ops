# Nexus Ops

**Nexus Ops** is a server-side mod for dedicated Minecraft servers. It keeps a live status card in Discord, warns you when something goes wrong, helps you find what is lagging, and lets staff run everyday jobs from Discord buttons.

Players **don't need the mod**. Unmodded clients can join as normal. Nexus Ops doesn't add blocks, items or gameplay.

## What it does

- **Staff status card** in Discord, updated by itself. It changes colour with server health: 🟢 Healthy, 🟡 Warning, 🔴 Critical, ⚫ Offline, 🔵 Maintenance.
- **Player card** (optional): a clean, button-free card for your players that says Online, Restarting, Maintenance or Offline, with who is on, the peak, a Smooth / Busy / Laggy word, uptime, the next restart and how to connect.
- **Alerts**: TPS drops, crashes, freezes, low disk space and old backups.
- **Lag scans**: a readable list of what is costing tick time, with click-to-teleport.
- **Scheduled restarts** with countdowns, and **maintenance mode**.
- **Staff buttons on the card** (bot mode): Broadcast, Save world, Item clear, Kick, Restart and Maintenance, plus optional Backup, Config, Players and Console buttons.

## Screenshots

| Staff status card with staff buttons | Public player card |
| --- | --- |
| ![Live status card with staff buttons](images/01-status-card-with-staff-buttons.png) | ![Public player card](images/02-public-player-card.png) |

**Restart alerts**

![Restart alerts](images/03-restart-alerts.png)

## Supported versions

**Currently available for:** NeoForge 26.1.2, NeoForge 1.21.1, Fabric 1.21.1, Forge 1.20.1, Fabric 1.20.1.

Every version has the same features and the same config file. On Fabric, the server also needs [Fabric API](https://modrinth.com/mod/fabric-api).

**Download:** [Nexus Ops on CurseForge](https://www.curseforge.com/minecraft/mc-mods/nexus-ops). Pick the file that matches your server's Minecraft version and loader.

## 5-minute quick start

1. Download the Nexus Ops jar for your loader and put it in the server's `mods` folder. On Fabric, put Fabric API there too.
2. Start the server once, then stop it. Nexus Ops creates `nexusops-server.toml` (see [where the config file lives](docs/getting-started.md#2-where-the-config-file-lives)).
3. In Discord, make a webhook for your staff channel ([how](docs/discord-setup.md#make-a-webhook)) and paste its link into `webhookUrl` at the top of the config file.
4. Start the server. The status card appears in that Discord channel within a minute.

Want buttons on the card? Use bot mode instead. See [Discord setup](docs/discord-setup.md).

## Documentation

| Page | What's in it |
| --- | --- |
| [Getting started](docs/getting-started.md) | Install, where the config file lives per loader, webhook mode vs bot mode |
| [Discord setup](docs/discord-setup.md) | Make a webhook, or make a bot with its token, channel and permissions |
| [The cards](docs/cards.md) | Each card and what every field means |
| [Config reference](docs/config-reference.md) | Every setting, with its default and allowed range |
| [Staff buttons and commands](docs/staff-buttons-and-commands.md) | Card buttons, in-game commands and Discord slash commands |
| [Alerts, restarts and maintenance](docs/alerts-restarts-maintenance.md) | Alerts, scheduled restarts, maintenance mode, reports |
| [FAQ and troubleshooting](docs/faq-troubleshooting.md) | Common problems and quick fixes |
| [Changelog](CHANGELOG.md) | What changed in each version |

## Keeping secrets safe

Your webhook links and bot token are passwords. Only put them in the config file on your server. Don't share screenshots that show them. Nexus Ops never writes them to its logs or its state file.

## License

MIT. See [LICENSE](LICENSE).

Made with help from AI tools.
