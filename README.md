# DBank

DBank is a banking plugin for Paper servers. It gives players a wallet, a personal bank account, and a PIN-protected item vault. Server owners can customize the banking menu, control the economy, and optionally connect their server to Discord.

## Features

- Configurable banking menus with preset and custom deposits and withdrawals.
- Player transfers, recent transactions, interest payouts, and a top-ten bank leaderboard.
- Five configurable bank levels with upgrade prices and balance limits.
- A 27-slot personal item vault and read-only staff inspection.
- Optional wallet fees on death, Discord staff alerts, and private Discord balance and history commands.
- Vault economy integration, LuckPerms-compatible permissions, and PlaceholderAPI placeholders.

## Requirements and installation

- **Server** — Paper 1.21.x, tested on Paper 1.21.11 with Java 21.
- **Required** — Vault for wallet integration with economy-aware plugins.
- **Optional** — LuckPerms for managing permissions and PlaceholderAPI for displaying balances in other plugins.

1. Download `DBank-1.0.16.jar` from **Releases** → **Assets** and install Vault if needed.
2. Stop the server and put the JAR in `plugins/`. When upgrading, back up `plugins/DBank/` and remove the previous DBank JAR.
3. Start the server, then run `/bank` in Minecraft. Edit `plugins/DBank/config.yml` to customize the setup.

Keep your existing `config.yml` when upgrading. DBank adds missing settings at startup and on `/dbank reload` while preserving custom values.

On first startup with this version, DBank imports any existing balances from `config.yml` and any history from `history.yml` into `bank.db`. The import is transactional and runs once. Keep the old files for your backup. After the upgrade, back up the whole `plugins/DBank/` folder while Paper is stopped. Restoring only the old YAML files would omit transactions completed after the upgrade.

## Commands

| Command | Purpose |
| --- | --- |
| `/bank` | Open the bank menu and recent transaction history |
| `/bank level`, `/bank upgrade` | Open the bank levels menu or buy the next level from your wallet |
| `/balance` | Show wallet and bank balances |
| `/banktop` | Show up to ten players with the highest positive bank balances |
| `/deposit <amount>`, `/withdraw <amount>` | Move funds between wallet and bank |
| `/banktransfer <online-player> <amount>` | Transfer funds between bank accounts |
| `/bankadmin <balance|add|remove|set> <player> [amount]` | Inspect or change bank balances with `dbank.admin` |
| `/dbank reload` | Reload settings with `dbank.reload` |
| `/dbank discord test` | Check staff webhook delivery with `dbank.reload` |
| `/banklink <code or unlink>` | Enter a six-digit Discord code or remove an existing link |
| `/bankvault` or `/vault` | Open your personal item vault after entering your PIN |
| `/vaultinspect <player or UUID>` | Inspect a player's item vault with `dbank.vault.inspect` |

Operators receive the admin and reload permissions by default. Vault exposes wallet balances. When PlaceholderAPI is installed, DBank exposes `%dbank_wallet%`, `%dbank_bank%`, `%dbank_total%`, `%dbank_name%`, and `%dbank_currency%`.

## LuckPerms and PlaceholderAPI

DBank uses Bukkit permission nodes, so LuckPerms can grant or deny access by user or group. The player permissions default to allowed. The admin and reload permissions default to operators.

| Permission | Controls |
| --- | --- |
| `dbank.bank` | Open and use the bank menu |
| `dbank.balance` | Run `/balance` |
| `dbank.banktop` | Run `/banktop` |
| `dbank.deposit`, `dbank.withdraw` | Use the corresponding command or bank menu action |
| `dbank.transfer` | Run `/banktransfer` |
| `dbank.history` | Open transaction history from the bank menu |
| `dbank.link` | Run `/banklink` |
| `dbank.upgrade` | Buy a bank level upgrade |
| `dbank.vault` | Use your own item vault |
| `dbank.vault.inspect` | Inspect any player's item vault (operators by default) |
| `dbank.admin`, `dbank.reload` | Manage bank balances or reload configuration and test Discord alerts (operators by default) |

For example, `/lp group default permission set dbank.transfer false` disables transfers for players in the default group when no higher-priority permission overrides it.

```text
/lp group default permission set dbank.vault false
/lp group vip permission set dbank.vault true
/lp group admin permission set dbank.vault.inspect true
```

Use your own group names if they differ from `vip` and `admin`.

PlaceholderAPI discovers the DBank expansion automatically. Use `%dbank_wallet%`, `%dbank_bank%`, or `%dbank_total%` for player balances, and `%dbank_name%` or `%dbank_currency%` for server settings. Viewing a balance placeholder is read-only. A player without an account sees the configured starting balances.

## Item vault

Run `/vault` (or `/bankvault`), then type four digits in chat when prompted. The first entry sets your PIN. Later entries unlock the vault. DBank cancels the PIN message so it does not appear in public chat. In the vault, left-click a stack in your inventory to store it. Left-click a stored stack to withdraw it into a free inventory slot. Closing the menu locks it. Five incorrect PIN attempts trigger a five-minute lockout. The vault has 27 slots. LuckPerms can grant or deny access with `dbank.vault`, which defaults to allowed.

