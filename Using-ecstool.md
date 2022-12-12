# Engage Certificate Storage Tool
The Engage Certificate Storage Tool, or ***ecstool*** is a command-line utility that allows you to manage certificate stores.  The utility is available for Windows, Linux, and Mac OSX platforms and is designed with administrative personnel in mind.  As such, it is a no-frills application that allow admins to quickly and easily modify and query certificate stores without the need for complex graphical user interfaces.

>**NOTE**: As certificate stores are ultimately exclusively managed by the Engage Engine, **ecstool** uses the Engine and therefore it (the Engine library) must be in a location on your computer where the operating can link to it.

To run ecstool, simply invoke the application with required parameters.  These parameters define the operation to be carried out.  For example, to show quick help:

```shell
$ ecstool --help
---------------------------------------------------------------------------------
Engage Certstore Tool version 1.191.9028 [RELEASE] for darwin_x64
Copyright (c) 2019 Rally Tactical Systems, Inc.
Build time: Nov 25 2020 @ 14:54:18
---------------------------------------------------------------------------------
usage: ecstool <file_name> [--pass:<passwordHexString>] [--tags:<tags>] <operation> ...
	Operations:
		list
		add <id> <certificate_pem_file> [<private_key_pem_file>]
		addp12 <id> <p12_or_pfx_file> [p12_export_password]
		import <id> <srcId> <srcFile> [srcPasswordHexString]
		del <id>
		show <id>
		tagset <id>
```

As you can see from the help provided, the first parameter must always be the name of the certificate store file.  The "***--pass***" parameter is an optional binary password represented as a string of hex digits.  For example, assuming our certificate store is named "***test.certstore***" and the password is "***ABC***" (which is represented in hex as "***404142***"), and we want to list the contents using the "***list***" operation; our command-line would be:

```shell
$ ecstool test.certstore --pass:404142 list
```

If the certificate store is not password protected, our command-line would simply be:

```shell
$ ecstool test.certstore list
```

The "***--tags***" parameter is also an option element which used to associated an arbitrary string of tags with an element when it being added or updated.

## Listing Contents
As described in the example above, the "***list***" operation lists the contents of the store, showing the ID of each element and whether that element contains just a certificate or a certificate and associated private key.  This command does not show *details* of each certificate, just essentially a directory listing of the contents.

```shell
$ ecstool test.certstore list
```

## Adding/Updating Contents
Adding a certificate private keys is performed using the "***add***" operation.  You can add just a certificate or a certificate and the private key for that certificate.

For this operation, the name of the file containing the PEM representation of the certificate must be provided as the first parameter following the "***add***" operation.  If there is a private key to be added as part of the operation, the name of the file containing the PEM representation must be provided following the name of the certificate PEM file.  (You cannot add just a private key - it must always be accompanied by a certificate.)

You can also add one or more tags to the certificate during the add operation.  While these tags may be used for your own purposes, some tags are recognized by Engage Engines and Rallypoints to designate whether the certificate has a "defaulting" operation.

>Note that adding an element with an ID that already exists will overwrite the existing element (including the certificate and private key).  In other words, "***add***" effectively means "***addOrUpdate***".

For example, assuming we are adding just a certificate which we will identify as "***rtsFactoryDefaultForClient***", our command-line looks as follows (assuming the certificate PEM resides in "***rtsFactoryDefaultEngage.pem***"):

```shell
$ ecstool test.certstore add rtsFactoryDefaultForClient rtsFactoryDefaultEngage.pem
---------------------------------------------------------------------------------
Engage Certstore Tool version 1.191.9028 [RELEASE] for darwin_x64
Copyright (c) 2019 Rally Tactical Systems, Inc.
Build time: Nov 25 2020 @ 14:54:18
---------------------------------------------------------------------------------
added/updated certificate for rtsFactoryDefaultForClient
```

Listing the certificate store would look as follows (notice "(CERTIFICATE ONLY"):
```shell
$ ecstool test.certstore list
---------------------------------------------------------------------------------
Engage Certstore Tool version 1.191.9028 [RELEASE] for darwin_x64
Copyright (c) 2019 Rally Tactical Systems, Inc.
Build time: Nov 25 2020 @ 14:54:18
---------------------------------------------------------------------------------
id................: {c9d197ad-f7c8-4958-a0cd-816d31e8524d}
fileName..........: test.certstore
version...........: 1
1 CERTIFICATES
	rtsFactoryDefaultForClient  (CERTIFICATE ONLY) []
```
>Note the `id` ({c9d197ad-f7c8-4958-a0cd-816d31e8524d}) shown in the listing.  This is a unique identifier generated when the store is first created.  Subsequent modifications to the store will retain this identifier.

Now let's say we have a private key that goes along with the certificate, and its PEM resides in "***rtsFactoryDefaultEngage.key***", our command-line looks as follows:

```shell
$ ecstool test.certstore add rtsFactoryDefaultForClient rtsFactoryDefaultEngage.pem rtsFactoryDefaultEngage.key
---------------------------------------------------------------------------------
Engage Certstore Tool version 1.191.9028 [RELEASE] for darwin_x64
Copyright (c) 2019 Rally Tactical Systems, Inc.
Build time: Nov 25 2020 @ 14:54:18
---------------------------------------------------------------------------------
added/updated certificate for rtsFactoryDefaultForClient
```

Listing the certificate store contents would now look as follows (notice "(CERTIFICATE + PRIVATE KEY"):

```shell
$ ecstool test.certstore list
---------------------------------------------------------------------------------
Engage Certstore Tool version 1.191.9028 [RELEASE] for darwin_x64
Copyright (c) 2019 Rally Tactical Systems, Inc.
Build time: Nov 25 2020 @ 14:54:18
---------------------------------------------------------------------------------
id................: {c9d197ad-f7c8-4958-a0cd-816d31e8524d}
fileName..........: test.certstore
version...........: 1
1 CERTIFICATES
	rtsFactoryDefaultForClient  (CERTIFICATE  + PRIVATE KEY) []
```

