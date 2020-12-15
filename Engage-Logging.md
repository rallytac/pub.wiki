# Engage Logging
Engage's logging subsystem is a high-performance component that allows developers and administrators alike to review activity of an Engage-based process for administratives and troubleshooting purposes.

## Output Targets
The logger has two primary output targets: the operating system's standard console as well as [Syslog](https://en.wikipedia.org/wiki/Syslog) or the Syslog-like logging subsystem offered by the OS.  

### Linux
On most Linux systems, Syslog output (and very often console output too) ends up in `/var/log` or some other place where logging is configured for.

### Windows
On Windows systems, Engage outputs to the console as well as the Windows Debugger.  You can use a tool like Microsoft's [DebugView](https://docs.microsoft.com/en-us/sysinternals/downloads/debugview) tool to monitor this output in realtime.

### Mac OSX
On OSX, Engage outputs to the operating system's [Console](https://support.apple.com/guide/console/welcome/mac) subsystem.

### Android
Android's output targets are very similar to Linux described above (Android is, after all, a Linux system). In addition, Engage's output can be monitored with the Android [Logcat](https://developer.android.com/studio/command-line/logcat) tool.

### iOS
... work is underway ...

## Log Levels
Each log message is classified by a *logging level*.  There are 5 levels:

|Value|Name|Indicator|Comments|
|-|-|-|-|
|0|Fatal|F|A fatal error has occurred - processing cannot continue. Fatals must be addressed right away.|
|1|Error|E|An error has occurred - processing will continue.  Errors should be addressed as soon as possible.|
|2|Warning|W|This is a warning that should be addressed soon.|
|3|Informational|I|The message is informational in nature.|
|4|Debug|D|Debugging.|

In normal production circumstances you should have your logging level set to `2` so that only warnings and other problems end up in the log.

If you're troubleshooting issues, setting the level to `3` gives you more information with minimal impact to the normal operation of the software.

If you need to really get into the weeds on a problem, set your level to `4` but be aware that this produces an enormous amount of logging that will likely impact performance.

## Message Tags
Log messages are *tagged* with a short string usually indicating where the message was being generated.  Most often these tags denote a software component inside the Engage software such as `InboundProcessor` (the thing that handles inbound network traffic), `Group` (an instance of an Engage group), `Engine` (the core Engine), and so on.  There are hundreds of these components and really only useful to C++ developers working on the software.

## Format

Each log line is formatted as follows:

``
date time [object] indicator/tag: message
``
* `date` : Date in `YYYY:MM:DD` format in Universal Coordinated Time (UTC).
* `time` : Time in `hh:mm:ss:lll` format (UTC) where `lll` is milliseconds.
* `object` : Internal object memory pointer.
* `indicator` : Indicator of the logging level as described above.
* `tag`: The message tag as described above.
* `message`: The message itself.

For example: Here's a log line indicating an error (`E`) reported by the `Leaf` component regarding a failure to connnect to `myrp.rallytac.com:7443`.

```shell
2020:12:06 11:50:01.970 [0x70beb024f0-                ] E/Leaf: {0x70d06f7a00} connect() failed for myrp.rallytac.com:7443
```

This log line (2 milliseconds later) is debug in nature (`D`) from `Leaf` indicating that it will wait for 1369 milliseconds before it retries that connection.
```shell
2020:12:06 11:50:01.972 [0x70beb024f0-                ] D/Leaf: {0x70d06f7a00} pause for 1369 before next connection attempt
```

## Processing & Analysis
With this knowledge in hand, you can now perform processing of log output such as forwarding certain levels or tagged components on to centralized logging systems.  This is usually done with an *agent* of some sort provided by these logging systems.

Also, using tools such as [grep](https://en.wikipedia.org/wiki/Grep) you can analyze output from logs and realtime streams with some pretty straightforward regular expressions.  For example: let's say we have a log file with thousands of lines.  

If we only want to see fatals (type `F`), our grep command-line would like something like this.

```shell
$ grep -E "\] [F]/" the_big_log_file.log
```

Here we're telling grep to only show us lines that contain `"] F/"` (quotes NOT included of course).  Note the `\` before the `]`.  This is important because `]` means something special to grep.  By preceding it with `\` we're telling grep to treat `]` as something to be searched for and not part of the regular expression syntax.

But, maybe we want to see errors as well.  So, just add `E` to the list of items we give to grep.
```shell
$ grep -E "\] [F,E]/" the_big_log_file.log
```

How about ANY log line output by Engage (assuming the log contains logging from other applications too).  There's a good bet that no (or few) other apps will output logging in a similar format (at least with the pattern of `] <something>/`):

So, let's include `F`, `E`, `W`, `I`, and `D` indicators as follows:

```shell
$ grep -E "\] [F,E,W,I,D]/" the_big_log_file.log
```
>Don't forget `-E` on the grep command-line.  This tells grep that the search argument is a regular expression.