# Notes
- Command prefix is `.` but `!` works too
- For commands that take `<player>` as argument, you can type part of their name (case-insensitive) or their `#id`. For example if a player is named `HaRrY` with id `132`, you can type `.avatar rry default` or `.avatar #132 default`
- Some commands like `.mute`, `.blacklist` etc are only available for admin level 3. If you want to authorize someone with access to all commands, type `.setadminlevel <player> 3`
- This wiki is up-to-date for v6.0.5, will update for v6.2.0 soon.. Please type !help in game to see up-to-date descriptions.

# Commands
## `.help (<cmd>)`

`.help` Shows you all available commands

`.help <cmd>` Shows you detailed help about a command. Example: `.help avatar`

## `.admin <pass> (hidden)`

`.admin aDmInPw#*123` Gives you admin rights

`.admin aDmInPw#*123 hidden` Makes you a "hidden" admin. No yellow name but you can still use chat commands.

## `.setadminlevel <player> <level> (hidden)`

Gives another player admin rights. You cannot promote/demote someone higher than your level. Also admin level 4 (room owner) cannot be promoted, they need to know the password. Alias: `sal`

## `.say <text>`

Writes text as a bot announcement, in color

## `.motd <msg>`

Shorthand to set / send a stored welcome message. Welcome message is sent once to every player who joins the room.

`.motd Press X to brake` Saves a new message

`.motd` Sends the stored message

`.motd clear` Clears the message

## `.mute <player>/all <minutes>`
`.mute rry 2` Mutes Harry for two minutes

`.mute #123 0` Unmutes player with id 123

## `.muteall <minutes>`
Mutes / unmutes everyone (except admins)

## `.afk (<player>)`

Toggles the AFK status of a player

## `.blacklist <key> <value>`

`.blacklist conn3137362E3731222E35352E323039` Saves this conn string and automatically bans them if they join again, even if they change their nickname

`.blacklist name BadBoy` Bans any player who joins with this exact name

`.blacklist namepart BadB` Bans any player who has the query in their nickname

`.blacklist auth SvfGuAyLb-uQ_gIQNWVufma-VbpyiNdwFjEztnNY_tg` Bans this auth key

`.blacklist clear` Clears the name and IP blacklists

## `.kick <player> (<reason>)`
Kicks a player

## `.ban <player> (<reason>)`
Bans a player

## `.clearban <id>`
Clears a recent ban. To see recent bans, type `.security recentbans`

`.clearban all`: Clears all bans

## `.security`
Allows to take certain security actions, needs admin level 3+. Alias: `sec`

`.security recentbans`: shows recently banned players

`.security captcha [on/off]`: turns on or off captcha when joining room

`.security password [value/random/null]`: sets or clears the room password

## `gamemode <mode>`
Changes the auto balancing mode. Alias: `gm`

`.gamemode manual`: turns off automatic balancing

`.gamemode 4v4 ws`: sets 4v4 and "winner stays" mode

`.gamemode 3v3`: sets 3v3 and automatically mixes all teams after a match

## `.avatar <player>/all <value>`
`.avatar rry 42` Sets Harry's avatar to 42

`.avatar rry default` Sets Harry's avatar to a default emoji (🎃), useful against annoying avatar macros.

`.avatar all clear` Clears everyone's custom avatars

## `.maps`
Shows you a list of available stadiums

`.maps fetch [url]` reads stadium data from a new JSON file (admin level 4 only)

## `.load <stadium>`
Loads a custom stadium (if it exists in `.maps` menu)

## `.kits`

Edits team kits

`.kits 0/1/2` sets kits 0/1/2 etc.

`.kits shuffle on/off` toggles automatic kit color shuffling after each game