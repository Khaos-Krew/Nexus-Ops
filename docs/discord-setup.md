# Discord setup

Nexus Ops can post to Discord in two ways: with a **webhook** (simplest) or with a **bot** (needed for staff buttons). Pick one.

> **Keep these private.** A webhook link or a bot token lets anyone post as that webhook or bot. Only paste them into the config file on your server. Never share them in chat, screenshots or files. If one leaks, delete the webhook or reset the token in Discord and make a new one.

## Turn on Developer Mode (for copying ids)

Bot mode needs channel, role and server ids. To copy them:

1. In Discord, open **User Settings** → **Advanced** and turn on **Developer Mode**.
2. Right-click a channel, role, server or user and choose **Copy ID**.

## Make a webhook

1. In Discord, open the channel where the staff card should go (for example a staff-only channel).
2. Click the gear icon (**Edit Channel**) → **Integrations** → **Webhooks** → **New Webhook**.
3. Give it a name, like `Nexus Ops`, and click **Copy Webhook URL**.
4. Open `nexusops-server.toml` and paste the link at the top:

   ```toml
   webhookUrl = "PASTE-YOUR-WEBHOOK-LINK-HERE"
   ```

5. Save (Fabric: run `/reload`). The card appears within a minute.

Leave `webhookUrl = ""` to turn Discord off.

## Make a bot

### Step 1: Create the bot

1. Open the [Discord Developer Portal](https://discord.com/developers/applications) and sign in.
2. Click **New Application**, give it a name like `Nexus Ops`, and create it.
3. Open the **Bot** tab. Click **Reset Token** (or **View Token**) and copy the token. Discord shows it only once, so keep it somewhere safe.
4. You don't need to turn on any **Privileged Gateway Intents**. Leave them off.

### Step 2: Invite the bot

1. Open the **OAuth2** → **URL Generator** page.
2. Under **Scopes**, tick **bot** and **applications.commands**.
3. Under **Bot Permissions**, tick:
   - **View Channels**
   - **Send Messages**
   - **Embed Links**
   - **Attach Files** (for crash and freeze log attachments, and the player card pictures)
   - **Read Message History** (so Nexus Ops can find its old card again)
4. Copy the generated link at the bottom, open it in your browser, pick your Discord server and click **Authorize**.

### Step 3: Put it in the config

In `nexusops-server.toml`, under `[discord]`:

```toml
[discord]
	mode = "bot"
	botToken = "PASTE-YOUR-BOT-TOKEN-HERE"
	channelId = "PASTE-THE-CHANNEL-ID-HERE"
	presence = true
```

Save (Fabric: run `/reload`). The bot posts the staff card in that channel, and its profile shows live status like `Watching My Server • 3/20 • TPS 20`.

**Keep `presence = true`.** That connection is also how the bot receives button clicks and slash commands.

### Step 4 (optional): Staff buttons and slash commands

Both also need your Discord server id in `[slashCommands] guildId`, and a list of who counts as staff. See [Staff buttons and commands](staff-buttons-and-commands.md).

## Ping a role on alerts

Put a role id in `[discord] alertRoleId`. The role must be mentionable, or the bot must have permission to mention it. Leave it empty for no ping.

## Use more than one channel

- **Player card:** its own channel or webhook in `[publicCard]`. See [The cards](cards.md#the-player-card).
- **Join/leave feed:** `[players] feedChannelId` or `feedWebhookUrl`.
- **Alerts by seriousness:** `[alertRouting]`. See [Alerts, restarts and maintenance](alerts-restarts-maintenance.md#send-alerts-to-different-channels).
- **Staff action log:** `[audit] channelId`.

The bot needs the same permissions in every channel it posts to.

---

Next: [The cards](cards.md) · [Back to the docs home](../README.md)
