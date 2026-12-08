# Getting started

This page covers installing Nexus Ops, where its config file lives, and the choice between webhook mode and bot mode.

## 1. Install

1. Download the Nexus Ops jar that matches your server from [CurseForge](https://www.curseforge.com/minecraft/mc-mods/nexus-ops):

   | Your server | File to download | Also needs |
   | --- | --- | --- |
   | NeoForge, Minecraft 26.1.2 | `nexusops-neoforge-26.1.2-…jar` | nothing extra |
   | NeoForge, Minecraft 1.21.1 | `nexusops-neoforge-1.21.1-…jar` | nothing extra |
   | Fabric, Minecraft 1.21.1 | `nexusops-fabric-1.21.1-…jar` | Fabric API |
   | Fabric, Minecraft 1.20.1 | `nexusops-fabric-1.20.1-…jar` | Fabric API |
   | Forge, Minecraft 1.20.1 | `nexusops-forge-1.20.1-…jar` | nothing extra |

2. Put the jar in the **server's** `mods` folder. Don't put it in players' game folders. Players don't need it.
3. Start the server once, then stop it. Nexus Ops creates its config file.

## 2. Where the config file lives

The file is always called `nexusops-server.toml`, but the folder depends on the loader:

| Loader | Config file |
| --- | --- |
| NeoForge 26.1.2 | `config/nexusops-server.toml` |
| NeoForge 1.21.1 | `config/nexusops-server.toml` |
| Fabric 1.21.1 | `config/nexusops-server.toml` |
| Fabric 1.20.1 | `config/nexusops-server.toml` |
| Forge 1.20.1 | `world/serverconfig/nexusops-server.toml` |

(`world` is the name of your world folder. If you renamed the world in `server.properties`, use that name.)

All five files have the same settings and the same defaults. Every setting is explained in the [config reference](config-reference.md).

### Loading your changes

- **NeoForge and Forge:** changes to the file are picked up by themselves while the server runs.
- **Fabric:** Nexus Ops re-reads the file when you run the Minecraft command `/reload` in the console or in game.

To push a fresh update to the Discord card right away, run `/nexusops reload`. It keeps the same card.

Nexus Ops also keeps a few small data files of its own (the saved card id, peaks, the audit log). You don't need to edit them.

## 3. Connect it to Discord: webhook or bot?

| | Webhook mode (default) | Bot mode |
| --- | --- | --- |
| Setup | One webhook link | A Discord bot, its token and a channel id |
| Status card | ✅ | ✅ |
| Alerts | ✅ | ✅ |
| Player card | ✅ (with its own webhook) | ✅ (with a channel id) |
| Live status in the bot's profile | ❌ | ✅ |
| Staff buttons on the card | ❌ | ✅ |
| Discord slash commands `/status` and `/lagscan` | ❌ | ✅ |

Start with webhook mode if you just want the card and alerts. Switch to bot mode when you want the staff buttons.

### Webhook mode in 3 steps

1. Make a webhook for your staff channel ([how](discord-setup.md#make-a-webhook)).
2. Paste its link into `webhookUrl` at the top of the config file. Keep `discord.mode = "webhook"`.
3. Save. The card appears within a minute (or run `/nexusops reload`).

### Bot mode in 4 steps

1. Make a Discord bot and invite it to your Discord server ([how](discord-setup.md#make-a-bot)).
2. In the config file, under `[discord]`, set:
   - `mode = "bot"`
   - `botToken = "…"` (the bot's token)
   - `channelId = "…"` (the channel for the staff card)
   - keep `presence = true`
3. Save (Fabric: run `/reload`).
4. To turn on the staff buttons, see [Staff buttons and commands](staff-buttons-and-commands.md).

## 4. Name your server on the card

Set `server_name` at the top of the file, for example `server_name = "My Survival Server"`. If it's empty, Nexus Ops uses the server's MOTD.

---

Next: [Discord setup](discord-setup.md) · [The cards](cards.md) · [Back to the docs home](../README.md)
