# Notes
- Command prefix is `.` but `!` works too
- For commands that take `<player>` as argument, you can type part of their name (case-insensitive) or their `#id`. For example if a player is named `HaRrY` with id `132`, you can type `.avatar rry default` or `.avatar #132 default`
- Some commands like `.mute`, `.blacklist` etc are only available for admin level 2. If you want to authorize someone with access to all commands, type `.admin <player> 2`

# Commands
## `.help (<cmd>)`

`.help` Shows you all available commands

`.help <cmd>` Shows you detailed help about a command. Example: `.help avatar`

## `.admin <pass> (hidden)`

`.admin aDmInPw#*123` Gives you admin rights

`.admin aDmInPw#*123 hidden` Makes you a "hidden" admin. No yellow name but you can still use chat commands.

## `.admin <player> <level> (hidden)`

Gives another player admin rights, only if you are already an admin

## `.say <text>`

Writes text as a bot announcement, in color

## `.m <msg>`

Shorthand to send a stored message. Useful if you want to send a message repetitively (to each new comer, etc)

`.m Press X to brake` Saves a new message

`.m` Sends the stored message

## `.mute <player>/all <minutes>`
`.mute rry 2` Mutes Harry for two minutes

`.mute #123 0` Unmutes player with id 123

`.mute all 2` Mutes everyone (except admins) for two minutes

## `.team <player>/all <team>`
Assigns a player to a team. Whenever the teams are shuffled, assigned players are guaranteed to remain in their preferred team.

- `<team>` value:
  - `0` or `none`: (default) removes team preferences
  - `1` or `red`: assigns player to red team
  - `2` or `blue`: assigns player to blue team
  - `-1` or `-r` etc: moves the player but does not save the preference

## `.afk (<player>)`

Toggles the AFK status of a player

## `.blacklist`

`.blacklist recent` Shows a list of recently left players with their connection strings

`.blacklist ip 3137362E3731222E35352E323039` Saves this conn string and automatically bans them if they join again, even if they change their nickname

`.blacklist name BadBoy` Bans any player who joins with this exact name

`.blacklist clear` Clears the name and IP blacklists

## `.kick <player> (<reason>)`
Kicks a player

## `.ban <player> (<reason>)`
Kicks a player and bans them from rejoining

## `.game <action>`
`.game restart` Restarts the game

`.game mix` Mixes the teams

`.game remix` Mixes the teams and restarts the game

## `poplimit <value>`
Sets a limit for the number of players in the room. When the limit is full, room is protected with a random password. Set value to zero to turn this off

## `statsmod on/off`
Toggles the logging and announcement of goals, assists, wins etc.

## `stats (<player>)`
Shows the current stats of player

## `top <category>`
Shows the top three players for a given score type. 
Category can be one of the following: `attackers`, `defenders`, `goals`, `assists`, `saves`

## `mode <value>`
Changes the auto balancing mode. Default value is 4.

- value:
  - `-1` or `manual`: turns off auto balancing, you control teams manually
  - `0` or `ffa`: adds everyone to the game as soon as they join
  - `1` or `1v1`: sets the game one vs. one, adds spectators to the defeated team when the game ends
  - `2` for `2v2`, `3` for `3v3` etc.

If value is greater than zero, the game will be in "winner stays" mode.

## `.setpw <value>`
`.setpw 123` Sets a custom password

`.setpw random` Sets a random password

`.setpw null` Clears the password

## `.avatar <player>/all <value>`
`.avatar rry 42` Sets Harry's avatar to 42

`.avatar rry default` Sets Harry's avatar to a default emoji (🎃), useful against annoying avatar macros.

`.avatar all clear` Clears everyone's custom avatars

## `.maps`
Shows you a list of available stadiums

## `.load <stadium>`
Loads a custom stadium