# Engage Certificate Storage Tool
The Engage Certificate Storage Tool, or ***ecstool*** is a command-line utility that allows you to manage certificate stores.  The utility is available for Windows, Linux, and Mac OSX platforms and is designed with administrative personnel in mind.  As such, it is a no-frills application that allow admins to quickly and easily modify and query certificate stores without the need for complex graphical user interfaces.

>**NOTE**: As certificate stores are ultimately exclusively managed by the Engage Engine, **ecstool** uses the Engine and therefore it (the Engine library) must be in a location on your computer where the operating can link to it.

To run ecstool, simply invoke the application with required parameters.  These parameters define the operation to be carried out.  For example, to show quick help:

```shell
$ ecstool --help
---------------------------------------------------------------------------------
Engage Certstore Tool version 1.124.8884 for darwin_x64
Copyright (c) 2019 Rally Tactical Systems, Inc.
Build time: Mar  3 2020 @ 14:47:43
darwin_x64
cpu:8
mfd:256
---------------------------------------------------------------------------------
usage: ecstool <file_name> [--pass:<passwordHexString>] <operation> ...
	Operations:
		list
		add <id> <certificate_pem_file> [<private_key_pem_file>]
		addp12 <id> <p12_or_pfx_file> [p12_export_password]
		del <id>
		show <id>
```

As you can see from the help provided, the first parameter must always be the name of the certificate store file.  The "***--pass***" parameter is an optional binary password represented as a string of hex digits.  For example, assuming our certificate store is named "***test.certstore***" and the password is "***ABC***" (which is represented in hex as "***404142***"), and we want to list the contents using the "***list***" operation; our command-line would be:

```shell
$ ecstool test.certstore --pass:404142 list
```

If the certificate store is not password protected, our command-line would simply be:

```shell
$ ecstool test.certstore list
```

## Listing Contents
As described in the example above, the "***list***" operation lists the contents of the store, showing the ID of each element and whether that element contains just a certificate or a certificate and associated private key.  This command does not show *details* of each certificate, just essentially a directory listing of the contents.

```shell
$ ecstool test.certstore list
```

## Adding/Updating Contents
Adding a certificate private keys is performed using the "***add***" operation.  You can add just a certificate or a certificate and the private key for that certificate.

For this operation, the name of the file containing the PEM representation of the certificate must be provided as the first parameter following the "***add***" operation.  If there is a private key to be added as part of the operation, the name of the file containing the PEM representation must be provided following the name of the certificate PEM file.  (You cannot add just a private key - it must always be accompanied by a certificate.)

>Note that adding an element with an ID that already exists will overwrite the existing element (including the certificate and private key).  In other words, "***add***" effectively means "***addOrUpdate***".

For example, assuming we are adding just a certificate which we will identify as "***rtsFactoryDefaultForClient***", our command-line looks as follows (assuming the certificate PEM resides in "***rtsFactoryDefaultEngage.pem***"):

```shell
$ ecstool test.certstore add rtsFactoryDefaultForClient rtsFactoryDefaultEngage.pem
---------------------------------------------------------------------------------
Engage Certstore Tool version 1.124.8884 for darwin_x64
Copyright (c) 2019 Rally Tactical Systems, Inc.
Build time: Mar  3 2020 @ 14:47:43
darwin_x64
cpu:8
mfd:256
---------------------------------------------------------------------------------
2020:03:03 20:27:33.091 [0x110d6d5c0-                ] I/CertStore: Loading 'test.certstore'
2020:03:03 20:27:33.093 [0x110d6d5c0-                ] I/CertStore: Saving 'test.certstore'
2020:03:03 20:27:33.128 [0x110d6d5c0-                ] I/CertStore: Added/updated certificate 'rtsFactoryDefaultForClient'
added/updated certificate for rtsFactoryDefaultForClient
```

Listing the certificate store would look as follows (notice "(CERTIFICATE ONLY"):
```shell
$ ecstool test.certstore list
---------------------------------------------------------------------------------
Engage Certstore Tool version 1.124.8884 for darwin_x64
Copyright (c) 2019 Rally Tactical Systems, Inc.
Build time: Mar  3 2020 @ 14:47:43
darwin_x64
cpu:8
mfd:256
---------------------------------------------------------------------------------
2020:03:03 20:29:04.973 [0x111f8d5c0-                ] I/CertStore: Loading 'test.certstore'
fileName..........: test.certstore
version...........: 1
1 CERTIFICATES
	rtsFactoryDefaultForClient  (CERTIFICATE ONLY)
```

