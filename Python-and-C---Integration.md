# Python and C++ Integration

`gstklvplugin` is implemented as a native GStreamer plugin in C11, but applications are not required to be written in C.

Once the shared library is visible to GStreamer, it can be controlled through the normal GStreamer APIs from:

- Python through GObject Introspection / PyGObject;
- C;
- C++;
- or any other language exposing compatible GStreamer bindings.

This page focuses on the **Python and C++ integration patterns used by the repository itself**.

> [!NOTE]
> If you only want to run the existing applications, start with:
>
> - [[SRT Streaming]]
> - [[UDP Streaming]]
> - [[MPEG-TS Recording]]
>
> This page is intended for developers embedding `gstklvplugin` into their own application.

---

# 1. Integration architecture

A typical application sits above GStreamer and updates telemetry independently from the streaming graph.

```mermaid
flowchart LR
    APP["Python / C++ application"]

    GNSS[/"GNSS"/] --> APP
    INS[/"INS / autopilot"/] --> APP
    PAYLOAD[/"Payload state"/] --> APP

    APP -->|"tags-json"| INJ["klvframeinject"]

    CAMERA[/"Video"/] --> ENC["Encoder + parser"]
    ENC --> INJ

    INJ -->|video_src| MUX["mpegtsmux"]
    INJ -->|klv_src| MUX

    MUX --> PMT["tspmtrewrite"]
    PMT --> TRANSPORT[("SRT / UDP / TS file")]

    classDef source fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef app fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef plugin fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef infra fill:#37474F,stroke:#90A4AE,color:#FFFFFF,stroke-width:2px;
    classDef output fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class GNSS,INS,PAYLOAD,CAMERA source;
    class APP app;
    class INJ,PMT plugin;
    class ENC,MUX infra;
    class TRANSPORT output;
```

The application normally does **not** construct ST 0601 binary packets itself.

Instead:

```text
application telemetry
        │
        ▼
flat JSON
        │
        ▼
gstklvplugin
        │
        ▼
ST 0601 KLV
```

---

# 2. Choose the correct integration path

There are three main patterns.

```mermaid
flowchart TD
    START(["Application requirement"])

    START --> RAW{"Metadata only?"}
    START --> VIDEO{"Metadata associated with video?"}
    START --> DECODE{"Receiving existing KLV?"}

    RAW --> ENC["klvmetaenc"]
    VIDEO --> INJ["klvframeinject"]
    DECODE --> DEC["klvmetadec"]

    INJ --> TS{"MPEG-TS?"}
    TS -->|Yes| PMT["mpegtsmux + tspmtrewrite"]
    TS -->|No| DIRECT["Consume video/KLV pads directly"]

    classDef start fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef decision fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef plugin fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef output fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class START start;
    class RAW,VIDEO,DECODE,TS decision;
    class ENC,INJ,DEC,PMT plugin;
    class DIRECT output;
```

### `klvmetaenc`

Use when the application already produces standalone JSON buffers and needs:

```text
application/json → meta/x-klv
```

### `klvmetadec`

Use when the application receives complete KLV packets and wants:

```text
meta/x-klv → application/json
```

### `klvframeinject`

Use when metadata must be associated with compressed video Access Units.

This is the recommended path for the SRT, UDP and MPEG-TS Motion Imagery workflows in this repository.

---

# 3. Runtime prerequisites

The plugin must first be visible to GStreamer.

For a build-tree development environment:

```bash
export GST_PLUGIN_PATH="$PWD/build/src:$GST_PLUGIN_PATH"
export KLV_TAGS_INI="$PWD/data/stanag4609_tags.ini"
```

or simply:

```bash
meson devenv -C build
```

Verify:

```bash
gst-inspect-1.0 klvmetaenc
gst-inspect-1.0 klvmetadec
gst-inspect-1.0 klvframeinject
gst-inspect-1.0 tspmtrewrite
```

---

# 4. Why `KLV_TAGS_INI` matters

The tag registry is not merely descriptive documentation.

It provides runtime definitions for:

```text
tag ID
name
type
encoded length
signedness
range
scale
units
```

