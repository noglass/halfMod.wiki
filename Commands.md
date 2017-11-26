All commands that begin with `hm_` can be run from chat by replacing the `hm_` with a `!`.

For example, to run the command `hm_info player` in chat, type: `!info player`.

# Internal halfMod Commands

Command | Flag | Description
:--- | :---: | :---:
`hm` | null | Various plugin handling commands. Can only be run from the halfMod console or through `hm_rcon`.
`hm plugins list` | null | List all loaded plugins.
`hm plugins info <plugin>` | null | Display info about a loaded plugin. `plugin` can be the name, path, or number (order in which it was loaded) of the plugin.
`hm plugins load <plugin>` | null | Load a plugin. `plugin` is the filename of the plugin without the extension starting in the `./halfMod/plugins/` directory.
`hm plugins unload <plugin>` | null | Unload a plugin. `plugin` can be the name, path, or number (order in which it was loaded) of the plugin.
`hm plugins reload <plugin>` | null | Reload a plugin. `plugin` can be the name, path, or number (order in which it was loaded) of the plugin.
`hm_credits` | none | Print credits.
`hm_exec <cfg file name>` | FLAG_CONFIG (f) | Execute a file as the server. Each line being a separate command. halfMod commands as well as minecraft commands are allowed here.
`hm_info [page]` | FLAG_ADMIN (a) | Lists all commands registered from loaded plugins. Displays 10 per page.
`hm_info <criteria> [page]` | FLAG_ADMIN (a) | Same as without a `criteria`, but only displays commands that have `criteria` somewhere in their command name or description.
`hm_info plugin <plugin> [page]` | FLAG_ADMIN (a) | Lists all commands registered by the provided plugin. `plugin` can be the name, path, or number (order in which it was loaded) of the plugin. A search criteria may not be provided for this method.
`hm_rcon <command ...>` | FLAG_RCON (r) | Execute a single command as the server. Accepts Minecraft commands as well as any created by halfMod or any plugins.
`hm_rehashfilter` | FLAG_CONFIG (f) | Reload the console filter file (filled with regex patterns to ignore from server output). Located at `./halfMod/config/consolefilter.txt`
`hm_reloadadmins` | FLAG_CONFIG (f) | Reload the admin config file. Located at `./halfMod/config/admins.conf`.
`hm_version` | none | Print various version info.

# admincmds

* `hm_ban <target> [minutes] [reason]`

    Ban player(s) for `minutes` minutes with `reason`. If `minutes` is empty or `0`, the ban is permanent.
* `hm_banip <target|ip> [minutes] [reason]`

    IP ban player(s) or IP for `minutes` minutes with `reason`. If `minutes` is empty or `0`, the ban is permanent.
* `hm_unban <player>`

    Lift a ban on a player's name. Always succeeds even if player is not banned.
* `hm_unbanip <player|IP>`

    Lift a ban on a player's name or an IP. When using an IP always succeeds even if IP is not banned. Fails when using a player's name if they have never connected to the server. Otherwise still succeeds even if they are not banned.
* `hm_kick <target> [reason]`

    Kick player(s) from the server.
* `hm_op <target>`

    Grant operator status for either player(s) or a specific player name.
* `hm_deop <target>`

    Revoke operator status for either player(s) or a specific player name.
* `hm_timeadd <time>`

    Add `time` to the world time.
* `hm_timeset <time>`

    Set the day time to `time`.
* `hm_weather <weather>`

    Clear or set the weather to `weather`.
* `hm_gamerule <gamerule> [value]`

    Set `gamerule` to `value` or view the current value of `gamerule`.
* `hm_gamemode <mode> [target]`

    Set your own or another's gamemode.
* `hm_tphere <target>`

    Teleport player(s) to yourself.
* `hm_noclip [target]`

   Toggle noclip on yourself or player(s).
* `hm_drought`

    Enable/Disable an eternal drought.
* `hm_flood`

    Enable/Disable an eternal flood.
* `hm_smite <target>`

    Strike down player(s) with lightning.
* `hm_rocket <target>`

    Launch player(s) into the air like a firework.
* `hm_slay <target>`

    Kill player(s).
* `hm_explode <target>`

    Kill player(s) with an explosion.

# baseplayerinfo

* `hm_seen <player>`

    Displays, to the entire server, how long it has been since a player was online. If `player` is online, displays how long they have been online.
* `hm_timetillday`

    Displays, to the entire server, how long until the sun will rise if it is night time. If it is day time, displays how much time is left in the day.
* `hm_whereami`

   Displays your current coordinates to the entire server.
* `hm_whois <target>`

    Displays, privately, everything halfMod knows about the player(s).

# enderbow

* `hm_enderbow`

    Enable/Disable ender bows.

# mailbox

* `hm_message <player> <message ...>`

    Leave a message for `player`.
* `hm_sendchest <player> [message ...]`

    Stand on top of a chest to seal and mail its contents to `player`.
* `hm_senditem <player> [message ...]`

    Throw an item on the ground and send it to a player.
* `hm_sendxp <player> <XP> [message ...]`

    Send `XP` experience levels to `player`. `XP` must be valid, and you must have enough to send. XP will be sent as actual XP points instead of levels. The exact amount of XP points you lost will be given to `player`.
* `hm_mailbox`

    Check your mailbox.
* `hm_mb_open <N>`

    Open the `N`th item in your mailbox.
* `hm_mb_accept <N>`

    Accept the attachment from the `N`th item in your mailbox.
* `hm_mb_return <N> [message ...]`

    Return the attachment from the `N`th item in your mailbox to the original sender with an optional message.
* `hm_mb_delete <N>`

    Delete the `N`th item in your mailbox. You will lose any unclaimed attachments.

# reservedslots

* `hm_reservedslots <slots>`

    Set the number of slots to keep reserved to `slots`. Default is `1`.

# statbar

* `hm_statbar on|off`

    Enable/Disable the statbar.
* `hm_statbar timer <N>`

    Set the amount of seconds to wait between updates.
* `hm_statbar displayteam [color]`

    Define a team to display the statbar for. Empty team will display to everyone.
* `hm_statbar displaytype <graph|list>`

    Set the display type to either graph or list. Graph can only display one stat while list can have many.
* `hm_statbar addstat <totalmemory|usedmemory|freememory|halfmodmemory|minecraftmemory|totalcpu|halfmodcpu|minecraftcpu|uptime>`

    Add a stat to be displayed.
* `hm_statbar removestat <totalmemory|usedmemory|freememory|halfmodmemory|minecraftmemory|totalcpu|halfmodcpu|minecraftcpu|uptime>`

    Remove a stat from being displayed.

# telepearl

* `hm_telepearl [player]`

    Set the player that your enderpearls will summon. Empty `player` will disable the telepearl for you so your pearls will work like normal.