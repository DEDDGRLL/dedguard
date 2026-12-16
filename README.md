<div align="center">

#  DEDGUARD

**A self-hosted Discord moderation and anti-nuke bot.**

Blacklist · Whitelist · Audit-log anti-nuke · Unified case log · Server backups · Activity logging

![Python](https://img.shields.io/badge/python-3.10%2B-3776AB?logo=python&logoColor=white)
![discord.py](https://img.shields.io/badge/discord.py-2.4%2B-5865F2?logo=discord&logoColor=white)
![SQLite](https://img.shields.io/badge/database-SQLite-003B57?logo=sqlite&logoColor=white)
![Slash commands](https://img.shields.io/badge/commands-slash-5865F2)

</div>

---

## Contents

- [Features](#-features)
- [Quick start](#-quick-start)
- [Configuration](#%EF%B8%8F-configuration)
- [Permissions](#-permissions)
- [Commands](#-commands)
- [How anti-nuke works](#-how-anti-nuke-works)
- [Backups](#-backups)
- [Project structure](#-project-structure)
- [FAQ & troubleshooting](#-faq--troubleshooting)

---

##  Features

| | |
|---|---|
|  **Anti-nuke** | Watches the audit log in real time and punishes anyone who mass-deletes channels or roles, mass-bans or kicks, spams webhooks, or mass-edits roles. |
|  **Quarantine** | Strips an attacker down to one no-permissions role instead of banning outright, saving their old roles so you can restore them after review. |
|  **Blacklist** | Bans a user ID on sight, including if they ever rejoin. |
|  **Whitelist** | Exempts trusted admins, co-owners and utility bots from the blacklist and from anti-nuke. |
|  **Moderation** | `/purge`, `/mute` (native timeout), `/unmute`, `/warn`, `/warnings`, `/clearwarnings`, `/ban`. |
|  **Unified case log** | Every action gets a numbered case per server. You can view, search, correct and delete cases. |
|  **Server backups** | Snapshots roles, categories, channels and permission overwrites. Restores are additive and never delete anything. You can also schedule automatic backups. |
|  **Activity logging** | Joins, leaves, bans, unbans and deleted messages go to a channel you choose. |
|  **Two permission tiers** | Administrators get everything. An optional Moderator role gets the day-to-day commands only. |
|  **Multi-server** | All settings, lists and cases are kept separate for each server. |
|  **Zero database setup** | SQLite tables are created automatically on first run and upgrade themselves in place. |

---

##  Quick start

### 1. Create the bot application

1. Go to the [Discord Developer Portal](https://discord.com/developers/applications) → **New Application**.
2. Open the **Bot** tab → **Reset Token** and copy the token somewhere safe.
3. On the same tab, under **Privileged Gateway Intents**, turn on:
   - **Server Members Intent**: needed for join/leave events and blacklist auto-ban.
   - **Message Content Intent**: needed for deleted-message logs to show what was said.

### 2. Invite it to your server

In **OAuth2 → URL Generator**:

- **Scopes:** `bot`, `applications.commands`
- **Bot permissions:** `Ban Members`, `Kick Members`, `Moderate Members`, `Manage Messages`, `Manage Roles`, `Manage Channels`, `View Audit Log`, `View Channel`, `Send Messages`

Open the generated URL and add the bot.

> [!IMPORTANT]
> Drag the bot's role **near the top** of your role list. Discord only lets a bot manage members and roles *below* its own highest role. If the bot sits too low, quarantine, kicks and bans will silently fail.

### 3. Install

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
pip install -r requirements.txt
```

### 4. Configure

Create a `.env` file in the project root (see [Configuration](#%EF%B8%8F-configuration)):

```env
DISCORD_TOKEN=your-bot-token-here
```

### 5. Run

```bash
python bot.py
```

On first launch the bot creates `nukeguard.db`, syncs its slash commands and prints which intents it was granted.

### 6. First-time setup in Discord

```
/settings logchannel channel:#mod-logs
/settings modrole role:@Moderators        (optional)
/whitelist add user_id:<trusted admin or bot ID>
/backup create
/settings show
```

---

##  Configuration

All configuration is through environment variables, loaded from `.env`:

| Variable | Required | Default | Description |
|---|:---:|---|---|
| `DISCORD_TOKEN` | ✅ | | Your bot token from the Developer Portal. |

---

##  Permissions

Access is checked in one place (a custom command tree in `bot.py`), so individual cogs don't carry their own permission checks.

| Tier | Who | Can use |
|---|---|---|
| **Administrator** | Anyone with the Discord *Administrator* permission | Every command |
| **Moderator** | Members with the role set by `/settings modrole` | Moderation, blacklist, and viewing the case log |
| **Everyone else** | | Nothing |

Until you run `/settings modrole`, the bot is **Administrator-only**.

Security-sensitive commands (`/antinuke`, `/whitelist`, `/settings`, `/backup`, `/modlog editreason`, `/modlog delete`) are always Administrator-only.

---

##  Commands

**Legend:** 🟢 Moderator or Administrator · 🔴 Administrator only

###  Moderation

| Command | Tier | Description |
|---|:---:|---|
| `/purge amount:<1-100>` | 🟢 | Bulk-delete recent messages in the current channel |
| `/mute user duration reason` | 🟢 | Timeout a member, e.g. `30s`, `10m`, `2h`, `1d` (max 28 days) |
| `/unmute user` | 🟢 | Remove an active timeout |
| `/warn user reason` | 🟢 | Log a warning (also DMs the member if their DMs are open) |
| `/warnings user` | 🟢 | View a member's warning history |
| `/clearwarnings user` | 🟢 | Wipe a member's warnings |
| `/ban user reason` | 🟢 | Ban a member |

###  Blacklist

| Command | Tier | Description |
|---|:---:|---|
| `/blacklist add user_id reason` | 🟢 | Ban now if present, and again whenever they rejoin |
| `/blacklist remove user_id` | 🟢 | Remove from the blacklist |
| `/blacklist list` | 🟢 | Show the blacklist |

###  Whitelist

Whitelisted users are exempt from blacklist auto-ban **and** anti-nuke punishment.

| Command | Tier | Description |
|---|:---:|---|
| `/whitelist add user_id` | 🔴 | Whitelist a user |
| `/whitelist remove user_id` | 🔴 | Remove from the whitelist |
| `/whitelist list` | 🔴 | Show the whitelist |

###  Anti-nuke

| Command | Tier | Description |
|---|:---:|---|
| `/antinuke enable` / `disable` | 🔴 | Turn protection on or off (on by default) |
| `/antinuke threshold actions seconds` | 🔴 | Trigger point (default **3 actions in 10 seconds**) |
| `/antinuke punishment action` | 🔴 | `quarantine` (default), `kick` or `ban` |
| `/antinuke status` | 🔴 | Show current config |
| `/antinuke restore user_id` | 🔴 | Give a quarantined user their original roles back |

###  Case log

| Command | Tier | Description |
|---|:---:|---|
| `/modlog case number` | 🟢 | View one case in full |
| `/modlog user user` | 🟢 | Every case involving a member |
| `/modlog recent limit` | 🟢 | Latest cases server-wide (default 15, max 25) |
| `/modlog editreason number reason` | 🔴 | Correct a case's reason |
| `/modlog delete number` | 🔴 | Remove a case logged in error |

Every warn, mute, unmute, ban, purge, blacklist change, anti-nuke punishment and backup is logged as a case. Moderation commands reply with the case number.

###  Backup

| Command | Tier | Description |
|---|:---:|---|
| `/backup create` | 🔴 | Snapshot the server structure now |
| `/backup list` | 🔴 | List saved snapshots |
| `/backup restore backup_id` | 🔴 | Recreate anything missing from a snapshot |
| `/backup delete backup_id` | 🔴 | Delete a snapshot |
| `/backup auto state interval_hours` | 🔴 | Schedule automatic snapshots (default every 24h) |

###  Settings

| Command | Tier | Description |
|---|:---:|---|
| `/settings logchannel channel` | 🔴 | Where logs and alerts are posted |
| `/settings quarantinerole role` | 🔴 | Use your own quarantine role instead of the auto-created one |
| `/settings modrole [role]` | 🔴 | Set the Moderator role (leave out `role` to clear it) |
| `/settings autoban state` | 🔴 | Toggle blacklist auto-ban on join |
| `/settings show` | 🔴 | View all settings at once |

###  Automatic logging

No commands needed. Once a log channel is set, the bot posts:

- 📥 Member joins / 📤 leaves
- 🔨 Bans / ♻️ unbans
- 🗑️ Deleted messages, with their content when it's cached
- Every numbered case (moderation, blacklist, anti-nuke, backups)

---

## How anti-nuke works

The bot listens to `on_audit_log_entry_create` and tracks these actions **for each user and each action type**:

- Channel deletions
- Channel creations
- Role deletions
- Kicks
- Bans
- Webhook creations
- Webhook edits
- Member role grants/revokes

If one user performs the **same type** of action `threshold` times within `window` seconds, they are punished straight away.

**Never punished:**
- The server owner
- The bot itself
- Whitelisted users

**Quarantine** (the default punishment):
1. Uses the role set by `/settings quarantinerole`. If none is set, it uses or creates a role called `Quarantined` and denies it access to every channel.
2. Saves the member's current roles to the database.
3. Replaces all of their roles with the quarantine role.
4. Logs the punishment as a case.

When you've reviewed what happened, `/antinuke restore user_id:<id>` gives the member their roles back.

> [!NOTE]
> Anti-nuke needs **View Audit Log**. Without it, Discord never sends audit log events to the bot and anti-nuke does nothing.

---

## Backups

Backups save your server's **structure**:

- Roles
- Categories
- Channels
- Permission overwrites

They do **not** include messages. Discord doesn't let anyone, bots included, recreate message history.

Restores are **additive and non-destructive**:
- Anything missing is recreated (matched by name).
- Existing roles and channels are updated to match the snapshot.
- Nothing that isn't in the backup is ever deleted.

The 10 most recent backups are kept for each server; older ones are pruned automatically. The auto-backup scheduler checks every hour and takes a snapshot when your chosen interval has passed.

---

## Project structure

```
.
├── bot.py               # Entry point: intents, permission gate, case logging, presence
├── database.py          # All SQLite logic; tables auto-created and auto-migrated
├── requirements.txt
├── .env                 # Your token (not committed)
├── nukeguard.db         # Created on first run (not committed)
└── cogs/
    ├── antinuke.py        # Audit-log monitoring, thresholds, quarantine
    ├── backup.py          # Structure snapshots, restore, auto-backup loop
    ├── blacklist.py       # Blacklist commands + auto-ban on join
    ├── logging_module.py  # Join/leave/ban/delete logging
    ├── moderation.py      # purge, mute, unmute, warn, warnings, clearwarnings, ban
    ├── modlog.py          # Unified case log viewer/editor
    ├── settings.py        # Per-server configuration
    └── whitelist.py       # Exemptions from blacklist and anti-nuke
```

### Adding a new cog

1. Create `cogs/yourcog.py` with an `async def setup(bot)` function.
2. Add `"cogs.yourcog"` to `EXTENSIONS` in `bot.py`.
3. Use `bot.db` for storage and `await bot.log_case(...)` to record actions.
4. If moderators should be able to use the new command, add its name to `MOD_ALLOWED_COMMANDS` in `bot.py`.

---

##  FAQ & troubleshooting

<details>
<summary><b>Slash commands don't show up</b></summary>

Commands are synced globally when the bot starts. Discord can take a while to show new global commands. Make sure the invite included the `applications.commands` scope, then restart Discord (Ctrl+R).
</details>

<details>
<summary><b>Deleted-message logs show no text</b></summary>

Turn on **Message Content Intent** in the Developer Portal and restart the bot. The console prints a warning on startup if this intent is missing. Only messages the bot saw while it was running (cached) can be shown.
</details>

<details>
<summary><b>Quarantine, kick or ban isn't working</b></summary>

The bot's role must be **above** the target's highest role, and the bot needs `Manage Roles`, `Kick Members` and `Ban Members`. Discord also never lets a bot act on the server owner.
</details>

<details>
<summary><b>How do I find a user ID?</b></summary>

Turn on **Developer Mode** (User Settings → Advanced), then right-click a user → **Copy User ID**.
</details>

<details>
<summary><b>Can I run one instance across several servers?</b></summary>

Yes. Settings, blacklist, whitelist, cases and backups are all stored separately for each server.
</details>

---

##  Requirements

- Python 3.10+
- [`discord.py`](https://github.com/Rapptz/discord.py) ≥ 2.4.0
- [`python-dotenv`](https://github.com/theskumar/python-dotenv) ≥ 1.0.0
- [`aiosqlite`](https://github.com/omnilib/aiosqlite) ≥ 0.20.0