The normal lookup order is:

```text
1. KLV_TAGS_INI
2. compiled installation path
3. data/stanag4609_tags.ini
4. ./stanag4609_tags.ini
```

For deployed applications, explicitly setting:

```text
KLV_TAGS_INI
```

is usually preferable to depending on the process working directory.

---

# 5. Application JSON contract

The application-facing metadata format is a **flat JSON object**.

Keys are ST 0601 tag IDs represented as strings:

```json
{
  "2": 1774034075143563,
  "5": 120.0,
  "13": 40.7128,
  "14": -74.0060,
  "15": 500.0,
  "65": 8
}
```

Rules:

- keys must be numeric strings;
- no nested JSON objects are expected;
- numeric metadata uses JSON numbers;
- textual tags use JSON strings;
- binary/opaque tags use `hex:` or `base64:`.

Example:

```json
{
  "3": "MISSION-ALPHA",
  "48": "hex:01020304",
  "81": "base64:AQIDBA=="
}
```

> [!IMPORTANT]
> `hex:` and `base64:` represent the actual binary Value of that tag.
>
> They do not tell the plugin how to semantically interpret a nested MISB structure.

---

# 6. Timestamps from an application

ST 0601 Tag 2 uses:

```text
microseconds since Unix epoch
```

## Python

```python
import time

timestamp_us = int(time.time() * 1_000_000)
```

## GLib / C++

GLib provides:

```cpp
gint64 timestamp_us = g_get_real_time();
```

`g_get_real_time()` already returns Unix time in microseconds, making it convenient for Tag 2.

Do not confuse this with:

```text
GStreamer PTS / DTS
```

which are media-timeline values expressed in nanoseconds.

➡️ **[[Video-Metadata Synchronization]]**

---

# 7. Python setup

A typical Python application uses PyGObject.

```python
import gi

gi.require_version("Gst", "1.0")

from gi.repository import Gst, GLib

Gst.init(None)
```

When using a build-tree plugin, environment variables should normally be configured **before** `Gst.init()`:

```python
import os

os.environ["GST_PLUGIN_PATH"] = "/path/to/gstklvplugin/build/src"
os.environ["KLV_TAGS_INI"] = "/path/to/gstklvplugin/data/stanag4609_tags.ini"

import gi

gi.require_version("Gst", "1.0")
from gi.repository import Gst, GLib

Gst.init(None)
```

---

# 8. Python sender architecture

The simplest way to construct a non-trivial pipeline is often:

```python
Gst.parse_launch(...)
```

A representative sender topology is:

```mermaid
flowchart LR
    SRC[/"videotestsrc / camera"/] --> ENC["H.264 encoder"]
    ENC --> PARSE["h264parse"]
    PARSE --> CAPS["byte-stream / AU"]
    CAPS --> INJ["klvframeinject"]

    INJ -->|video_src| VQ["queue"]
    INJ -->|klv_src| KQ["queue"]

    VQ --> MUX["mpegtsmux"]
    KQ --> MUX

    MUX --> PMT["tspmtrewrite"]
    PMT --> NET[("SRT / UDP / file")]

    classDef input fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef plugin fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef infra fill:#37474F,stroke:#90A4AE,color:#FFFFFF,stroke-width:2px;
    classDef output fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class SRC input;
    class INJ,PMT plugin;
    class ENC,PARSE,CAPS,VQ,KQ,MUX infra;
    class NET output;
```

The critical video contract before `klvframeinject` is:

```text
video/x-h264,
stream-format=byte-stream,
alignment=au
```

or the equivalent H.265 caps.

---

# 9. Python pipeline skeleton

A minimal structural example:

```python
pipeline_desc = """
videotestsrc is-live=true !
videoconvert !
video/x-raw,format=I420,width=640,height=480,framerate=2/1 !
x264enc tune=zerolatency speed-preset=ultrafast !
h264parse !
video/x-h264,stream-format=byte-stream,alignment=au !
klvframeinject name=inject

inject.video_src !
queue !
mpegtsmux name=mux alignment=7 !
tspmtrewrite name=pmtrw !
fakesink

inject.klv_src !
queue !
meta/x-klv,parsed=true,stream-format=klv,stream-type=(int)21 !
mux.
"""

pipeline = Gst.parse_launch(pipeline_desc)
```

