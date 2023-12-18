# Linguistics Processing With Engage
Something fairly new (since around October 2022 or so) on our journey of innovation has been the development of a new (micro?) service named `Engage Linguistics Service` (or `ELS` for short).  And it's pretty darn cool!

As it's name implies, `ELS` does *linguistics* "stuff" - basically it performs operations based on language.  (Yeah, we could have chosen the name "*Engage Language Service*" but we figured that using the term "*linguistics*" makes us sound smart(er than we really are!) - so we went with that!)  Anyway ... ELS is a cool piece of software you're going to want to learn more about and give a go in your own environment.

Let's get to it...

First-off, ELS is a headless "*service*" application just like Engage Bridge Service (EBS) and Engage Activity Recorder (EAR).  This means it runs somewhere on the network and performs operations on your Engage groups.  (Hopefully you know what those are!)  Similar to EBS, ELS kinda "*patches*" groups together but with a difference.  Rather than just essentially forwarding traffic between groups in a session like EBS does, ELS instead carries out a variety of transformative operations on the content of the traffic it is processing.  These transformations encompass a number of different operations such as converting spoken voice into text (*transcription*), converting text into spoken voice (*synthesis*), and conversion of text from one language to another (*translation*).  This has all kinds of cool applications in areas such as subtitles and transcriptions, covert communications, and the **like**.  But, for the first go-around of the code, we decided to tackle the most difficult of all: translating spoken languages across groups.

Great, so what does THAT mean!?  Well, it means you can setup ELS to take, say, a group where everyone is speaking English, convert that to, say, French, and send the French version of what was said to another group where French-speakers are.  (Of course  that works in reverse too - someone speaks French on the French group and the English people hear that in English.)  Or you could translate between German and Polish; or between Spanish, Latvian, Italian, Ukrainin, Korean, and Japanese.  So we're not just talking about one language to another language; we're talking multiple languages translated simultaneously between each other.  Pretty slick huh!?

>Because we're just using regular Engage groups, your users can use whatever device they have to speak and listen.  Engage (and ELS) will take care of the rest.  So now you can have German-speaking folks on desktop computers speaking to Dutch users on Android devices and English-speaking people on two-way radios and Farsi users on Apple iOS devices.

## How's It Work
Above we'd said that ELS behaves a lot like EBS in that it kinda "patches" groups together.  In fact, its a helluva lot like EBS - purposefully so - especially in terms of how its configured.  In EBS, you define *bridges* and the groups within those bridges.  In ELS you define *sessions* and the groups within those sessions.  (We worked pretty hard to be as consistent as we can with this stuff to flatten the learning curve.  Hopefully you'll think we did a good job.)

### Architecture
In an Engage-based system you've got a lot of ways to architect the layout of your service components, what platforms they're running on, what networks they're working over, and where these things are located.  To keep things as simple as possible, though, here's a diagram showing a fairly typical architecture.
![image](res/els/els-basic-architecture.png)

What we have here is a single machine/VM running Ubuntu 22.04 housing ELS, a proxy for ELS to speak to a back-end, and a Rallypoint (RP).  Then, we have Engage-based client applications connecting to that infrastructure in two ways: either directly to the RP where ELS lives, or to other RPs which are in turn connected (*peered*) to ELS' RP.  It doesn't really matter how these clients are connecting into the RP-based infrastructure - i.e. what their *ingress method* is.  All that's really important is that they can get connected and that they register with the RPs with the correct group (channel) identifiers - see below.

### Configuration

>***SUPER IMPORTANT - PLEASE READ !!!!***

>ELS (and its proxy described below) are a little different from the other things we make in that they do not currently reload their configurations at runtime.  There's a number of reasons for this - not the least of which being that this stuff is really really REALLY complicated and having the code process configuration changes at runtime is a very risky endeavour.  So, if you make changes to your ELS (or proxy) configurations, those services MUST be restarted

Alright, let's take a look at some examples of how to configure ELS.

First-off, ELS requires a JSON file that provides it's *core* configuration.  We won't show the whole thing here - it's pretty much a template.  But we will talk about a couple of settings unique to ELS.

```json
{
   .
   .
   "lingoConfigurationFileName":"/etc/engagelingod/lingo.json",
   .
   .
   "proxy":
   {
        "address":"127.0.0.1",
        "port":5555
   },
   .
   .
}
```
#### -lingoConfigurationFileName
In this JSON file we tell ELS what *sessions* we have and what *groups* are in those sessions.  For example: let's imagine we want to translate between an English channel (we'll give it an ID of `diners-english`) and a French channel (`waiters-french`).  (Yup, you guessed it - the imaginary situation is a bunch of English-speaking people dining in French restaurant!)

