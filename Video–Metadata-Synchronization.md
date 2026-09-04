<html><head></head><body><h1>Video–Metadata Synchronization</h1><p><code inline="">gstklvplugin</code> can generate KLV metadata <strong>for each encoded video Access Unit</strong> while preserving the timing relationship between both streams.</p><p>This functionality is primarily provided by:</p><pre><code class="language-text">klvframeinject
</code></pre><p>The element receives an encoded H.264 or H.265 video stream and produces two synchronized outputs:</p><pre><code class="language-text">                       ┌────────── video_src ──────────► Video
                       │
Video ─► klvframeinject
                       │
                       └────────── klv_src ───────────► KLV
</code></pre><p>For every input video buffer, the generated KLV buffer receives the <strong>same GStreamer PTS and DTS</strong> as the corresponding video buffer.</p><blockquote><p>[!IMPORTANT]<br>A MISB ST 0601 <strong>Tag 2 timestamp</strong> and a GStreamer <strong>PTS/DTS timestamp</strong> are different concepts.</p><p>Tag 2 represents absolute UTC time.</p><p>PTS and DTS identify positions on the GStreamer media timeline.</p></blockquote><p>Understanding that distinction is essential when building synchronized Motion Imagery pipelines.</p><hr><h1>1. Two different time domains</h1><p>A typical <code inline="">gstklvplugin</code> workflow contains two independent but related notions of time:</p><pre><code class="language-text">                    TIME
                     │
        ┌────────────┴─────────────┐
        │                          │
        ▼                          ▼
 Absolute metadata time      Media timeline
        │                          │
        ▼                          ▼
 MISB ST 0601 Tag 2        GstBuffer PTS / DTS
        │                          │
        ▼                          ▼
      UTC                    GStreamer clock
</code></pre><p>They solve different problems.</p><hr><h1>2. MISB ST 0601 Tag 2</h1><p>MISB ST 0601.8 defines:</p><pre><code class="language-text">Tag 2 — UNIX Time Stamp
</code></pre><p>as an unsigned 64-bit value representing:</p><pre><code class="language-text">microseconds since
1970-01-01 00:00:00 UTC
</code></pre><p>Conceptually:</p><pre><code class="language-text">2026-09-04 12:00:00.123456 UTC
                │
                ▼
 microseconds since Unix epoch
                │
                ▼
             uint64
                │
                ▼
          ST 0601 Tag 2
</code></pre><p>This timestamp describes the <strong>absolute UTC time associated with the metadata</strong>.</p><p>It is part of the KLV payload itself.</p><hr><h1>3. GStreamer timestamps</h1><p>GStreamer timing is carried by <code inline="">GstBuffer</code>.</p><p>The most relevant fields are:</p><pre><code class="language-text">PTS
DTS
duration
</code></pre><p>and they use:</p><pre><code class="language-text">GstClockTime
</code></pre><p>whose unit is:</p><pre><code class="language-text">nanoseconds
</code></pre><p>These values do not normally represent Unix UTC timestamps.</p><p>They represent positions on a media timeline.</p><hr><h1>4. PTS — Presentation Timestamp</h1><p>PTS means:</p><pre><code class="language-text">Presentation Timestamp
</code></pre><p>and identifies when the buffer should be <strong>presented</strong>.</p><p>For video:</p><pre><code class="language-text">Frame A → PTS = T0
Frame B → PTS = T1
Frame C → PTS = T2
</code></pre><p>Conceptually:</p><pre><code class="language-text">Media timeline

T0                 T1                 T2
│                  │                  │
▼                  ▼                  ▼
Frame A            Frame B            Frame C
</code></pre><p>A downstream element can use these timestamps to maintain the intended presentation timing.</p><hr><h1>5. DTS — Decoding Timestamp</h1><p>DTS means:</p><pre><code class="language-text">Decoding Timestamp
</code></pre><p>and identifies when a compressed media buffer should be <strong>decoded or processed</strong>.</p><p>For some video streams:</p><pre><code class="language-text">DTS != PTS
</code></pre><p>because decoding order and presentation order may differ.</p><p>Conceptually:</p><pre><code class="language-text">Decode order:
A → C → B