For real streaming, replace the final `fakesink` with the intended:

```text
srtsink
udpsink
filesink
```

and configure transport-specific properties.

---

# 10. Accessing plugin elements from Python

Named elements are retrieved from the pipeline:

```python
inject = pipeline.get_by_name("inject")
pmtrw = pipeline.get_by_name("pmtrw")
mux = pipeline.get_by_name("mux")
```

Always verify the result:

```python
if inject is None:
    raise RuntimeError("klvframeinject was not created")
```

---

# 11. Updating metadata from Python

Build a normal Python dictionary:

```python
import json
import time

def build_metadata():
    return {
        "2": int(time.time() * 1_000_000),
        "5": 120.0,
        "13": 40.7128,
        "14": -74.0060,
        "15": 500.0,
        "65": 8,
    }
```

Then:

```python
inject.set_property(
    "tags-json",
    json.dumps(build_metadata())
)
```

Set an initial value **before entering `PLAYING`** if the first video Access Unit should already contain application metadata.

---

# 12. Updating metadata per video Access Unit

For frame-associated metadata, a useful pattern is to update the property as video buffers reach the injector.

```python
sink_pad = inject.get_static_pad("sink")

def on_video_buffer(pad, info):
    metadata = build_metadata()

    inject.set_property(
        "tags-json",
        json.dumps(metadata)
    )

    return Gst.PadProbeReturn.OK

sink_pad.add_probe(
    Gst.PadProbeType.BUFFER,
    on_video_buffer
)
```

The injector then snapshots its current properties when processing the video buffer.

This provides:

```text
video AU
   │
   ├── video output PTS/DTS
   │
   └── generated KLV PTS/DTS
```

on the same GStreamer media-time position.

---

# 13. Application telemetry architecture

In a real UAV/payload application, metadata should normally come from a shared application state rather than being generated inside the GStreamer callback.

For example:

```mermaid
flowchart LR
    GNSS[/"GNSS thread"/] --> STATE[(Telemetry state)]
    AP[/"Autopilot / MAVLink"/] --> STATE
    SENSOR[/"Payload sensor"/] --> STATE

    STATE --> SNAP["Create frame metadata snapshot"]
    SNAP --> JSON[/"ST 0601 JSON"/]
    JSON --> INJ["klvframeinject"]

    classDef source fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef state fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef process fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;

    class GNSS,AP,SENSOR source;
    class STATE,JSON state;
    class SNAP,INJ process;
```

The application decides:

- which sensor sample belongs to the frame;
- whether to use latest-sample or interpolation;
- how UTC synchronization is established;
- what metadata is valid at that instant.

`gstklvplugin` then handles binary ST 0601 representation and GStreamer media timing.

---

# 14. Python bus handling

A production application should watch the GStreamer bus.

```python
loop = GLib.MainLoop()

bus = pipeline.get_bus()
bus.add_signal_watch()

def on_message(bus, message):
    msg_type = message.type

    if msg_type == Gst.MessageType.ERROR:
        err, debug = message.parse_error()

        print(f"GStreamer error: {err.message}")

        if debug:
            print(debug)

        loop.quit()

    elif msg_type == Gst.MessageType.EOS:
        loop.quit()

bus.connect("message", on_message)
```

Start:

```python
pipeline.set_state(Gst.State.PLAYING)

try:
    loop.run()
finally:
    pipeline.set_state(Gst.State.NULL)
```

Always return a pipeline to:

```text
Gst.State.NULL
```

during shutdown.

---

# 15. Python receiver architecture

A receiver usually demultiplexes video and KLV.

