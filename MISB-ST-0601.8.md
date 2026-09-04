<html><head></head><body><h1>MISB ST 0601.8</h1><p><code inline="">gstklvplugin</code> uses <strong>MISB ST 0601.8 — UAS Datalink Local Set</strong> as its metadata baseline.</p><p>MISB ST 0601 defines a compact KLV Local Set intended primarily for carrying metadata associated with UAS Motion Imagery, including platform state, sensor geometry, geographic coordinates, target information, timing and references to other MISB metadata sets.</p><p>The current <code inline="">gstklvplugin</code> registry follows the <strong>ST 0601.8 allocation from Tag 1 through Tag 95</strong>.</p><blockquote><p>[!IMPORTANT]<br>The project intentionally targets <strong>MISB ST 0601.8</strong>.</p><p>Support for ST 0601.8 must not be interpreted as support for every later revision of MISB ST 0601.</p></blockquote><hr><h2>1. What ST 0601 defines</h2><p>SMPTE ST 336 defines the general:</p><pre><code class="language-text">Key + Length + Value
</code></pre><p>binary encoding model.</p><p>MISB ST 0601 defines what the Value of the <strong>UAS Datalink Local Set</strong> means.</p><p>The relationship is:</p><pre><code class="language-text">SMPTE ST 336
      │
      └── KLV binary encoding
              │
              ▼
        MISB ST 0601.8
              │
              └── UAS metadata semantics
</code></pre><p>An ST 0601 packet therefore consists of:</p><pre><code class="language-text">┌──────────────────────────────────────────────┐
│ UAS Datalink Local Set Universal Label       │
│ 16 bytes                                     │
├──────────────────────────────────────────────┤
│ BER-encoded Local Set length                 │
├──────────────────────────────────────────────┤
│ Tag 2  │ Length │ UNIX Time Stamp            │
├────────┼────────┼────────────────────────────┤
│ Tag X  │ Length │ Metadata                   │
├────────┼────────┼────────────────────────────┤
│ Tag Y  │ Length │ Metadata                   │
├────────┼────────┼────────────────────────────┤
│ ...                                          │
├────────┼────────┼────────────────────────────┤
│ Tag 65 │ Length │ UAS LS Version Number      │
├────────┼────────┼────────────────────────────┤
│ Tag 1  │   2    │ Checksum                   │
└──────────────────────────────────────────────┘
</code></pre><hr><h1>2. UAS Datalink Local Set Universal Label</h1><p>MISB ST 0601.8 defines the UAS Datalink Local Set Universal Label as:</p><pre><code class="language-text">06 0E 2B 34 02 0B 01 01
0E 01 03 01 01 00 00 00
</code></pre><p>or:</p><pre><code class="language-text">06 0E 2B 34 02 0B 01 01 0E 01 03 01 01 00 00 00
</code></pre><p><code inline="">gstklvplugin</code> uses this complete 16-byte Universal Label.</p><p>The current implementation validates the complete key rather than relying on only a prefix or partial match.</p><p>Historical or experimental UAS Local Set keys are not used.</p><hr><h1>3. Mandatory Local Set structure</h1><p>ST 0601.8 defines several packet-level requirements that are especially important when generating UAS metadata.</p><h2>3.1 Tag 2 must be first</h2><p>Every UAS Datalink Local Set must begin with:</p><pre><code class="language-text">Tag 2 — UNIX Time Stamp
</code></pre><p>Conceptually:</p><pre><code class="language-text">Local Set
│
├── Tag 2   ← first metadata item
├── Tag ...
├── Tag ...
├── Tag 65
└── Tag 1   ← last
</code></pre><p>Tag 2 represents the time of birth of the metadata contained in that Local Set.</p><hr><h2>3.2 Tag 1 must be last</h2><p>Every UAS Datalink Local Set must terminate with:</p><pre><code class="language-text">Tag 1 — Checksum
</code></pre><p>The checksum is used to detect corrupted metadata.</p><p><code inline="">gstklvplugin</code> treats Tag 1 specially: applications do not need to provide the final checksum as an ordinary metadata value when using the encoder path because it is generated from the encoded packet.</p><hr><h2>3.3 Tag 65 identifies the ST 0601 version</h2><p>ST 0601.8 defines:</p><pre><code class="language-text">Tag 65 — UAS LS Version Number
</code></pre><p>as a one-byte unsigned value identifying the revision of ST 0601 used to generate the metadata.</p><p>For the baseline implemented by this project:</p><pre><code class="language-text">Tag 65 = 8
</code></pre><p>corresponds to:</p><pre><code class="language-text">MISB ST 0601.8
</code></pre><p>The normative requirements in ST 0601.8 state that Tag 65 shall be present in each UAS Datalink Local Set.</p><blockquote><p>[!NOTE]<br>ST 0601.8 contains an internal editorial inconsistency regarding Tag 65.</p><p>The normative requirements in Section 6.2 state that every Local Set shall contain Tag 65, while explanatory text later in the Tag 65 section states that it does not need to be present in every packet.</p><p><code inline="">gstklvplugin</code> documentation treats the explicit Section 6.2 requirement as the normative rule.</p></blockquote><hr><h1>4. UNIX Time Stamp — Tag 2</h1><p>Tag 2 is defined as:</p><pre><code class="language-text">UNIX Time Stamp
</code></pre><p>with:</p><pre><code class="language-text">Type:       uint64
Length:     8 bytes
Units:      microseconds
Epoch:      1970-01-01 00:00:00 UTC
Resolution: 1 microsecond
</code></pre><p>Conceptually:</p><pre><code class="language-text">UTC timestamp
      │
      ▼
