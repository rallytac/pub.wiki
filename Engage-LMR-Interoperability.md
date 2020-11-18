# ------ WORK IN PROGRESS ------ #

# Vocality
The Vocality LMR gateway has a number of options available for traffic management, streaming, and the like.  In this section, we'll be exploring how to use `engagebridged` as a bridge between Vocality RTP streams and those of Engage.

Here's the basic idea:

A: is the wireless connection from a handheld radio to a donor radio connected to the Vocality gateway.
B: is the wired audio connection from the donor radio to the gateway
C: is the bi-directional RTP stream between the gateway and `engagebridged`
D: is the bi-directional RTP stream between EBS and Engage endpoints

```
            A 
    |. . . . . . . .|
    |               |
---------       ---------  B ---------------     C     ------
| Radio |       | Donor |----| Vocality GW |-----------| EBS |
---------       ---------    ---------------           -------
                                                          |
                                                          | D
                                                          |
                                                  -------------------  
                                                  | Engage Endpoint |
                                                  -------------------                                       
```

What we're going to do is setup `engagebridged` to, quite literally, bridge traffic between (C) and (D).  We're going to do this by having `engagebridged` bridge between what it sees as two *raw* Engage groups/channels.  We're not going to `engagebridged` process the contents of the RTP packets.  Rather, we're simply going to have it forward traffic from (C) to (D) (and the other way of course).

The first thing we're going to do is defined configuration for (C) - which we're going essentially view as a *trunk* connection to the Vocality box.  This trunk is configured as a simple UDP traffic stream with no encryption or any other fancy stuff.  Also, we're going to use *unicast* addresses for this thing - the `rx` and `tx` elements are key here.

Notice how in the configuration below we have an `rx` address of `192.168.1.182`.  This is the IP addresses of the machine running `engagebridged`.  The `tx` address (`192.168.1.19`) is the IP address of the Vocality gateway.  Both are using port `15000` but that's just coincidental - they can be different.

So, what this tells `engagebridged` to do is to listen for incoming traffic on UDP port `15000` on the NIC of the bridging machine.  It also tells `engagebridged` to send outgoing traffic to `192.168.1.19`.

```javascript
      {
         "id": "{1a9ef287-21d1-e811-62f1-94dd9c4757a1}",
         "type": 3,                                                  <---- Type 3 is `raw`
         "name": "Vocality Trunk",
         "rx": { "address": "192.168.1.182", "port": 15000 },        <--- The engagebridged machine
         "tx": { "address": "192.168.1.19", "port": 15000}           <---- The Vocality box
      }
```

Next, we need an Engage group that users are actually going to use.  For this example we're going to have a group named `Moto APX` (because the radio system we're using here is a Motorola APX P25 system).  This group is a run-of-the-mill Engage group with encryption and multicast addresses.

```javascript
    {
         "id": "{a796871f-82e5-aad6-dc95-be325ccf09c3}",
         "type": 3,                                                  <---- Type 3 is `raw`
         "name": "Moto APX",
         "cryptoPassword": "18ECC15EBC43D587653D1FA503AD8E29686488B7AE515E02AE262E0F2523F891",
         "rx": { "address": "239.119.138.104", "port": 52296 },      <---- Plain old multicast 
         "tx": { "address": "239.119.138.104", "port": 52296 }       <----  Plain old multicast
    }
```

So, now we have what we need for `engagebridged` to link `Vocality Trunk` to `Moto APX`.  When we put these two definitions into a bridge, `engagebridged` will take any traffic it receives over unicast from Vocality and steer it out to the multicast where the Engage endpoints are residing.  Similarly, any traffic produced by the Engage endpoints will be forwarded to the Vocality box.

>What's super important here is that the group types are of type `3`.  This tells `engagebridged` not to perform any processing on the contents of the packets - just to treat them as *raw* and forward those packets back and forth between `Vocality Trunk` and `Moto APX`.

Our final bridging definition now looks as follows:

```javascript
{
    "bridges":[
       {
          "id":"{99840657-2d65-4217-af55-82287e1290a5}",
          "groups":[
             "{1a9ef287-21d1-e811-62f1-94dd9c4757a1}",
             "{a796871f-82e5-aad6-dc95-be325ccf09c3}"
          ]
       }        
    ],
 
    "groups": [       
      {
         "id": "{1a9ef287-21d1-e811-62f1-94dd9c4757a1}",
         "type": 3,
         "name": "Vocality Trunk",
         "rx": { "address": "192.168.1.182", "port": 15000 },
         "tx": { "address": "192.168.1.19", "port": 15000}
      },
      {
         "id": "{a796871f-82e5-aad6-dc95-be325ccf09c3}",
         "type": 3,
         "name": "Moto APX",
         "cryptoPassword": "18ECC15EBC43D587653D1FA503AD8E29686488B7AE515E02AE262E0F2523F891",
         "rx": { "address": "239.119.138.104", "port": 52296 },
         "tx": { "address": "239.119.138.104", "port": 52296 }
      }
    ]
 }
 
```

