<html><head></head><body><h1>Pipeline Architecture</h1><p><code inline="">gstklvplugin</code> is designed as a set of independent GStreamer building blocks rather than as a single fixed video-metadata pipeline.</p><p>The four elements have clearly separated responsibilities:</p>
Element | Responsibility
-- | --
klvmetaenc | Convert application JSON into MISB ST 0601.8 KLV
klvmetadec | Convert MISB ST 0601.8 KLV into application JSON
klvframeinject | Generate KLV alongside encoded video and synchronize both outputs using PTS/DTS
tspmtrewrite | Rewrite MPEG-TS PMT metadata signalling after mpegtsmux

<hr><h1>15. Example H.264 sender</h1><p>A conceptual H.264 sender looks like:</p><pre><code class="language-text">videotestsrc
    │
    ▼
x264enc
    │
    ▼
h264parse
    │
    ▼
klvframeinject
   /        \
  /          \
 ▼            ▼
queue        queue
  │            │
  └──────┬─────┘
         ▼
     mpegtsmux
         │
         ▼
   tspmtrewrite
         │
         ▼
   network / file
</code></pre><p>The source does not have to be:</p><pre><code class="language-text">videotestsrc
</code></pre><p>A real application could use:</p><pre><code class="language-text">camera source
RTSP source
video file
hardware capture
application source
</code></pre><p>provided the resulting stream entering <code inline="">klvframeinject</code> has the required encoded-video format.</p><hr><h1>16. H.265 architecture</h1><p>The same architectural pattern applies to H.265:</p><pre><code class="language-text">Video Source
     │
     ▼
H.265 Encoder
     │
     ▼
 h265parse
     │
     ▼
klvframeinject
    /     \
 video    KLV
    \     /
   mpegtsmux
       │
       ▼
 tspmtrewrite
</code></pre><p>The metadata path does not depend on whether the associated video elementary stream is H.264 or H.265.</p><hr><h1>17. SRT sender</h1><p>For SRT:</p><pre><code class="language-text">Video + KLV
     │
     ▼
  MPEG-TS
     │
     ▼
tspmtrewrite
     │
     ▼
  srtsink
</code></pre><p>The repository examples use:</p><pre><code class="language-text">mpegtsmux alignment=7
</code></pre><p>which produces chunks of:</p><pre><code class="language-text">7 × 188 bytes
=
1316 bytes
</code></pre><p>This maps naturally to the commonly used 1316-byte MPEG-TS-over-network payload size.</p><p>Current example architecture:</p><pre><code class="language-text">mpegtsmux alignment=7
        │
        ▼
tspmtrewrite
        │
        ▼
srtsink
</code></pre><hr><h1>18. SRT receiver</h1><p>The reverse path is:</p><pre><code class="language-text">srtsrc
  │
  ▼
tsdemux
 /    \
▼      ▼
Video  KLV
</code></pre><p>The repository receiver uses:</p><pre><code class="language-text">blocksize = 1316
latency   = 125
</code></pre><p>for the tested example configuration.</p><p>These are example transport settings, not requirements of KLV itself.</p><p>The complete receiver is:</p><pre><code class="language-mermaid">flowchart LR
    S["srtsrc"] --&gt; D["tsdemux"]

    D --&gt;|video| VP["H.264/H.265 parser"]
    VP --&gt; VD["decoder"]
    VD --&gt; VS["video sink"]

    D --&gt;|meta/x-klv| KD["klvmetadec"]
    KD --&gt; J["JSON"]
</code></pre><hr><h1>19. UDP sender</h1><p>UDP uses the same media architecture:</p><pre><code class="language-text">Video
 │
 ▼
Encoder
 │
 ▼
Parser
 │
 ▼
klvframeinject
 /      \
Video   KLV
 \      /
mpegtsmux
    │
    ▼
tspmtrewrite
    │
    ▼
 udpsink
