# Video-Metadata Synchronization

`klvframeinject` copies PTS/DTS from each incoming compressed video AU to its generated KLV buffer.

## Different time domains

```mermaid
flowchart TD
    TIME["Time"] --> UTC["Absolute metadata time"]
    TIME --> MEDIA["Media timeline"]
    UTC --> TAG2["ST 0601 Tag 2"]
    MEDIA --> PTS["GstBuffer PTS / DTS"]

    classDef root fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef absolute fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef media fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef detail fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;

    class TIME root;
    class UTC absolute;
    class MEDIA media;
    class TAG2,PTS detail;
```

- Tag 2: Unix UTC microseconds.
- PTS/DTS: GStreamer nanosecond media timeline.

## Per-AU contract

```text
incoming video AU: PTS=T, DTS=D
video_src:         PTS=T, DTS=D
klv_src:           PTS=T, DTS=D
```

Do not pair data solely by callback arrival order.

## Sensor alignment is separate

The application decides how GNSS, INS and payload samples are time-aligned before updating `tags-json`.

## v1.0.2 fallback warning

`use-system-time` is a convenience path using Unix seconds. Production ST 0601 code should set Tag 2 explicitly in microseconds.

## PTS, DTS and running time

`GstBuffer` PTS/DTS are timestamps in the pipeline's media-time domain. GStreamer also applies Segment information to map timestamps into **running time**, which is what clocked sinks use for scheduling.

This matters on the receiver: two buffers can have a meaningful timestamp relationship even when the KLV callback executes earlier than the decoded video callback.

## Decode reordering

Compressed video can have decode order different from presentation order. Preserving both timestamps avoids the false assumption that `DTS == PTS` for every encoded stream.

The metadata association the plugin creates is therefore:

```text
video AU PTS/DTS
       ↕
generated KLV PTS/DTS
```

not simply "metadata number N belongs to frame number N".

## Network transport does not redefine metadata time

Suppose a frame/metadata pair corresponds to UTC `T0`, but SRT buffering delivers it 125 ms later. The ST 0601 timestamp should still describe `T0`; transport latency belongs to the network/media pipeline, not the original sensor event.

## Receiver pacing strategy

For human-visible demonstrations:

- keep the video sink clock-synchronised;
- keep the metadata sink/handler clock-synchronised when possible;
- avoid a leaky video queue paired with an unthrottled metadata print path;
- use summary output when terminal I/O itself becomes a source of jitter.

For machine processing, use PTS/running-time matching rather than relying on terminal print order.

## Sensor timestamp architecture

A production UAV stack often has multiple clocks:

```text
GNSS PPS / UTC
autopilot monotonic clock
camera capture clock
mission computer system clock
GStreamer clock
```

`gstklvplugin` does not discipline these clocks. The application must decide how measurements are mapped into a common time reference before constructing the metadata snapshot.

## Timestamp-generation recommendation

Use the most authoritative timestamp closest to the measurement/capture event:

1. GNSS/PTP-disciplined capture/telemetry time if available;
2. a calibrated system-clock mapping;
3. current system time only as a low-accuracy fallback.

Then serialize Tag 2 in microseconds and keep GStreamer timestamps in their native media timeline.

## PTS, DTS, segment time and wall clock

GStreamer exposes several related timing concepts. For this plugin, the key point is that a `GstBuffer` PTS/DTS is interpreted within the active segment/media timeline, not automatically as Unix epoch time.

A receiver should therefore avoid code such as:

```text
utc_us = pts_ns / 1000
```

unless it has explicitly established an epoch mapping. In most pipelines, that conversion is meaningless.

## Decode reordering

Compressed video can have different decode and presentation order. That is why the element copies **both** PTS and DTS rather than assuming they are always identical. Receivers concerned with what the operator sees should normally associate metadata with **presentation time**.

## Network arrival time is a third clock

A packet captured at UTC time `A`, assigned media PTS `T`, and received at wall-clock time `B` has three different timestamps with different purposes:

| Time | Meaning |
|---|---|
| ST 0601 Tag 2 | absolute metadata/capture time |
| PTS/DTS | media scheduling / frame association |
| arrival time | transport/network observation time |

Network jitter or SRT buffering changes arrival time; it should not rewrite the original capture metadata time.

## Receiver matching strategy

A robust receiver pipeline keeps video and metadata branch timestamps intact and allows the GStreamer clock/sinks to schedule them. An application that needs explicit frame/metadata objects can maintain a small timestamp-indexed buffer and match within an application-defined tolerance.

Do not assume:

```text
next KLV callback == next displayed video callback
```

because decode reordering, queueing and sink scheduling can change callback order.

## Common UTC sources

Systems needing meaningful Tag 2 values typically derive them from a disciplined time source such as GNSS, PTP, NTP or another mission clock architecture. `gstklvplugin` does not discipline the host clock; it only encodes the time value supplied by the application.

## Synchronisation acceptance questions

Before calling a system "frame-synchronised", define:

- what physical event Tag 2 represents;
- maximum allowed sensor-to-frame age;
- whether values are sampled, interpolated or extrapolated;
- how PTS is generated upstream;
- how receiver display latency is handled;
- what tolerance is acceptable when matching metadata to decoded frames.

The plugin solves the **media association** part, not the complete sensor time-transfer problem.

## References

- [GStreamer `GstBuffer` timestamp API](https://gstreamer.freedesktop.org/documentation/gstreamer/gstbuffer.html)
- [src/plugins/klvframeinject.c](https://github.com/mkassimi98/gstklvplugin/tree/main/src/plugins/klvframeinject.c)
- [doc/plugin_usage_guide.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/plugin_usage_guide.md)
- [doc/srt_pipelines.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/srt_pipelines.md)
- [MISB ST 0601.8 PDF](https://upload.wikimedia.org/wikipedia/commons/1/19/MISB_Standard_0601.pdf)

---

For the complete standards and upstream bibliography, see [[References-and-Source-Material|References and Source Material]].
