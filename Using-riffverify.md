# Engage Recording Verification Tool
Recordings made by Engage are, by defaulted, digitally signed to prevent against tampering.  This is done using [ECDSA](https://en.wikipedia.org/wiki/Elliptic_Curve_Digital_Signature_Algorithm) based on contents of the recorded file.  The resulting signature is stored inside the recorded file.

Now, ECDSA works it's magic using an X.509 certificate - specifically the public key of the certificate.  So if you want to check that a recording has not been tampered with, you're going to need that specific certificate.  Fortunately, you don't have to go hunting for it because Engage will automatically store the certificate in the recorded file as well.  Cool huh!?

So, all you need to verify a recording is the actual recorded file and our handy-dandy ``riffverify`` utility.

>This thing is called ``riffverify`` because Engage's recordings (at the least audio files) are stored in [Resource Interchange File Format](https://en.wikipedia.org/wiki/Resource_Interchange_File_Format) - aka known as *RIFF* - which is kinda like a little database consisting of various "chunks" of data.  Those chunks mean different things to different applications - audio apps, for example, care about the ``RIFF``, ``fmt ``, and ``data`` chunks in the file as that's the bare minimum they need to play audio.  Engage adds more chunks named ``json``, ``cert``, and ``sig `` which respectively describe the metadata of the recording (like who the transmitter was, when it happened, which Engage node it came from, and so on), the public portion of the certificate used for signing the recording, and the actual signature.

## Using riffverify
While ``riffverify`` can be run as an interactive tool to provide on-screen feedback on verification, it can also be used as part of a workflow where its invoked by other tools and applications that expect simple, succinct, feedback.  This second option is know as ``quiet mode`` and is specificied with the ``--quiet`` command-line option.

Let's give this a whirl.  Assume we have 2 recordings - ``good.wav`` and ``bad.wave``.  The good one is a signed, unmodified recording while the bad one is also signed and, subsequent to signing, has been tampered with (actually, just a single byte was modified in the file).

### Interactive Operation
Invoking ``riffutil`` in interactive mode for the good file would look as follows:

```shell
$ ./riffverify good.wav
```

The output would look something like this:

```shell
---------------------------------------------------------------------------------
Engage RIFF Verification Tool version 1.233.9073 [RELEASE] for darwin_x64
Copyright (c) 2019 Rally Tactical Systems, Inc.
Build time: Dec 12 2022 @ 11:06:46
---------------------------------------------------------------------------------
1
```

Notice the ``1`` that is output.  This means that the file has been verified and all is fine.

If we do the same for the bad file (the one where just a single byte has been changed in the file), we'd get a ``0`` as the output (and an error message).

```shell
$ ./riffverify bad.wav
---------------------------------------------------------------------------------
Engage RIFF Verification Tool version 1.233.9073 [RELEASE] for darwin_x64
Copyright (c) 2019 Rally Tactical Systems, Inc.
Build time: Dec 12 2022 @ 11:06:46
---------------------------------------------------------------------------------
2022-12-12 11:09:33.856 [5503/0x113acd600-                ] E/RiffUtils: 'bad.wav' failed signature verification!
0
```

### Non-Interactive Operation
If you wanted to use ``riffverify`` as part of a workflow, you'd want to do things a little differently.  First, the application invoking ``riffverify`` isn't going to care about the title stuff that ``riffverify`` prints out.  Nor is it going to care about other messages coming from the underlying Engage Engine inside ``riffutil``.  So we'll make that nice and quiet, as follows:

```shell
$ ./riffverify good.wav --quiet
```

The output now is just the ``1`` value.  Also, the process exit code will be ``0`` - which the invoking application should check in addition to reading the output to ``STDOUT`` (the ``1`` value).
```shell
1
```

But ... some operating systems may output some extra stuff to ``STDERR`` which we'd want to toss away too.  So, we'll redirect messages to ``STDERR`` to the the Twilight Zone (``/dev/null``) as follows:

```shell
$ ./riffverify good.wav 2> /dev/null
1
```

Doing the same for the bad file, we'll get ``0`` as the on-screen output and the process exit code will be a non-zero value.

```shell
$ ./riffverify bad.wav --quiet 2> /dev/null
0
```