microseconds since Unix epoch
      │
      ▼
unsigned 64-bit integer
      │
      ▼
8-byte big-endian value
</code></pre><p>For example, applications using the JSON interface should represent Tag 2 as an integer:</p><pre><code class="language-json">{
  "2": 1770260492651783
}
</code></pre><p>rather than using seconds or floating-point Unix time.</p><hr><h2>4.1 ST 0601 time vs. GStreamer time</h2><p>The ST 0601 timestamp and GStreamer timestamps solve different problems.</p><pre><code class="language-text">ST 0601 Tag 2
      │
      └── absolute UTC metadata time

GstBuffer PTS / DTS
      │
      └── position on the media pipeline timeline
</code></pre><p>A KLV buffer may therefore contain:</p><pre><code class="language-text">Tag 2 = absolute UTC time
</code></pre><p>while simultaneously carrying:</p><pre><code class="language-text">GstBuffer PTS = media presentation time
</code></pre><p><code inline="">gstklvplugin</code> uses GStreamer timestamps to associate metadata with video while preserving ST 0601 timestamps inside the KLV payload.</p><p>See:</p><p>➡️ <strong>[[Video–Metadata Synchronization]]</strong></p><hr><h1>5. Tag and Length encoding</h1><p>ST 0601.8 uses two related but distinct encodings.</p><h2>Tag identifiers</h2><p>Local Set tag identifiers use:</p><pre><code class="language-text">BER-OID
</code></pre><p>using the minimum number of bytes necessary.</p><p>For the current ST 0601.8 allocation, Tags 1–95 all fit into a single byte.</p><p>Examples:</p><pre><code class="language-text">Tag 2  → 02
Tag 13 → 0D
Tag 65 → 41
Tag 81 → 51
Tag 95 → 5F
</code></pre><hr><h2>Length fields</h2><p>Item lengths use:</p><pre><code class="language-text">BER Short Form
</code></pre><p>or:</p><pre><code class="language-text">BER Long Form
</code></pre><p>again using the minimum valid representation.</p><p>Examples:</p><pre><code class="language-text">05
</code></pre><p>means:</p><pre><code class="language-text">5 bytes
</code></pre><p>while:</p><pre><code class="language-text">81 80
</code></pre><p>means:</p><pre><code class="language-text">128 bytes
</code></pre><p>See:</p><p>➡️ <strong>[[Checksums, BER and Universal Labels]]</strong></p><hr><h1>6. Byte ordering</h1><p>ST 0601 metadata uses <strong>big-endian byte order</strong>.</p><p>For a multi-byte integer:</p><pre><code class="language-text">0x12345678
</code></pre><p>the transmitted representation is:</p><pre><code class="language-text">12 34 56 78
</code></pre><p>with the most significant byte first.</p><p>This applies to the numeric binary representation used inside KLV Values.</p><hr><h1>7. Metadata types</h1><p>The ST 0601.8 registry used by <code inline="">gstklvplugin</code> contains several categories of metadata.</p>
Category | Examples
-- | --
Unsigned integers | Heading, speed, altitude
Signed integers | Latitude, longitude, attitude
Strings | Mission ID, platform designation
64-bit timestamps | Tags 2 and 72
Enumerations / flags | Operational and status information
Scaled values | Coordinates, angles, pressure, distances
Raw binary data | Referenced or nested structures
Nested Local Sets | Security, RVT, VMTI, SAR metadata