Staff with `dbank.vault.inspect` can use `/vaultinspect <player|uuid>` to view a read-only snapshot. The console lists stacks and their slots. DBank logs who inspected each vault. Offline inspection requires a Paper version with access to offline player data. Otherwise the target must be online.

Vault items are saved with the player's world data. Include player data in your server backups.

## Bank levels

Accounts start at level 1, including accounts migrated from earlier releases. Click **Bank Upgrades** in `/bank`, or run `/bank level`, to compare all five tiers and buy the next level. On layouts without a separate upgrades button, open **Account & Upgrades**. Each offer shows the new capacity and the amount charged to the wallet. `/bank upgrade` is also available from chat. The `dbank.upgrade` permission defaults to allowed.

| Level | Default capacity | Price to reach it |
| --- | ---: | ---: |
| 1 | 10,000 | Free |
| 2 | 50,000 | 2,000 |
| 3 | 250,000 | 10,000 |
| 4 | 1,000,000 | 50,000 |
| 5 | 10,000,000 | 250,000 |

Edit the values under `bank-levels.levels` in `plugins/DBank/config.yml` and use `/dbank reload` to apply them. Capacities must increase at every level, and level 1 must cover `starting-bank`. Each payment into the bank must fit within its capacity. Interest stops at capacity. Existing funds remain available for withdrawal if a balance already exceeds its limit. Set `bank-levels.enabled: false` to disable the level system.

## Wallet fees on death

Set `death-penalty.enabled: true` in `plugins/DBank/config.yml` and use `/dbank reload`. Choose `mode: percentage` to charge a share of the wallet, or `mode: fixed` to charge up to the configured `fixed-amount`. Percentage fees are rounded to the nearest cent. Bank savings stay intact, and each charged fee appears in transaction history when history is enabled.

## Bank menu layout

In `plugins/DBank/config.yml`, set the rows, filler, button slots, and item materials under `menus`. Slots start at **0** in the top-left and advance left to right. A three-row menu uses slots **0–26**. For example, this moves the history button and changes its icon:

```yaml
menus:
  bank:
    buttons:
      history: {slot: 18, item: WRITABLE_BOOK}
```

The [default configuration](src/main/resources/config.yml) lists all available controls, including tier, purchase, and back items under `menus.levels`. Missing entries use the defaults, so existing servers can start with a partial `menus` section. Set a menu's filler to `AIR` to leave unused slots empty. When editing the history menu, list the slots for recent entries in display order and keep the back button separate. Run `/dbank reload` and reopen the menu. Invalid layouts leave the active layout in place.

The default bank layout has four rows, an outline set by `menus.bank.frame`, and a dedicated **Bank Upgrades** button. Existing stock layouts adopt the new design automatically. Existing custom layouts keep their slots and icons. To add the separate upgrades button to a custom layout, set `menus.bank.buttons.upgrades.enabled: true` and choose an unused slot.

## Discord staff alerts

Create a webhook in a private staff channel, set `discord.enabled: true` in `plugins/DBank/config.yml`, and supply the URL through `DBANK_DISCORD_WEBHOOK_URL` or `discord.webhook-url`. Save the file, then run `/dbank reload` and `/dbank discord test`. Staff alerts cover admin bank changes, transfers at or above the configured threshold, and interest payouts.

New Discord embeds use the configured `bank-name` after `/dbank reload`. Staff webhooks also use that name as the message sender when Discord permits it. The bot automatically syncs its nickname in the configured Discord server if it has Discord's Change Nickname permission.

## Private Discord balance and history

1. Create a dedicated [Discord application](https://discord.com/developers/applications). Install it in your Discord server with the `bot` and `applications.commands` scopes. Leave the app's **Interactions Endpoint URL** empty so Discord sends commands through the Gateway connection.
2. Put the Discord server ID in `discord-player.guild-id` as a quoted string, and set `discord-player.enabled: true` in `plugins/DBank/config.yml`.
3. Set `DBANK_DISCORD_BOT_TOKEN` in the environment that launches Paper. If your host cannot set environment variables, enter the token in `discord-player.bot-token` in the server's `plugins/DBank/config.yml`. The environment variable takes precedence. Restart Paper and check that the console reports that the private Discord commands registered. Keep your configuration private if it contains a token or webhook URL.
4. A player runs `/dbank link` in Discord, then enters the private six-digit code in Minecraft with `/banklink <code>`. Each code can be used once and expires after five minutes. Discord replies privately to `/dbank balance` and `/dbank history`. Players can remove the link with `/banklink unlink` in Minecraft.

Use this feature on a server that authenticates Minecraft UUIDs, such as an online-mode server or a correctly configured authenticated proxy. Use a separate Discord app for each server installation. Existing DBank links carry over from the earlier HTTP integration.

## Storage and performance

SQLite saves account changes and their in-game history together. Balances are stored as integer cents and cached for reads. Each write updates the affected accounts, and an interest cycle commits its payouts as one batch. DBank waits for the local commit before reporting success. Discord traffic runs off the Minecraft thread.

Run `mvn verify` with Java 21 to build the release. Distribute `target/DBank-1.0.16.jar`.
