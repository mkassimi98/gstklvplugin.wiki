<html><head></head><body><h1>Understanding KLV</h1><p>KLV stands for <strong>Key-Length-Value</strong>.</p><p>It is a binary data-encoding model standardized by <strong>SMPTE ST 336</strong> and widely used in professional Motion Imagery systems to carry metadata together with video.</p><p>In <code inline="">gstklvplugin</code>, KLV is primarily used to represent <strong>MISB ST 0601.8 UAS Datalink Local Set metadata</strong>.</p><p>This page explains how KLV works, how an ST 0601 packet is structured, and how that representation maps to the elements provided by <code inline="">gstklvplugin</code>.</p><hr><h2>1. The basic idea</h2><p>Every KLV item consists of three parts:</p><pre><code class="language-text">+----------------------+----------------------+----------------------+
|         Key          |        Length        |        Value         |
+----------------------+----------------------+----------------------+
</code></pre><p>where:</p><ul><li><p><strong>Key</strong> identifies what the data represents;</p></li><li><p><strong>Length</strong> specifies the size of the Value;</p></li><li><p><strong>Value</strong> contains the actual encoded data.</p></li></ul><p>Conceptually:</p><pre><code class="language-text">KLV = Key + Length + Value
</code></pre><p>For example:</p><pre><code class="language-text">Key
 ↓
"What kind of metadata is this?"

Length
 ↓
"How many bytes follow?"

Value
 ↓
"The actual metadata"
</code></pre><p>The important idea is that KLV defines the <strong>binary structure</strong>, while another standard defines the <strong>meaning of the data</strong>.</p><p>For <code inline="">gstklvplugin</code>:</p><pre><code class="language-text">SMPTE ST 336
      │
      └── defines how KLV is encoded

MISB ST 0601.8
      │
      └── defines what the metadata means
</code></pre><hr><h1>2. KLV is independent of transport</h1><p>KLV itself does not define whether metadata is transported using:</p><ul><li><p>MPEG Transport Stream;</p></li><li><p>UDP;</p></li><li><p>SRT;</p></li><li><p>RTP;</p></li><li><p>a file;</p></li><li><p>shared memory;</p></li><li><p>another application protocol.</p></li></ul><p>SMPTE ST 336 defines the byte-level representation independently of the transport mechanism.</p><p>This distinction is important.</p><p>For example:</p><pre><code class="language-text">                  KLV packet
                      │
        ┌─────────────┼─────────────┐
        ▼             ▼             ▼
     MPEG-TS         RTP          File
        │
        ▼
   SRT / UDP
</code></pre><p>The same logical KLV metadata can therefore be carried through different transport mechanisms.</p><p><code inline="">gstklvplugin</code> concentrates primarily on KLV used with <strong>GStreamer and MPEG Transport Stream workflows</strong>.</p><hr><h1>3. Universal Labels</h1><p>At the outer level, many KLV structures are identified using a <strong>16-byte SMPTE Universal Label</strong>, commonly abbreviated as <strong>UL</strong>.</p><p>For the MISB ST 0601.8 UAS Datalink Local Set, the Universal Label used by <code inline="">gstklvplugin</code> is:</p><pre><code class="language-text">06 0E 2B 34 02 0B 01 01
0E 01 03 01 01 00 00 00
</code></pre><p>or:</p><pre><code class="language-text">06 0E 2B 34 02 0B 01 01 0E 01 03 01 01 00 00 00
</code></pre><p>This 16-byte key identifies the following Value as a:</p><pre><code class="language-text">MISB ST 0601 UAS Datalink Local Set
</code></pre><p>A complete packet therefore begins conceptually as:</p><pre><code class="language-text">+---------------------------+
| 16-byte Universal Label   |
+---------------------------+
| BER Length                |
+---------------------------+
| Local Set                 |
|                           |
| ... metadata items ...    |
|                           |
+---------------------------+
</code></pre><hr><h1>4. What is a Local Set?</h1><p>Using a 16-byte Universal Label for every individual metadata field would add significant overhead.</p><p>A <strong>Local Set</strong> solves this by identifying the complete metadata set once and then using compact integer tag identifiers inside it.</p><p>Instead of:</p><pre><code class="language-text">16-byte key
length
value

