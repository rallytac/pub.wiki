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

That'll get you to engage-cmd's prompt where you'd normally enter your commands.  But, here, all we want to do is fire up the tool, join the groups we care about, transmit the audio file, and then exit.  So we're going to have tell engage-cmd the name of the audio file.

But, before we do that, we have to deal with the *format* of the audio file.

### Audio File Content
As described above, the Engage Engine will read the file as if it was reading audio directly from the microphone.  So, our file is going to have to match that format.  

First off, Engage needs the individual audio samples to be encoded as signed, 16-bit linear PCM in little-endian format.  Then, those samples need to be sampled at a rate that Engage will support.  That rate can either be 16Khz or 8Khz and is established in the Engine's policy configuration.  Also, the number of channels (1 or 2) is important as the Engine could be configured for either 1 channel (mono) or 2 channels (stereo).  [The Engine's default format is 16Khz, stereo (2 channels).]

>So, bottom-line, the audio file must be signed, 16-bit linear PCM little-endian at a sampling rate of either 16Khz or 8Khz rate and mono or stereo.  **AND** the configuration in the Engine's policy needs to match those settings.

### Audio File Format
Engage can load a regular Microsoft .WAV file or a raw audio file.  (A raw file is simply the actual audio samples themselves while a .WAV file contains those samples as well as a header that describes the samples).

When loading a .WAV file Engage can check that the format of the .WAV matches the Engine's audio configuration.  But, when loading a raw file, Engage has no way to verify the format.  So, if you have a format mismatch with a raw file, the result will be awful audio.  Beware!

### Actually Playing The File

Playing the file is as easy as adding the `-tf` parameter (which stands for "transmit file").  So, if our audio file is named `a_raw_announcement.raw`, our command line looks as follows:

```shell
$ engage-cmd -ep:policy.json -mission:m1.json -tf:a_raw_announcement.raw
```

If the file's name is `a_wav_announcement.wav`, the command-line would be:
```shell
$ engage-cmd -ep:policy.json -mission:m1.json -tf:a_wav_announcement.wav
```

### Checking The Result
Once the operation has completed and engage-cmd exits, you'll likely want to see if things all worked out.  You do this by checking the process exit code.  If all went well, engage-cmd will exit with an exit code of `0`.  If something went wrong, a value other than `0` will be returned.  Then, its a simple matter for your OS shell to check that exit code.

For example: on *nix-style systems, you'd check the value of `$?`.  On Windows, you'd check `errorlevel`.
