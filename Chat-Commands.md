# Command Reference Manual

Comprehensive documentation for **Chat**, **Game**, **Security**, **Teams**, and **Utility** categories.

---

## 1. Chat Commands

### Overview

| Command | Usage | Description | Min Level | Cooldown |
| :--- | :--- | :--- | :--- | :--- |
| **`gemini`** | `.gemini [prompt]` | Sends a prompt to the Gemini AI bot. | Level 1 | 3s |
| **`gemini_listen`** | `.gemini_listen [N]` | Sets Gemini to reply every N messages (`0` to disable). | Level 3 | 3s |
| **`pm`** | `.pm [player] [message]` | Sends a private whisper to a player. | Level 4 | 3s |
| **`say`** | `.say [message]` | Broadcasts an official message signed with your name. | Level 3 | 1s |
| **`sayanon`** | `.sayanon [message]` | Broadcasts an anonymous message. | Level 4 | 1s |
| **`teamchat`** | `.team [message]` | Sends a message visible only to your current team. | Level 0 | 5s |
| **`mute`** | `.mute [player] [minutes]` | Temporarily mutes a single player. | Level 3 | 1s |
| **`unmute`** | `.unmute [player]` | Unmutes a specific player. | Level 3 | 1s |
| **`muteall`** | `.muteall [minutes]` | Mutes all non-SuperAdmin players. | Level 3 | 1s |
| **`unmuteall`** | `.unmuteall` | Unmutes all non-SuperAdmin players. | Level 3 | 1s |

### AI Integration

#### `.gemini [prompt]`
* **Description:** Queries the `gemini-2.5-flash` model and posts the response directly in chat.
* **Minimum Admin Level:** 1
* **Cooldown:** 3 seconds
* **Notes:**
  * Only available if `GEMINI_API_KEY` is configured in environment variables.
  * Configured to output Turkish text constrained to Haxball text input lengths (~100 characters).

#### `.gemini_listen [N]`
* **Description:** Toggles Gemini's automatic response feature. Caches chat messages and generates a response every `N` messages.
* **Minimum Admin Level:** 3
* **Cooldown:** 3 seconds
* **Parameters:** `N` (Integer between `0` and `30`). Set to `0` to disable automatic listening.

### Communication & Messaging

#### `.pm [player] [message]`
* **Description:** Sends a private message (whisper) directly to a specific player.
* **Minimum Admin Level:** 4
* **Cooldown:** 3 seconds

#### `.say [message]`
* **Description:** Broadcasts an official room announcement formatted as `<Name>: <Message>`.
* **Minimum Admin Level:** 3
* **Cooldown:** 1 second

#### `.sayanon [message]`
* **Description:** Broadcasts an anonymous room announcement without displaying the sender's name.
* **Minimum Admin Level:** 4
* **Cooldown:** 1 second

#### `.teamchat [message]`
* **Description:** Sends a message that is only visible to members of your current team (Red, Blue, or Spectators).
* **Minimum Admin Level:** 0 (Available to all players)
* **Cooldown:** 5 seconds

### Moderation Tools

#### `.mute [player] [minutes]`
* **Description:** Restricts a player from sending chat messages for a specified duration in minutes.
* **Minimum Admin Level:** 3
* **Cooldown:** 1 second
* **Restrictions:** Cannot target yourself or players with SuperAdmin level or higher. Maximum duration is 30 minutes.

#### `.unmute [player]`
* **Description:** Removes the chat restriction from a previously muted player.
* **Minimum Admin Level:** 3
* **Cooldown:** 1 second

#### `.muteall [minutes]`
* **Description:** Silences chat for all regular players in the room for a specified duration (1–30 minutes).
* **Minimum Admin Level:** 3
* **Cooldown:** 1 second
* **Notes:** Players with `AdminLevel.SuperAdmin` or higher are exempt from global mutes.

#### `.unmuteall`
* **Description:** Restores chat privileges for all non-SuperAdmin players in the room.
* **Minimum Admin Level:** 3
* **Cooldown:** 1 second

---

## 2. Game Commands

### Overview