Presentation order:
A → B → C
</code></pre><p>This can occur when the video coding structure includes reordered frames.</p><p>Therefore <code inline="">gstklvplugin</code> preserves both timestamps instead of assuming:</p><pre><code class="language-text">PTS == DTS
</code></pre><hr><h1>6. PTS/DTS vs UTC</h1><p>Consider:</p><pre><code class="language-text">Tag 2
=
1788523200123456
</code></pre><p>and:</p><pre><code class="language-text">GstBuffer PTS
=
5,000,000,000 ns
</code></pre><p>These numbers describe completely different things.</p><p>The Tag 2 value means approximately:</p><pre><code class="language-text">absolute UTC time
</code></pre><p>while:</p><pre><code class="language-text">PTS = 5 seconds
</code></pre><p>may simply mean:</p><pre><code class="language-text">present this buffer five seconds after the beginning
of the current media timeline
</code></pre><p>Therefore:</p><pre><code class="language-text">Tag 2 ≠ PTS
Tag 2 ≠ DTS
</code></pre><p>and converting between them requires an explicitly defined clock relationship.</p><hr><h1>7. Why both are useful</h1><p>A synchronized Motion Imagery workflow commonly needs both.</p><h3>ST 0601 Tag 2 answers:</h3><blockquote><p>When did this metadata exist in absolute UTC time?</p></blockquote><h3>GStreamer PTS answers:</h3><blockquote><p>At what point in this media stream should this metadata be presented?</p></blockquote><p>Together:</p><pre><code class="language-text">                 Metadata packet
                      │
        ┌─────────────┴─────────────┐
        │                           │
        ▼                           ▼
     Tag 2                         PTS
        │                           │
        ▼                           ▼
Absolute UTC time          media/frame association
</code></pre><hr><h1>8. <code inline="">klvframeinject</code></h1><p><code inline="">klvframeinject</code> exists to make the media-side association between encoded video and generated KLV explicit.</p><p>The input is:</p><pre><code class="language-text">video/x-h264
</code></pre><p>or:</p><pre><code class="language-text">video/x-h265
</code></pre><p>using:</p><pre><code class="language-text">stream-format = byte-stream
alignment     = au
</code></pre><p>The <code inline="">au</code> alignment is important.</p><p>It means that each input buffer represents an encoded:</p><pre><code class="language-text">Access Unit
</code></pre><p>which normally corresponds to one encoded picture/frame unit.</p><hr><h1>9. One input Access Unit → one KLV buffer</h1><p>The basic design is:</p><pre><code class="language-text">Input video AU
       │
       ▼
klvframeinject
       │
       ├──────────────► video_src
       │
       └──────────────► klv_src
</code></pre><p>For each input video buffer:</p><pre><code class="language-text">1 video AU
     │
     └──► 1 generated KLV buffer
</code></pre><p>This creates a direct relationship between the generated metadata and the video Access Unit being processed.</p><hr><h1>10. Timestamp propagation</h1><p>When a video buffer arrives with:</p><pre><code class="language-text">PTS = T_pts
DTS = T_dts
</code></pre><p><code inline="">klvframeinject</code> generates a KLV buffer with:</p><pre><code class="language-text">KLV PTS = T_pts
KLV DTS = T_dts
</code></pre><p>The video output preserves the timing of the input buffer.</p><p>Conceptually:</p><pre><code class="language-text">                     input video buffer
                     PTS = 3.000 s
                     DTS = 2.966 s
                            │
                            ▼
                     klvframeinject
                       /           \
                      /             \
                     ▼               ▼
             output video          KLV
             PTS = 3.000 s     PTS = 3.000 s
             DTS = 2.966 s     DTS = 2.966 s
</code></pre><p>This is the central synchronization mechanism of the element.</p><hr><h1>11. Frame-by-frame relationship</h1><p>Imagine a 30 fps stream.</p><p>The media timeline might look approximately like:</p><pre><code class="language-text">Frame 0
PTS = 0 ms
│
├──── KLV 0
│     PTS = 0 ms
│
Frame 1
PTS = 33.33 ms
│
├──── KLV 1
│     PTS = 33.33 ms
│
Frame 2
PTS = 66.67 ms
│
├──── KLV 2
│     PTS = 66.67 ms
│
Frame 3
PTS = 100 ms
│
└──── KLV 3
      PTS = 100 ms
