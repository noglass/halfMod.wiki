# Internal halfMod Commands

* `hm`

    Various plugin handling commands. Can only be run from the halfMod console or through `hm_rcon`.
* `hm plugins list`

    List all loaded plugins.
* `hm plugins info <plugin>`

    Display info about a loaded plugin. `plugin` can be the name, path, or number (order in which it was loaded) of the plugin.
* `hm plugins load <plugin>`

    Load a plugin. `plugin` is the filename of the plugin without the extension starting in the `./halfMod/plugins/` directory.
* `hm plugins unload <plugin>`

    Unload a plugin. `plugin` can be the name, path, or number (order in which it was loaded) of the plugin.
* `hm plugins reload <plugin>`

    Reload a plugin. `plugin` can be the name, path, or number (order in which it was loaded) of the plugin.
* `hm_credits`

    Print credits.
* `hm_exec <cfg file name>`

    Execute a file as the server. Each line being a separate command.
* `hm_info [page]`

    Lists all commands registered from loaded plugins. Displays 10 per page.
* `hm_info <criteria> [page]`

    Same as without a `criteria`, but only displays commands that have `criteria` somewhere in their command name or description.
* `hm_info plugin <plugin> [page]`

    Lists all commands registered by the provided plugin. `plugin` can be the name, path, or number (order in which it was loaded) of the plugin. A search criteria may not be provided for this method.
* `hm_rcon <command ...>`

    Execute a single command as the server. Accepts Minecraft commands as well as any created by halfMod or any plugins.
* `hm_rehashfilter`

    Reload the console filter file (filled with regex patterns to ignore from server output). Located at `./halfMod/config/consolefilter.txt`
* `hm_reloadadmins`

    Reload the admin config file. Located at `./halfMod/config/admins.conf`.
* `hm_version`

    Print various version info.

# admincmds.hmo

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

# baseplayerinfo.hmo

* `hm_seen <player>`

    Displays, to the entire server, how long it has been since a player was online. If `player` is online, displays how long they have been online.
* `hm_timetillday`

    Displays, to the entire server, how long until the sun will rise if it is night time. If it is day time, displays how much time is left in the day.
* `hm_whereami`

   Displays your current coordinates to the entire server.
* `hm_whois <target>`

    Displays, privately, everything halfMod knows about the player(s).