| Command | Usage | Description | Min Level | Cooldown |
| :--- | :--- | :--- | :--- | :--- |
| **`stop`** | `.stop` | Stops current game and schedules auto-start in 60s. | Level 1 | 3s |
| **`start`** | `.start` | Immediately starts the game and clears auto-start timers. | Level 1 | 3s |
| **`restart`** | `.restart` | Stops and restarts the game immediately. | Level 1 | 3s |
| **`pause`** | `.pause` | Toggles pause status (auto-unpauses in 30s when paused). | Level 1 | 3s |
| **`map`** | `.map` or `.map [name]` | Lists available stadiums or changes active stadium. | Level 2 | 3s |
| **`kits`** | `.kits`, `.kits [query]`, `.kits print` | Lists available team kits, updates active kit, or prints hex code details. | Level 2 | 3s |

### Game Flow Management

#### `.stop`
* **Description:** Stops the currently running match and sets a timer to start the game automatically after 60 seconds.
* **Minimum Admin Level:** 1
* **Cooldown:** 3 seconds

#### `.start`
* **Description:** Starts a match immediately and clears any pending automatic start timers.
* **Minimum Admin Level:** 1
* **Cooldown:** 3 seconds

#### `.restart`
* **Description:** Restarts the match by stopping it and immediately starting it back up after a short 500ms delay.
* **Minimum Admin Level:** 1
* **Cooldown:** 3 seconds

#### `.pause`
* **Description:** Toggles the game pause state. When pausing, an automatic unpause timer is scheduled for 30 seconds. Unpausing manually clears this timer.
* **Minimum Admin Level:** 1
* **Cooldown:** 3 seconds

### Environment & Customization

#### `.map [map]`
* **Description:** Displays available stadium maps or changes the map to the selected stadium name.
* **Minimum Admin Level:** 2
* **Cooldown:** 3 seconds
* **Usage Options:**
  * **No arguments:** Outputs the list of all available stadium names.
  * **`[map_name]`:** Loads the selected stadium map and starts the game automatically.

#### `.kits [id / name / print]`
* **Description:** Displays available team kits, changes room kit colors, or prints color codes.
* **Minimum Admin Level:** 2
* **Cooldown:** 3 seconds
* **Usage Options:**
  * **No arguments:** Sends a list of available kits with their IDs and names to the user.
  * **`[id]` / `[name]`:** Sets team colors by matching numeric ID or kit name substring.
  * **`random`:** Selects and applies a random team kit.
  * **`print`:** Displays the color data hex code breakdown for the currently selected kit via private messages.

---

## 3. Security Commands

### Overview

| Command | Usage | Description | Min Level | Cooldown |
| :--- | :--- | :--- | :--- | :--- |
| **`ban`** | `.ban [player] [duration] [reason]` | Bans a player for a specified duration (default 1h). | Level 2 | 3s |
| **`kick`** | `.kick [player] [reason]` | Kicks a player from the room. | Level 2 | 3s |
| **`showban`** | `.showban id/name/last [val]` | Displays active ban records by ID, name, or recency. | Level 2 | 3s |
| **`clearban`** | `.clearban [id / all]` | Removes a specific ban by ID or clears all bans. | Level 2 | 3s |
| **`blacklist`** | `.blacklist [exactname/partialname] [name]` | Adds auto-ban rules for player names. | Level 3 | 3s |
| **`unblacklist`** | `.unblacklist [exactname/partialname] [name]` | Removes name auto-ban rules. | Level 3 | 3s |
| **`admin`** | `.admin [password]` | Authenticates player as Admin/SuperAdmin/Dev via password. | Level 0 | 5s |
| **`promote`** | `.promote [player] [rank]` | Promotes a player's admin level. | Level 2 | 3s |
| **`demote`** | `.demote [player] [rank]` | Demotes a player's admin level. | Level 2 | 3s |
| **`toggleadmin`** | `.toggleadmin [player]` | Toggles native Haxball host admin icon/status. | Level 2 | 3s |
| **`calladmin`** | `.calladmin [reason]` | Alerts staff on Discord webhook (if enabled). | Level 0 | 20s |

### Punishments & Bans