OK, now that we have `engagebridged` doing its thing and forwarding UDP packets between these two groups, we need to have configuration for the Engage endpoints.  Well, that's pretty straightforward.  These guys don't need to know anything more than they have to join a group named `Moto APX` and, magically, they will be chatting back and forth with the APX radios via the gateway.  The group configuration for the endpoints looks as follows:

```javascript
    {
         "id": "{a796871f-82e5-aad6-dc95-be325ccf09c3}",
         "type": 1,                                                  <---- Type 1 is `audio`
         "name": "Moto APX",
         "cryptoPassword": "18ECC15EBC43D587653D1FA503AD8E29686488B7AE515E02AE262E0F2523F891",
         "rx": { "address": "239.119.138.104", "port": 52296 },
         "tx": { "address": "239.119.138.104", "port": 52296 },
         "txAudio": { "encoder": 1, "framingMs": 20 }                <---- Match the vocoder on the Vocality box
      }
```

There are two important differences here in the definition for `Moto APX` for the Engage endpoints vs the definition provided to `engagebridged`.

First, the group type is `1` - meaning that it is an audio group.  Remember, `engagebridged` doesn't want to care about what *type* of group it is - just the addressing and (in this case) the encryption key for `Moto APX`.

Second, we have a `txAudio` element in the JSON telling Engage to use an audio encoder of type `1` (which means G.711 uLaw) and have a RTP framing size of 20ms.  We've set this configuration because we've configured the Vocality talkgroup for G.711 uLaw with 20ms RTP timings.

Once you have this in place, audio flows nicely and everyone's happy.

## Adding Rallypoints to the mix
Now, let's say we're not going to use multicast for `Moto APX` but, instead, go via a Rallypoint - as below:

```
            A 
    |. . . . . . . .|
    |               |
---------       ---------  B ---------------     C     ------
| Radio |       | Donor |----| Vocality GW |-----------| EBS |
---------       ---------    ---------------           -------
                                                          |
                                                          | D
                                                          |
                                                     --------------  
                                                     | Rallypoint |
                                                     --------------
                                                          |
                                                          |
                                                  -------------------  
                                                  | Engage Endpoint |
                                                  -------------------                                       
```

That's super easy to do.  All we need to do is tell `engagebridged` to have it's version of `Moto APX` go via a Rallypoint.  And also tell the same to the Engage endpoints.

The modified `engagebridged` configuration would then look as follows - assuming our Rallypoint is at `demo.rallytac.com`:

```javascript
{
    "bridges":[
       {
          "id":"{99840657-2d65-4217-af55-82287e1290a5}",
          "groups":[
             "{1a9ef287-21d1-e811-62f1-94dd9c4757a1}",
             "{a796871f-82e5-aad6-dc95-be325ccf09c3}"
          ]
       }        
    ],
 
    "groups": [       
      {
         "id": "{1a9ef287-21d1-e811-62f1-94dd9c4757a1}",
         "type": 3,
         "name": "Vocality Trunk",
         "rx": { "address": "192.168.1.182", "port": 15000 },
         "tx": { "address": "192.168.1.19", "port": 15000}
      },
      {
         "id": "{a796871f-82e5-aad6-dc95-be325ccf09c3}",
         "type": 3,
         "name": "Moto APX",
         "cryptoPassword": "18ECC15EBC43D587653D1FA503AD8E29686488B7AE515E02AE262E0F2523F891",
         "rx": { "address": "239.119.138.104", "port": 52296 },
         "tx": { "address": "239.119.138.104", "port": 52296 },
         "rallypoints":[ {"host": {"address":"demo.rallytac.com", "port":7443}} ]      <---- Go via an RP
      }
    ]
 }
 
```

The configuration for the Engage endpoints would be:
```javascript
    {
         "id": "{a796871f-82e5-aad6-dc95-be325ccf09c3}",
         "type": 1,
         "name": "Moto APX",
         "cryptoPassword": "18ECC15EBC43D587653D1FA503AD8E29686488B7AE515E02AE262E0F2523F891",
         "rx": { "address": "239.119.138.104", "port": 52296 },
         "tx": { "address": "239.119.138.104", "port": 52296 },
         "txAudio": { "encoder": 1, "framingMs": 20 },
         "rallypoints":[ {"host": {"address":"demo.rallytac.com", "port":7443}} ]      <---- Go via an RP
      }
```
