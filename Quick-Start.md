# Quick Start

This page takes a fresh checkout from build to a real video + KLV workflow.

## Build and inspect

```bash
git clone https://github.com/mkassimi98/gstklvplugin.git
cd gstklvplugin
git checkout v1.0.2

meson setup build
meson compile -C build
meson test -C build --print-errorlogs
meson devenv -C build
gst-inspect-1.0 --plugin klvplugin
```

Expected factories:

```text
klvmetaenc
klvmetadec
klvframeinject
tspmtrewrite
```

## Full ST 0601.8 exercise

```bash
python3 examples/test_95_tags.py
```

## JSON shape

```json
{
  "2": 1770260492651783,
  "5": 34.5,
  "13": 40.63919,
  "14": -73.92060,
  "15": 486.7,
  "65": 8
}
```

Binary tags use `hex:` or `base64:`.

## SRT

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

## UDP

```bash
python3 examples/udp-pipelines/python/udp_receiver_95tags.py \
  --host 0.0.0.0 --port 5000 --print-summary
```

```bash
python3 examples/udp-pipelines/python/udp_sender_95tags.py \
  --host 127.0.0.1 --port 5000 --count 50
```

## Record and read TS

```bash
python3 examples/ts/python/klv_recorder.py \
  --output examples/ts/recordings/capture.ts --count 50
```

```bash
python3 examples/ts/python/klv_video_reader.py \
  examples/ts/recordings/capture.ts --print-all
```

Verify PMT:

```bash
python3 tools/verify_ts_klv.py \
  examples/ts/recordings/capture.ts --list-all
```

Expected current signalling:

```text
stream_type = 0x06
registration_descriptor = KLVA
metadata_descriptor = present
```

## Next

- [[Pipeline-Architecture|Pipeline Architecture]]
- [[Plugin-Reference|Plugin Reference]]
- [[SRT-Streaming|SRT Streaming]]



## Pre-flight check

Before debugging metadata, make sure the environment itself is healthy:

```bash
gst-inspect-1.0 --exists klvmetaenc
gst-inspect-1.0 --exists klvmetadec
gst-inspect-1.0 --exists klvframeinject
gst-inspect-1.0 --exists tspmtrewrite

test -f "$KLV_TAGS_INI" && echo "registry OK"
```

## What success looks like

A minimal end-to-end run should prove four independent things:

| Layer | Evidence |
|---|---|
| plugin discovery | all four element factories visible |
| ST 0601 registry | `test_95_tags.py` encodes/decodes current Tags 1–95 |
| video/KLV association | sender generates one KLV buffer per compressed video AU |
| TS signalling | verifier reports current `0x06 + KLVA + metadata_descriptor` model |

## Sender/receiver sequence

```mermaid
sequenceDiagram
    participant App as Application
    participant Inj as klvframeinject
    participant Mux as mpegtsmux
    participant PMT as tspmtrewrite
    participant Net as SRT/UDP/File
    participant Demux as tsdemux
    participant Dec as klvmetadec

    App->>Inj: update tags-json
    App->>Inj: next encoded video AU
    Inj-->>Mux: video AU (PTS/DTS)
    Inj-->>Mux: KLV (same PTS/DTS)
    Mux-->>PMT: MPEG-TS
    PMT-->>Net: TS with KLV PMT signalling
    Net-->>Demux: MPEG-TS
    Demux-->>Dec: meta/x-klv
    Dec-->>App: application/json
```

## First production-quality metadata snapshot

For an ST 0601.8-oriented application, start with fields you can source correctly rather than filling dozens with dummy values. A sensible first packet usually includes:

- Tag 2: UTC timestamp in microseconds;
- Tag 5: platform heading if available;
- Tags 13/14/15: sensor position;
- Tag 65: local set version `8`;
- additional fields only when the upstream telemetry source is valid.

Tag 1 is generated internally.

## Quick validation after capture

```bash
python3 tools/verify_ts_klv.py capture.ts --list-all
```

Then inspect decoded metadata with the repository reader. If both work, you have separated **transport signalling** from **KLV semantic decoding**, which makes troubleshooting much easier.

## References

- [Repository Quick Start](https://github.com/mkassimi98/gstklvplugin/blob/main/README.md)
- [doc/examples.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/examples.md)
- [doc/95_tags.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/95_tags.md)
- [doc/plugin_usage_guide.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/plugin_usage_guide.md)
- [GStreamer `mpegtsmux`](https://gstreamer.freedesktop.org/documentation/mpegtsmux/mpegtsmux.html)
- [GStreamer `tsdemux`](https://gstreamer.freedesktop.org/documentation/mpegtsdemux/tsdemux.html)

---

For the complete standards and upstream bibliography, see [[References-and-Source-Material|References and Source Material]].
