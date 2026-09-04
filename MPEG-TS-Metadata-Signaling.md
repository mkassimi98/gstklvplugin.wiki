<html><head></head><body><h1>MPEG-TS Metadata Signaling</h1><p><code inline="">gstklvplugin</code> can carry <strong>MISB ST 0601 KLV metadata alongside video inside an MPEG Transport Stream</strong>.</p><p>The transport path is typically:</p><pre><code class="language-text">Video ───────────────┐
                     │
                     ▼
                  mpegtsmux
                     │
KLV ─────────────────┘
                     │
                     ▼
                tspmtrewrite
                     │
                     ▼
                  MPEG-TS
                     │
            ┌────────┼────────┐
            ▼        ▼        ▼
           SRT      UDP      File
</code></pre><p>The role of:</p><pre><code class="language-text">tspmtrewrite
</code></pre><p>is not to modify the KLV payload itself.</p><p>Its purpose is to ensure that the <strong>MPEG-TS Program Map Table (PMT)</strong> identifies the KLV elementary stream using the metadata signalling required by the current <code inline="">gstklvplugin</code> interoperability model.</p><blockquote><p>[!IMPORTANT]<br>The current implementation deliberately uses:</p><pre><code class="language-text">stream_type              = 0x06
registration_descriptor  = KLVA
metadata_descriptor      = 0x26
</code></pre><p>rather than blindly changing the KLV elementary stream to <code inline="">stream_type = 0x15</code>.</p><p>This is an intentional compatibility decision based on the actual KLV payload emitted through GStreamer's <code inline="">mpegtsmux</code>.</p></blockquote><hr><h1>1. MPEG Transport Stream overview</h1><p>MPEG Transport Stream is designed to multiplex multiple elementary streams into a single transport.</p><p>A simplified stream may contain:</p><pre><code class="language-text">MPEG Transport Stream
│
├── Program Specific Information
│   │
│   ├── PAT
│   └── PMT
│
├── Video Elementary Stream
│
└── KLV Metadata Elementary Stream
</code></pre><p>The elementary streams are packetized and distributed across fixed-size MPEG-TS packets.</p><p>For normal MPEG-TS:</p><pre><code class="language-text">TS packet size = 188 bytes
</code></pre><p>Each transport packet begins with:</p><pre><code class="language-text">sync byte = 0x47
</code></pre><hr><h1>2. Packet Identifiers — PIDs</h1><p>Each logical stream inside an MPEG Transport Stream is associated with a:</p><pre><code class="language-text">PID
</code></pre><p>or:</p><pre><code class="language-text">Packet Identifier
</code></pre><p>Conceptually:</p><pre><code class="language-text">PID 0x0000
    │
    └── PAT

PID 0x0100
    │
    └── Video

PID 0x0101
    │
    └── KLV

PID 0x1000
    │
    └── PMT
</code></pre><p>The exact PID values are selected by the muxer and can vary.</p><p>The important point is that a receiver needs a way to determine:</p><pre><code class="language-text">PID X = video
PID Y = KLV metadata
</code></pre><p>That information is provided primarily through the <strong>Program Map Table</strong>.</p><hr><h1>3. Program Association Table — PAT</h1><p>The PAT is carried on:</p><pre><code class="language-text">PID = 0x0000
</code></pre><p>Its main job is to associate MPEG-TS programs with their corresponding PMT PIDs.</p><p>Conceptually:</p><pre><code class="language-text">PAT
│
└── Program 1
      │
      └── PMT PID = 0x1000
</code></pre><p>A receiver normally begins by reading the PAT:</p><pre><code class="language-text">MPEG-TS
   │
   ▼
find PID 0x0000
   │
   ▼
parse PAT
   │
   ▼
discover PMT PID
</code></pre><p><code inline="">tspmtrewrite</code> follows this same process.</p><hr><h1>4. Program Map Table — PMT</h1><p>The PMT describes the elementary streams belonging to a program.</p><p>For example:</p><pre><code class="language-text">PMT
│
├── Video ES
│   ├── PID
│   └── stream_type
│
└── Metadata ES
    ├── PID
    ├── stream_type
    └── descriptors
