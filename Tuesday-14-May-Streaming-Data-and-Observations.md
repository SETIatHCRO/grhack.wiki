## Antenna 4J - Streaming 104 MHz BW UDP

**Switch:**

**Source IP:** 

**Destination IP and Port:**


## Antenna 1A - (sma) on Tuning C ##


**Observing Cycles every hour**
Time logs show that changing sources takes about 90 seconds. Changing sources *and* tuning takes about 150 seconds, e.g., data for 0329+54 are good at about XX:12:30.

| Time   |      Source      |  Center Tuning Frequency |
|----------|:-------------:|------:|
|   XX:00   |   GPS Satellite |     1570 MHz    |
|   XX:10   |   0329+54       |     1400 MHz    |
|   XX:20   |   Crab Pulsar   |     1400 MHz    |
|   XX:30   |   Cas A         |     1400 MHz    |
|   XX:40   |   W3OH          |     1400 MHz    |
|   XX:50   |   W3OH          |     6660 MHz    |

**Beamformer Packet Data Format**

Data are streamed in 4160 byte packets consisting of a 64 byte header (described below) and 4096 bytes of time-series payload, as 2048 complex time samples (8br+8bi). The packet rate is 51.2 kHz, for a total sample rate of 51.2 kHz * 2048 = 104.8576 MHz. Streaming data look like:

<64 byte header><4096 bytes data><64 byte header><4096 bytes data><64 byte header><4096 bytes data>....

**Beamformer Packet Header**
```
typedef struct _packetHeader
{
        uint8_t group, version, bitsPerSample, binaryPoint;
        uint32_t order;
        uint8_t type, streams, polCode, hdrLen;
        uint32_t src;
        uint32_t chan;
        uint32_t seq;
        double freq;
        double sampleRate;
        float usableFraction;
        float reserved;
        uint64_t absTime;
        uint32_t flags;
        uint32_t len;
}PacketHeader;
```
**Proposed commands for GNU Radio control block**
```
ssh obs@tumulus

ataephem <source name>

  ataephem casa
  java.lang.RuntimeException: Could not generate DH keypair
  some unhandled exception - Invalid NORAD number: -1
  AntUtil: Found casa at ra,dec = 23.39077778,58.80777778
  Writing ephemeris to file casa.ephem.

  ataephem xxx
  java.lang.RuntimeException: Could not generate DH keypair
  some unhandled exception - Invalid NORAD number: -1
  The source, xxx, was not found or no tracks generated.


atatrackephem <ant name> <source name>
atagetazel <ant name>
atasetazel <ant name> <az> el>
atasetskyfreq c <freq in MHz>
atagetskyfreq c
atagetradec <ant name>
atasetfocus <ant name> <freq in MHz>
autoattenall.sh
```
```
atalistants -l
1a 1b 1c 1d 1e 1f 1g 1h 1j 1k 
2a 2b 2c 2d 2e 2f 2h 2g 2j 2k 2l 2m 
3c 3d 3e 3f 3g 3h 3j 3l 
4e 4f 4g 4h 4j 4k 4l 
5b 5c 5e 5g 5h 
```

