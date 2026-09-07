# Pipeline Architecture

`gstklvplugin` is a set of composable GStreamer building blocks.

## Responsibility map

| Component | Responsibility |
|---|---|
| `klvmetaenc` | standalone JSON → KLV |
| `klvmetadec` | KLV → JSON |
| `klvframeinject` | per-AU KLV + PTS/DTS association |
| `mpegtsmux` | standard MPEG-TS multiplexing |
| `tspmtrewrite` | PMT KLV signalling |
| SRT/UDP/file sink | transport/storage |

## Sender

```mermaid
flowchart LR
    CAM[/"Video source"/] --> ENC["Encoder"]
    ENC --> PARSE["h264parse / h265parse"]
    PARSE --> INJ["klvframeinject"]
    META[/"Telemetry snapshot"/] --> INJ
    INJ -->|video_src| QV["queue"]
    INJ -->|klv_src| QK["queue"]
    QV --> MUX["mpegtsmux"]
    QK --> MUX
    MUX --> PMT["tspmtrewrite"]
    PMT --> OUT[("SRT / UDP / TS file")]

    classDef input fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef plugin fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef metadata fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef infra fill:#37474F,stroke:#90A4AE,color:#FFFFFF,stroke-width:2px;
    classDef output fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class CAM input;
    class META metadata;
    class INJ,PMT plugin;
    class ENC,PARSE,QV,QK,MUX infra;
    class OUT output;
```

`klvframeinject` expects compressed byte-stream, AU-aligned H.264/H.265.

## Receiver

```mermaid
flowchart LR
    IN[("SRT / UDP / TS file")] --> DEMUX["tsdemux"]
    DEMUX -->|video| VP["parser"] --> VD["decoder"] --> VS(["video sink"])
    DEMUX -->|meta/x-klv| KD["klvmetadec"] --> JSON[/"JSON"/]

    classDef transport fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef infra fill:#37474F,stroke:#90A4AE,color:#FFFFFF,stroke-width:2px;
    classDef plugin fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef output fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;
    classDef metadata fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;

    class IN transport;
    class DEMUX,VP,VD infra;
    class KD plugin;
    class VS output;
    class JSON metadata;
```

`tsdemux` pads are dynamic; route by caps.

## Per-AU timestamp contract

```text
video input:  PTS=T, DTS=D
video output: PTS=T, DTS=D
KLV output:   PTS=T, DTS=D
```

This is not the same as ST 0601 Tag 2.

## Metadata update model

Application builds current telemetry JSON → sets `tags-json` → next video AU snapshots it → injector emits matched video/KLV.

The application remains responsible for sensor fusion and measurement-time alignment.

## Standalone JSON/KLV path

```mermaid
flowchart LR
    JSON[/"application/json"/] --> ENC["klvmetaenc"]
    ENC --> KLV[("meta/x-klv")]
    KLV --> DEC["klvmetadec"]
    DEC --> OUT[/"application/json"/]

    classDef input fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef plugin fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef data fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef output fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class JSON input;
    class ENC,DEC plugin;
    class KLV data;
    class OUT output;
```

`klvmetaenc` and `klvframeinject` are alternative KLV producers for different use cases.

## Related

- [[Video-Metadata-Synchronization|Video-Metadata Synchronization]]
- [[MPEG-TS-Metadata-Signaling|MPEG-TS Metadata Signaling]]



## Layered architecture

The most maintainable integration treats the system as layers:

```mermaid
flowchart TD
    SENS["Sensors / telemetry"] --> APP["Application model"]
    APP --> META["ST 0601 metadata snapshot"]
    CAM["Camera / video input"] --> ENC["Video encode + parse"]
    META --> ASSOC["Frame association"]
    ENC --> ASSOC
    ASSOC --> KLV["KLV + video streams"]
    KLV --> MUX["MPEG-TS mux"]
    MUX --> SIGNAL["PMT signalling"]
    SIGNAL --> TRANSPORT["SRT / UDP / file"]
    TRANSPORT --> DEMUX["Receiver demux"]
    DEMUX --> PRESENT["Video presentation + JSON consumer"]

    classDef source fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef plugin fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef metadata fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef signal fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef output fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class SENS,CAM source;
    class APP,ENC,ASSOC,MUX,DEMUX plugin;
    class META,KLV metadata;
    class SIGNAL,TRANSPORT signal;
    class PRESENT output;
```

This separation prevents common design errors such as using network arrival time as Tag 2, using PTS as a UTC timestamp, or assuming a PMT descriptor fixes an incompatible PES payload.

## Sender construction details

### Video branch

`klvframeinject` is intentionally downstream of the codec parser because the element expects byte-stream, Access-Unit-aligned H.264/H.265. The parser is therefore not just cosmetic: it establishes the buffer contract used for frame-level metadata association.

### Metadata branch

`tags-json` is a snapshot-style control interface. The application can update it from telemetry state while the streaming thread keeps processing AUs. The element locks property access while snapshotting state.

### Mux boundary

The video and KLV branches enter `mpegtsmux` as separate elementary streams. Separate queues avoid serialising both branches on one streaming thread.

### Signalling boundary

`tspmtrewrite` operates on an already formed 188-byte MPEG-TS stream. It is not a KLV encoder and should never be placed before the muxer.

## Receiver construction details

`tsdemux` creates pads dynamically. A robust application inspects caps instead of assuming a fixed pad name or ordering.

Typical routing:

```text
video/x-h264  -> queue -> h264parse -> decoder -> video sink
video/x-h265  -> queue -> h265parse -> decoder -> video sink
meta/x-klv    -> queue -> klvmetadec -> appsink/fakesink
```

## Clock and latency ownership

| Layer | Owns what? |
|---|---|
| sensor/application | measurement timestamps and interpolation policy |
| ST 0601 Tag 2 | absolute metadata UTC time |
| GStreamer buffers | media PTS/DTS |
| mux/demux | elementary-stream multiplexing and recovery |
| SRT | retransmission/latency behaviour |
| receiver application | matching/presentation policy |

## Architecture anti-patterns

- putting `klvmetaenc` in front of `klvframeinject`;
- feeding raw video directly into `klvframeinject`;
- updating Tag 2 from receiver arrival time;
- matching metadata and frames by callback count only;
- connecting both injector outputs without queues in a complex live graph;
- assuming `mpegtsmux` alone produces the final desired PMT semantics;
- rewriting `stream_type` without considering PES payload format.

## References

- [doc/plugin_usage_guide.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/plugin_usage_guide.md)
- [doc/code_reference.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/code_reference.md)
- [src/plugins/klvframeinject.c](https://github.com/mkassimi98/gstklvplugin/tree/main/src/plugins/klvframeinject.c)
- [src/plugins/tspmtrewrite.c](https://github.com/mkassimi98/gstklvplugin/tree/main/src/plugins/tspmtrewrite.c)
- [GStreamer `GstBuffer`](https://gstreamer.freedesktop.org/documentation/gstreamer/gstbuffer.html)
- [GStreamer `mpegtsmux`](https://gstreamer.freedesktop.org/documentation/mpegtsmux/mpegtsmux.html)
- [GStreamer `tsdemux`](https://gstreamer.freedesktop.org/documentation/mpegtsdemux/tsdemux.html)

---

For the complete standards and upstream bibliography, see [[References-and-Source-Material|References and Source Material]].