#### `.ban [player] [duration] [reason]`
* **Description:** Kicks and registers a timed ban for a player.
* **Minimum Admin Level:** 2
* **Cooldown:** 3 seconds
* **Defaults:** Duration defaults to 1 hour if unspecified.
* **Restrictions:** Cannot ban yourself or SuperAdmin+ ranks (unless holding equal permissions).

#### `.kick [player] [reason]`
* **Description:** Kicks a player from the current session without adding a permanent/timed ban record.
* **Minimum Admin Level:** 2
* **Cooldown:** 3 seconds

#### `.showban [id | name | last] [val]`
* **Description:** Inspects registered ban entries.
* **Minimum Admin Level:** 2
* **Cooldown:** 3 seconds
* **Parameters:**
  * `id [number]`: Search for a specific ban entry by ID.
  * `name [text]`: Search for bans matching a name query.
  * `last [number]`: Displays recent N bans (Max 15, default 5).

#### `.clearban [id | all]`
* **Description:** Unbans a specific ban ID or clears all room bans.
* **Minimum Admin Level:** 2
* **Cooldown:** 3 seconds

### Blacklist Rules

#### `.blacklist [exactname | partialname] [name]`
* **Description:** Configures automated ban rules based on player names.
* **Minimum Admin Level:** 3
* **Cooldown:** 3 seconds
* **Options:**
  * `exactname`: Case-sensitive exact string match.
  * `partialname`: Case-insensitive substring match.

#### `.unblacklist [exactname | partialname] [name]`
* **Description:** Removes an existing rule from the automated ban blacklist.
* **Minimum Admin Level:** 3
* **Cooldown:** 3 seconds

### Privilege & Administration

#### `.admin [password]`
* **Description:** Grants admin permissions based on pre-configured security passwords.
* **Minimum Admin Level:** 0
* **Cooldown:** 5 seconds

#### `.promote [player] [rank]`
* **Description:** Increases a player's permission rank (`vip`, `admin`, `superadmin`, `dev`, or `+N`).
* **Minimum Admin Level:** 2
* **Cooldown:** 3 seconds

#### `.demote [player] [rank]`
* **Description:** Lowers a player's admin level or resets it to 0.
* **Minimum Admin Level:** 2
* **Cooldown:** 3 seconds

#### `.toggleadmin [player]`
* **Description:** Toggles the visible native Haxball admin status (green icon) for yourself or a targeted player.
* **Minimum Admin Level:** 2
* **Cooldown:** 3 seconds

#### `.calladmin [reason]`
* **Description:** Sends a ping alert with the given reason to the moderation team via a Discord webhook.
* **Minimum Admin Level:** 0
* **Cooldown:** 20 seconds
* **Notes:** Requires `DISCORD_CALLADMIN_URL` environment variable configuration.

---

## 4. Teams Commands

### Overview

| Command | Usage | Description | Min Level | Cooldown |
| :--- | :--- | :--- | :--- | :--- |
| **`afk`** | `.afk` or `.afk [player]` | Marks yourself or a target player as AFK. | Level 0 | 60s |
| **`back`** | `.back` or `.back [player]` | Removes AFK status for yourself or a target player. | Level 0 | 10s |
| **`mix`** | `.mix` | Shuffles players from both teams into spectators and rebalances. | Level 2 | 3s |
| **`remix`** | `.remix` | Stops match, shuffles teams, rebalances, and restarts. | Level 2 | 3s |
| **`red`** | `.red [player]` | Moves a specified player directly to the Red team. | Level 2 | 1s |
| **`blue`** | `.blue [player]` | Moves a specified player directly to the Blue team. | Level 2 | 1s |
| **`spec`** | `.spec [player]` | Moves a specified player to Spectators. | Level 2 | 1s |
| **`swap`** | `.swap [player1] [player2]` | Swaps team placements between two players. | Level 2 | 1s |
| **`balance`** | `.balance` | Triggers a team rebalance process. | Level 2 | 3s |

### AFK Status Management

#### `.afk [player]`
* **Description:** Sets the user's or target player's state to AFK, reorders spectators, schedules team rebalancing, and updates automatic AFK detection.
* **Minimum Admin Level:** 0
* **Cooldown:** 60 seconds
* **Notes:** Non-SuperAdmin users invoking `.afk` on themselves receive a mandatory 30-second cooldown on the `.back` command.