</code></pre><p>Only the final transport element changes.</p><p>This demonstrates an important architectural principle:</p><pre><code class="language-text">KLV generation
video synchronization
MPEG-TS muxing
metadata signalling
</code></pre><p>are independent from:</p><pre><code class="language-text">SRT
UDP
File
</code></pre><hr><h1>20. UDP receiver</h1><p>The reverse path is:</p><pre><code class="language-text">udpsrc
   │
   ▼
tsdemux
  /   \
 ▼     ▼
Video  KLV
        │
        ▼
   klvmetadec
        │
        ▼
       JSON
</code></pre><p>The same KLV and MPEG-TS logic is therefore reused for both UDP and SRT.</p><hr><h1>21. File recording</h1><p>The output of:</p><pre><code class="language-text">tspmtrewrite
</code></pre><p>can also be written directly to disk:</p><pre><code class="language-text">video + KLV
     │
     ▼
mpegtsmux
     │
     ▼
tspmtrewrite
     │
     ▼
 filesink
     │
     ▼
capture.ts
</code></pre><p>This creates a self-contained MPEG Transport Stream that can later be:</p><pre><code class="language-text">played
demultiplexed
inspected
archived
processed offline
</code></pre><hr><h1>22. File playback</h1><p>The corresponding file workflow is:</p><pre><code class="language-text">capture.ts
    │
    ▼
 filesrc
    │
    ▼
 tsdemux
   /    \
  ▼      ▼
Video    KLV
          │
          ▼
     klvmetadec
          │
          ▼
         JSON
</code></pre><p>Metadata playback should be paced according to the media timeline when the objective is synchronized replay rather than a fast metadata dump.</p><hr><h1>23. Python examples</h1><p>The repository provides Python examples covering the primary pipeline families.</p><h2>Full ST 0601.8 round trip</h2><pre><code class="language-bash">python3 examples/test_95_tags.py
</code></pre><hr><h2>SRT</h2><p>Receiver:</p><pre><code class="language-bash">python3 examples/srt-pipelines/python/srt_receiver_95tags.py \
  --host 127.0.0.1 \
  --port 5000
</code></pre><p>Sender:</p><pre><code class="language-bash">python3 examples/srt-pipelines/python/srt_sender_95tags.py \
  --host 0.0.0.0 \
  --port 5000 \
  --count 50
</code></pre><hr><h2>UDP</h2><p>Receiver:</p><pre><code class="language-bash">python3 examples/udp-pipelines/python/udp_receiver_95tags.py \
  --host 0.0.0.0 \
  --port 5000
</code></pre><p>Sender:</p><pre><code class="language-bash">python3 examples/udp-pipelines/python/udp_sender_95tags.py \
  --host 127.0.0.1 \
  --port 5000 \
  --count 50
</code></pre><hr><h2>MPEG-TS file recording</h2><p>Recorder:</p><pre><code class="language-bash">python3 examples/ts/python/klv_recorder.py \
  --output examples/ts/recordings/capture.ts \
  --count 50
</code></pre><p>Reader:</p><pre><code class="language-bash">python3 examples/ts/python/klv_video_reader.py \
  examples/ts/recordings/capture.ts \
  --print-all
</code></pre><hr><h1>24. C++ examples</h1><p>The C++ applications are built using CMake:</p><pre><code class="language-bash">cmake -S . -B build \
  -DGSTKLVPLUGIN_BUILD_EXAMPLES=ON

cmake --build build
</code></pre><p>Meson remains the recommended build/test system for the plugin itself.</p><hr><h2>SRT</h2><pre><code class="language-bash">./build/gstklv_srt_receiver \
  --host 127.0.0.1 \
  --port 5000
</code></pre><pre><code class="language-bash">./build/gstklv_srt_sender \
  --host 0.0.0.0 \
  --port 5000 \
  --count 50
</code></pre><hr><h2>UDP</h2><pre><code class="language-bash">./build/gstklv_udp_receiver \
  --host 0.0.0.0 \
  --port 5000
</code></pre><pre><code class="language-bash">./build/gstklv_udp_sender \
  --host 127.0.0.1 \
  --port 5000 \
  --count 50