</code></pre><p>Therefore a downstream system can associate:</p><pre><code class="language-text">Video PTS == KLV PTS
</code></pre><p>as representing the same media-time point.</p><hr><h1>12. What synchronization means here</h1><p>It is important to define the claim precisely.</p><p><code inline="">klvframeinject</code> provides:</p><pre><code class="language-text">timestamp correspondence
</code></pre><p>between its video output and generated KLV output.</p><p>That means:</p><pre><code class="language-text">Video AU N
   │
   ├── PTS N
   └── DTS N

KLV N
   │
   ├── PTS N
   └── DTS N
</code></pre><p>It does <strong>not</strong> by itself guarantee:</p><pre><code class="language-text">network packets arrive simultaneously
</code></pre><p>or:</p><pre><code class="language-text">video and metadata experience identical downstream latency
</code></pre><p>or:</p><pre><code class="language-text">every external receiver will automatically associate them correctly
</code></pre><p>Those properties depend on the rest of the transport and receiver pipeline.</p><hr><h1>13. Synchronization before MPEG-TS muxing</h1><p>A typical sender uses two queues after <code inline="">klvframeinject</code>:</p><pre><code class="language-text">                        ┌── video_src ─► queue ────────┐
                        │                              │
video ─► klvframeinject                               ├─► mpegtsmux
                        │                              │
                        └── klv_src ───► queue ────────┘
</code></pre><p>The queues decouple scheduling of the two branches.</p><p>The timestamps carried by the buffers allow <code inline="">mpegtsmux</code> to multiplex the streams according to their media timeline rather than relying only on the order in which threads happen to push buffers.</p><hr><h1>14. Why queues matter</h1><p>Without separate queues:</p><pre><code class="language-text">video branch
KLV branch
</code></pre><p>can block each other as downstream elements perform work.</p><p>A typical topology therefore uses:</p><pre><code class="language-text">video_src
   │
   ▼
 queue
   │
   ▼
mpegtsmux
</code></pre><p>and:</p><pre><code class="language-text">klv_src
   │
   ▼
 queue
   │
   ▼
mpegtsmux
</code></pre><p>Conceptually:</p><pre><code class="language-text">           klvframeinject
              /      \
             /        \
          queue      queue
            │          │
            └────┬─────┘
                 ▼
             mpegtsmux
</code></pre><p>The buffers retain their timestamps across those branches.</p><hr><h1>15. KLV output caps</h1><p>The metadata output of <code inline="">klvframeinject</code> uses:</p><pre><code class="language-text">meta/x-klv
</code></pre><p>with:</p><pre><code class="language-text">parsed = true
</code></pre><p>The important point is that a KLV output buffer represents a complete parsed KLV unit suitable for the downstream GStreamer KLV/MPEG-TS path.</p><p>Conceptually:</p><pre><code class="language-text">klvframeinject
      │
      ▼
meta/x-klv, parsed=true
      │
      ▼
mpegtsmux
</code></pre><hr><h1>16. Pipeline events and timeline context</h1><p>Synchronization in GStreamer involves more than only buffer timestamps.</p><p>Events such as:</p><pre><code class="language-text">STREAM_START
SEGMENT
EOS
</code></pre><p>provide stream and timeline context.</p><p><code inline="">klvframeinject</code> forwards normal sink events to both output branches.</p><p>This allows both:</p><pre><code class="language-text">video_src
</code></pre><p>and:</p><pre><code class="language-text">klv_src
</code></pre><p>to participate in the same surrounding pipeline timeline.</p><p>Caps are handled separately because the outputs use different media types:</p><pre><code class="language-text">video_src
    │
    └── video/x-h264 or video/x-h265

klv_src
    │
    └── meta/x-klv