```mermaid
flowchart LR
    SOURCE[("SRT / UDP / TS file")] --> DEMUX["tsdemux"]

    DEMUX -->|video/x-h264| VQ["queue"]
    VQ --> PARSE["h264parse"]
    PARSE --> DEC["decoder"]
    DEC --> VIDEO(["Video"])

    DEMUX -->|meta/x-klv| KQ["queue"]
    KQ --> KDEC["klvmetadec"]
    KDEC --> JSON[/"application/json"/]

    classDef input fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef infra fill:#37474F,stroke:#90A4AE,color:#FFFFFF,stroke-width:2px;
    classDef plugin fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef metadata fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef output fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class SOURCE input;
    class DEMUX,VQ,PARSE,DEC,KQ infra;
    class KDEC plugin;
    class JSON metadata;
    class VIDEO output;
```

---

# 16. Dynamic pads from `tsdemux`

`tsdemux` creates pads dynamically.

Applications must listen to:

```text
pad-added
```

and inspect the caps.

Python example:

```python
def on_pad_added(demux, pad):
    caps = pad.get_current_caps()

    if not caps:
        caps = pad.query_caps(None)

    structure = caps.get_structure(0)
    media_type = structure.get_name()

    if media_type == "video/x-h264":
        sink_pad = video_queue.get_static_pad("sink")

    elif media_type == "meta/x-klv":
        sink_pad = klv_queue.get_static_pad("sink")

    else:
        return

    if not sink_pad.is_linked():
        pad.link(sink_pad)
```

Then:

```python
demux.connect("pad-added", on_pad_added)
```

Do not depend on pad creation order.

---

# 17. Reading decoded JSON in Python

`klvmetadec` produces an ordinary `GstBuffer` containing UTF-8 JSON.

Common application interfaces include:

```text
appsink
fakesink signal-handoffs=true
filesink
```

### `fakesink` handoff

```python
def on_handoff(sink, buffer, pad):
    ok, info = buffer.map(Gst.MapFlags.READ)

    if not ok:
        return

    try:
        json_text = info.data.decode("utf-8")
        print(json_text)

    finally:
        buffer.unmap(info)
```

Configure:

```python
sink.set_property("signal-handoffs", True)
sink.connect("handoff", on_handoff)
```

---

# 18. Using `appsink`

For application integration, `appsink` is usually a better boundary.

Typical pipeline end:

```text
klvmetadec !
appsink name=metadata_sink
```

Python:

```python
metadata_sink = pipeline.get_by_name("metadata_sink")

metadata_sink.set_property("emit-signals", True)

def on_new_sample(appsink):
    sample = appsink.emit("pull-sample")

    if sample is None:
        return Gst.FlowReturn.ERROR

    buffer = sample.get_buffer()

    ok, info = buffer.map(Gst.MapFlags.READ)

    if not ok:
        return Gst.FlowReturn.ERROR

    try:
        payload = info.data.decode("utf-8")
        print(payload)

    finally:
        buffer.unmap(info)

    return Gst.FlowReturn.OK

metadata_sink.connect("new-sample", on_new_sample)
```

---

# 19. Presentation timing on a receiver

Metadata can arrive through the pipeline before the user sees the corresponding decoded video frame.

Therefore:

```text
network arrival order
```

is not necessarily:

```text
presentation order
```

If terminal or UI metadata must track displayed frames:

- keep video sink `sync=true`;
- keep metadata handoff/sink clock-synchronised;
- do not make only one branch leaky;
- preserve PTS/DTS;
- avoid excessive synchronous terminal output.

The repository examples use presentation-timed metadata output for this reason.

---

# 20. C++ initialization

A native C++ application begins with normal GStreamer initialization:

```cpp
#include <gst/gst.h>

int main(int argc, char **argv)
{
    gst_init(&argc, &argv);

    // ...
}
```

No special C++ API is required for `gstklvplugin`.

The plugin is exposed through ordinary GObject/GStreamer element APIs.

---

# 21. Constructing a C++ pipeline

A simple option is:

```cpp
GError *error = nullptr;

GstElement *pipeline =
    gst_parse_launch(pipeline_description, &error);

if (!pipeline) {
    if (error) {
        g_printerr("Pipeline error: %s\n", error->message);
        g_error_free(error);
    }

    return 1;
}
```

Named elements can be retrieved from the bin:

```cpp
GstElement *inject =
    gst_bin_get_by_name(
        GST_BIN(pipeline),
        "inject"
    );
```

