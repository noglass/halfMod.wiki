This page aims to be a complete reference for the halfMod API.

# Events

Events are functions in a plugin that are called from halfMod when a server output line triggers them.

Returning a non-0 value from an event will tell halfMod to stop processing this line entirely. This means that if the second plugin returns `1` from the `onWarnThread` event, then only the first and second plugins' `onWarnThread` event will be called. If any plugin after the second one has an `onWarnThread` event, it will never be called.

The arguments passed to every event are the same. The first argument is the `hmHandle` class that contains the current plugin. The second argument is a `regex` `smatch`. The `smatch` will contain various pieces of info. The first index, `[0]`, of the `smatch` will contain the full, unmodified line of server output that triggered the event. The following indexes will contain split info from the line in the order of appearance.

Full list of built in events:
```
int onPlayerConnect(hmHandle&,smatch);     // Called when a player connects
// 1 = player name, 2 = ip, 3 = port
int onPlayerAuth(hmHandle&,smatch);        // Called when a player is authorized
// 1 = Auth #, 2 = player name, 3 = uuid
int onPlayerJoin(hmHandle&,smatch);        // Called when a player has fully joined the server
// 1 = player name
int onWarnThread(hmHandle&,smatch);        // Called on all [Server thread/WARN] lines
// 1 = thread message
int onInfoThread(hmHandle&,smatch);        // Called on all [Server thread/INFO] lines
// 1 = thread message
int onServerShutdown(hmHandle&,smatch);    // Called on all [Server Shutdown Thread/INFO] lines
// 1 = shutdown message
int onPlayerDisconnect(hmHandle&,smatch);  // Called when a player disconnects
// 1 = player name, 2 = reason
int onPlayerLeave(hmHandle&,smatch);       // Called when a player has fully left the server
// 1 = player name
int onPlayerAdvancement(hmHandle&,smatch); // Called when a player completes an advancement
// 1 = player name, 2 = advancement
int onPlayerGoal(hmHandle&,smatch);        // Called when a player completes a goal
// 1 = player name, 2 = goal
int onPlayerChallenge(hmHandle&,smatch);   // Called when a player completes a challenge
// 1 = player name, 2 = challenge
int onPlayerAction(hmHandle&,smatch);      // Called when a player sends an action message (/me)
// 1 = player name, 2 = message
int onPlayerText(hmHandle&,smatch);        // Called when a player sends a message (/say)
// 1 = player name, 2 = message
int onFakePlayerText(hmHandle&,smatch);    // Called when an entity or non-existant player uses the /say command (when the name is wrapped in square brackets instead of angles)
// 1 = player name, 2 = message
int onPlayerDeath(hmHandle&,smatch);       // Called when a player dies
// 1 = player name, 2 = death message
int onWorldInit(hmHandle&,smatch);         // Called when the world has completely finished initializing
// 1 = world prep time
int onHShellConnect(hmHandle&,smatch);     // Called when halfMod has connected to halfShell
// 1 = halfShell version, 2 = minecraft screen name, 3 = minecraft version
int onHShellDisconnect(hmHandle&,smatch);  // Called when halfMod has disconnected from halfShell
// smatch is empty
```
There are two exceptions to the events:
```
void onPluginStart(hmHandle&,hmGlobal*);       // Called on plugin load
void onPluginEnd(hmHandle&);                   // Called on plugin unload
```
The `hmGlobal` struct is passed as a pointer to the `onPluginStart` event. This is the only place a plugin can obtain this info. It is very important that you always pass this struct to the `recallGlobal(hmGlobal*)` function from within this event.
```
hmGlobal *recallGlobal(hmGlobal *global);
```
This is a very basic function. It was the solution to passing all needed info including players and server settings to each plugin without using any `global` variables.

The first time you call this function from within a plugin, the pointer passed will be statically assigned inside the function. Each plugin has its own environment that no other plugin can communicate with or change. Whenever you call the `recallGlobal()` function it will return the stored pointer. So you can _recall_ the struct elsewhere.

The struct contains the file descriptor for the halfShell server, so any calls that send data to halfShell will fail if the struct was not stored in the `onPluginStart` event.

Example `onPluginStart` event:
```
void onPluginStart(hmHandle &handle, hmGlobal *global)
{
    recallGlobal(global);
    handle.pluginInfo("Total Recall",
                      "nigel",
                      "Storing the hmGlobal struct for future use!"
                      "v0.0.1",
                      "http://harrison.ford.justca.me/to/recall/his/struct");
}
```
The `hmHandle::pluginInfo()` function is required to be inside the `onPluginStart` event or the plugin will fail to load.

Now to recall and use some of the data:
```
int onPlayerJoin(hmHandle &handle, smatch args)
{
    hmGlobal *global;
    global = recallGlobal(global);
    hmReplyToClient(args[1].str(),"Welcome to the server! There are currently " + data2str("%i",global->players.size()) + " players online.");
    hmOutVerbose("Client " + args[1].str() + " has joined and has flags: " + data2str("%i",hmGetPlayerFlags(args[1].str())));
    return 0;
}
```
The only thing we needed to `recallGlobal()` for was to get the total number of players online, but inside of `hmReplyToClient()`, `hmOutVerbose()`, and `hmGetPlayerFlags()` there are calls to `recallGlobal()`. This means these functions would not have _functioned_ without passing the pointer of `hmGlobal` to `recallGlobal()` in the `onPluginStart` event.

# More coming soon...
This might just take longer than actually writing the API did...