To add another certificate, simply repeat the command line with a different identifier and different certificate and private key files.  For example, let's add the RTS CA certificate.  We don't have the private key for this certificate, so we'll just add the certificate.

```shell
$ ecstool test.certstore add rtsCertificateAuthority rtsCA.pem
---------------------------------------------------------------------------------
Engage Certstore Tool version 1.191.9028 [RELEASE] for darwin_x64
Copyright (c) 2019 Rally Tactical Systems, Inc.
Build time: Nov 25 2020 @ 14:54:18
---------------------------------------------------------------------------------
added/updated certificate for rtsCertificateAuthority
```

If we list our contents, now, we see the new entity:

```shell
$ ecstool test.certstore list
---------------------------------------------------------------------------------
Engage Certstore Tool version 1.191.9028 [RELEASE] for darwin_x64
Copyright (c) 2019 Rally Tactical Systems, Inc.
Build time: Nov 25 2020 @ 14:54:18
---------------------------------------------------------------------------------
id................: {c9d197ad-f7c8-4958-a0cd-816d31e8524d}
fileName..........: test.certstore
version...........: 1
2 CERTIFICATES
	rtsFactoryDefaultForClient  (CERTIFICATE  + PRIVATE KEY) []
	rtsCertificateAuthority  (CERTIFICATE ONLY) []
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
Engage Certstore Tool version 1.191.9028 [RELEASE] for darwin_x64
Copyright (c) 2019 Rally Tactical Systems, Inc.
Build time: Nov 25 2020 @ 14:54:18
---------------------------------------------------------------------------------
added/updated certificate for rtsFactoryDefaultForClient
```

## Deleting Contents
Deleting an element is performed with the "***del***" operation, specifying the identifier to be removed.  For example, to remove the CA certificate we added earlier:

```shell
$ ecstool test.certstore del rtsCertificateAuthority
---------------------------------------------------------------------------------
Engage Certstore Tool version 1.191.9028 [RELEASE] for darwin_x64
Copyright (c) 2019 Rally Tactical Systems, Inc.
Build time: Nov 25 2020 @ 14:54:18
---------------------------------------------------------------------------------
removed certificate and key for rtsCertificateAuthority
```

## Showing Certificates
For a description of a certificate, use the "***show***" operation.  For example:

```shell
$ ecstool test.certstore show rtsFactoryDefaultForClient
---------------------------------------------------------------------------------
Engage Certstore Tool version 1.191.9028 [RELEASE] for darwin_x64
Copyright (c) 2019 Rally Tactical Systems, Inc.
Build time: Nov 25 2020 @ 14:54:18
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
      "certificate" : {
         "certificate":"@certstore://rtsFactoryDefaultForClient",
         "key":"@certstore://rtsFactoryDefaultForClient"
      }
   }
.
.
```

Please refer to the [Engage Security](Engage-Security) wiki article for more detailed information.

## Tagging
As discussed in the [Engage Security](Engage-Security.md) wiki article, Engage Engines and Rallypoints can use ***tagged*** certificate elements to automatically import certificates and keys from the active certificate store if security-related JSON configuration elements are left blank.  

Tags are simply a string of characters that are associated with a certificate element in the store.  These tags are associated (or cleared) during add/update operations by using the "***--tags:***" command-line parameter.

For example, as per the example above showing how to add a certificate, tagging it is as simple as including "***--tags:***" on the command-line.  In this case we'll tag `rtsFactoryDefaultForClient` as the default Engine certificate.

```shell
$ ecstool test.certstore --tags:-enginedefault add rtsFactoryDefaultForClient rtsFactoryDefaultEngage.pem rtsFactoryDefaultEngage.key
```

Listing the certificate store would look as follows (notice the `[-enginedefault]` tag):

```shell
$ ecstool test.certstore list
---------------------------------------------------------------------------------
Engage Certstore Tool version 1.191.9028 [RELEASE] for darwin_x64
Copyright (c) 2019 Rally Tactical Systems, Inc.
Build time: Nov 25 2020 @ 14:54:18
---------------------------------------------------------------------------------
id................: {c9d197ad-f7c8-4958-a0cd-816d31e8524d}
fileName..........: test.certstore
version...........: 1
2 CERTIFICATES
	rtsFactoryDefaultForClient  (CERTIFICATE  + PRIVATE KEY) [-enginedefault]
	rtsCertificateAuthority  (CERTIFICATE ONLY) []
```

You can also just set (or unset) the tags in the certificate store using the "***tagset***" operation.  This will not modify the certificate contents, just the tags associated with it.

```shell
$ ecstool test.certstore --tags:-cadefault tagset rtsCertificateAuthority
```

Listing the contents now show the following:
```shell
id................: {c9d197ad-f7c8-4958-a0cd-816d31e8524d}
fileName..........: test.certstore
version...........: 1
2 CERTIFICATES
	rtsFactoryDefaultForClient  (CERTIFICATE  + PRIVATE KEY) [-enginedefault]
	rtsCertificateAuthority  (CERTIFICATE ONLY) [-cadefault]
```

### Predefined Tags
There are current 2 tags recognized by Engage Engines:
|Name|Description|
|-|-|
|`-enginedefault`|The default certificate used for general X.509 operations.|
|`-cadefault`|The default Certificate Authority certificate.|

On a Rallypoint, the same logic applies but with a slightly different name for the default certificate:
|Name|Description|
|-|-|
|`-rpdefault`|The default certificate used for general X.509 operations.|
|`-cadefault`|The default Certificate Authority certificate.|