<hr><h1>24. ST 0601.8 is a baseline, not a ceiling</h1><p>The ST 0601 family has continued to evolve after revision 8.</p><p>Later versions can add:</p><pre><code class="language-text">new tags
new Local Sets
new Pack structures
new interpretation rules
new replacement representations
</code></pre><p>For this reason, the project explicitly identifies its metadata version instead of describing itself generically as supporting every version of ST 0601.</p><p>Current baseline:</p><pre><code class="language-text">gstklvplugin v1.0.2
        │
        ▼
MISB ST 0601.8
        │
        ▼
Tags 1–95
</code></pre><p>Future support for later ST 0601 revisions should be introduced explicitly and accompanied by corresponding registry, implementation, test and documentation updates.</p><hr><h1>25. Relationship with the rest of gstklvplugin</h1><p>ST 0601 is only the metadata-semantic layer.</p><p>The complete project architecture is:</p><pre><code class="language-text">Application metadata
        │
        ▼
  MISB ST 0601.8
        │
        ▼
  SMPTE ST 336 KLV
        │
        ▼
   GStreamer buffer
        │
        ▼
video/KLV synchronization
        │
        ▼
     MPEG-TS
        │
        ▼
MISB ST 1402-oriented signalling
        │
        ▼
 SRT / UDP / File
</code></pre><p>Therefore:</p><pre><code class="language-text">ST 0601
</code></pre><p>answers:</p><blockquote><p>What does this metadata mean?</p></blockquote><p>while:</p><pre><code class="language-text">ST 336
</code></pre><p>answers:</p><blockquote><p>How is the KLV binary data encoded?</p></blockquote><p>and:</p><pre><code class="language-text">ST 1402 / MPEG-TS
</code></pre><p>addresses:</p><blockquote><p>How is metadata identified and transported together with Motion Imagery?</p></blockquote><hr><h1>26. Next steps</h1><p>For the complete registry:</p><p>➡️ <strong>[[ST 0601 Tag Reference]]</strong></p><p>For binary encoding details:</p><p>➡️ <strong>[[Checksums, BER and Universal Labels]]</strong></p><p>For synchronization:</p><p>➡️ <strong>[[Video–Metadata Synchronization]]</strong></p><p>For MPEG Transport Stream carriage:</p><p>➡️ <strong>[[MPEG-TS Metadata Signaling]]</strong></p><p>For the broader standards relationship:</p><p>➡️ <strong>[[Standards and Compliance]]</strong></p><hr><h2>References</h2><p>This page is based primarily on:</p><ul><li><p><strong>MISB ST 0601.8 — UAS Datalink Local Set, 23 October 2014</strong></p></li><li><p><strong>SMPTE ST 336 — Data Encoding Protocol Using Key-Length-Value</strong></p></li><li><p>the <code inline="">gstklvplugin</code> v1.0.2 tag registry;</p></li><li><p>the current <code inline="">gstklvplugin</code> implementation and test suite.</p></li></ul><p>The original applicable standard remains authoritative whenever this explanatory documentation and the normative specification differ.</p></body></html>