</code></pre><hr><h2>MPEG-TS recording</h2><pre><code class="language-bash">./build/gstklv_ts_recorder \
  --output examples/ts/recordings/capture.ts \
  --count 50
</code></pre><p>Reader:</p><pre><code class="language-bash">./build/gstklv_ts_reader \
  --input examples/ts/recordings/capture.ts \
  --print-all
</code></pre><hr><h1>25. Python vs C++</h1><p>Both example families implement the same conceptual architecture:</p><pre><code class="language-text">                gstklvplugin
                      │
        ┌─────────────┴─────────────┐
        │                           │
        ▼                           ▼
      Python                       C++
        │                           │
        └─────────────┬─────────────┘
                      ▼
                GStreamer 1.x
</code></pre><p>The plugin itself is written in C and does not require applications to use a specific programming language.</p><p>Any environment capable of constructing GStreamer pipelines can integrate the elements.</p><hr><h1>26. Receiver presentation timing</h1><p>A receiver should not assume that KLV should be displayed immediately when it is demultiplexed.</p><p>Consider:</p><pre><code class="language-text">tsdemux
  │
  ├── KLV parsed quickly
  │
  └── Video goes through decoder
</code></pre><p>The video branch may incur additional decoding/rendering latency.</p><p>If metadata is printed immediately while video is still being decoded, users can observe:</p><pre><code class="language-text">metadata appears early
video appears later
</code></pre><p>even though both streams carry correct timestamps.</p><p>The repository receiver examples therefore pace KLV output relative to the media presentation timeline.</p><p>See:</p><p>➡️ <strong>[[Video–Metadata Synchronization]]</strong></p><hr><h1>27. Application-level architecture</h1><p>A real UAV system can be organized as:</p><pre><code class="language-mermaid">flowchart LR
    GNSS["GNSS"] --&gt; APP["Payload Application"]
    INS["INS / Autopilot"] --&gt; APP
    PAY["Payload Metadata"] --&gt; APP

    CAM["Camera"] --&gt; ENC["Video Encoder"]
    ENC --&gt; PARSE["Parser"]
    PARSE --&gt; KFI["klvframeinject"]

    APP --&gt; KFI

    KFI --&gt;|Video| QV["queue"]
    KFI --&gt;|KLV| QK["queue"]

    QV --&gt; MUX["mpegtsmux"]
    QK --&gt; MUX

    MUX --&gt; PMT["tspmtrewrite"]
    PMT --&gt; NET["SRT / UDP"]
</code></pre><p>This separates:</p><pre><code class="language-text">sensor acquisition
telemetry processing
video encoding
metadata encoding
media synchronization
transport muxing
network transport
</code></pre><p>into clearly defined stages.</p><hr><h1>28. <code inline="">appsrc</code> integration</h1><p>Applications do not have to rely on predefined GStreamer source elements.</p><p>A custom application can provide video or metadata-related data using:</p><pre><code class="language-text">appsrc
</code></pre><p>or construct/update element properties through the GStreamer API.</p><p>Conceptually:</p><pre><code class="language-text">Custom C++ / Python application
             │
             ├── video / media data
             │
             └── ST 0601 metadata
                      │
                      ▼
               GStreamer pipeline
</code></pre><p>The plugin is therefore suitable as a component inside a larger application rather than only as a command-line pipeline.</p><hr><h1>29. Dynamic metadata architecture</h1><p>A typical real-time application may update telemetry much faster or slower than the video frame rate.</p><p>For example:</p><pre><code class="language-text">GNSS          10 Hz
INS          100 Hz
Video         30 fps
</code></pre><p>The application decides how to construct the metadata snapshot associated with each frame.</p><p>Conceptually:</p><pre><code class="language-text">GNSS ─────┐
          │
INS ──────┼──► Application state ───► klvframeinject
          │
Payload ──┘
                                      ▲
                                      │
                                    Video