Remember to release references:

```cpp
gst_object_unref(inject);
```

when they are no longer required.

---

# 22. Updating `tags-json` from C++

A minimal example:

```cpp
#include <glib.h>
#include <sstream>

std::ostringstream json;

json
    << "{"
    << "\"2\":"
    << static_cast<unsigned long long>(g_get_real_time())
    << ","
    << "\"5\":120.0,"
    << "\"13\":40.7128,"
    << "\"14\":-74.0060,"
    << "\"15\":500.0,"
    << "\"65\":8"
    << "}";

g_object_set(
    inject,
    "tags-json",
    json.str().c_str(),
    nullptr
);
```

`g_get_real_time()` is useful here because its unit is already:

```text
microseconds since Unix epoch
```

---

# 23. Prefer a JSON library in production C++

Manually constructing JSON with `std::ostringstream` is acceptable for a small example.

For a real application containing:

```text
strings
optional fields
binary payloads
many tags
escaping
validation
```

a proper JSON library is preferable.

The plugin only requires that the resulting text follows the documented flat JSON contract.

---

# 24. C++ receiver dynamic pads

A C/C++ receiver can connect to `pad-added`.

Example:

```cpp
static void
on_pad_added(
    GstElement *demux,
    GstPad *new_pad,
    gpointer user_data)
{
    ReceiverContext *ctx =
        static_cast<ReceiverContext *>(user_data);

    GstCaps *caps =
        gst_pad_get_current_caps(new_pad);

    if (!caps)
        caps = gst_pad_query_caps(new_pad, nullptr);

    if (!caps)
        return;

    const GstStructure *s =
        gst_caps_get_structure(caps, 0);

    const gchar *name =
        gst_structure_get_name(s);

    GstElement *queue = nullptr;

    if (g_str_has_prefix(name, "video/x-h264"))
        queue = ctx->video_queue;

    else if (g_str_has_prefix(name, "meta/x-klv"))
        queue = ctx->klv_queue;

    if (queue) {
        GstPad *sink_pad =
            gst_element_get_static_pad(queue, "sink");

        if (!gst_pad_is_linked(sink_pad))
            gst_pad_link(new_pad, sink_pad);

        gst_object_unref(sink_pad);
    }

    gst_caps_unref(caps);
}
```

Connect:

```cpp
g_signal_connect(
    demux,
    "pad-added",
    G_CALLBACK(on_pad_added),
    &context
);
```

---

# 25. Reading JSON in C++

With a `fakesink` handoff:

```cpp
#include <iostream>
#include <string>

static void
on_handoff(
    GstElement *,
    GstBuffer *buffer,
    GstPad *,
    gpointer)
{
    GstMapInfo map;

    if (!gst_buffer_map(
            buffer,
            &map,
            GST_MAP_READ))
        return;

    std::string json(
        reinterpret_cast<char *>(map.data),
        map.size
    );

    std::cout << json << std::endl;

    gst_buffer_unmap(buffer, &map);
}
```

For application code requiring pull semantics, `appsink` is also available from the C/C++ API.

---

# 26. Bus handling in C++

A native application should process at least:

```text
ERROR
EOS
```

messages.

For example:

```cpp
GstBus *bus =
    gst_element_get_bus(pipeline);

bool running = true;

while (running) {
    GstMessage *msg =
        gst_bus_timed_pop_filtered(
            bus,
            GST_CLOCK_TIME_NONE,
            static_cast<GstMessageType>(
                GST_MESSAGE_ERROR |
                GST_MESSAGE_EOS
            )
        );

    if (!msg)
        continue;

    switch (GST_MESSAGE_TYPE(msg)) {
        case GST_MESSAGE_ERROR: {
            GError *err = nullptr;
            gchar *debug = nullptr;

            gst_message_parse_error(
                msg,
                &err,
                &debug
            );

            g_printerr(
                "GStreamer error: %s\n",
                err ? err->message : "unknown"
            );

            g_clear_error(&err);
            g_free(debug);

            running = false;
            break;
        }

        case GST_MESSAGE_EOS:
            running = false;
            break;

        default:
            break;
    }

    gst_message_unref(msg);
}

gst_object_unref(bus);
```

