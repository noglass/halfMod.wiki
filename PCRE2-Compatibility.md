This page documents proper methods for preserving `PCRE2` <-> `std::regex` compatibility across plugins and extensions.

# Introduction

By including the `halfmod.h` API your plugin/extension will automatically have the proper definitions for whichever regex library halfMod has been compiled with. If you are not including the API then you need to include `.hmAPIBuild.h`. And copy the `#ifdef HM_USE_PCRE2` block from the top of `halfmod.h`.  

`pcre2_halfwrap.h` was written to mimic the exact functionality of `std::regex`. Same function prototypes and class definitions just with a different namespace. `halfmod.h` will define the `rens` namespace. Depending on the contents of `./src/usePCRE2.sh`, `rens` will either be `std` or `pcre2w`. Nearly all functionality of `std::regex` has been mimicked by `pcre2_halfwrap.h`, check the file if you aren't sure about something.  

# Usage

Simply make all your normal `std::regex` calls a part of the `rens` namespace. You can also simply add `using namespace rens;` To the top of your file and keep all namespaces off all regex calls. By doing this, you will need to implicitly ensure every other `std` call has the `std` namespace.

# Examples

Regular example:
```cpp
#include "halfmod.h"

#define VERSION "v0.0.1"

int exampleHook(hmHandle &handle, hmHook hook, rens::smatch args);

extern "C" int onPluginStart(hmHandle &handle, hmGlobal *global)
{
    recallGlobal(global);
    handle.pluginInfo("Regex Compatibility Example",
                      "nigel",
                      "Just a demonstration",
                      VERSION,
                      "https://github.com/nigelSaysHesHappy/halfMod/wiki/PCRE2-Compatibility");
    handle.hookPattern("example","^\\[[0-9]{2}:[0-9]{2}:[0-9]{2}\\] \\[Server thread/INFO\\]: \\[Server\\] [Hh]ello (.*)$",&exampleHook);
    return 0;
}
int exampleHook(hmHandle &handle, hmHook hook, rens::smatch args)
{
    hmSendRaw("say Goodbye " + args[1].str() + " :)");
    return 0;
}
```

# Compiling

If you are not compiling with the compile script, then you need to check the contents of `./src/usePRCE2.sh` and if `$usePCRE` is true, link the library with `./src/o/pcre2halfwrap.o` and `-lpcre2-8`.