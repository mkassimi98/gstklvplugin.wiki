# GStreamer Interoperability

## KLV caps

The repository uses:

```text
meta/x-klv, parsed=true
```

and commonly adds:

```text
stream-format=klv
stream-type=(int)21
```

before `mpegtsmux`. `tspmtrewrite` then emits the current PMT `0x06 + KLVA` representation.

## `klvframeinject` video input

```text
video/x-h264, stream-format=byte-stream, alignment=au
video/x-h265, stream-format=byte-stream, alignment=au
```

## Dynamic demux pads

Route `tsdemux` pads by caps rather than order.

## Working transport model

```mermaid
flowchart LR
    KLV[("Raw KLV")] --> MUX["mpegtsmux"]
    MUX --> PMT["tspmtrewrite"]
    PMT --> TS[("0x06 + KLVA")]
    TS --> DEMUX["tsdemux"]
    DEMUX --> OUT[("meta/x-klv")]

    classDef data fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef plugin fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef signal fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef output fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;
    class KLV data;
    class MUX,DEMUX plugin;
    class PMT,TS signal;
    class OUT output;
```

## Plugin registry

Use a disposable `GST_REGISTRY` in CI/containers to avoid stale blacklist state.

## Caps negotiation is part of the protocol

The plugin's public contract is not only element names. Caps determine whether neighbouring GStreamer elements agree on the buffer representation.

Critical examples:

```text
klvframeinject sink:
  H.264/H.265 byte-stream + AU alignment

klvframeinject KLV source:
  meta/x-klv, parsed=true, stream-format=klv

mpegtsmux KLV sink:
  meta/x-klv, parsed=true

tspmtrewrite:
  video/mpegts, systemstream=true, packetsize=188
```

## Request pads vs dynamic pads

`mpegtsmux` accepts multiple streams through request pads; `tsdemux` exposes streams through dynamic source pads. An application should handle both APIs explicitly instead of depending on autoplugging magic for a standards-sensitive pipeline.

## `alignment=7`

The repository's network examples choose mux alignment `7`. GStreamer documents this as the UDP-oriented packet grouping on `GstBaseTsMux`.

This is a **buffer grouping** setting, not a change to the 188-byte MPEG-TS packet format.

## Clocked sinks

GStreamer schedules clock-synchronised sinks from timestamps/segments. A metadata handoff placed on an unsynchronised sink can run as soon as buffers arrive, which makes terminal output appear early relative to decoded video even when timestamps are correct.

## Plugin discovery and ABI

GStreamer plugins are dynamically loaded shared objects. If the plugin cannot load, inspect:

- architecture;
- GStreamer ABI/version;
- GLib/GStreamer shared-library resolution;
- plugin registry blacklist;
- compiled install path.

## GStreamer version baseline

The project declares GStreamer **1.20 or newer**. When debugging a target, record both the core and relevant plugin versions:

```bash
gst-launch-1.0 --version
gst-inspect-1.0 mpegtsmux
gst-inspect-1.0 tsdemux
gst-inspect-1.0 srtsrc
```

Distribution packaging can split GStreamer modules across multiple packages, so a new core version does not guarantee every encoder, decoder, SRT or MPEG-TS plugin is installed.

## Caps as an interoperability contract

Caps are not just descriptive labels. In this project they communicate assumptions such as:

- KLV buffers are complete/parsed;
- video is byte-stream formatted;
- video buffer alignment is by AU;
- TS packets are 188 bytes.

When a pipeline links only after removing caps filters, that can hide rather than solve an interoperability problem.

## Queue behaviour

Queues create thread boundaries. Configure them deliberately: a leaky video queue combined with a non-leaky metadata queue can destroy the operator-visible relationship even if original PTS values match.

## Typefind vs explicit caps

For network sources, explicit MPEG-TS caps reduce ambiguity and startup variability. For file paths, typefinding may be convenient, but deterministic test pipelines often benefit from explicit media assumptions.

## References

- [GStreamer `mpegtsmux`](https://gstreamer.freedesktop.org/documentation/mpegtsmux/mpegtsmux.html)
- [GStreamer `GstBaseTsMux`](https://gstreamer.freedesktop.org/documentation/mpegtsmux/GstBaseTsMux.html)
- [GStreamer `tsdemux`](https://gstreamer.freedesktop.org/documentation/mpegtsdemux/tsdemux.html)
- [GStreamer `GstBuffer`](https://gstreamer.freedesktop.org/documentation/gstreamer/gstbuffer.html)
- [GStreamer plugin development](https://gstreamer.freedesktop.org/documentation/plugin-development/)
- [doc/plugin_usage_guide.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/plugin_usage_guide.md)

---

For the complete standards and upstream bibliography, see [[References-and-Source-Material|References and Source Material]].