</code></pre><hr><h1>17. What happens if PTS or DTS is unknown?</h1><p>GStreamer allows timestamps to be:</p><pre><code class="language-text">GST_CLOCK_TIME_NONE
</code></pre><p>when they are unknown or not applicable.</p><p>If the incoming video buffer has:</p><pre><code class="language-text">PTS = GST_CLOCK_TIME_NONE
</code></pre><p>then the generated KLV buffer cannot magically reconstruct the missing presentation timestamp.</p><p>The relationship becomes:</p><pre><code class="language-text">Video PTS = NONE
KLV PTS   = NONE
</code></pre><p>The same applies to DTS.</p><p>Therefore good synchronization begins upstream:</p><blockquote><p>Video buffers entering <code inline="">klvframeinject</code> should carry meaningful timestamps whenever possible.</p></blockquote><hr><h1>18. KLV duration</h1><p>GStreamer buffers can also contain:</p><pre><code class="language-text">duration
</code></pre><p>which describes how long the buffer covers on the media timeline.</p><p>In the current <code inline="">klvframeinject</code> implementation, synchronization is explicitly performed using:</p><pre><code class="language-text">PTS
DTS
</code></pre><p>for the generated KLV buffer.</p><p>The KLV buffer does not currently inherit the video buffer's <code inline="">duration</code> field.</p><p>Therefore:</p><pre><code class="language-text">Video
├── PTS      preserved
├── DTS      preserved
└── duration preserved on video copy

KLV
├── PTS      copied from video
├── DTS      copied from video
└── duration not explicitly copied
</code></pre><p>For the current one-KLV-per-video-AU workflow, PTS/DTS provide the primary association.</p><hr><h1>19. Metadata source</h1><p><code inline="">klvframeinject</code> can generate its metadata from:</p><pre><code class="language-text">tags-json
</code></pre><p>or from its fallback properties.</p><p>The generic interface is:</p><pre><code class="language-text">tags-json="{...}"
</code></pre><p>containing ST 0601 tag IDs and values.</p><p>Conceptually:</p><pre><code class="language-text">application
     │
     ▼
update tags-json
     │
     ▼
next video AU arrives
     │
     ▼
klvframeinject
     │
     ▼
KLV generated from current metadata
</code></pre><p>The metadata properties are protected internally while they are read so that application-side updates do not race with packet construction.</p><hr><h1>20. Property snapshot semantics</h1><p>When an input frame arrives, <code inline="">klvframeinject</code> reads the current metadata state and uses it to construct the corresponding KLV buffer.</p><p>Conceptually:</p><pre><code class="language-text">time ─────────────────────────────────────────►

metadata A
    │
    ▼
Frame 100 arrives
    │
    └──► KLV 100 contains metadata A

metadata updated to B
                  │
                  ▼
Frame 101 arrives
                  │
                  └──► KLV 101 contains metadata B
</code></pre><p>This makes the element useful for live applications where telemetry changes continuously.</p><hr><h1>21. Dynamic metadata</h1><p>An application can therefore update metadata independently of the video source.</p><p>For example:</p><pre><code class="language-text">Telemetry thread
      │
      ├── latitude
      ├── longitude
      ├── heading
      ├── altitude
      └── other tags
             │
             ▼
        tags-json
             │
             ▼
      klvframeinject
</code></pre><p>while encoded video arrives through:</p><pre><code class="language-text">camera
  │
encoder
  │
parser
  │
klvframeinject
</code></pre><p>At the instant an Access Unit is processed, the current metadata values are encoded into its companion KLV buffer.</p><hr><h1>22. Fallback properties</h1><p>If <code inline="">tags-json</code> is empty, <code inline="">klvframeinject</code> has a simpler fallback path based on properties corresponding to:</p><pre><code class="language-text">Tag 2  → timestamp
Tag 5  → heading
Tag 13 → latitude
Tag 14 → longitude
Tag 15 → altitude
</code></pre><p>This allows quick demonstrations without building a full JSON metadata object.</p><p>For richer applications, <code inline="">tags-json</code> provides access to the broader ST 0601.8 registry.</p><hr><h1>23. Strict ST 0601.8 generation</h1><p>For a strict ST 0601.8 UAS Local Set, applications must remember that packet-level requirements go beyond simply providing geographical fields.</p><p>In particular:</p><pre><code class="language-text">Tag 2
│
└── must represent a valid ST 0601 timestamp

Tag 65
│
└── identifies the UAS Local Set version