```json
{
    "voiceToVoiceSessions": [
        {
            "id": "bistro-le-souffle",
            "groups": [
                "waiters-french",
                "diners-english"
            ]
        }
    ],

    "groups": [        
        {
            "id": "waiters-french",
            "type": 1,
            "languageCode": "fr-FR",
            "txAudio": {
                "encoder": 25
            },
            "rallypoints": [
                {
                    "id": "local-rp",
                    "host": {
                        "address": "127.0.0.1",
                        "port": 7443
                    }
                }
            ]
        },
        {
            "id": "diners-english",
            "type": 1,
            "languageCode": "en-US",
            "txAudio": {
                "encoder": 25
            },
            "rallypoints": [
                {
                    "id": "local-rp",
                    "host": {
                        "address": "127.0.0.1",
                        "port": 7443
                    }
                }
            ]
        }
    ]
}
```

Notice how we have a *voice-to-voice* session with an ID of `bistro-le-souffle`.  In that session, we have the IDs of the two groups we want ELS to translate between - `diners-english` and `waiters-french`.  Then, in the `groups` section we tell ELS about those groups.  In this case they're both using the Opus code (encoder `25`) and both use the same Rallypoint.  That is pretty-much standard Engage stuff.

The important field in those group definitions, though, is `languageCode`.  This tells ELS what language is being spoken on that group - `en-US` denotes English (in an American dialect) and French in the dialect spoken in France itself (`fr-FR`).  [There's TONS of languages and dialects.  We'll get into that later.]

>The group definitions really are just **standard** Engage group definitions.  So whatever settings your groups have, put 'em here.  That includes things like crypto passwords if your groups are encrypted, specialized codecs, multicast addressing instead of Rallypoint links, and so on.  ELS uses our standard Engage Engine so all group configuration items you use elsewhere are valid here as well.