</code></pre><p>A receiver uses the PMT to understand what kind of data is carried by each PID.</p><p>Without appropriate signalling, a PID containing valid KLV bytes may still be difficult for another implementation to identify correctly.</p><hr><h1>5. Elementary stream signalling</h1><p>Each PMT elementary-stream entry contains at least:</p><pre><code class="language-text">stream_type
elementary_PID
ES_info_length
descriptors...
</code></pre><p>Conceptually:</p><pre><code class="language-text">PMT Elementary Stream Entry
│
├── stream_type
├── elementary_PID
└── descriptors
</code></pre><p>The combination of:</p><pre><code class="language-text">stream_type
+
registration descriptors
+
metadata descriptors
</code></pre><p>can identify the semantic meaning of a stream.</p><hr><h1>6. GStreamer KLV input to <code inline="">mpegtsmux</code></h1><p>GStreamer <code inline="">mpegtsmux</code> accepts KLV metadata using:</p><pre><code class="language-text">meta/x-klv, parsed=true
</code></pre><p>This means that <code inline="">gstklvplugin</code> can produce complete KLV buffers and provide them directly to the muxer.</p><p>A typical pipeline is:</p><pre><code class="language-text">klvframeinject
      │
      ▼
meta/x-klv, parsed=true
      │
      ▼
   mpegtsmux
</code></pre><p>Video enters another request pad of the same muxer:</p><pre><code class="language-text">H.264 / H.265
      │
      ▼
   mpegtsmux
</code></pre><p>The result is one MPEG Transport Stream containing both elementary streams.</p><hr><h1>7. What <code inline="">mpegtsmux</code> provides</h1><p><code inline="">mpegtsmux</code> performs the actual MPEG-TS multiplexing.</p><p>Its responsibilities include:</p><pre><code class="language-text">elementary stream packetization
PES construction
PID assignment
PAT generation
PMT generation
TS packet creation
stream interleaving
</code></pre><p>It is therefore responsible for the media container.</p><p>However, the exact signalling produced by the generic GStreamer KLV path does not necessarily represent every MISB metadata-transport structure required by every standards profile.</p><p>This is where:</p><pre><code class="language-text">tspmtrewrite
</code></pre><p>is used.</p><hr><h1>8. Why <code inline="">tspmtrewrite</code> exists</h1><p>The sender architecture is:</p><pre><code class="language-text">                 VIDEO
                   │
                   ▼
              mpegtsmux
                   ▲
                   │
                  KLV
                   │
                   ▼
              MPEG-TS
                   │
                   ▼
             tspmtrewrite
                   │
                   ▼
         MPEG-TS with rewritten
             KLV signalling
</code></pre><p><code inline="">tspmtrewrite</code> inspects the transport stream after it has been created.</p><p>It:</p><ol><li><p>discovers the PMT PID from the PAT;</p></li><li><p>parses the PMT;</p></li><li><p>finds the KLV elementary stream;</p></li><li><p>identifies it through its existing <code inline="">KLVA</code> registration;</p></li><li><p>updates its stream signalling;</p></li><li><p>adds the MISB-oriented metadata descriptor;</p></li><li><p>rebuilds the PMT;</p></li><li><p>updates PMT versioning and continuity information.</p></li></ol><p>The KLV payload itself remains unchanged.</p><hr><h1>9. Current gstklvplugin signalling</h1><p>The current implementation represents the KLV elementary stream using:</p><pre><code class="language-text">stream_type = 0x06
</code></pre><p>together with:</p><pre><code class="language-text">registration_descriptor
descriptor_tag = 0x05
identifier     = "KLVA"
</code></pre><p>and:</p><pre><code class="language-text">metadata_descriptor
descriptor_tag = 0x26
</code></pre><p>Therefore the resulting PMT entry is conceptually:</p><pre><code class="language-text">KLV Elementary Stream
│
├── stream_type = 0x06
│
├── PID = KLV_PID
│
├── registration_descriptor (0x05)
│     │
│     └── "KLVA"
│
└── metadata_descriptor (0x26)
      │
      └── MISB / KLVA metadata information
</code></pre><hr><h1>10. <code inline="">stream_type = 0x06</code></h1><p>MPEG-TS stream type:</p><pre><code class="language-text">0x06
</code></pre><p>identifies:</p><pre><code class="language-text">PES packets containing private data
</code></pre><p>By itself, this does not explain what kind of private data is present.</p><p>That is why descriptors are important.</p><p>Conceptually:</p><pre><code class="language-text">stream_type = 0x06
       │
       ▼
"private data"
       │
       ▼
look at descriptors
       │
       ▼