Tag 1
│
└── checksum, generated last
</code></pre><p>For the ST 0601.8 baseline:</p><pre><code class="language-json">{
  "2": 1788523200123456,
  "13": 37.418,
  "14": -5.893,
  "65": 8
}
</code></pre><p>is conceptually more appropriate than omitting the version identifier when strict ST 0601.8 packet generation is required.</p><hr><h1>24. Current v1.0.2 Tag 2 fallback limitation</h1><p>There is an important distinction in the current <code inline="">klvframeinject</code> fallback timestamp properties.</p><p>The current properties are exposed as:</p><pre><code class="language-text">timestamp
use-system-time
</code></pre><p>and the default:</p><pre><code class="language-text">use-system-time = true
</code></pre><p>uses the system Unix clock.</p><p>However, in the current v1.0.2 implementation the fallback path obtains that value using second-resolution Unix time.</p><p>MISB ST 0601 Tag 2 requires:</p><pre><code class="language-text">microseconds since Unix epoch
</code></pre><p>Therefore:</p><blockquote><p>[!WARNING]<br>The current <code inline="">use-system-time</code> fallback path in <code inline="">klvframeinject</code> does not by itself generate a correctly scaled ST 0601 Tag 2 value.</p><p>For standards-correct Tag 2 generation in the current implementation, provide an explicit microsecond timestamp through the metadata path rather than relying on the second-based fallback.</p></blockquote><p>This limitation concerns the <strong>Tag 2 value inside the KLV packet</strong>.</p><p>It does not change the PTS/DTS synchronization mechanism described above.</p><hr><h1>25. Absolute-time synchronization strategy</h1><p>A production system often has:</p><pre><code class="language-text">camera clock
autopilot / telemetry clock
system UTC clock
GStreamer media clock
</code></pre><p>These clocks are not automatically identical.</p><p>A good architecture establishes an explicit relationship between them.</p><p>For example:</p><pre><code class="language-text">               synchronized UTC source
                  /           \
                 /             \
                ▼               ▼
        video capture time    telemetry time
                │               │
                │               ▼
                │            Tag 2
                │
                ▼
          media pipeline
                │
                ▼
               PTS
</code></pre><p>Possible UTC synchronization sources include:</p><pre><code class="language-text">GNSS
PTP
NTP
hardware time synchronization
disciplined system clock
</code></pre><p>The choice depends on the timing accuracy required by the system.</p><hr><h1>26. Do not derive UTC from PTS without a reference</h1><p>A common mistake is:</p><pre><code class="language-text">Tag 2 = PTS
</code></pre><p>This is normally incorrect.</p><p>PTS could be:</p><pre><code class="language-text">3,500,000,000 ns
</code></pre><p>meaning:</p><pre><code class="language-text">3.5 seconds into the current media timeline
</code></pre><p>It provides no absolute UTC information by itself.</p><p>To derive UTC from media time, the system would need an explicit mapping such as:</p><pre><code class="language-text">UTC_at_pipeline_reference
+
running_time
=
UTC_for_frame
</code></pre><p>Without such a reference:</p><pre><code class="language-text">PTS → UTC
</code></pre><p>is undefined.</p><hr><h1>27. Likewise, do not use Tag 2 as raw GStreamer PTS</h1><p>The opposite conversion is also not normally correct.</p><p>Consider:</p><pre><code class="language-text">Tag 2 = 1788523200123456 µs
</code></pre><p>Converting that directly into nanoseconds and assigning it as a GStreamer PTS would produce:</p><pre><code class="language-text">1788523200123456000 ns
</code></pre><p>which represents time since the Unix epoch rather than the normal running-time domain expected by the pipeline.</p><p>PTS must remain consistent with the current GStreamer segment and media timeline.</p><hr><h1>28. Sender architecture</h1><p>A typical complete sender architecture is:</p><pre><code class="language-text">Camera
  │
  ▼
Video Encoder
  │
  ▼
H.264 / H.265 Parser
  │
  │    Access Units + PTS/DTS
  ▼
klvframeinject ◄──────────── Telemetry / metadata
  │        │
  │        └──── KLV
  │              PTS/DTS copied from video
  │
  └───────────── Video
       │           │
       ▼           ▼
     queue        queue
       │           │
       └─────┬─────┘
             ▼
         mpegtsmux
             │
             ▼
        tspmtrewrite
             │
             ▼
       SRT / UDP / File
