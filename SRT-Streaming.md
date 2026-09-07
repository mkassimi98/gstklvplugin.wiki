# SRT Streaming

The SRT examples transport video + KLV as one MPEG-TS stream.

## Python

Receiver first:

```bash
python3 examples/srt-pipelines/python/srt_receiver_95tags.py \
  --host 127.0.0.1 --port 5000 --print-summary
```

Sender:

```bash
python3 examples/srt-pipelines/python/srt_sender_95tags.py \
  --host 0.0.0.0 --port 5000 --count 50
```

## Repository tuning

```text
mpegtsmux alignment=7
7 × 188 = 1316 bytes
srtsrc blocksize=1316
latency=125
```

The receivers keep video and metadata output clock-synchronised.

## C++

```bash
cmake -S . -B build-cmake -DGSTKLVPLUGIN_BUILD_EXAMPLES=ON
cmake --build build-cmake
./build-cmake/gstklv_srt_receiver --host 127.0.0.1 --port 5000
./build-cmake/gstklv_srt_sender --host 0.0.0.0 --port 5000 --count 50
```

## Troubleshooting

If KLV prints but video does not, verify alignment/blocksize and use an explicit parser/decoder. If logs drift, check sink sync and asymmetric/leaky queues.



## Why MPEG-TS over SRT

SRT handles reliable low-latency transport over UDP, while MPEG-TS keeps video and KLV in one multiplexed program. `gstklvplugin` remains responsible for metadata generation/signalling; the GStreamer SRT plugin provides the network transport.

## 1316-byte transport choice

The repository uses:

```text
7 TS packets × 188 bytes = 1316 bytes
```

GStreamer's `GstBaseTsMux` explicitly documents alignment `7` as the UDP-streaming-oriented choice. The same chunking has proven reliable in the repository's SRT examples.

## Listener/caller roles

SRT supports different connection modes. The repository examples expose host/port options around the chosen sender/receiver role; do not confuse the socket role with the media direction.

When deploying across NAT/firewalls, verify:

- which side listens;
- which side initiates;
- the UDP port is allowed;
- container port publishing uses UDP;
- SRT latency matches both endpoints.

## Latency vs synchronisation

Increasing SRT latency changes end-to-end delay but should not change the relative video/KLV PTS relationship. If metadata appears ahead of video, look at receiver sink synchronisation and decode latency before changing Tag 2.

## Headless operation

On CI/servers, use the example's headless mode or a non-display sink. A missing X/Wayland sink can make it look as if transport failed even when KLV and video elementary streams are arriving.

## Validation workflow

1. start receiver;
2. start sender;
3. capture TS if needed with `capture_ts_from_srt.py`;
4. verify PMT with `verify_ts_klv.py`;
5. inspect receiver pad creation;
6. compare KLV/video timestamps.

## Canonical live topology

```mermaid
flowchart LR
    CAM[/"Video source"/] --> ENC["H.264 encoder"]
    ENC --> PARSE["h264parse"]
    PARSE --> INJ["klvframeinject"]
    META[/"tags-json"/] --> INJ
    INJ -->|video_src| QV["queue"]
    INJ -->|klv_src| QK["queue"]
    QV --> MUX["mpegtsmux alignment=7"]
    QK --> MUX
    MUX --> PMT["tspmtrewrite"]
    PMT --> SINK["srtsink"]
    SINK --> NET[("SRT over UDP")]
    NET --> SRC["srtsrc"]
    SRC --> DEMUX["tsdemux"]
    DEMUX -->|video| VIDEO(["Decoded video"])
    DEMUX -->|KLV| KDEC["klvmetadec"]
    KDEC --> JSON[/"JSON"/]

    classDef source fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef plugin fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef metadata fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef infra fill:#37474F,stroke:#90A4AE,color:#FFFFFF,stroke-width:2px;
    classDef signal fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef output fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;
    class CAM source;
    class META,JSON metadata;
    class INJ,PMT,KDEC plugin;
    class ENC,PARSE,QV,QK,MUX,SINK,SRC,DEMUX infra;
    class NET signal;
    class VIDEO output;
```

## Example sender settings that matter

The repository integration guide records the SRT combination that proved reliable for the demo pipelines:

```text
mpegtsmux alignment=7
srtsink latency=125 sync=false async=false wait-for-connection=false
srtsrc blocksize=1316 latency=125
```

These are **example integration settings**, not KLV-standard requirements. Tune SRT latency for the real network and application latency budget.

## Metadata update rate

`klvframeinject` produces one KLV buffer per encoded AU. The telemetry source does not have to update at video rate: the next AU snapshots whatever metadata state is current. If the physical sensor update rate is lower than the frame rate, the application should decide whether repeated samples, interpolation or another time-alignment policy is appropriate.

## Operational verification

For a deployment test, verify all four layers separately:

1. `gst-inspect-1.0` sees the plugin;
2. sender creates video and KLV buffers with matching media timestamps;
3. captured MPEG-TS contains the expected KLV PMT entry;
4. receiver creates both video and `meta/x-klv` pads.

Capture the actual transport stream when debugging interoperability instead of inferring PMT state from application logs.

## Security note

SRT transport features do not replace application-level trust policy for the metadata itself. ST 0601 Tag 1 is an error-detection checksum, not cryptographic authentication. See [[Security-and-Robustness|Security and Robustness]].

## References

- [doc/srt_pipelines.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/srt_pipelines.md)
- [SRT examples](https://github.com/mkassimi98/gstklvplugin/tree/main/examples/srt-pipelines/)
- [tools/capture_ts_from_srt.py](https://github.com/mkassimi98/gstklvplugin/tree/main/tools/capture_ts_from_srt.py)
- [GStreamer `srtsink`](https://gstreamer.freedesktop.org/documentation/srt/srtsink.html)
- [GStreamer `srtsrc`](https://gstreamer.freedesktop.org/documentation/srt/srtsrc.html)
- [GStreamer `GstBaseTsMux` alignment](https://gstreamer.freedesktop.org/documentation/mpegtsmux/GstBaseTsMux.html)

---

For the complete standards and upstream bibliography, see [[References-and-Source-Material|References and Source Material]].