#### `.back [player]`
* **Description:** Removes AFK status for yourself or a target player, reorders spectator queues, and schedules team rebalancing.
* **Minimum Admin Level:** 0
* **Cooldown:** 10 seconds

### Team Shuffling & Balancing

#### `.mix`
* **Description:** Moves all active players on Red and Blue teams into spectators with randomized spectating timestamps, then triggers team rebalancing.
* **Minimum Admin Level:** 2
* **Cooldown:** 3 seconds

#### `.remix`
* **Description:** Stops the game, moves active players on both teams into spectators with randomized timestamps, schedules rebalancing, and automatically restarts the match (unless Captain Mode is enabled).
* **Minimum Admin Level:** 2
* **Cooldown:** 3 seconds

#### `.balance`
* **Description:** Manually schedules an automated team rebalance after a short 500ms delay.
* **Minimum Admin Level:** 2
* **Cooldown:** 3 seconds

### Player Assignments & Swaps

#### `.red [player]`
* **Description:** Directs a player to the Red team and schedules team rebalancing.
* **Minimum Admin Level:** 2
* **Cooldown:** 1 second

#### `.blue [player]`
* **Description:** Directs a player to the Blue team and schedules team rebalancing.
* **Minimum Admin Level:** 2
* **Cooldown:** 1 second

#### `.spec [player]`
* **Description:** Moves a player to spectators, updates their spectating start timestamp, and schedules team rebalancing.
* **Minimum Admin Level:** 2
* **Cooldown:** 1 second

#### `.swap [player1] [player2]`
* **Description:** Exchanging positions between two active players across opposite teams.
* **Minimum Admin Level:** 2
* **Cooldown:** 1 second
* **Restrictions:** Cannot swap a player with themselves, swap AFK players, or swap players already on the same team.

---

## 5. Utility Commands

### Overview

| Command | Usage | Description | Min Level | Cooldown |
| :--- | :--- | :--- | :--- | :--- |
| **`help`** | `.help` or `.help [command]` | Displays available commands by category or command info. | Level 0 | 5s |
| **`version`** | `.version` | Displays the current bot version. | Level 0 | 5s |
| **`bb`** | `.bb` | Kicks yourself with a farewell message. | Level 0 | 1s |
| **`discord`** | `.discord` | Shares the room's Discord invite URL (if configured). | Level 0 | 5s |
| **`elo`** | `.elo` or `.elo [player]` | Displays your or another player's current Elo rating. | Level 0 | 5s |
| **`eval`** | `.eval [code]` | Evaluates JS/TS expressions in room context. | Level 4 | 3s |
| **`fetch`** | `.fetch [target] [url]` | Re-fetches remote admins, stadiums, or kits. | Level 4 | 5s |
| **`get`** | `.get [varName]` | Displays value of system configurations/team lists. | Level 2 | 3s |
| **`set`** | `.set [varName] [val]` | Modifies room settings and configurations. | Level 3 | 3s |
| **`list`** | `.list admins / afks` | Lists all connected admins or AFK players. | Level 0 | 5s |
| **`top`** | `.top elo / winrate` | Displays leaderboards for Elo or Win Rate. | Level 0 | 5s |
| **`vip`** | `.vip [renk/golsevinci] [val]` | Customizes VIP chat color or goal celebration text. | Level 0 | 5s |
| **`setvip`** | `.setvip [player] [duration]` | Grants or revokes player VIP status. | SuperAdmin | 5s |

### Help & Room Info

#### `.help [command]`
* **Description:** Displays available commands accessible to your admin level grouped by category, or shows detail/usage instructions for a specific command.
* **Minimum Admin Level:** 0
* **Cooldown:** 5 seconds

#### `.version`
* **Description:** Outputs current bot runtime version defined in system environment.
* **Minimum Admin Level:** 0
* **Cooldown:** 5 seconds

#### `.bb`
* **Description:** Kicks yourself from the room with a farewell message (`Yine bekleriz! 👋`).
* **Minimum Admin Level:** 0
* **Cooldown:** 1 second