</code></pre><p>The important synchronization point is:</p><pre><code class="language-text">klvframeinject
</code></pre><p>because this is where each generated metadata buffer receives the media timestamps of its corresponding video Access Unit.</p><hr><h1>29. MPEG-TS does not remove the relationship</h1><p>After both branches enter:</p><pre><code class="language-text">mpegtsmux
</code></pre><p>they become different elementary streams inside the same MPEG Transport Stream.</p><p>Conceptually:</p><pre><code class="language-text">MPEG-TS
│
├── Video elementary stream
│     ├── frame / AU at T0
│     ├── frame / AU at T1
│     └── frame / AU at T2
│
└── KLV elementary stream
      ├── metadata at T0
      ├── metadata at T1
      └── metadata at T2
</code></pre><p>Transport multiplexing interleaves packets on the wire, so bytes belonging to video and KLV are not expected to appear physically adjacent.</p><p>Their <strong>timing information</strong>, not byte adjacency, preserves the association.</p><hr><h1>30. Transport order vs media time</h1><p>Suppose the muxer emits packets in this order:</p><pre><code class="language-text">TS video packet
TS video packet
TS KLV packet
TS video packet
TS KLV packet
...
</code></pre><p>This does not imply that:</p><pre><code class="language-text">nearest packet = associated metadata
</code></pre><p>Association should be based on timestamps and stream semantics.</p><p>Conceptually:</p><pre><code class="language-text">WIRE ORDER
──────────►

V V V K V K V V K ...

       ≠

MEDIA RELATIONSHIP

Frame T0 ↔ Metadata T0
Frame T1 ↔ Metadata T1
Frame T2 ↔ Metadata T2
</code></pre><hr><h1>31. Receiver architecture</h1><p>A typical receiver performs the reverse process:</p><pre><code class="language-text">SRT / UDP / File
        │
        ▼
      MPEG-TS
        │
        ▼
     tsdemux
       /   \
      /     \
     ▼       ▼
  Video     KLV
    │        │
    ▼        ▼
 decoder   klvmetadec
    │        │
    ▼        ▼
 frames     JSON
</code></pre><p>Both streams retain timing information from the transport pipeline.</p><p>The application can then associate decoded metadata with the appropriate video presentation time.</p><hr><h1>32. Receiver-side matching</h1><p>Conceptually, the receiver may observe:</p><pre><code class="language-text">Video frame
PTS = T

KLV metadata
PTS = T
</code></pre><p>and associate them:</p><pre><code class="language-text">          PTS = T
        ┌───────┐
        │       │
        ▼       ▼
      Video    KLV
        │       │
        └───┬───┘
            ▼
      same media time
</code></pre><p>The exact application strategy depends on:</p><pre><code class="language-text">latency
jitter
decoder reordering
buffering
transport
desired tolerance
</code></pre><p>Receivers should not assume that the KLV callback and video callback will occur at exactly the same wall-clock instant.</p><hr><h1>33. Jitter and buffering</h1><p>Network transport can introduce:</p><pre><code class="language-text">delay
jitter
packet reordering
buffering
</code></pre><p>For example:</p><pre><code class="language-text">Sender:

Video T0 ─────┐
KLV   T0 ─────┘


Network:

Video T0 ───────────────►
KLV   T0 ─────────────────────►


Receiver:

arrival times differ
        │
        ▼
timestamps still identify T0
</code></pre><p>The media timestamp relationship survives even if wall-clock arrival times differ.</p><p>This is one reason timestamp-based synchronization is more robust than matching data by arrival order.</p><hr><h1>34. SRT latency</h1><p>When using SRT, buffering may deliberately delay delivery to recover from network loss and jitter.</p><p>That latency does not inherently break video/KLV synchronization because both streams remain inside the same MPEG Transport Stream and retain their timing relationship.</p><p>Conceptually:</p><pre><code class="language-text">sender timeline
      │
      ▼
MPEG-TS
      │
      ▼
SRT latency buffer
      │
      ▼
receiver timeline
</code></pre><p>The important requirement is to process both elementary streams consistently after demultiplexing.</p><hr><h1>35. Why metadata should describe the frame, not the network time</h1><p>Suppose a frame was captured at:</p><pre><code class="language-text">12:00:00.100 UTC
</code></pre><p>but network buffering causes it to arrive at:</p><pre><code class="language-text">12:00:00.500 UTC
</code></pre><p>The metadata should describe:</p><pre><code class="language-text">12:00:00.100 UTC
</code></pre><p>not:</p><pre><code class="language-text">12:00:00.500 UTC
</code></pre><p>Conceptually:</p><pre><code class="language-text">capture / metadata time
        │
        └── Tag 2