Now let's say we have a private key that goes along with the certificate, and its PEM resides in "***rtsFactoryDefaultEngage.key***", our command-line looks as follows:

```shell
$ ecstool test.certstore add rtsFactoryDefaultForClient rtsFactoryDefaultEngage.pem rtsFactoryDefaultEngage.key
---------------------------------------------------------------------------------
Engage Certstore Tool version 1.124.8884 for darwin_x64
Copyright (c) 2019 Rally Tactical Systems, Inc.
Build time: Mar  3 2020 @ 20:32:00
darwin_x64
cpu:8
mfd:256
---------------------------------------------------------------------------------
2020:03:03 20:32:07.551 [0x11998b5c0-                ] I/CertStore: Loading 'test.certstore'
2020:03:03 20:32:07.592 [0x11998b5c0-                ] I/CertStore: Saving 'test.certstore'
2020:03:03 20:32:07.627 [0x11998b5c0-                ] I/CertStore: Added/updated certificate 'rtsFactoryDefaultForClient'
added/updated certificate for rtsFactoryDefaultForClient
```

Listing the certificate store contents would now look as follows (notice "(CERTIFICATE + PRIVATE KEY"):

```shell
$ ecstool test.certstore list
---------------------------------------------------------------------------------
Engage Certstore Tool version 1.124.8884 for darwin_x64 [*** DEBUG BUILD ***]
Copyright (c) 2019 Rally Tactical Systems, Inc.
Build time: Mar  3 2020 @ 20:32:00
darwin_x64
cpu:8
mfd:256
---------------------------------------------------------------------------------
2020:03:03 20:33:43.417 [0x10cd545c0-                ] I/CertStore: Loading 'test.certstore'
fileName..........: test.certstore
version...........: 1
1 CERTIFICATES
	rtsFactoryDefaultForClient  (CERTIFICATE  + PRIVATE KEY)
```

To add another certificate, simply repeat the command line with a different identifier and different certificate and private key files.  For example, let's add the RTS CA certificate.  We don't have the private key for this certificate, so we'll just add the certificate.

```shell
$ ecstool test.certstore add rtsCertificateAuthority rtsCA.pem
---------------------------------------------------------------------------------
Engage Certstore Tool version 1.124.8884 for darwin_x64
Copyright (c) 2019 Rally Tactical Systems, Inc.
Build time: Mar  3 2020 @ 20:32:00
darwin_x64
cpu:8
mfd:256
---------------------------------------------------------------------------------
2020:03:03 20:36:37.671 [0x1140565c0-                ] I/CertStore: Loading 'test.certstore'
2020:03:03 20:36:37.713 [0x1140565c0-                ] I/CertStore: Saving 'test.certstore'
2020:03:03 20:36:37.748 [0x1140565c0-                ] I/CertStore: Added/updated certificate 'rtsCertificateAuthority'
added/updated certificate for rtsCertificateAuthority
```

If we list our contents, now, we see the new entity:

```shell
$ ecstool test.certstore list
---------------------------------------------------------------------------------
Engage Certstore Tool version 1.124.8884 for darwin_x64
Copyright (c) 2019 Rally Tactical Systems, Inc.
Build time: Mar  3 2020 @ 20:32:00
darwin_x64
cpu:8
mfd:256
---------------------------------------------------------------------------------
2020:03:03 20:36:41.028 [0x10f2cf5c0-                ] I/CertStore: Loading 'test.certstore'
fileName..........: test.certstore
version...........: 1
2 CERTIFICATES
	rtsFactoryDefaultForClient  (CERTIFICATE  + PRIVATE KEY)
	rtsCertificateAuthority  (CERTIFICATE ONLY)
```