"this private data is KLVA KLV metadata"
</code></pre><p>The descriptors refine the interpretation of the stream.</p><hr><h1>11. Registration descriptor — <code inline="">0x05</code></h1><p>The MPEG registration descriptor uses:</p><pre><code class="language-text">descriptor_tag = 0x05
</code></pre><p>The first four payload bytes contain a registration identifier.</p><p>For KLV metadata, the identifier is:</p><pre><code class="language-text">KLVA
</code></pre><p>ASCII representation:</p><pre><code class="language-text">K  L  V  A
│  │  │  │
4B 4C 56 41
</code></pre><p>Therefore the important bytes are:</p><pre><code class="language-text">05 04 4B 4C 56 41
</code></pre><p>conceptually:</p><pre><code class="language-text">05
│
└── registration_descriptor

04
│
└── descriptor payload length

4B 4C 56 41
│
└── "KLVA"
</code></pre><p>This descriptor allows consumers to recognize the private stream as KLV metadata rather than arbitrary private PES data.</p><hr><h1>12. Metadata descriptor — <code inline="">0x26</code></h1><p><code inline="">tspmtrewrite</code> additionally inserts:</p><pre><code class="language-text">metadata_descriptor
</code></pre><p>identified by:</p><pre><code class="language-text">descriptor_tag = 0x26
</code></pre><p>The descriptor provides additional metadata-specific information.</p><p>The current <code inline="">gstklvplugin</code> implementation exposes the relevant fields as element properties.</p><hr><h1>13. Default metadata descriptor values</h1><p>The current defaults are:</p>
Field | Default
-- | --
metadata_application_format | 0xFFFF
metadata_application_format_identifier | MISB
metadata_format | 0xFF
metadata_format_identifier | KLVA
metadata_service_id | 0x01
decoder_config_flags | 0x00

<p>The use of:</p><pre><code class="language-text">metadata_application_format = 0xFFFF
</code></pre><p>means that an explicit four-character application identifier follows:</p><pre><code class="language-text">MISB
</code></pre><p>Likewise:</p><pre><code class="language-text">metadata_format = 0xFF
</code></pre><p>means that an explicit four-character format identifier follows:</p><pre><code class="language-text">KLVA
</code></pre><hr><h1>14. Default metadata descriptor bytes</h1><p>With the default configuration, the descriptor payload generated by <code inline="">tspmtrewrite</code> is:</p><pre><code class="language-text">FF FF
4D 49 53 42
FF
4B 4C 56 41
01
00
</code></pre><p>which can be interpreted as:</p><pre><code class="language-text">FF FF
│
└── metadata_application_format = 0xFFFF

4D 49 53 42
│
└── "MISB"

FF
│
└── metadata_format = 0xFF

4B 4C 56 41
│
└── "KLVA"

01
│
└── metadata_service_id

00
│
└── decoder_config_flags
</code></pre><p>The complete descriptor includes:</p><pre><code class="language-text">26 0D
</code></pre><p>before the payload:</p><pre><code class="language-text">26 0D
FF FF 4D 49 53 42
FF 4B 4C 56 41
01 00
</code></pre><p>where:</p><pre><code class="language-text">26
│
└── metadata_descriptor tag

0D
│
└── 13-byte payload
</code></pre><hr><h1>15. Why not simply use <code inline="">stream_type = 0x15</code>?</h1><p>This is one of the most important design decisions in <code inline="">gstklvplugin</code>.</p><p>A standards-level metadata transport model can use:</p><pre><code class="language-text">stream_type = 0x15
</code></pre><p>for metadata carried in PES packets.</p><p>It may therefore appear tempting to rewrite:</p><pre><code class="language-text">0x06
</code></pre><p>into:</p><pre><code class="language-text">0x15
</code></pre><p>and declare the stream standards-correct.</p><p>That is <strong>not sufficient</strong>.</p><p>The PMT signalling and the elementary-stream payload structure must agree.</p><hr><h1>16. Signalling does not transform payload bytes</h1><p>Changing:</p><pre><code class="language-text">stream_type
</code></pre><p>only changes metadata in the PMT.</p><p>It does not automatically transform:</p><pre><code class="language-text">raw KLV packet
</code></pre><p>into a different MPEG metadata access-unit representation.</p><p>Conceptually:</p><pre><code class="language-text">raw KLV bytes
     │
     │ change PMT only
     ▼
