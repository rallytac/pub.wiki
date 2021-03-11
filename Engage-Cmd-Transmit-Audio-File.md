# Transmitting An Audio File With engage-cmd

Beginning with version 1.206.9042 of the Engage Engine we now support the ability to use an audio file as a virtual microphone to use in place of the computer's microphone or an [Application-Defined Audio Device](Writing-an-Application-Defined-Audio-Device-(ADAD)-for-Engage).

This capability is exposed in new JSON parameters to the `engageBeginGroupTxAdvanced` API function and can be utilized by any application using the Engage Engine.

One of those applications is the `engage-cmd` tool which exposes the capability in it's scripting language as well as a simple command-line parameter.  In this article we'll talk about how to make that happen using the command-line.

## By Example
So let's say we want to transmit a pre-recorded announcement on an Engage group.  We're going to need to fire up engage-cmd with the usual configuration its interested in and then provide it with informnation about the file to be transmitted.

So, as with any other time you use engage-cmd, you're going to need an Engine policy file and a mission configuration.  (You may also need a certificate store or another acceptable mechanism to provide the Engine with it's X.509 certificates).

So, let's say our policy file is named `policy.json` and our mission is named `m1.json`, our basic command-line to get things going is going to look as follows:

```shell
$ engage-cmd -ep:policy.json -mission:m1.json
```

That'll get you to engage-cmd's prompt where you'd normally enter your commands.  But, here, all we want to do is fire up the tool, join the groups we care about, transmit the audio file, and then exit.

We do this by adding the `-tf` parametere (which stands for "transmit file").  So, if our audio file is named `announcement1.raw`, our command line looks as follows:

```shell
$ engage-cmd -ep:policy.json -mission:m1.json -tf:announcement1.raw
```

### Audio File Format
If you're wondering what that audio file looks like (and why it's named `.raw`); you're wondering the right thing.

The engage-cmd tool does not perform audio conversion or process the audio file in any way other than to tell the Engage Engine to stream that file as if it came from the microphone.  So, the audio format has to match the format the Engine would expect from the microphone in its policy configuration.  The default for is 16-bit linear PCM sampled at 16Khz with 2 channels (stereo).  So, if that's your policy configuration, make sure the audio file (`announcement1.raw` in this case) has to be in that format.  And **ONLY** the raw audio must be present in the file - no headers and other metadata as you'd expect from .WAV, .MP3, .MP4 or other audio file formats.

### Checking The Result
Once the operation has completed and engage-cmd exits, you'll likely want to see if things all worked out.  You do this by checking the process exit code.  If all went well, engage-cmd will exit with an exit code of `0`.  If something went wrong, a value other than `0` will be returned.  Then, its a simple matter for your OS shell to check that exit code.

For example: on *nix-style systems, you'd check the value of `$?`.  On Windows, you'd check `errorlevel`.