transport delay
        │
        └── should not redefine Tag 2
</code></pre><p>This distinction is especially important for:</p><pre><code class="language-text">geolocation
sensor pointing
target tracking
multi-sensor fusion
post-flight analysis
</code></pre><hr><h1>36. Metadata freshness</h1><p>A per-frame KLV architecture does not automatically guarantee that every metadata value was measured exactly at that frame's capture instant.</p><p>For example:</p><pre><code class="language-text">GNSS       10 Hz
attitude  100 Hz
video      30 fps
</code></pre><p>The application may need to decide whether to:</p><pre><code class="language-text">use latest sample
interpolate
extrapolate
time-align sensor measurements
</code></pre><p>before updating <code inline="">klvframeinject</code>.</p><p>Therefore:</p><pre><code class="language-text">KLV/frame PTS synchronization
</code></pre><p>and:</p><pre><code class="language-text">sensor measurement synchronization
</code></pre><p>are related but separate engineering problems.</p><hr><h1>37. Example sensor timing problem</h1><p>Consider:</p><pre><code class="language-text">GNSS sample:
12:00:00.000

Video frame:
12:00:00.025

Next GNSS sample:
12:00:00.100
</code></pre><p>For the video frame, an application could choose:</p><pre><code class="language-text">latest available:
12:00:00.000

interpolated:
value estimated at 12:00:00.025

delayed processing:
wait for surrounding samples
</code></pre><p><code inline="">gstklvplugin</code> does not impose one of these sensor-fusion policies.</p><p>Its responsibility begins once the application supplies the metadata to associate with the frame.</p><hr><h1>38. Recommended timing architecture</h1><p>For demanding systems, a good conceptual architecture is:</p><pre><code class="language-text">                Common time source
                       │
       ┌───────────────┼────────────────┐
       │               │                │
       ▼               ▼                ▼
    Camera           GNSS/INS         Payload
       │               │                │
       ▼               ▼                ▼
 timestamp          timestamp         timestamp
       │               │                │
       └───────────────┬┴────────────────┘
                       ▼
                 time alignment
                       │
                       ▼
                 ST 0601 metadata
                       │
                       ▼
                klvframeinject
                       │
            ┌──────────┴──────────┐
            ▼                     ▼
          video                   KLV
          PTS T                  PTS T
</code></pre><p>This separates:</p><pre><code class="language-text">clock synchronization
sensor fusion/time alignment
KLV encoding
media synchronization
transport
</code></pre><p>into explicit responsibilities.</p><hr><h1>39. Testing synchronization</h1><p>A useful synchronization test assigns known timestamps to input video buffers:</p><pre><code class="language-text">Video input:

Frame 0 → PTS 1 s, DTS 0.9 s
Frame 1 → PTS 2 s, DTS 1.9 s
Frame 2 → PTS 3 s, DTS 2.9 s
</code></pre><p>The KLV output should contain:</p><pre><code class="language-text">KLV 0 → PTS 1 s, DTS 0.9 s
KLV 1 → PTS 2 s, DTS 1.9 s
KLV 2 → PTS 3 s, DTS 2.9 s
</code></pre><p>That verifies the media-timeline contract independently of the actual ST 0601 Tag 2 value.</p><hr><h1>40. Debugging synchronization</h1><p>Enable plugin debugging with:</p><pre><code class="language-bash">export KLV_DEBUG=1
</code></pre><p>and use normal GStreamer debugging when necessary:</p><pre><code class="language-bash">GST_DEBUG=3
</code></pre><p>The plugin can report generated KLV sizes and PTS values, making it easier to verify that metadata is being produced for the expected video Access Units.</p><p>Useful questions when debugging include:</p><pre><code class="language-text">Does the input video have valid PTS?
Does it have valid DTS?
Does each input buffer represent one Access Unit?
Does each input buffer produce one KLV buffer?
Do video and KLV outputs have matching PTS?
Are both branches reaching mpegtsmux?
Is receiver-side buffering changing callback order?
</code></pre><hr><h1>41. Common synchronization mistakes</h1><h2>Using Unix UTC directly as PTS</h2><p>Incorrect:</p><pre><code class="language-text">PTS = Unix timestamp
</code></pre><p>unless the complete pipeline was explicitly designed around that time domain.</p><hr><h2>Using PTS directly as Tag 2</h2><p>Incorrect:</p><pre><code class="language-text">Tag 2 = PTS
</code></pre><p>unless an explicit conversion to UTC has been defined.</p><hr><h2>Generating metadata after the associated frame is lost</h2><p>If the application cannot identify which metadata belongs to which frame, copying a timestamp later cannot reconstruct the original physical relationship.</p><hr><h2>Matching receiver data only by arrival order</h2><p>Incorrect:</p><pre><code class="language-text">next KLV callback
=
next video callback
</code></pre><p>Network buffering and decoder reordering can invalidate this assumption.</p><p>Prefer media timestamps.</p><hr><h2>Ignoring DTS for reordered compressed video</h2><p>PTS and DTS can differ.</p><p>Preserving both avoids imposing assumptions on the encoded video structure.</p><hr><h2>Assuming identical PTS means identical sensor measurement time</h2><p>PTS identifies media association.</p><p>The metadata values themselves still need to have been sampled or time-aligned correctly.</p><hr><h1>42. Responsibilities by layer</h1><p>A useful way to separate timing responsibilities is:</p>
Layer | Timing responsibility
-- | --
Sensor / GNSS / INS | Measurement timestamps
Application | Sensor time alignment
MISB ST 0601 | Absolute metadata UTC time through Tag 2
klvframeinject | Associate generated KLV with video PTS/DTS
GStreamer | Media timeline and scheduling
mpegtsmux | Multiplex timed streams
SRT / UDP | Transport bytes over the network
Receiver | Recover and associate timed video/KLV streams

<p>No single timestamp replaces all of these layers.</p><hr><h1>43. Summary</h1><p>The key synchronization rule in <code inline="">gstklvplugin</code> is simple:</p><pre><code class="language-text">Incoming video AU
PTS = T
DTS = D
       │
       ▼
klvframeinject
       │
       ├──────────────► Video
       │               PTS = T
       │               DTS = D
       │
       └──────────────► KLV
                       PTS = T
                       DTS = D
</code></pre><p>while inside the KLV payload:</p><pre><code class="language-text">Tag 2
=
absolute UTC time in microseconds since Unix epoch
</code></pre><p>Therefore:</p><pre><code class="language-text">PTS/DTS
│
└── synchronize KLV with the media timeline

Tag 2
│
└── identifies absolute metadata time
</code></pre><p>Both are important, but they are not interchangeable.</p><hr><h1>44. Related pages</h1><p>For the KLV binary format:</p><p>➡️ <strong>[[Understanding KLV]]</strong></p><p>For ST 0601 timing requirements:</p><p>➡️ <strong>[[MISB ST 0601.8]]</strong></p><p>For Tag 2 and other metadata fields:</p><p>➡️ <strong>[[ST 0601 Tag Reference]]</strong></p><p>For packet encoding and integrity:</p><p>➡️ <strong>[[Checksums, BER and Universal Labels]]</strong></p><p>For MPEG-TS transport:</p><p>➡️ <strong>[[MPEG-TS Metadata Signaling]]</strong></p><p>For complete streaming pipelines:</p><p>➡️ <strong>[[Pipeline Architecture]]</strong></p><hr><h2>References</h2><p>This page is based on:</p><ul><li><p><strong>MISB ST 0601.8 — UAS Datalink Local Set</strong></p></li><li><p><strong>SMPTE ST 336 — Data Encoding Protocol Using Key-Length-Value</strong></p></li><li><p><strong>GStreamer <code inline="">GstBuffer</code> timestamp semantics</strong></p></li><li><p>the current <code inline="">gstklvplugin</code> <code inline="">klvframeinject</code> implementation.</p></li></ul><p>For normative metadata timing requirements, MISB ST 0601 remains authoritative. For GStreamer media timing semantics, the upstream GStreamer documentation remains authoritative.</p></body></html>