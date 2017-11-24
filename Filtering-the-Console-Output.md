The file used to define regex patterns to filter from the console output is located in `./halfMod/config/consolefilter.txt`. There is an example file in the repo that has been configured to work well with the included plugins; ignoring various large outputs that plugins will call for.

# Setup

Each line in the file consists of two parts, the first is a number that will tell halfMod how to ignore the pattern. If this number is `0` then the line simply will not be printed to the console, but the line will still be processed by halfMod and any plugins. If this value is anything other than `0`, then it will not be printed and it will also completely skip any processing of the line. This will be referred to as `blocking`. The second part of the line is the regex pattern and it is separated from the number with a space.

# Blocking Regex Patterns

The usefulness of `blocking` is that each line halfMod has to process will take some amount of time to do so. If you have a plugin constantly making the server output something but doesn't actually need the output you should definitely add a blocking regex pattern to the consolefilter to make everything run faster.

# Non-blocking Regex Patterns

If you have a plugin that is constantly making the server output data that it needs, you should make a non-blocking regex pattern for it. This will keep your console looking nicer. It won't help halfMod run any faster, but it will keep everything nice and tidy. This can also be used to ignore messages like boats or players moving incorrectly.

# Patterns

The patterns are C++ regex style. This is pretty much like every other style except POSIX.

The pattern is searched across the entire line, so if you do not include any word boundaries (`^` or `$`, for example) then the pattern can be found anywhere on the line. Patterns can be as loose or strict as you like. However, the looser the pattern, the more possibility of catching unintended lines. For example, if you wanted to make a non-blocking pattern for lines like this:
```
[22:22:22] [Server thread/WARN]: Boat moved wrongly!