</code></pre><p><code inline="">gstklvplugin</code> handles:</p><pre><code class="language-text">metadata encoding
+
video/KLV media timestamp association
</code></pre><p>but does not perform sensor fusion itself.</p><hr><h1>30. Responsibilities outside gstklvplugin</h1><p>The plugin deliberately does not implement:</p><pre><code class="language-text">camera acquisition
GNSS parsing
INS fusion
autopilot communication
video encoding algorithms
SRT protocol implementation
UDP implementation
video decoding
sensor interpolation
system clock synchronization
</code></pre><p>Those tasks are handled by the surrounding application or standard GStreamer components.</p><p>This keeps <code inline="">gstklvplugin</code> focused on:</p><pre><code class="language-text">KLV
ST 0601
frame association
MPEG-TS metadata signalling
</code></pre><hr><h1>31. Element responsibility boundaries</h1><p>A useful debugging model is:</p><pre><code class="language-text">JSON wrong?
    │
    ▼
Application / klvmetaenc

KLV bytes wrong?
    │
    ▼
klvmetaenc / klvframeinject

Video and KLV PTS mismatch?
    │
    ▼
klvframeinject

TS malformed?
    │
    ▼
mpegtsmux / pipeline

PMT KLV signalling wrong?
    │
    ▼
tspmtrewrite

Network loss?
    │
    ▼
SRT / UDP / network

KLV not exposed by receiver?
    │
    ▼
PMT / tsdemux / receiver pipeline

JSON decode wrong?
    │
    ▼
klvmetadec / tag registry
</code></pre><p>Separating responsibilities greatly simplifies debugging.</p><hr><h1>32. Caps boundaries</h1><p>The major interfaces in the architecture are:</p><pre><code class="language-text">JSON application
       │
       ▼
application/json
       │
       ▼
klvmetaenc
       │
       ▼
meta/x-klv
</code></pre><p>and:</p><pre><code class="language-text">encoded video
       │
       ▼
video/x-h264
or
video/x-h265
       │
       ▼
klvframeinject
</code></pre><p>with:</p><pre><code class="language-text">klvframeinject klv_src
       │
       ▼
meta/x-klv, parsed=true
</code></pre><p>followed by:</p><pre><code class="language-text">mpegtsmux
       │
       ▼
video/mpegts
</code></pre><p>These media-type boundaries make the architecture composable with the rest of GStreamer.</p><hr><h1>33. Sender failure domains</h1><p>If a sender does not work, debug from left to right.</p><pre><code class="language-text">Video source
    │
    ▼
Encoder
    │
    ▼
Parser
    │
    ▼
klvframeinject
    │
    ▼
Queues
    │
    ▼
mpegtsmux
    │
    ▼
tspmtrewrite
    │
    ▼
Sink
</code></pre><p>Useful questions:</p><pre><code class="language-text">Is video reaching klvframeinject?

Are the video caps byte-stream + AU aligned?

Does klvframeinject emit video_src?

Does klvframeinject emit klv_src?

Does the KLV branch have meta/x-klv?

Are both branches connected to mpegtsmux?

Is tspmtrewrite receiving 188-byte MPEG-TS?

Does the PMT contain KLVA signalling?

Is the network/file sink receiving data?
</code></pre><hr><h1>34. Receiver failure domains</h1><p>Debug the receiver in the opposite direction:</p><pre><code class="language-text">Source
  │
  ▼
MPEG-TS data
  │
  ▼
tsdemux
 /    \
Video  KLV
 │      │
 ▼      ▼
decode klvmetadec
</code></pre><p>Useful questions:</p><pre><code class="language-text">Is MPEG-TS arriving?

Can GStreamer parse the PAT/PMT?

Does tsdemux expose a video pad?

Does tsdemux expose meta/x-klv?

Does the KLV stream have valid timestamps?

Can klvmetadec recognize the ST 0601 UL?

Does the KLV checksum validate?