### Adding From PKCS12
You can also add elements to the certificate store from a [PKCS12](https://en.wikipedia.org/wiki/PKCS_12) file archive.  Such archives typically have the extension "***.p12***" or "***.pfx***" and may contain multiple certificates and/or private keys.  These archives are also usually password proected with what's known as the "***export password***" assigned by the creator of the archive.

Note the following caveats, though:
>- Only the first certificate element in the archive will be imported.
>
>- If the first certificate does not have a private key associated with it; only the certificate will be imported.
>
>- You cannot import only a private key.  In order to import the private key from the archive, it must have a corresponding certificate.

Let's say that instead of the "***rtsFactoryDefaultForClient***" certificate and it's private key being in two seperate files as in the earlier example; they were rather in a PKCS12 file named "***rtsFactoryDefaultForClient.p12***" which has an export password of "***12345***".  To import, your command-line would look as follows (using the "***addp12***" operation):
```shell
$ ecstool test.certstore addp12 rtsFactoryDefaultForClient rtsFactoryDefaultEngage.p12 12345
---------------------------------------------------------------------------------
Engage Certstore Tool version 1.124.8884 for darwin_x64
Copyright (c) 2019 Rally Tactical Systems, Inc.
Build time: Mar  3 2020 @ 20:32:00
darwin_x64
cpu:8
mfd:256
---------------------------------------------------------------------------------
2020:03:03 20:32:07.551 [0x11998b5c0-                ] I/CertStore: Loading 'test.certstore'
2020:03:03 20:32:07.592 [0x11998b5c0-                ] I/CertStore: Saving 'test.certstore'
2020:03:03 20:32:07.627 [0x11998b5c0-                ] I/CertStore: Added/updated certificate 'rtsFactoryDefaultForClient'
added/updated certificate for rtsFactoryDefaultForClient
```

## Deleting Contents
Deleting an element is performed with the "***del***" operation, specifying the identifier to be removed.  For example, to remove the CA certificate we added earlier:

```shell
$ ecstool test.certstore del rtsCertificateAuthority
---------------------------------------------------------------------------------
Engage Certstore Tool version 1.124.8884 for darwin_x64
Copyright (c) 2019 Rally Tactical Systems, Inc.
Build time: Mar  3 2020 @ 20:32:00
darwin_x64
cpu:8
mfd:256
---------------------------------------------------------------------------------
2020:03:03 20:39:08.531 [0x1085d15c0-                ] I/CertStore: Loading 'test.certstore'
2020:03:03 20:39:08.571 [0x1085d15c0-                ] I/CertStore: Saving 'test.certstore'
2020:03:03 20:39:08.606 [0x1085d15c0-                ] I/CertStore: Deleted certificate 'rtsCertificateAuthority'
removed certificate and key for rtsCertificateAuthority
```

## Showing Certificates
For a description of a certificate, use the "***show***" operation.  For example:

```shell
$ ecstool test.certstore show rtsFactoryDefaultForClient
---------------------------------------------------------------------------------
Engage Certstore Tool version 1.124.8884 for darwin_x64
Copyright (c) 2019 Rally Tactical Systems, Inc.
Build time: Mar  3 2020 @ 20:32:00
darwin_x64
cpu:8
mfd:256
---------------------------------------------------------------------------------
2020:03:03 20:40:36.814 [0x1021d85c0-                ] I/CertStore: Loading 'test.certstore'
id...............: [rtsFactoryDefaultForClient]
subject..........: [/C=US/ST=Washington/L=Seattle/O=Rally Tactical Systems, Inc./OU=(c) 2019 Rally Tactical Systems, Inc. - For authorized use only/CN=Engage Factory Default Certificate/emailAddress=support@rallytac.com]
issuer...........: [/C=US/ST=Washington/L=Seattle/O=Rally Tactical Systems, Inc./OU=(c) 2019 Rally Tactical Systems, Inc. - For authorized use only/CN=Rally Tactical Systems Root CA 1/emailAddress=support@rallytac.com]
selfSigned.......: [0]
version..........: [1]
notBefore........: [Sep  7 01:53:06 2019 GMT]
notAfter.........: [Sep  4 01:53:06 2029 GMT]
```

## Using The Certificate Store
Using the elements in the certificate store is a function of the application using the Engage Engine and the appropriate JSON configuration.  As a quick example, though; to use the certificate store we managed with the above examples, the application would call the "***engageOpenCertStore***" API for the "***test.certstore***" and then have JSON elements refer to the IDs created - such as:

```javascript
.
.
   "security":{
      "certificate":"@certstore://rtsFactoryDefaultForClient",
      "certificateKey":"@certstore://rtsFactoryDefaultForClient"
   }
.
.
```

Please refer to the [Engage Security](Engage-Security) wiki article for more detailed information.