>ELS does have other types of sessions as well as we've aluded to earlier.  We're not going to talk about those right now as we're not yet satisfied with our work on them.  So we'll just be using voice-to-voice` sessions right now.

Easy huh!?

OK, now that you've fired up ELS with this configuration, you're going to need to setup some Engage clients (or third-party systems like radios) to talk on those groups.  In your Engage system you'll have a group with an ID of `diners-english` which you'll provide to your English people and another of `waiters-french` which you'd provide to your French folks.  Assuming those groups connect to the same Rallypoint that ELS is connected to (or they're meshed together in some way), you'll have near real-time translations between those groups.  [We say *near realtime* because its not technically possible to have *actual* realtime translation.  There's going to be a second or two of delay between when you say something in one language and it comes out translated into another.]

Alright, now let's say we have some German folks walk in the door of our lovely restaurant, we'd want to add them too - no?  Here's what that'll look like (we'll also compress the JSON a little for readability):

```json
{
    "voiceToVoiceSessions": [
        {
            "id": "bistro-le-souffle",
            "groups": ["waiters-french", "diners-english", "diners-german"]
        }
    ],

    "groups": [        
        {
            "id": "waiters-french",
            "type": 1,
            "languageCode": "fr-FR",
            "txAudio": {"encoder": 25},
            "rallypoints": [{"id": "local-rp","host": {"address": "127.0.0.1","port": 7443}}]
        },
        {
            "id": "diners-english",
            "type": 1,
            "languageCode": "en-US",
            "txAudio": {"encoder": 25},
            "rallypoints": [{"id": "local-rp","host": {"address": "127.0.0.1","port": 7443}}]
        },
        {
            "id": "diners-german",
            "type": 1,
            "languageCode": "de-DE",
            "txAudio": {"encoder": 25},
            "rallypoints": [{"id": "local-rp","host": {"address": "127.0.0.1","port": 7443}}]
        }
    ]
}
```


Cool, let's add a new place of business right next door to our fancy French restaurant.  Let's imagine it's a Spanish Bar named "Las Taberna".  This place will cater to the unique tastes of Italians, Estonians, Germans, and Zulus.

```json
{
    "voiceToVoiceSessions": [
        {
            "id": "bistro-le-souffle",
            "groups": ["waiters-french", "diners-english", "diners-german"]
        },
        {
            "id": "las-taberna",
            "groups": ["bartender-spanish", "patrons-italian", 
                       "patrons-estonian", "patrons-german", 
                       "patrons-zulu"]
        }
    ],

    "groups": [        
        {
            "id": "waiters-french",
            "type": 1,
            "languageCode": "fr-FR",
            "txAudio": {"encoder": 25},
            "rallypoints": [{"id": "local-rp","host": {"address": "127.0.0.1","port": 7443}}]
        },
        {
            "id": "diners-english",
            "type": 1,
            "languageCode": "en-US",
            "txAudio": {"encoder": 25},
            "rallypoints": [{"id": "local-rp","host": {"address": "127.0.0.1","port": 7443}}]
        },
        {
            "id": "diners-german",
            "type": 1,
            "languageCode": "de-DE",
            "txAudio": {"encoder": 25},
            "rallypoints": [{"id": "local-rp","host": {"address": "127.0.0.1","port": 7443}}]
        },


        {
            "id": "bartender-spanish",
            "type": 1,
            "languageCode": "es-ES",
            "txAudio": {"encoder": 25},
            "rallypoints": [{"id": "local-rp","host": {"address": "127.0.0.1","port": 7443}}]
        },
        {
            "id": "patrons-italian",
            "type": 1,
            "languageCode": "it-IT",
            "txAudio": {"encoder": 25},
            "rallypoints": [{"id": "local-rp","host": {"address": "127.0.0.1","port": 7443}}]
        },
        {
            "id": "patrons-estonian",
            "type": 1,
            "languageCode": "et-EE",
            "txAudio": {"encoder": 25},
            "rallypoints": [{"id": "local-rp","host": {"address": "127.0.0.1","port": 7443}}]
        },
        {
            "id": "patrons-german",
            "type": 1,
            "languageCode": "de-DE",
            "txAudio": {"encoder": 25},
            "rallypoints": [{"id": "local-rp","host": {"address": "127.0.0.1","port": 7443}}]
        },
        {
            "id": "patrons-zulu",
            "type": 1,
            "languageCode": "zu-ZA",
            "txAudio": {"encoder": 25},
            "rallypoints": [{"id": "local-rp","host": {"address": "127.0.0.1","port": 7443}}]
        }
    ]
}
```

>Notice how we have a **different** German group for our bar vs the German group for the restaurant.  Even though both groups speak German, they have nothing to do with each other and, besides, they're in different places.  So it wouldn't make sense to have the same group in two different sessions (or *places of business* if you like).

As you can see, this stuff is pretty simple.  Just make sure you have the language code correct (**CASE SENSITIVE**) and that you're not trying to put the same group into multiple sessions; and you'll be golden.

#### -proxy
Now, we here at RTS are hard-working, independent people of action.  And we like to think we can do everything ourselves and not offload hairy scary stuff off to other people.

But it turns out that there is some programming that others can just do better than us.  (Hard to believe huh!?)  Language stuff is one of those disciplines where we've decided to lean on others for some of the work.  And that's where powerhouses like Microsoft, Amazon, Google, and the like come into play.  Those folks have tons of super-smart people, billions of R&D dollars, and almost unlimited computing resources available to them.  And they've all invested a great deal into language processing, machine-learning, AI, and the like.  So, we figured we'd hand off some of the heavy lifting to them.  But ... we also wanted to keep our code as "clean" as possible while being super flexible at the same time.

So, what we did was split off some of the logic of ELS into external applications that talk to these backend systems ("clouds" if you will) to take advantage of the cool stuff those folks have built.  We did this by creating a *proxy*.  Its really just a program that runs alongside ELS that carries out cloud-specific operations using the native interfaces of the particular backend - while keeping those, varying, implementations outside of the core of ELS.

This is where the `proxy` settings in the configuration comes into play.  You need only supply the address of the machine where the proxy is residing, and the TCP port it's listening on.  This is almost always the same machine as ELS so we specify `127.0.0.1` as the address; and `5555` as the port (that's the proxy's default listening port).

## The Proxy
We have a few proxies in the works for the above-mentioned providers - and a couple of others we're not going to talk about right now.  The one that's furtherest along at the time of this writing - i.e. production-ready - is our proxy for Microsoft's Azure Cognitive Services.  We've called it `elsproxyazured`.

You install the Azure proxy just like any of our other Linux software - using an installation package that you download from our artifacts repository or grab from your favorite vendor.  Once installed, the proxy runs as a Linux daemon (hence the `d` at the end of its name) and waits for ELS to talk to it via TCP (remember from above it listens on port `5555` by default).

And just like everything else we make, you need to configure it with a configuration file.  In the case of the Azure proxy, the configuration file is `/etc/elsproxyazured/elsproxyazured_conf.json`.  Here's what it looks like:

```json
{
    "settings": {
        "general":{
            "maxRunSecs":86400
        },
        "networking": {
            "listenPort": 5555
        },
        "metrics": {
            "enabled": false,
            "intervalSecs": 30,
            "directory": ""
        },
        "azure": {
            "authentication": {
                "speech":{
                    "region": "",
                    "key": "",
                    "hosts": {
                        "stt":"",
                        "tts":""
                    },
                    "endpoints": {
                        "stt": "",
                        "tts": ""
                    }
                },
                "translator":{
                    "region": "",
                    "key": "",
                    "baseUrl": ""
                }
            },
            "transcription": {
                "silenceAppendMs": 50
            },
            "translation": {
                "requestTimeoutMs": 5000
            }
        },
        "watchdog": {
            "enabled": true,
            "intervalMs": 2000,
            "hangDetectionMs": 10000,
            "abortOnHang": true,
            "slowExecutionThresholdMs": 500
        }
    }
}
```

- **general.maxRunSecs** : Tells the proxy how long it should run for (seconds) before shutting down and being restarted by the Linux `systemd` manager.  The default of `86400` is 24 hours.  Now, you don't *really* need to have the proxy restart but, because we're using binary, 3rd-party code in the proxy, we figured its best if it restarts every now and again to get the cobwebs out.  (Basically, we don't know exactly what's happening inside an external party's binary code so we get a little paranoid about things like resource leaks, runaway loops, and other nasties we don't know about.)

- **general.networking.listenPort** : The TCP port the proxy must listen on for connections from ELS.
- **general.metrics** : This section deals with capturing of metrics of usage of Azure Cognitive Service.  Metrics are written to rotating text files in CSV format.  See below for details of the CSV data structure.
- **general.metrics.enabled** : Set this to `true` if you want to capture metrics.
- **general.metrics.intervalSecs** : The number of seconds between records being written to the active metrics file.  The default is `30`.
- **general.metrics.directory** : The path to the directory where metrics files are to be written.
- **azure.authentication** : For Azure Cognitive Services, we use the Speech and Translator services.  So, you're going to need authentication information for these two services.  Please check with your Microsoft representative on how to obtain these - as well as the URL required for the Azure Cognitive Services Translation Service.
- **azure.authentication.speech** : This section is authentication information for Azure Cognitive Speech Services.  You'll pretyy much always need the `region` and `key` fields but, then, depending on your Azure setup, you may also need settings for hosts or endpoints to connect to.  This stuff varies depending on your Azure environment so, again, please get with your Microsoft representative for further information. If your Azure environment requires that you connect to particular *host* machines, you'll need to enter that information accordingly.  The `stt` host is for Speech-To-Text (also known as *Automatic Speech Recognition*) while `tts` is for Text-To-Speech (also known as *Speech Synthesis*).  On the other hand, if your environment has custom endpoints, then you'll need to fill in the corresponding endpoint values for `stt` and `tss` in the `endpoints` section.  These two sections are generally needed if you have a custom deployment off Azure Cognitive Services such as a *sovereign cloud*.
- **azure.authentication.translator** : Here you'll need to provide information related to Azure Cognitive Service's **translation** feature.  Note that what is meant by *translation* is translating of *text to text*.  It does not mean translation of *voice* - it's only for text.  However, for ELS to perform voice-to-voice translation, you still need this section filled out as the process of translating voice to voice includes text translation.
- **watchdog.xxxx** : Leave this stuff alone unless instructed otherwise by support personnel.


That's pretty much it as far as ELS and the Azure Cognitive Services proxy go.  We'll update this document with details on our upcoming proxies for Amazon Web Services, Google Cloud, and the like as they become available.

## Metrics CSV files
Metrics are written as [Comma-Seperated Values](https://en.wikipedia.org/wiki/Comma-separated_values) to text files that can be imported into a variety of processing applications such as spreadsheets and databases.  Each CSV record is constructed as follows:

- **date** : The UTC datestamp when the record was written.
- **time** : The UTC timestamp when the record was written.
- **info** : Information about the ELS pipeline source of the record.
- **type** : The type of operation - `transcription`, `translation`, or `synthesis`
- **audioBytesRead** : Number of audio bytes received from Azure Cognitive Services.
- **audioBytesWritten** : Number of audio bytes written to Azure Cognitive Services.
- **textBytesRead** : Number of text bytes received from Azure Cognitive Services.
- **textBytesRead** : Number of text bytes received from Azure Cognitive Services.

Here's an example showing 3 voice-to-voice translations.  The first is for the pipeline named `kitchen`:  
- It's first records shows `10,240` bytes of audio written to Azure Cognitive Services for **transcription**.
- The second record shows `32,000` bytes of audio written, and `11` bytes of text received from **transcription**.
- Next, we see `27` bytes of text written and `11` bytes received for **translation**.
- We then get a **synthesis** record showing `25,200` audio bytes received and `12` bytes of text written.
- Finally, we see a further **synthesis** record showing `29,600` bytes of audio received and `15` bytes of text written.

A similar pattern is seen in the next group for the `staff` pipeline and, another, for the `customers` pipeline.

> Note that the spacing between the groups in this example have been inserted to make reading the example easier.  Also, the example is truncated so you won't see the remainder of the `customers` records.

```javascript
date,time,info,audioBytesRead,audioBytesWritten,textBytesRead,textBytesWritten
"2023-12-18,21:44:42","p-kitchen",transcription,0,10240,0,0
"2023-12-18,21:44:47","p-kitchen",transcription,0,32000,11,0
"2023-12-18,21:44:52","p-kitchen",translation,0,0,27,11
"2023-12-18,21:44:57","p-kitchen",synthesis,25200,0,0,12
"2023-12-18,21:45:02","p-kitchen",synthesis,29600,0,0,15

