# WORK IN PROGRESS !!!


# Scripting Engage-Cmd with Lua

Engage-Cmd (`engage-cmd`) is a command-line tool hosting an Engage Engine and typically runs in an operating system console/terminal environment.  You can pass parameters on the invocation command-line to engage-cmd, instruct it to perform operations while in interactive mode once engage-cmd is running, or script your operations using the [Lua](http://www.lua.org/) language.  In this document we will concern ourselves with using Lua as the scripting language.

To fire up engage-cmd and get it to run your script you need some basic command-line parameters to get things going.  These parameters include the certificate store, the engine policy, and the mission configuration.

```shell
$ engage-cmd -cs:<certificate_store_file> -ep:<engine_policy_file> -mission:<mission_file> -script:<lua_script_file>
```

## Hello World!
Let's say we have a simple "hello world" script - let's call it "hello.lua" - as follows:
```lua
print('hello world')
```

To run this with a certificate store named ``all-rts-certs.certstore``, a policy file name ``ep.json``, and a mission file named ``m1.json``; do the following:

```shell
$ engage-cmd -cs:all-rts-certs.certstore -ep:ep.json -mission:m1.json -script:hello.lua
```

## A Little More Meat
Of course, just printing "hello world" is not going to do a whole lot for us.  So let's look at something a little more useful.  Let's say we have a Lua script that sets up all the groups in our mission and, once that's done, we'll transmit for 5 seconds on the first audio group.

```lua
-- Create all the groups ("-1" means "all groups")
ecCreateGroup(-1)

-- Join all those groups
ecJoinGroup(-1)

-- Wait for all of them to be ready
ecWaitForGroupReady(-1)

-- Begin transmission on group 1 - which we know is the index of the first audio group
ecBeginGroupTx(1)

-- Pause for 5 seconds - we should be transmitting by now so let that go on for 5 second (5,000 milliseconds)
ecSleep(5000)

-- End the transmission on group 1
ecEndGroupTx(1)
```

What'll happen here is that all the groups in the mission will be created, followed right away by them all being joined.  Now, the Engage Engine does all this stuff asynchronously so we have to wait until things are ready to rock and roll before we continue.  So, we call `ecWaitForGroup()` and wait for it to come back.  For all of these calls we've specified `-1` as the group index which engage-cmd interprets as "all groups" rather than a specific group index.

Then, once we're ready, we tell engage-cmd to begin transmission on group `1` (not `-1`!!), we then pause for a few seconds by calling `ecSleep()`, and then finish off by calling `ecEndGroupTx()` to stop transmission.  Pretty straight forward, huh!?

## A Teeny-Weeny Load Generator
OK, we've got the basics done so no we can play around with Lua a little more to write a script that'll exercise things a little more and end up with a nice little load-generator script.

```lua
ecCreateGroup(-1)
ecJoinGroup(-1)
ecWaitForGroupReady(-1)

-- We'll transmit on group 1 for up to 5 seconds at a time.  We'll do this
-- 250 times, pausing 2 seconds between iterations.
for x = 1, 250 do
        ecBeginGroupTx(1)
        ecWaitForGroupTxStarted(1)
        ecLogInfo('..................... began transmission')
    
        ecSleep(1000 + math.ceil(math.random() * 4000))
    
        ecEndGroupTx(1)
        ecWaitForGroupTxEnded(1)
        ecLogInfo('..................... ended transmission')
    
        ecSleep(2000)
end
```

## A Teeny-Weeny Load Generator v2
Our load generator above is going to transmit whatever it captures from the device microphone.  Maybe we don't want that.  Maybe we want to transmit some cool 70's disco music or poetry reading by James Earl Jones (who could *POSSIBLY* say no to that!?).  So, let's use the `ecSetTxUri()` function to transmit from an audio file.

```lua
-- Up front, set the "transmit URI" for all audio groups to our awesome James Earl Jones poetry reading with
-- a repeat count of 0
ecSetTxUri(0, '/mysounds/jej-poetry-slam.wav')

ecCreateGroup(-1)
ecJoinGroup(-1)
ecWaitForGroupReady(-1)

-- We'll transmit on group 1 between 20 and 25 seconds at a time so we get to hear more of
-- that terrific voice
for x = 1, 250 do
        ecBeginGroupTx(1)
        ecWaitForGroupTxStarted(1)
    
        ecSleep(20000 + math.ceil(math.random() * 5000))
    
        ecEndGroupTx(1)
        ecWaitForGroupTxEnded(1)
    
        ecSleep(2000)
end
```

---
## Logging
Logging functions allow for the Lua script to log messages using the Engine's logging subsystem.  This means that any logging done with these functions will not only be synchronized with the rest of the logging system but also be directed to the same outputs as the rest of Engage's logging.  In addition, log lines are colorized on supported ANSI-compatible terminals as well as being able to be filtered based on logging levels, thread identifiers, component tags, and so on.

|Function|Description|Return Type:\<value\>|Comments|
|-|-|-|-|
|ecLogFatal(msg)|Log a fatal message|||
|ecLogError(msg)|Log an error message|||
|ecLogWarn(msg)|Log a warning message|||
|ecLogInfo(msg)|Log an informational message|||
|ecLogDebug(msg)|Log a debug message|||

---
## Engine Operations
These functions operate on the Engage Engine
|Function|Description|Return Type:\<value\>|Comments|
|-|-|-|-|
|ecStartEngine()|Starts the Engine||*beta*|
|ecStopEngine()|Starts the Engine||*beta*|
|ecRestartEngine()|Restarts the Engine||*beta*|
|ecReinitEngine()|Reinitializes the Engine||*beta*|

---
## Group Operations
These functions operate on the Engage groups specified in the `-mission
|Function|Description|Return Type:\<value\>|Comments|
|-|-|-|-|
|ecGetGroupType(index)|Return the Engage group for `index`|integer: 1 for audio, 2 for presence, 3 for raw||
|ecIsGroupTypeAudio(index)|Tests whether the group type for `index` is audio|boolean||
|ecIsGroupTypePresence(index)|Tests whether the group type for `index` is presence|boolean||
|ecIsGroupTypeRaw(index)|Tests whether the group type for `index` is raw|boolean||
|ecIsGroupCreated(index)|Tests whether the group for `index` has been created|boolean|`-1` tests all groups|
|ecIsGroupJoined(index)|Tests whether the group for `index` has been joined|boolean|`-1` tests all groups|
|ecIsGroupConnected(index)|Tests whether the group for `index` has been connected|boolean|`-1` tests all groups|
|ecIsGroupReady(index)|Tests whether the group for `index` is ready - i.e. created, joined, and connected|boolean|`-1` tests all groups|
|ecWaitForGroupReady(index)|Waits until the group for `index` is ready - i.e. created, joined, and connected|boolean|`-1` waits for all groups to be ready|
|ecIsGroupTxStarted(index)|Returns true if TX has started for audio group `index`|boolean|`-1` tests all audio groups and returns true if *all* group TX has started|
|ecIsGroupTxFailed(index)|Returns true if TX has failed for audio group `index`|boolean|`-1` tests all audio groups and returns true if *any* group TX has failed|
|ecIsGroupTxEnded(index)|Returns true if TX has ended for audio group `index`|boolean|`-1` tests all audio groups and returns true if *all* group TX has ended|
|ecWaitForGroupTxStarted(index)|Waits until the group for `index` has begun TX|boolean|`-1` waits for all groups to begin TX|
|ecWaitForGroupTxEnded(index)|Waits until the group for `index` has ended TX or TX failure|boolean|`-1` waits for all groups' TX to end or TX failure on any group|
|ecCreateGroup(index)|Creates group for `index`||`-1` creates all groups|
|ecDeleteGroup(index)|Deletes group for `index`||`-1` deletes all groups|
|ecJoinGroup(index)|Joins group for `index`||`-1` joins all groups|
|ecLeaveGroup(index)|Leaves group for `index`||`-1` leaves all groups|
|ecBeginGroupTx(index)|Begins TX on audio group for `index`||`-1` begins TX on all audio groups|
|ecEndGroupTx(index)|End TX on audio group for `index`||`-1` end TX on all audio groups|
|ecMuteGroupRx(index)|Mutes RX on audio group for `index`||`-1` mutes RX on all audio groups|
|ecUnmuteGroupRx(index)|Unmutes RX on audio group for `index`||`-1` unmutes RX on all audio groups|
|ecMuteGroupTx(index)|Mutes TX on audio group for `index`||`-1` mutes TX on all audio groups|
|ecUnmuteGroupTx(index)|Unmutes TX on audio group for `index`||`-1` unmutes TX on all audio groups|
|ecSetTxPriority(priority)|Sets the priority (`0` - `255`) to be used for audio TX||Applies to TX on all audio groups|
|ecSetTxFlags(flags)|Sets the flags (16-bit value) to be used for audio TX||Applies to TX on all audio groups|


---
## Miscellaneous
|Function|Description|Return Type:\<value\>|Comments|
|-|-|-|-|
|ecSleep(ms)|Pause operation for `ms` milliseconds|||
|ecSetExitCode(exitCode)|Sets the process exit code||Sets the integer value for engage-cmd to return to the calling process upon completion|
|ecSetTxUri(repeatCount, uri)|Sets the name of the file to TX and the number of times to repeat||`repeatCount` of `0` transmits the file once, a value of `-1` will repeat indefinitely; `uri` must be the path name to a locally accessible raw audio file containing only linear PCM, signed 16-bit samples, with a sampling rate and number of channels matching the Engine's currently configured internal audio processing settings|