Is metadata being paced against video presentation?
</code></pre><hr><h1>35. Environment configuration</h1><p>For an uninstalled build:</p><pre><code class="language-bash">export GST_PLUGIN_PATH="$PWD/build/src:$GST_PLUGIN_PATH"
export KLV_TAGS_INI="$PWD/data/stanag4609_tags.ini"
</code></pre><p>Verify discovery:</p><pre><code class="language-bash">gst-inspect-1.0 klvmetaenc
gst-inspect-1.0 klvmetadec
gst-inspect-1.0 klvframeinject
gst-inspect-1.0 tspmtrewrite
</code></pre><p>For debugging:</p><pre><code class="language-bash">export GST_DEBUG=3
</code></pre><p>and for additional <code inline="">klvframeinject</code> diagnostics:</p><pre><code class="language-bash">export KLV_DEBUG=1
</code></pre><hr><h1>36. Architecture and standards</h1><p>The pipeline also maps cleanly onto the standards stack:</p><pre><code class="language-text">Application
    │
    ▼
MISB ST 0601.8
metadata semantics
    │
    ▼
SMPTE ST 336
KLV representation
    │
    ▼
GStreamer
media buffers + timing
    │
    ▼
MPEG Transport Stream
multiplexing
    │
    ▼
MISB ST 1402-oriented
metadata signalling
    │
    ▼
SRT / UDP / File
</code></pre><p>No single element implements this entire stack.</p><p>Instead, the architecture combines specialized components.</p><hr><h1>37. Recommended architecture</h1><p>For live video plus dynamic metadata, the recommended high-level design is:</p><pre><code class="language-text">               APPLICATION
                    │
          telemetry / metadata
                    │
                    ▼
Camera ─► Encoder ─► Parser
                    │
                    ▼
              klvframeinject
                /        \
               /          \
            queue        queue
               \          /
                \        /
                 mpegtsmux
                     │
                     ▼
               tspmtrewrite
                     │
                     ▼
               SRT / UDP
</code></pre><p>For offline metadata conversion:</p><pre><code class="language-text">JSON
 │
 ▼
klvmetaenc
 │
 ▼
KLV
 │
 ▼
klvmetadec
 │
 ▼
JSON
</code></pre><p>For recorded Motion Imagery:</p><pre><code class="language-text">Video + KLV
     │
     ▼
mpegtsmux
     │
     ▼
tspmtrewrite
     │
     ▼
capture.ts
</code></pre><p>These three architectures cover the principal use cases provided by the project.</p><hr><h1>38. Architecture summary</h1><p>The most important responsibility boundaries are:</p><pre><code class="language-text">klvmetaenc
    │
    └── JSON → KLV

klvmetadec
    │
    └── KLV → JSON

klvframeinject
    │
    ├── encoded video passthrough
    ├── per-AU KLV generation
    └── PTS/DTS association

mpegtsmux
    │
    └── video + KLV → MPEG-TS

tspmtrewrite
    │
    └── MPEG-TS PMT KLV signalling

srtsink / udpsink / filesink
    │
    └── transport / storage
</code></pre><p>This modular design is the core architectural principle of <code inline="">gstklvplugin</code>.</p><hr><h1>39. Related pages</h1><p>For installation:</p><p>➡️ <strong>[[Installation]]</strong></p><p>For a first working pipeline:</p><p>➡️ <strong>[[Quick Start]]</strong></p><p>For individual elements:</p><p>➡️ <strong>[[klvmetaenc]]</strong></p><p>➡️ <strong>[[klvmetadec]]</strong></p><p>➡️ <strong>[[klvframeinject]]</strong></p><p>➡️ <strong>[[tspmtrewrite]]</strong></p><p>For metadata timing:</p><p>➡️ <strong>[[Video–Metadata Synchronization]]</strong></p><p>For MPEG-TS signalling:</p><p>➡️ <strong>[[MPEG-TS Metadata Signaling]]</strong></p><p>For SRT:</p><p>➡️ <strong>[[SRT Streaming]]</strong></p><p>For UDP:</p><p>➡️ <strong>[[UDP Streaming]]</strong></p><p>For recorded transport streams:</p><p>➡️ <strong>[[MPEG-TS Recording]]</strong></p><p>For application integration:</p><p>➡️ <strong>[[Python and C++ Integration]]</strong></p></body></html>