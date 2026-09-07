# klvframeinject

Live per-AU metadata generator with one sink and two outputs.

## Caps

```text
sink:
video/x-h264, stream-format=byte-stream, alignment=au
video/x-h265, stream-format=byte-stream, alignment=au

video_src: same encoded video
klv_src:   meta/x-klv, parsed=true, stream-format=klv
```

## Properties

| Property | Default | Role |
|---|---:|---|
| `latitude` | 0.0 | fallback Tag 13 |
| `longitude` | 0.0 | fallback Tag 14 |
| `heading` | 0.0 | fallback Tag 5 |
| `altitude` | 1000.0 | fallback Tag 15 |
| `timestamp` | 0 | fallback timestamp |
| `use-system-time` | true | convenience time fallback |
| `tags-json` | empty | full JSON metadata snapshot |

## Per-frame contract

```mermaid
flowchart LR
    AU[/"Video AU"/] --> INJ["klvframeinject"]
    META[/"Current tags-json"/] --> INJ
    INJ --> V["video_src"]
    INJ --> K["klv_src"]
    V --> VT["PTS=T DTS=D"]
    K --> KT["PTS=T DTS=D"]

    classDef input fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef metadata fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef plugin fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef timing fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    class AU input;
    class META metadata;
    class INJ plugin;
    class V,K,VT,KT timing;
```

Fallback mode emits Tags 2/5/13/14/15 only.

## v1.0.2 warnings

- `use-system-time` returns Unix seconds while Tag 2 requires microseconds;
- current checksum coverage is not the full normative ST 0601 range;
- fallback mode does not add Tag 65.

Use explicit `tags-json` for production metadata.



## Why this is a custom `GstElement`

A normal one-in/one-out transform is not sufficient because the element must produce **two correlated streams**:

1. the original compressed video;
2. a newly generated KLV buffer.

The custom element design lets both outputs be stamped from the exact same incoming `GstBuffer`.

## Metadata snapshot thread-safety

The element protects its configurable state with a `GMutex`. When a video AU arrives it snapshots:

```text
latitude
longitude
heading
altitude
timestamp / use-system-time
tags-json
```

The application can therefore update properties from another thread without constructing a KLV packet itself.

## `tags-json` parsing

The current injector parser accepts numeric fields and quoted string fields. `hex:` and `base64:` string prefixes are converted to raw bytes. Tags are then sorted numerically before encoding.

The current code only accepts tag IDs in the declared ST 0601.8 range `1..95` and skips undefined registry entries.

## Fallback mode

Fallback mode is designed for smoke tests and simple demos. It is intentionally small and does not attempt to be a complete ST 0601.8 packet authoring policy.

Current fallback set:

```text
Tag 2  timestamp
Tag 5  heading
Tag 13 latitude
Tag 14 longitude
Tag 15 altitude
```

For production, use `tags-json`.

## Event/caps behaviour

The sink receives normal stream events and the element exposes video caps matching the accepted H.264/H.265 byte-stream AU formats. The KLV source advertises parsed KLV with `stream-format=klv`.

## Current checksum limitation

The implementation currently builds Local Set TLVs first, calculates BCC over the TLV area before the checksum tag, and only afterwards constructs the outer UL + BER Length wrapper.

That does not match the complete ST 0601.8 checksum coverage. This is a known v1.0.2 implementation gap, not a recommended checksum variant.

## Timestamp limitation

The `timestamp` property description and `use-system-time` fallback are seconds-based. ST 0601 Tag 2 is microseconds. Explicitly set Tag 2 in `tags-json` for production metadata.

## Recommended application pattern

```python
# Update the next metadata snapshot.
inject.set_property("tags-json", json.dumps(tags))

# The next compressed AU arriving on the sink pad snapshots that state.
```

Set an initial `tags-json` before the pipeline reaches PLAYING if the first video AU must already carry metadata.

## Why AU alignment matters

The element associates **one input encoded Access Unit** with one metadata snapshot. If upstream buffers contain partial AUs or arbitrary byte chunks, the one-buffer/one-picture assumption no longer holds. `h264parse` / `h265parse` should therefore normalize the stream before injection.

## Event propagation

Normal stream/timeline events such as segment and EOS must reach both output branches so that muxers and downstream elements can reason about both streams as part of the same pipeline lifetime. Caps are branch-specific because the two outputs represent different media types.

## Metadata cadence examples

| Sensor / source | Example rate | Video 30 fps behaviour |
|---|---:|---|
| GNSS | 10 Hz | several frames may reuse the newest GNSS sample |
| INS | 100 Hz | application may select/interpolate sample near frame time |
| payload state | event driven | current state persists until updated |

The plugin snapshots state; it does not invent interpolation semantics.

## Production checklist

Before using the element in a standards-sensitive deployment:

- provide Tag 2 explicitly in microseconds;
- provide Tag 65 where the profile requires it;
- validate the current checksum limitation against your receiver expectations;
- verify the registry file deployed with the binary;
- ensure PTS/DTS are meaningful upstream;
- capture and inspect the resulting TS/KLV bytes.

## References

- [src/plugins/klvframeinject.c](https://github.com/mkassimi98/gstklvplugin/tree/main/src/plugins/klvframeinject.c)
- [include/gstklv/klvframeinject.h](https://github.com/mkassimi98/gstklvplugin/tree/main/include/gstklv/klvframeinject.h)
- [doc/plugin_usage_guide.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/plugin_usage_guide.md)
- [GStreamer `GstBuffer`](https://gstreamer.freedesktop.org/documentation/gstreamer/gstbuffer.html)
- [MISB ST 0601.8 PDF](https://upload.wikimedia.org/wikipedia/commons/1/19/MISB_Standard_0601.pdf)

---

For the complete standards and upstream bibliography, see [[References-and-Source-Material|References and Source Material]].
