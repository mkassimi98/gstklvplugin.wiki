# Python and C++ Integration

The plugin is C11, but GStreamer applications can integrate it from Python, C or C++.

## Python `tags-json`

```python
import json
import time

payload = {
    "2": int(time.time() * 1_000_000),
    "5": 120.0,
    "13": 40.7128,
    "14": -74.0060,
    "15": 500.0,
    "65": 8,
}
inject.set_property("tags-json", json.dumps(payload))
```

## C++ `tags-json`

```cpp
std::ostringstream oss;
oss << "{"
    << "\"2\":" << static_cast<unsigned long long>(g_get_real_time()) << ","
    << "\"5\":120.0,"
    << "\"13\":40.7128,"
    << "\"14\":-74.0060,"
    << "\"15\":500.0,"
    << "\"65\":8"
    << "}";
g_object_set(inject, "tags-json", oss.str().c_str(), nullptr);
```

## Receiver integration

`tsdemux` exposes dynamic pads. Route video caps to the decoder branch and `meta/x-klv` to `klvmetadec`.

Read decoded JSON with `appsink` or a handoff sink. Keep presentation-sensitive output clocked.

## Deployment

Set `KLV_TAGS_INI` explicitly unless using the normal installed registry location.



## Application architecture

A typical embedded application has at least three concerns:

```mermaid
flowchart LR
    TEL["Telemetry thread"] --> STATE[(Shared metadata state)]
    STATE --> APP["GStreamer control code"]
    CAM["Video pipeline"] --> INJ["klvframeinject"]
    APP --> INJ
    INJ --> PIPE["Mux / transport"]

    classDef source fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef data fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef plugin fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef output fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class TEL,CAM source;
    class STATE data;
    class APP,INJ plugin;
    class PIPE output;
```

The telemetry thread should not manually manipulate the streaming thread's buffers. Update application state / element properties and let the GStreamer streaming thread process AUs normally.

## Bus handling

Every real application should monitor the `GstBus` for:

- `ERROR`;
- `WARNING`;
- `EOS`;
- state changes during startup/debugging.

Many "KLV bugs" are actually an upstream caps negotiation or missing-plugin error already reported on the bus.

## `appsrc` / `appsink`

For standalone JSON/KLV integration:

- use `appsrc` to push `application/json` into `klvmetaenc`;
- use `appsink` to receive KLV or decoded JSON;
- set time format/timestamps deliberately if the metadata is part of a timed graph.

## Dynamic `tsdemux` pads

Connect to the demuxer's pad-added signal and inspect caps before linking.

Pseudocode:

```text
if caps start with video/x-h264:
    link video branch
elif caps start with video/x-h265:
    link video branch
elif caps start with meta/x-klv:
    link metadata branch
```

## Error handling for `tags-json`

Treat JSON generation as an application boundary:

- serialize integer timestamps as integer text;
- keep keys numeric;
- validate raw `hex:` strings have an even number of hexadecimal digits;
- validate Base64 at the producer boundary;
- avoid NaN/Infinity values that are not standard JSON numbers.

## C/C++ ownership

When using GStreamer/GLib APIs directly, follow normal refcount and mapped-buffer lifetime rules. Do not retain pointers into a `GstMapInfo` after unmapping the buffer.

## Recommended application architecture

Keep telemetry acquisition, metadata model construction and GStreamer pipeline control separate:

```mermaid
flowchart LR
    SENS["GNSS / INS / payload"] --> MODEL["Application telemetry model"]
    MODEL --> JSON["ST 0601 JSON snapshot"]
    JSON --> GST["GStreamer element properties / appsrc"]
    GST --> PIPE["gstklvplugin pipeline"]

    classDef source fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef app fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef plugin fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    class SENS source;
    class MODEL,JSON app;
    class GST,PIPE plugin;
```

This keeps JSON/KLV concerns out of sensor drivers and keeps physical sensor semantics out of the GStreamer element.

## Error handling

Applications should listen to the GStreamer bus and treat `ERROR`, `WARNING`, `EOS` and state-change failures as first-class events. Standards-related warnings such as checksum mismatch should be surfaced to the application policy rather than disappearing in console logs.

## Dynamic-pad safety

When handling `tsdemux`'s `pad-added` signal:

1. query current caps;
2. inspect the structure name;
3. link only to the matching branch;
4. reject/ignore unexpected pads deliberately;
5. handle link failures.

Do not assume the first pad is video or that pad creation order is stable.

## 64-bit timestamps in language bindings

Preserve Tag 2/72 as integer types. Python naturally supports large integers; in C++ use an unsigned 64-bit representation and avoid intermediate `double` conversion.

## Thread ownership

UI, telemetry and GStreamer streaming threads may be different. Property updates on `klvframeinject` are internally snapshotted, but the application should still design a clear ownership model for its own telemetry structures and UI state.

## References

- [doc/plugin_usage_guide.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/plugin_usage_guide.md)
- [Python/C++ examples](https://github.com/mkassimi98/gstklvplugin/tree/main/examples/)
- [GStreamer `appsrc`](https://gstreamer.freedesktop.org/documentation/app/appsrc.html)
- [GStreamer `appsink`](https://gstreamer.freedesktop.org/documentation/app/appsink.html)
- [GStreamer `GstBuffer`](https://gstreamer.freedesktop.org/documentation/gstreamer/gstbuffer.html)

---

For the complete standards and upstream bibliography, see [[References-and-Source-Material|References and Source Material]].