raw KLV bytes
</code></pre><p>The payload is still the same.</p><p>Therefore:</p><pre><code class="language-text">set stream_type = 0x15
</code></pre><p>does <strong>not</strong> imply:</p><pre><code class="language-text">correctly formed MPEG metadata access unit
</code></pre><hr><h1>17. The GStreamer interoperability problem</h1><p>The current GStreamer <code inline="">mpegtsmux</code> KLV path accepts:</p><pre><code class="language-text">meta/x-klv, parsed=true
</code></pre><p>and carries those KLV units through its MPEG-TS path.</p><p>It does not automatically wrap the application KLV buffers in every metadata access-unit structure that would be implied by blindly signalling them as another metadata stream type.</p><p>If the resulting PID is changed to:</p><pre><code class="language-text">stream_type = 0x15
</code></pre><p>while leaving the raw payload unchanged, GStreamer <code inline="">tsdemux</code> attempts to interpret the payload according to the metadata-access-unit representation associated with that stream type.</p><p>The payload does not match that expectation.</p><p>The result is a demuxing failure.</p><hr><h1>18. Current compatibility solution</h1><p>For this reason, <code inline="">gstklvplugin</code> deliberately uses:</p><pre><code class="language-text">stream_type = 0x06
</code></pre><p>plus:</p><pre><code class="language-text">registration_descriptor = KLVA
</code></pre><p>plus:</p><pre><code class="language-text">metadata_descriptor = 0x26
</code></pre><p>Conceptually:</p><pre><code class="language-text">                 Actual payload
                       │
                       ▼
                    raw KLV
                       │
                       ▼
             MPEG private PES data
                       │
                       ▼
               stream_type 0x06
                       │
                       ▼
               descriptor "KLVA"
                       │
                       ▼
           metadata_descriptor 0x26
</code></pre><p>This preserves agreement between:</p><pre><code class="language-text">PMT signalling
</code></pre><p>and:</p><pre><code class="language-text">actual bytes carried
</code></pre><p>while maintaining interoperability with GStreamer's <code inline="">tsdemux</code>.</p><hr><h1>19. Why this is preferable to fake <code inline="">0x15</code></h1><p>The alternative would be:</p><pre><code class="language-text">PMT says:
metadata access units
       │
       ▼
stream_type = 0x15

but payload contains:
raw KLV
</code></pre><p>That creates a semantic mismatch.</p><p><code inline="">gstklvplugin</code> instead chooses:</p><pre><code class="language-text">PMT says:
private PES identified as KLVA
       │
       ▼
payload:
raw KLV
</code></pre><p>The signalling therefore reflects the actual implementation rather than pretending that another wire format is present.</p><hr><h1>20. What would be required for true <code inline="">0x15</code> carriage?</h1><p>Supporting a <code inline="">0x15</code> metadata transport model correctly would require more than modifying the PMT.</p><p>A dedicated transport implementation would need to ensure that the KLV metadata is wrapped in the appropriate MPEG metadata access-unit representation expected for that signalling mode.</p><p>Conceptually:</p><pre><code class="language-text">KLV
 │
 ▼
metadata access-unit construction
 │
 ▼
PES metadata payload
 │
 ▼
stream_type = 0x15
</code></pre><p>Only then would:</p><pre><code class="language-text">PMT signalling
</code></pre><p>and:</p><pre><code class="language-text">PES payload structure
</code></pre><p>describe the same transport format.</p><p>The current <code inline="">gstklvplugin</code> + <code inline="">mpegtsmux</code> path does not perform that additional wrapping step.</p><hr><h1>21. <code inline="">tspmtrewrite</code> operation</h1><p>At runtime:</p><pre><code class="language-text">MPEG-TS input
      │
      ▼
scan TS packets
      │
      ▼
find PID 0x0000
      │
      ▼
parse PAT
      │
      ▼
discover PMT PID
      │
      ▼
parse PMT
      │
      ▼
find ES containing KLVA registration
      │
      ▼
rewrite PMT entry
      │
      ▼
rebuild PMT section
      │
      ▼
replace PMT packets
</code></pre><p>Only elementary streams already identified through the:</p><pre><code class="language-text">KLVA
</code></pre><p>registration descriptor are candidates for rewriting.</p><hr><h1>22. PMT version number</h1><p>MPEG-TS receivers use the PMT:</p><pre><code class="language-text">version_number
</code></pre><p>to detect changes.</p><p>If the PMT contents change:</p><pre><code class="language-text">old PMT
   │
   ▼
rewrite
   │
   ▼