"2023-12-18,21:45:14","p-staff",transcription,0,3680,0,0
"2023-12-18,21:45:19","p-staff",transcription,0,48000,10,0
"2023-12-18,21:45:24","p-staff",translation,0,0,26,10
"2023-12-18,21:45:29","p-staff",synthesis,26200,0,0,11
"2023-12-18,21:45:34","p-staff",synthesis,29600,0,0,15

"2023-12-18,21:45:40","p-customers",transcription,0,1600,0,0
"2023-12-18,21:45:45","p-customers",transcription,0,88000,15,0
"2023-12-18,21:45:50","p-customers",translation,0,0,23,15
.
.
```

### Using the metrics data
Using the above data is pretty straightforward, but there's a bit of understanding to get comfortable with:

- Text bytes are just that - text.  And, specifically, 8-bit characters. And these represent UTF-8 characters.  Now, for straightforward character sets, UTF-8 generally uses 1 byte to represent one character - such as `A` or `B` or `C`.  For more sophisticated representations - say like Arabic (`عربي`) or Chinese (`汉语;`), more than a single byte is used.  So, one needs to be careful as how you interpret the ELS-reported values of `bytes` vs `characters`.
- Audio in ELS' interaction with Azure Cognitive Services is done in 16-bit samples, with 8,000 samples processed per second.  So, when we see an audio bytes value of, say, `26,200`; it means `26,200` *bytes* (of 8-bits each).  Divide that by 2 to get `13,100` *samples*.  Remembering that there are 8,000 samples in a second; it follows that `13,100 / 8,000` = `1.6375` seconds of audio.

> Yes, of course we could do these calculations inside our software and present CSV records that are easier to read in raw form.  But then we run the risk of losing granularity in the data we report.  So we've opted to present the *really* raw data and let you use it as desired.

## Supported Languages
Different backends (connected via the proxy) have varying degrees of support for languages.  Here's what we have so far.

### Microsoft Azure Cognitive Services:
https://learn.microsoft.com/en-us/azure/cognitive-services/speech-service/language-support?tabs=stt#supported-languages


## But Wait, There's More
We're betting that you're looking at the ELS `lingo.json` file above and thinking to yourself that most of that stuff is really a template with just the definition of sessions, their member groups and, for each group, what its ID and language code is.  You're also maybe wondering how that can be made less of a hassle to configure.

Well we have good news... Go check out our [lmc](https://github.com/rallytac/pub/tree/main/misc/lmc) bash script.  Its a cool little *meta-compiler* that takes a template "meta" file and gennerates the JSON you need.  For example, the JSON from above for our restaurant and bar setups would be written in YAML-like syntax and given to the `lmc` script - resulting in JSON that looks pretty much like above.

Here's an example of that:

```yaml
+bistro-le-souffle
    -waiters-french:fr-FR
    -diners-english:en-US
    -diners-german:de-DE

+las-taberna
    -bartender-spanish:es-ES
    -patrons-italian:it-IT
    -patrons-estonian:et-EE
    -patrons-german:de-DE
    -patrons-zulu:zu-ZA
```

Much cleaner and easier don't you think!?  Check it out, you'll like it - [https://github.com/rallytac/pub/tree/main/misc/lmc](https://github.com/rallytac/pub/tree/main/misc/lmc).