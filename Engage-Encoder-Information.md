# G.711
- Coding delay of 0.2ms
- RTP packetization is modulus 20ms
- Max RTP packetization is 60ms

|Codec|Value|Default RTP Payload ID|
|-|-|-|
|G.711 ulaw @ 64kbps|1|0|
|G.711 alaw @ 64kbps|2|8|

# GSM
- Coding delay of 2.3ms
- RTP packetization is fixed at 20ms

|Codec|Value|RTP Payload ID|
|-|-|-|
|GSM 6.10 @ 13.3kbps|3|3|2.3ms|RTP fixed at 30ms|

# G.729A (As of Engage 1.240.9080)
- Coding delay of 0.1ms
- RTP packetization is modulus 10ms
- Max RTP packetization is 80ms

|Codec|Value|Default RTP Payload ID|
|-|-|-|
|G.729A @ 8kbps|4|18

# Linear/Raw PCM
- RTP packetization is modulus 10ms
- Max RTP packetization is 60ms
- Samples are encoded as signed, 16-bit integers in Little Endian format

|Codec|Value|Default RTP Payload ID|
|-|-|-|
|Linear PCM @ 128kbps|5|99|

# AMR Narrowband
- Coding delay of 2.5ms
- RTP packetization is fixed at 20ms

|Codec|Value|Default RTP Payload ID|
|-|-|-|
|AMR Narrowband @ 4.75kbps|10|122
|AMR Narrowband @ 5.15kbps|11|122
|AMR Narrowband @ 5.9kbps|12|122
|AMR Narrowband @ 6.7kbps|13|122
|AMR Narrowband @ 7.4kbps|14|122
|AMR Narrowband @ 7.95kbps|15|122
|AMR Narrowband @ 10.2kbps|16|122
|AMR Narrowband @ 12.2kbps|17|122

# Opus
- Coding delay of 0.9ms
- Max RTP packetization is 100ms

|Codec|Value|Default RTP Payload ID|
|-|-|-|
|Opus @ 6kbps|20|118|
|Opus @ 8kbps|21|118|
|Opus @ 10kbps|22|118|
|Opus @ 12kbps|23|118|
|Opus @ 14kbps|24|118|
|Opus @ 16kbps|25|118|
|Opus @ 18kbps|26|118|
|Opus @ 20kbps|27|118|
|Opus @ 22kbps|28|118|
|Opus @ 24kbps|29|118|

# Speex 
- Coding delay of 20ms
- RTP packetization is modulus 20ms
- Max RTP packetization is 60ms
- Available with Engage 1.208.9046 onward

|Codec|Value|Default RTP Payload ID|
|-|-|-|
|Speex Narrowband @ 2.15kbps|30|97|
|Speex Narrowband @ 3.95kbps|31|97|
|Speex Narrowband @ 5.95kbps|32|97|
|Speex Narrowband @ 8kbps|33|97|
|Speex Narrowband @ 11kbps|34|97|
|Speex Narrowband @ 15kbps|35|97|
|Speex Narrowband @ 18.2kbps|36|97|
|Speex Narrowband @ 24.6kbps|37|97|

# Codec2 (**EXPERIMENTAL**)
- Coding delay varies based on encoder
- RTP packetization varies based on encoder
- Available with Engage 1.212.9050 onward
- More information on [Wikipedia](https://en.wikipedia.org/wiki/Codec_2)

|Codec|Value|Default RTP Payload ID|
|-|-|-|
|Codec2 @ 0.45kbps|40|88|
|Codec2 @ 0.7kbps|41|87|
|Codec2 @ 1.2kbps|42|85|
|Codec2 @ 1.3kbps|43|84|
|Codec2 @ 1.4kbps|44|83|
|Codec2 @ 1.6kbps|45|82|
|Codec2 @ 2.4kbps|46|81|
|Codec2 @ 3.2kbps|47|80|

# MELPe
- Coding delay varies based on encoder
- RTP packetization varies based on encoder
- Available with Engage 1.212.9050 onward
- More information on [Wikipedia](https://en.wikipedia.org/wiki/Mixed-excitation_linear_prediction)

|Codec|Value|Default RTP Payload ID|
|-|-|-|
|MELPe @ 0.6kbps|50|79|
|MELPe @ 1.2kbps|51|78|
|MELPe @ 2.4kbps|52|77|