new PMT
</code></pre><p>the version number must change.</p><p><code inline="">tspmtrewrite</code> therefore increments the PMT version:</p><pre><code class="language-text">version = (version + 1) mod 32
</code></pre><p>Conceptually:</p><pre><code class="language-text">version 7
    │
    ▼
rewrite
    │
    ▼
version 8
</code></pre><p>and:</p><pre><code class="language-text">version 31
    │
    ▼
rewrite
    │
    ▼
version 0
</code></pre><hr><h1>23. PMT CRC</h1><p>A PMT section contains its own MPEG-2 PSI CRC.</p><p>Changing any PMT byte invalidates the existing CRC.</p><p>Therefore:</p><pre><code class="language-text">parse PMT
   │
   ▼
modify PMT
   │
   ▼
rebuild section
   │
   ▼
recalculate CRC
</code></pre><p>must be treated as one operation.</p><p><code inline="">tspmtrewrite</code> uses the project's MPEG-TS PSI helpers to rebuild the modified PMT section with consistent section data.</p><hr><h1>24. Continuity counter</h1><p>MPEG Transport Stream packets contain a four-bit:</p><pre><code class="language-text">continuity_counter
</code></pre><p>for each PID.</p><p>It operates modulo 16:</p><pre><code class="language-text">0
1
2
...
14
15
0
1
...
</code></pre><p><code inline="">tspmtrewrite</code> seeds its rewritten PMT continuity counter from the incoming PMT and increments it modulo 16 when replacing subsequent PMT packets.</p><p>This avoids creating unnecessary continuity discontinuities in the PMT PID.</p><hr><h1>25. No modification of KLV packets</h1><p><code inline="">tspmtrewrite</code> does <strong>not</strong> inspect or change:</p><pre><code class="language-text">ST 0601 tags
KLV Universal Labels
BER encoding
Tag 1 checksum
Tag 2 timestamps
JSON metadata
</code></pre><p>The data flow is:</p><pre><code class="language-text">KLV packet
      │
      ▼
mpegtsmux
      │
      ▼
PES / MPEG-TS
      │
      ▼
tspmtrewrite
      │
      └── changes PMT only
</code></pre><p>This separation is intentional.</p><hr><h1>26. No modification of video</h1><p>Likewise, <code inline="">tspmtrewrite</code> does not alter:</p><pre><code class="language-text">H.264
H.265
video PTS
video DTS
NAL units
video elementary-stream contents
</code></pre><p>The video path is already packetized by <code inline="">mpegtsmux</code>.</p><p><code inline="">tspmtrewrite</code> operates only on the transport-level Program Specific Information needed for metadata signalling.</p><hr><h1>27. Element properties</h1><p>The metadata descriptor can be configured through:</p><pre><code class="language-text">metadata-app-format
metadata-app-identifier
metadata-format
metadata-format-identifier
metadata-service-id
metadata-flags
</code></pre><p>Defaults:</p><pre><code class="language-text">metadata-app-format      = 0xFFFF
metadata-app-identifier  = MISB

metadata-format          = 0xFF
metadata-format-identifier = KLVA

metadata-service-id      = 0x01
metadata-flags           = 0x00
</code></pre><p>For most normal <code inline="">gstklvplugin</code> workflows these defaults should be used unless the application has a specific interoperability requirement.</p><hr><h1>28. Element caps</h1><p><code inline="">tspmtrewrite</code> operates on:</p><pre><code class="language-text">video/mpegts
systemstream = true
packetsize   = 188
</code></pre><p>for both its sink and source.</p><p>Conceptually:</p><pre><code class="language-text">video/mpegts
188-byte packets
      │
      ▼
tspmtrewrite
      │
      ▼
video/mpegts
188-byte packets
</code></pre><p>It is therefore intended to be placed <strong>after</strong> the MPEG-TS muxer.</p><hr><h1>29. Correct element order</h1><p>Recommended:</p><pre><code class="language-text">video + KLV
     │
     ▼
 mpegtsmux
     │
     ▼
tspmtrewrite
     │
     ▼
 srtsink
</code></pre><p>or:</p><pre><code class="language-text">mpegtsmux
   │
   ▼
tspmtrewrite
   │
   ▼
udpsink
</code></pre><p>or:</p><pre><code class="language-text">mpegtsmux
   │
   ▼
tspmtrewrite
   │
   ▼
filesink
</code></pre><p>Incorrect:</p><pre><code class="language-text">KLV
 │
 ▼
tspmtrewrite
 │
 ▼
