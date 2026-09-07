# UDP Streaming

UDP uses the same MPEG-TS/KLV architecture as SRT, without SRT recovery/congestion behaviour.

## Python

```bash
python3 examples/udp-pipelines/python/udp_receiver_95tags.py \
  --host 0.0.0.0 --port 5000 --print-summary
```

```bash
python3 examples/udp-pipelines/python/udp_sender_95tags.py \
  --host 127.0.0.1 --port 5000 --count 50
```

Receiver TS caps should correspond to:

```text
video/mpegts, systemstream=true, packetsize=188
```

The examples keep `mpegtsmux alignment=7`.

## C++

```bash
./build-cmake/gstklv_udp_receiver --host 0.0.0.0 --port 5000
./build-cmake/gstklv_udp_sender --host 127.0.0.1 --port 5000 --count 50
```

## Transport note

UDP does not provide retransmission. Packet loss can break TS continuity or encoded video. Use SRT where loss recovery and latency management are required.



## What changes compared with SRT

The KLV, video, mux and PMT layers are identical. Only the transport endpoint changes.

```text
same metadata
same PTS/DTS
same MPEG-TS
same PMT signalling
different network delivery guarantees
```

UDP has no built-in retransmission or congestion recovery. A dropped datagram can remove several 188-byte TS packets, potentially affecting PAT/PMT, KLV, or encoded video.

## Receiver caps

Give `udpsrc` explicit TS caps so downstream typefinding is deterministic:

```text
video/mpegts, systemstream=true, packetsize=188
```

## Datagram sizing

Keeping `mpegtsmux alignment=7` groups 1316 bytes of TS payload per GStreamer output buffer. Actual network MTU and encapsulation should still be considered on the deployment network.

## When UDP is a good fit

- trusted/local networks;
- low-overhead multicast/unicast architectures;
- controlled packet loss;
- systems that already provide reliability elsewhere.

Prefer SRT when packet loss recovery and controllable receive latency are required.

## Troubleshooting packet loss

Use continuity counters and receiver warnings to distinguish:

- source/mux errors;
- network datagram loss;
- demux discontinuity;
- codec decode failure.

Do not "fix" UDP loss by weakening KLV checksum/PMT validation.

## Canonical UDP topology

```mermaid
flowchart LR
    V[/"Encoded video"/] --> MUX["mpegtsmux alignment=7"]
    K[("KLV")] --> MUX
    MUX --> PMT["tspmtrewrite"]
    PMT --> TX["udpsink"]
    TX --> NET[("UDP")]
    NET --> RX["udpsrc + TS caps"]
    RX --> DEMUX["tsdemux"]
    DEMUX --> VO(["Video"])
    DEMUX --> KD["klvmetadec"]
    KD --> J[/"JSON"/]

    classDef source fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef metadata fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef plugin fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef transport fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef output fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;
    class V source;
    class K,J metadata;
    class PMT,KD plugin;
    class MUX,TX,NET,RX,DEMUX transport;
    class VO output;
```

## Unicast, multicast and controlled networks

The repository examples are simple unicast reference pipelines. GStreamer UDP elements can also participate in multicast/network-specific deployments, but multicast group membership, TTL, routing and switch configuration are outside `gstklvplugin`.

## Loss and recovery expectations

A UDP datagram carrying several TS packets can contain any mixture of video, PSI or KLV. Loss is therefore not a "metadata-only" problem. A robust receiver should observe continuity counters, decoder warnings and PMT/PAT availability before blaming KLV parsing.

Repeated PSI and codec parameter sets can improve recovery after loss, but those are transport/video-system design choices outside ST 0601 itself.

## Validation tip

When a UDP stream works locally but not across a network segment, first save the sender output to a TS file and validate the file. If the file is correct, the remaining problem is likely network delivery rather than KLV generation or PMT construction.

## References

- [UDP examples](https://github.com/mkassimi98/gstklvplugin/tree/main/examples/udp-pipelines/)
- [tests/smoke/smoke_udp_loopback.py](https://github.com/mkassimi98/gstklvplugin/tree/main/tests/smoke/smoke_udp_loopback.py)
- [GStreamer `udpsrc`](https://gstreamer.freedesktop.org/documentation/udp/udpsrc.html)
- [GStreamer `udpsink`](https://gstreamer.freedesktop.org/documentation/udp/udpsink.html)
- [GStreamer `GstBaseTsMux`](https://gstreamer.freedesktop.org/documentation/mpegtsmux/GstBaseTsMux.html)

---

For the complete standards and upstream bibliography, see [[References-and-Source-Material|References and Source Material]].