16-byte key
length
value

16-byte key
length
value
</code></pre><p>a Local Set can use:</p><pre><code class="language-text">16-byte Local Set key
        │
        ▼
+-------------------------------+
| Tag | Length | Value          |
| Tag | Length | Value          |
| Tag | Length | Value          |
| ...                           |
+-------------------------------+
</code></pre><p>This is particularly useful for frequently transmitted metadata such as UAV telemetry.</p><hr><h1>5. ST 0601 Local Set structure</h1><p>A simplified MISB ST 0601 packet looks like:</p><pre><code class="language-text">┌───────────────────────────────────────────────┐
│ UAS Local Set Universal Label                 │
│ 16 bytes                                      │
├───────────────────────────────────────────────┤
│ BER-encoded Local Set length                  │
├───────────────────────────────────────────────┤
│ Tag 2  │ Length │ Precision Time Stamp        │
├────────┼────────┼─────────────────────────────┤
│ Tag X  │ Length │ Metadata value              │
├────────┼────────┼─────────────────────────────┤
│ Tag Y  │ Length │ Metadata value              │
├────────┼────────┼─────────────────────────────┤
│ ...                                           │
├────────┼────────┼─────────────────────────────┤
│ Tag 1  │   2    │ Checksum                    │
└───────────────────────────────────────────────┘
</code></pre><p>The Value portion of the outer KLV packet is therefore itself a collection of smaller:</p><pre><code class="language-text">Tag + Length + Value
</code></pre><p>structures.</p><hr><h1>6. Tags</h1><p>Inside an ST 0601 Local Set, metadata fields are identified by integer <strong>Tag IDs</strong>.</p><p>Examples include:</p>
Tag | Metadata item
-- | --
1 | Checksum
2 | Precision Time Stamp
5 | Platform Heading Angle
13 | Sensor Latitude
14 | Sensor Longitude
15 | Sensor True Altitude
65 | UAS LS Version Number

<hr><h1>25. Next steps</h1><p>Now that the KLV structure is clear, continue with:</p><p>➡️ <strong>[[MISB ST 0601.8]]</strong></p><p>Detailed explanation of the UAS Datalink Local Set implemented by <code inline="">gstklvplugin</code>.</p><p>➡️ <strong>[[ST 0601 Tag Reference]]</strong></p><p>Complete metadata tag reference for the project's ST 0601.8 baseline.</p><p>➡️ <strong>[[Checksums, BER and Universal Labels]]</strong></p><p>Detailed binary encoding rules.</p><p>➡️ <strong>[[Video–Metadata Synchronization]]</strong></p><p>Relationship between ST 0601 timestamps, GStreamer PTS/DTS and video frames.</p><p>➡️ <strong>[[MPEG-TS Metadata Signaling]]</strong></p><p>How KLV is identified and transported inside MPEG Transport Streams.</p><hr><h2>References</h2><p>This page is based on the concepts and requirements defined by:</p><ul><li><p><strong>SMPTE ST 336:2017 — Data Encoding Protocol Using Key-Length-Value</strong></p></li><li><p><strong>MISB ST 0601.8 — UAS Datalink Local Set</strong></p></li><li><p><strong>MISB ST 1402 — KLV Metadata in Motion Imagery</strong></p></li><li><p><strong>GStreamer <code inline="">meta/x-klv</code> / <code inline="">mpegtsmux</code> documentation</strong></p></li></ul><p>For exact normative requirements, the applicable version of the original standard always takes precedence over this explanatory documentation.</p></body></html>