#### `.discord`
* **Description:** Broadcasts the Discord server invite link to the room chat.
* **Minimum Admin Level:** 0
* **Cooldown:** 5 seconds
* **Notes:** Only registered if `DISCORD_INVITE_URL` environment variable exists.

### Stats & Leaderboards

#### `.elo [player]`
* **Description:** Displays current Elo score for yourself or a target player.
* **Minimum Admin Level:** 0
* **Cooldown:** 5 seconds

#### `.top [elo | winrate]`
* **Description:** Fetches and broadcasts top 6 leaderboard standings for specified stat criteria (`elo` or `winrate`).
* **Minimum Admin Level:** 0
* **Cooldown:** 5 seconds

#### `.list [admins | afks]`
* **Description:** Lists connected active room staff along with admin levels, or lists all players currently flagged as AFK.
* **Minimum Admin Level:** 0
* **Cooldown:** 5 seconds

### System Configuration & Dev Tools

#### `.get [varName]`
* **Description:** Queries internal variable state.
* **Minimum Admin Level:** 2
* **Cooldown:** 3 seconds
* **Supported Variables:** `captainmode` (`cm`), `allcaptainmode` (`acm`), `autobalance`, `forceequalteams` (`et`), `password`, `captcha`, `blocknewtab`, `team [red/blue/spec/afk]`, `teams` (`tc`), `autopassword`, `afkdetector`, `automap` (`am`).

#### `.set [varName] [value]`
* **Description:** Updates internal variable settings.
* **Minimum Admin Level:** 3
* **Cooldown:** 3 seconds
* **Supported Options:**
  * **`captainmode` (`cm`)**: Toggles captain mode (`true`/`false`).
  * **`allcaptainmode` (`acm`)**: Toggles whole team captain mode (`true`/`false`).
  * **`autobalance`**: Toggles team auto balancing (`true`/`false`).
  * **`forceequalteams` (`et`)**: Enforces strictly equal team size matching (`true`/`false`).
  * **`password`**: Sets room password or clears it (`false`).
  * **`captcha`**: Enables/disables reCAPTCHA verification.
  * **`blocknewtab`**: Toggles multi-tab blocking.
  * **`teams` (`tc`)**: Updates team capacity ratios (e.g. `3v3`).
  * **`autopassword`**: Sets player count capacity threshold for auto password enforcement.
  * **`afkdetector`**: Enables/disables active AFK detection tracking.
  * **`automap` (`am`)**: Enables/disables auto stadium map selection.

#### `.fetch [target] [url]`
* **Description:** Re-fetches data resources (`admins`, `stadiums`, `maps`, `kits`) from a specified or saved external URL.
* **Minimum Admin Level:** 4
* **Cooldown:** 5 seconds

#### `.eval [code]`
* **Description:** Evaluates JavaScript code expressions with room and manager context scope directly.
* **Minimum Admin Level:** 4
* **Cooldown:** 3 seconds

### VIP System

#### `.vip [renk | golsevinci] [value]`
* **Description:** VIP configuration command. Customizes custom chat text color or registers goal celebration messages (up to 5 saved slots).
* **Minimum Admin Level:** 0 (Requires active VIP status)
* **Cooldown:** 5 seconds

#### `.setvip [player] [duration]`
* **Description:** Grants or revokes VIP privileges for a player for a specified duration (e.g. `1d`, `30m`). Setting an expired duration removes VIP status.
* **Minimum Admin Level:** SuperAdmin
* **Cooldown:** 5 seconds


## Notes
* Command prefix is `.` but `!` works too
* For commands that take `[player]` as argument, you can type part of their name (case-insensitive) or their `#id`. For example if a player is named `HaRrY` with id `132`, you can type `.avatar rry default` or `.avatar #132 default`
* Some commands like `.mute`, `.blacklist` etc are only available for admin level 3. If you want to authorize someone with access to all commands, type `.promote [player] superadmin`
* Almost any command that takes arguments use spaces as separator, so do NOT have spaces in your admin passwords, etc. If a player name has multiple words, use one of the words to refer to them.
* You can also use `.help` and `.help [commandName]` chat commands in game