---

# 27. Pipeline cleanup

Whether using Python or C++, return the pipeline to:

```text
NULL
```

before destroying the application.

Python:

```python
pipeline.set_state(Gst.State.NULL)
```

C++:

```cpp
gst_element_set_state(
    pipeline,
    GST_STATE_NULL
);

gst_object_unref(pipeline);
```

Correct cleanup matters especially for:

- network sockets;
- SRT resources;
- video devices;
- hardware decoders;
- file handles.

---

# 28. Threading and metadata updates

`klvframeinject` protects its mutable property state internally and snapshots the current values when a video buffer arrives.

A normal application can therefore have:

```text
telemetry thread
    │
    ▼
update application state

GStreamer streaming thread
    │
    ▼
snapshot current metadata
```

However, the application should still provide its own synchronization around any shared telemetry structures used to build the JSON snapshot.

Do not mutate a shared Python/C++ object from several threads without an appropriate application-level synchronization strategy.

---

# 29. Recommended application boundary

A clean architecture keeps:

```text
GStreamer pipeline
```

focused on:

- video;
- KLV;
- timestamps;
- muxing;
- transport.

And keeps:

```text
application logic
```

focused on:

- sensors;
- MAVLink/autopilot data;
- GNSS/INS fusion;
- UTC synchronization;
- metadata validity;
- mission state.

```mermaid
flowchart TD
    APP["Application domain"]
    MEDIA["GStreamer domain"]

    APP --> SENSOR["Sensor acquisition"]
    APP --> FUSION["Time alignment / fusion"]
    APP --> JSON["ST 0601 JSON snapshot"]

    MEDIA --> VIDEO["Video encoding"]
    MEDIA --> KLV["KLV generation"]
    MEDIA --> TS["Mux / transport"]

    JSON --> KLV
    VIDEO --> KLV
    KLV --> TS

    classDef app fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef media fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef metadata fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef output fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class APP,SENSOR,FUSION app;
    class MEDIA,VIDEO,KLV,TS media;
    class JSON metadata;
```

This separation makes the system much easier to test and evolve.

---

# 30. SRT integration

The repository's current SRT workflow uses:

```text
mpegtsmux alignment=7
```

which corresponds to:

```text
7 × 188 = 1316 bytes
```

The current Python receiver examples use:

```text
srtsrc blocksize=1316
latency=125
```

The sender examples also use SRT latency around:

```text
125 ms
```

for the demonstrated local/live configuration.

These are **project example settings**, not universal values that every deployment must use.

Network conditions may require different latency settings.

➡️ **[[SRT Streaming]]**

---

# 31. UDP integration

The UDP workflow retains the same core MPEG-TS architecture.

Typical receiver caps:

```text
video/mpegts,
systemstream=true,
packetsize=188
```

UDP provides no retransmission itself, so packet loss can affect:

```text
TS continuity
H.264/H.265 decoding
KLV delivery
```

Use an appropriate network strategy for the operational environment.

➡️ **[[UDP Streaming]]**

---

# 32. MPEG-TS file integration

The same:

```text
video + KLV
        │
        ▼
mpegtsmux
        │
        ▼
tspmtrewrite
```

pipeline can terminate at:

```text
filesink
```

instead of a network sink.

The repository includes:

### Python

```text
examples/ts/python/klv_recorder.py
examples/ts/python/klv_video_reader.py
```

### C++

```text
gstklv_ts_recorder
gstklv_ts_reader
```

The readers include additional handling for practical MPEG-TS/PES behaviour and playback pacing.

➡️ **[[MPEG-TS Recording]]**

---

# 33. Current C++ build model

The plugin itself should normally be built and tested using Meson:

```bash
meson setup build
meson compile -C build
meson test -C build --print-errorlogs
```

C++ example binaries are enabled with CMake:

```bash
cmake -S . -B build-cmake \
  -DGSTKLVPLUGIN_BUILD_EXAMPLES=ON

cmake --build build-cmake
```

The repository currently provides binaries including:

