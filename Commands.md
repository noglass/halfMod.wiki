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