mpegtsmux
</code></pre><p>because <code inline="">tspmtrewrite</code> expects an already generated MPEG Transport Stream.</p><hr><h1>30. Complete sender architecture</h1><p>A typical sender is:</p><pre><code class="language-text">Camera
  │
  ▼
H.264 / H.265 Encoder
  │
  ▼
Parser
  │
  ▼
klvframeinject ◄──────── Telemetry
  │        │
  │        │
  │        └──── KLV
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
</code></pre><hr><h1>31. Receiver architecture</h1><p>The receiver can use:</p><pre><code class="language-text">SRT / UDP / File
        │
        ▼
      MPEG-TS
        │
        ▼
      tsdemux
       /    \
      /      \
     ▼        ▼
   Video      KLV
               │
               ▼
          klvmetadec
               │
               ▼
              JSON
</code></pre><p>The:</p><pre><code class="language-text">0x06 + KLVA
</code></pre><p>signalling allows GStreamer <code inline="">tsdemux</code> to expose the KLV stream as:</p><pre><code class="language-text">meta/x-klv
</code></pre><p>instead of attempting to interpret an incompatible metadata access-unit payload.</p><hr><h1>32. MPEG-TS packet interleaving</h1><p>Once multiplexed, the stream does not look like:</p><pre><code class="language-text">VIDEO FRAME
KLV
VIDEO FRAME
KLV
</code></pre><p>at the byte level.</p><p>Instead:</p><pre><code class="language-text">TS Packet PID_VIDEO
TS Packet PID_VIDEO
TS Packet PID_PMT
TS Packet PID_KLV
TS Packet PID_VIDEO
TS Packet PID_KLV
...
</code></pre><p>The transport stream interleaves packets from multiple PIDs.</p><p>Association between metadata and video should rely on:</p><pre><code class="language-text">timing
stream identity
PES / transport semantics
</code></pre><p>rather than physical byte adjacency.</p><hr><h1>33. KLV PID identification</h1><p>When examining a captured TS, identify the KLV stream by looking for an elementary-stream PMT entry containing:</p><pre><code class="language-text">stream_type = 0x06
</code></pre><p>and:</p><pre><code class="language-text">registration_descriptor = KLVA
</code></pre><p>and:</p><pre><code class="language-text">metadata_descriptor = present
</code></pre><p>Do not identify KLV based only on:</p><pre><code class="language-text">stream_type = 0x06
</code></pre><p>because many unrelated private-data streams can use the same stream type.</p><p>The descriptors provide the necessary context.</p><hr><h1>34. Verifying a generated transport stream</h1><p>The repository provides:</p><pre><code class="language-text">tools/verify_ts_klv.py
</code></pre><p>for inspecting captured MPEG Transport Streams.</p><p>Example:</p><pre><code class="language-bash">python3 tools/verify_ts_klv.py capture.ts --list-all
</code></pre><p>For the current <code inline="">gstklvplugin</code> transport path, the expected indicators include:</p><pre><code class="language-text">stream_type: 0x06
registration_descriptor: KLVA
metadata_descriptor: present
</code></pre><p>This is one of the easiest ways to verify the resulting PMT without manually decoding PSI bytes.</p><hr><h1>35. Capturing a stream</h1><p>For an SRT workflow, the repository also contains:</p><pre><code class="language-text">tools/capture_ts_from_srt.py
</code></pre><p>A typical validation flow is:</p><pre><code class="language-bash">python3 tools/capture_ts_from_srt.py \
  --host 127.0.0.1 \
  --port 5000 \
  --output capture.ts \
  --duration 5