```text
gstklv_srt_sender
gstklv_srt_receiver
gstklv_udp_sender
gstklv_udp_receiver
gstklv_ts_recorder
gstklv_ts_reader
```

Meson remains the canonical project test runner.

---

# 34. Python example applications

Current examples include:

```text
examples/srt-pipelines/python/
    srt_sender_95tags.py
    srt_receiver_95tags.py

examples/udp-pipelines/python/
    udp_sender_95tags.py
    udp_receiver_95tags.py

examples/ts/python/
    klv_recorder.py
    klv_video_reader.py
```

For the full repository metadata exercise:

```bash
python3 examples/test_95_tags.py
```

---

# 35. Binary / nested metadata from Python

Byte tags can be produced from arbitrary bytes:

```python
import base64

payload = b"\x01\x02\x03\x04"

metadata = {
    "94": "base64:" + base64.b64encode(payload).decode("ascii")
}
```

or:

```python
metadata = {
    "81": "hex:01020304"
}
```

This is particularly relevant to opaque tags such as:

```text
81 — Image Horizon Pixel Pack
94 — MIIS Core Identifier
95 — SAR Motion Imagery Metadata
```

The bytes are transported without claiming semantic parsing of their referenced specifications.

---

# 36. Metadata validation before injection

Applications should validate metadata before sending it to the plugin.

Recommended checks include:

```text
tag exists in registry
correct JSON type
value inside engineering range
valid timestamp units
valid binary encoding
required tags present
data freshness acceptable
```

A robust application architecture is:

```mermaid
flowchart LR
    RAW[/"Raw telemetry"/] --> VALIDATE{"Validate"}
    VALIDATE -->|Invalid| DROP(["Reject / mark unavailable"])
    VALIDATE -->|Valid| SNAP["Create snapshot"]
    SNAP --> JSON[/"tags-json"/]
    JSON --> INJ["klvframeinject"]

    classDef input fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef validation fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef error fill:#B71C1C,stroke:#EF9A9A,color:#FFFFFF,stroke-width:2px;
    classDef process fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef metadata fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;

    class RAW input;
    class VALIDATE validation;
    class DROP error;
    class SNAP,INJ process;
    class JSON metadata;
```

---

# 37. Do not use fallback mode for a full telemetry model

If:

```text
tags-json = ""
```

`klvframeinject` falls back to only:

```text
Tag 2
Tag 5
Tag 13
Tag 14
Tag 15
```

This is useful for:

```text
quick demos
smoke tests
basic pipelines
```

but is not the intended interface for a full ST 0601 telemetry application.

Use:

```text
tags-json
```

instead.

---

# 38. Important current implementation notes

### `klvmetaenc`

Its current JSON parser handles up to:

```text
64 tags per buffer
```

For complete per-frame Tags 1–95 workflows, repository examples use `klvframeinject`.

### `klvframeinject`

Current `v1.0.2` caveats include:

- explicit Tag 2 microseconds should be supplied through `tags-json` for production;
- fallback `use-system-time` uses Unix seconds;
- current BCC coverage differs from strict ST 0601 requirements.

See:

➡️ **[[Known Issues and Limitations]]**

➡️ **[[Checksums, BER and Universal Labels]]**

---

# 39. Troubleshooting application integration

## Element creation returns `None` / `nullptr`

Check:

```bash
gst-inspect-1.0 --plugin klvplugin
```

and:

```text
GST_PLUGIN_PATH
```

---

## Tags are skipped

Check:

```text
KLV_TAGS_INI
```

and confirm the requested tag exists in:

```text
data/stanag4609_tags.ini
```

---

## Only five metadata tags appear

You are probably using fallback mode.

Set:

```text
tags-json
```

before frames arrive.

---

## Video works but no KLV appears

Check:

```text
inject.klv_src
    → queue
    → meta/x-klv
    → mpegtsmux
```

and confirm `tspmtrewrite` follows `mpegtsmux`.

---

## `tsdemux` produces no KLV branch

Verify the actual Transport Stream:

```bash
python3 tools/verify_ts_klv.py \
  capture.ts \
  --list-all
```

The current expected signalling is:

```text
stream_type = 0x06
registration_descriptor = KLVA
metadata_descriptor = present
```

---

## Metadata and video look out of sync

Check:

- PTS/DTS propagation;
- sink `sync` settings;
- leaky queues;
- decoder buffering;
- network jitter;
- metadata production timing.

➡️ **[[Video-Metadata Synchronization]]**

---

# 40. Recommended production checklist

Before integrating `gstklvplugin` into a production application:

- [ ] Plugin discovery works from the deployed location.
- [ ] `KLV_TAGS_INI` resolves correctly.
- [ ] Metadata values are range-validated.
- [ ] Tag 2 uses Unix microseconds.
- [ ] Required ST 0601 tags are supplied according to the chosen conformance policy.
- [ ] Video input to `klvframeinject` is AU-aligned.
- [ ] PTS/DTS are valid before the injector.
- [ ] Dynamic `tsdemux` pads are routed by caps.
- [ ] Bus errors and EOS are handled.
- [ ] Pipeline shutdown reaches `NULL`.
- [ ] Network-specific buffering is tested under realistic conditions.
- [ ] Generated MPEG-TS PMT signalling has been verified.
- [ ] The application has a clear policy for stale/missing telemetry.
- [ ] Current known `v1.0.2` limitations are acceptable or mitigated.

---

# 41. Repository integration references

### Main application integration guide

[`doc/plugin_usage_guide.md`](https://github.com/mkassimi98/gstklvplugin/blob/main/doc/plugin_usage_guide.md)

This is the primary repository document for embedding the plugin in Python/C++ applications.

### General examples

[`doc/examples.md`](https://github.com/mkassimi98/gstklvplugin/blob/main/doc/examples.md)

### SRT documentation

[`doc/srt_pipelines.md`](https://github.com/mkassimi98/gstklvplugin/blob/main/doc/srt_pipelines.md)

### Python SRT sender

[`examples/srt-pipelines/python/srt_sender_95tags.py`](https://github.com/mkassimi98/gstklvplugin/blob/main/examples/srt-pipelines/python/srt_sender_95tags.py)

### Python SRT receiver

[`examples/srt-pipelines/python/srt_receiver_95tags.py`](https://github.com/mkassimi98/gstklvplugin/blob/main/examples/srt-pipelines/python/srt_receiver_95tags.py)

### Complete ST 0601.8 test/example

[`examples/test_95_tags.py`](https://github.com/mkassimi98/gstklvplugin/blob/main/examples/test_95_tags.py)

---

# 42. GStreamer references

### GStreamer Application Development Manual

https://gstreamer.freedesktop.org/documentation/application-development/

### GstBuffer

https://gstreamer.freedesktop.org/documentation/gstreamer/gstbuffer.html

### GstPad

https://gstreamer.freedesktop.org/documentation/gstreamer/gstpad.html

### GstBus

https://gstreamer.freedesktop.org/documentation/gstreamer/gstbus.html

### AppSink

https://gstreamer.freedesktop.org/documentation/app/appsink.html

### MPEG-TS muxer

https://gstreamer.freedesktop.org/documentation/mpegtsmux/mpegtsmux.html

### PyGObject

https://pygobject.gnome.org/

---

# 43. Related Wiki pages

➡️ **[[Plugin Reference]]**

Overview of the four plugin elements.

➡️ **[[klvframeinject]]**

Per-frame video/KLV element reference.

➡️ **[[klvmetaenc]]**

Standalone JSON → KLV integration.

➡️ **[[klvmetadec]]**

Standalone KLV → JSON integration.

➡️ **[[tspmtrewrite]]**

MPEG-TS PMT integration.

➡️ **[[Pipeline Architecture]]**

End-to-end media architecture.

➡️ **[[Video-Metadata Synchronization]]**

PTS/DTS and UTC timing model.

➡️ **[[SRT Streaming]]**

Live SRT workflow.

➡️ **[[UDP Streaming]]**

Live UDP workflow.

➡️ **[[MPEG-TS Recording]]**

File-based integration.

➡️ **[[Troubleshooting]]**

Common runtime and deployment issues.