</code></pre><p>followed by:</p><pre><code class="language-bash">python3 tools/verify_ts_klv.py capture.ts --list-all
</code></pre><p>This separates:</p><pre><code class="language-text">stream capture
</code></pre><p>from:</p><pre><code class="language-text">PMT / KLV verification
</code></pre><p>and is useful for debugging live streaming pipelines.</p><hr><h1>36. Expected metadata descriptor</h1><p>With default properties, the KLV elementary stream should contain a metadata descriptor equivalent to:</p><pre><code class="language-text">26 0D
FF FF
4D 49 53 42
FF
4B 4C 56 41
01
00
</code></pre><p>or continuously:</p><pre><code class="language-text">26 0D FF FF 4D 49 53 42 FF 4B 4C 56 41 01 00
</code></pre><p>The ASCII sections are:</p><pre><code class="language-text">4D 49 53 42 → MISB
4B 4C 56 41 → KLVA
</code></pre><hr><h1>37. Current implementation limitations</h1><p>The current PMT rewriting implementation has several intentionally documented boundaries.</p><h2>PMT section size</h2><p><code inline="">tspmtrewrite</code> currently rewrites PMT sections only when the rebuilt section fits within the supported single 188-byte packet representation.</p><p>A PMT that becomes too large is not rewritten.</p><p>This is a current implementation limitation rather than a general MPEG-TS limitation.</p><hr><h2>Single KLV PID per PMT workflow</h2><p>The current project is designed around the typical:</p><pre><code class="language-text">one video stream
+
one KLV metadata stream
</code></pre><p>workflow.</p><p>Complex STANAG/MISP systems containing multiple independent KLV metadata services may require additional handling beyond the current implementation.</p><hr><h2>No metadata AU conversion</h2><p><code inline="">tspmtrewrite</code> does not convert:</p><pre><code class="language-text">raw KLV
</code></pre><p>into another MPEG metadata access-unit format.</p><p>Therefore it must not be interpreted as a generic converter between all ST 1402 carriage modes.</p><hr><h1>38. MPEG-TS signalling vs ST 0601 metadata</h1><p>These are completely separate layers.</p><h3>ST 0601</h3><p>Defines:</p><pre><code class="language-text">Tag 2
Tag 5
Tag 13
...
Tag 95
</code></pre><p>and the meaning of the metadata.</p><h3>SMPTE ST 336</h3><p>Defines:</p><pre><code class="language-text">Key
Length
Value
</code></pre><p>binary encoding.</p><h3>MPEG-TS / ST 1402-oriented signalling</h3><p>Defines how the metadata stream is carried and identified inside MPEG Transport Stream.</p><p>Conceptually:</p><pre><code class="language-text">MISB ST 0601.8
      │
      ▼
metadata semantics
      │
      ▼
SMPTE ST 336
      │
      ▼
KLV bytes
      │
      ▼
MPEG-TS
      │
      ▼
PMT metadata signalling
</code></pre><hr><h1>39. MPEG-TS signalling does not validate KLV</h1><p>A PMT can correctly contain:</p><pre><code class="language-text">0x06
+
KLVA
+
metadata_descriptor
</code></pre><p>while the KLV payload itself is invalid.</p><p>For example:</p><pre><code class="language-text">wrong ST 0601 UL
bad checksum
invalid BER
invalid tag value
</code></pre><p>are KLV-level problems.</p><p>Likewise, valid KLV can be carried in a badly signalled MPEG-TS.</p><p>Therefore validation should be separated:</p><pre><code class="language-text">KLV validation
      │
      ├── UL
      ├── BER
      ├── tags
      └── checksum

TS validation
      │
      ├── PAT
      ├── PMT
      ├── PID
      ├── stream_type
      └── descriptors
</code></pre><p>Both layers matter.</p><hr><h1>40. Why <code inline="">KLVA</code> matters</h1><p>Suppose two PMT entries both use:</p><pre><code class="language-text">stream_type = 0x06
</code></pre><p>One contains:</p><pre><code class="language-text">private vendor data
</code></pre><p>and another contains:</p><pre><code class="language-text">KLV metadata
</code></pre><p>Without additional descriptors they are difficult to distinguish.</p><p>With:</p><pre><code class="language-text">registration_descriptor = KLVA
</code></pre><p>the second PID can be identified explicitly.</p><p>Conceptually:</p><pre><code class="language-text">0x06
│
└── private PES data
       │
       ▼
registration = KLVA
       │
       ▼
KLV metadata
</code></pre><hr><h1>41. Debugging checklist</h1><p>When KLV is not visible on the receiver, check:</p><pre><code class="language-text">1. Does mpegtsmux receive meta/x-klv, parsed=true?

2. Does the KLV stream exist in the PMT?

3. Does it have:
   registration_descriptor = KLVA?

4. Is stream_type = 0x06?

5. Is metadata_descriptor 0x26 present?

6. Does the PMT version change after rewriting?

7. Are PMT continuity counters valid?

8. Does tsdemux expose a meta/x-klv pad?

9. Are KLV packets themselves valid?

10. Do KLV buffers carry useful PTS/DTS?
</code></pre><p>This helps distinguish:</p><pre><code class="language-text">KLV encoding problem
</code></pre><p>from:</p><pre><code class="language-text">MPEG-TS signalling problem
</code></pre><p>from:</p><pre><code class="language-text">receiver pipeline problem
</code></pre><hr><h1>42. Common mistakes</h1><h2>Changing only <code inline="">stream_type</code> to <code inline="">0x15</code></h2><p>Incorrect:</p><pre><code class="language-text">raw KLV PES
+
PMT stream_type = 0x15
</code></pre><p>without constructing the associated metadata payload representation.</p><hr><h2>Assuming <code inline="">0x06</code> alone means KLV</h2><p>It does not.</p><p>Use:</p><pre><code class="language-text">KLVA registration
</code></pre><p>to identify the stream.</p><hr><h2>Adding the descriptor before muxing</h2><p><code inline="">tspmtrewrite</code> expects:</p><pre><code class="language-text">video/mpegts
</code></pre><p>not raw KLV.</p><p>It belongs after:</p><pre><code class="language-text">mpegtsmux
</code></pre><hr><h2>Modifying PMT without updating its version</h2><p>Receivers may not correctly recognize that the PMT has changed.</p><hr><h2>Modifying PMT without rebuilding CRC</h2><p>Any PMT content change requires a valid new PSI CRC.</p><hr><h2>Using TS packet adjacency for synchronization</h2><p>Video and KLV streams are multiplexed independently.</p><p>Use media timing rather than physical packet adjacency.</p><hr><h1>43. Design philosophy</h1><p>The <code inline="">gstklvplugin</code> transport implementation follows a simple rule:</p><blockquote><p><strong>Signalling should describe the bytes that are actually present on the wire.</strong></p></blockquote><p>Therefore the project prefers:</p><pre><code class="language-text">0x06 + KLVA + metadata_descriptor
</code></pre><p>with actual raw KLV payloads over:</p><pre><code class="language-text">0x15
</code></pre><p>when the corresponding MPEG metadata access-unit representation is not actually being generated.</p><p>This avoids a transport stream that looks correct only when inspecting its PMT but fails when a receiver parses the elementary stream.</p><hr><h1>44. Summary</h1><p>The complete current transport path is:</p><pre><code class="language-text">MISB ST 0601 metadata
       │
       ▼
SMPTE ST 336 KLV
       │
       ▼
meta/x-klv, parsed=true
       │
       ▼
   mpegtsmux
       │
       ▼
MPEG Transport Stream
       │
       ▼
  tspmtrewrite
       │
       ├── stream_type = 0x06
       ├── registration = KLVA
       ├── metadata_descriptor = 0x26
       ├── PMT version update
       └── continuity handling
       │
       ▼
SRT / UDP / File
</code></pre><p>At the receiver:</p><pre><code class="language-text">MPEG-TS
   │
   ▼
tsdemux
   │
   └── identifies KLVA private stream
           │
           ▼
       meta/x-klv
           │
           ▼
      klvmetadec
           │
           ▼
          JSON
</code></pre><hr><h1>45. Related pages</h1><p>For KLV fundamentals:</p><p>➡️ <strong>[[Understanding KLV]]</strong></p><p>For the metadata model:</p><p>➡️ <strong>[[MISB ST 0601.8]]</strong></p><p>For all ST 0601 tags:</p><p>➡️ <strong>[[ST 0601 Tag Reference]]</strong></p><p>For packet encoding:</p><p>➡️ <strong>[[Checksums, BER and Universal Labels]]</strong></p><p>For timing:</p><p>➡️ <strong>[[Video–Metadata Synchronization]]</strong></p><p>For complete pipelines:</p><p>➡️ <strong>[[Pipeline Architecture]]</strong></p><p>For the element itself:</p><p>➡️ <strong>[[tspmtrewrite]]</strong></p><hr><h2>References</h2><p>This page is based on:</p><ul><li><p><strong>MISB ST 1402 — KLV transport and metadata signalling concepts</strong></p></li><li><p><strong>ISO/IEC 13818-1 — MPEG-2 Systems / Transport Stream</strong></p></li><li><p><strong>SMPTE ST 336 — KLV encoding</strong></p></li><li><p><strong>MISB ST 0601.8 — UAS Datalink Local Set</strong></p></li><li><p><strong>GStreamer <code inline="">mpegtsmux</code> and <code inline="">tsdemux</code> behaviour</strong></p></li><li><p>the current <code inline="">gstklvplugin</code> <code inline="">tspmtrewrite</code> implementation.</p></li></ul><p>The exact applicable standards remain authoritative for formal transport conformance.</p></body></html>