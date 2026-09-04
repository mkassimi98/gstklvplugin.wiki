<html><head></head><body><h1>ST 0601 Tag Reference</h1><p>This page provides an implementation-oriented reference for the <strong>MISB ST 0601.8 UAS Datalink Local Set</strong> metadata registry used by <code inline="">gstklvplugin</code>.</p><p>The current project baseline is:</p><pre><code class="language-text">gstklvplugin v1.0.2
        │
        ▼
MISB ST 0601.8
        │
        ▼
Tags 1–95
</code></pre><p>The runtime registry is stored in:</p><pre><code class="language-text">data/stanag4609_tags.ini
</code></pre><blockquote><p>[!IMPORTANT]<br>This page is a practical reference for <code inline="">gstklvplugin</code>.</p><p>It does not replace the normative MISB ST 0601.8 specification. Where exact encoding, reserved values, error indicators or semantic requirements are important, the original standard takes precedence.</p></blockquote><hr><h1>1. JSON representation</h1><p><code inline="">gstklvplugin</code> represents ST 0601 metadata using numeric tag IDs as JSON object keys.</p><p>For example:</p><pre><code class="language-json">{
  "2": 1770260492651783,
  "5": 145.2,
  "13": 37.418,
  "14": -5.893,
  "15": 740.0,
  "65": 8
}
</code></pre><p>This maps directly to:</p><pre><code class="language-text">Tag 2  → UNIX Time Stamp
Tag 5  → Platform Heading Angle
Tag 13 → Sensor Latitude
Tag 14 → Sensor Longitude
Tag 15 → Sensor True Altitude
Tag 65 → UAS Datalink LS Version Number
</code></pre><hr><h1>2. Type conventions</h1><p>The following types are used by the project registry:</p>
Registry type | Meaning
-- | --
uint8 | Unsigned 8-bit integer
uint16 | Unsigned 16-bit integer
uint32 | Unsigned 32-bit integer
uint64 | Unsigned 64-bit integer
int8 | Signed 8-bit integer
int16 | Signed 16-bit integer
int32 | Signed 32-bit integer
String | ISO 646 compatible text
bytes | Opaque binary payload

<p>This means the plugin preserves the Value as binary data rather than attempting to interpret every referenced metadata specification.</p><hr><h2>Supplying binary data</h2><p>Binary values can be supplied using hexadecimal notation:</p><pre><code class="language-json">{
  "81": "hex:01020304"
}
</code></pre><p>or Base64:</p><pre><code class="language-json">{
  "81": "base64:AQIDBA=="
}
</code></pre><p>Internally:</p><pre><code class="language-text">JSON
 │
 ▼
decode hex/base64
 │
 ▼
raw bytes
 │
 ▼
KLV Value
</code></pre><p>No numeric scaling is applied to these values.</p><hr><h2>Decoding binary data</h2><p>When an opaque value is decoded:</p><pre><code class="language-text">KLV bytes
    │
    ▼
klvmetadec
    │
    ▼
base64 representation
</code></pre><p>This allows applications to preserve metadata that <code inline="">gstklvplugin</code> does not semantically interpret.</p><hr><h1>12. Tag 81 — Image Horizon Pixel Pack</h1><p>Tag 81 contains an:</p><pre><code class="language-text">Image Horizon Pixel Pack
</code></pre><p>defined as a structured Pack associated with the MISB Floating Length Pack conventions.</p><p>Its conceptual structure includes:</p><pre><code class="language-text">start x0
start y0

end x1
end y1
</code></pre><p>and may additionally contain:</p><pre><code class="language-text">start latitude
start longitude

end latitude
end longitude
</code></pre><p><code inline="">gstklvplugin</code> currently treats this Value as:</p><pre><code class="language-text">opaque bytes
</code></pre><p>rather than implementing a semantic parser for the complete Pack.</p><p>This guarantees byte-exact preservation without claiming full RP 0701 support.</p><hr><h1>13. Tags 82–89 — Full Corner coordinates</h1><p>The complete mapping is:</p><pre><code class="language-text">Upper-left
├── Tag 82 Latitude
└── Tag 83 Longitude

Upper-right
├── Tag 84 Latitude
└── Tag 85 Longitude

Lower-right
├── Tag 86 Latitude
└── Tag 87 Longitude

Lower-left
├── Tag 88 Latitude
└── Tag 89 Longitude
</code></pre><p>Latitude values use:</p><pre><code class="language-text">int32
±90°
</code></pre><p>Longitude values use:</p><pre><code class="language-text">int32
±180°
</code></pre><p>with WGS84 coordinates.</p><p>The reserved raw value:</p><pre><code class="language-text">0x80000000
</code></pre><p>is used as an error indicator for these mapped signed values.</p><hr><h1>14. Tags 90–93 — Full attitude fields</h1><p>The final full-range attitude values are:</p><pre><code class="language-text">90 → Platform Pitch Angle (Full)
91 → Platform Roll Angle (Full)
92 → Platform Angle of Attack (Full)
93 → Platform Sideslip Angle (Full)
</code></pre><p><code inline="">gstklvplugin</code> represents these as:</p><pre><code class="language-text">int32
</code></pre><p>mapped to:</p><pre><code class="language-text">±90°
</code></pre><p>with approximately:</p><pre><code class="language-text">42 nanodegrees
</code></pre><p>of mapping resolution.</p><p>The reserved signed value:</p><pre><code class="language-text">0x80000000
</code></pre><p>represents the error/out-of-range condition.</p><hr><h1>15. Tag 93 specification note</h1><p>ST 0601.8 contains an internal inconsistency for:</p><pre><code class="language-text">Tag 93 — Platform Sideslip Angle (Full)
</code></pre><p>The summary table lists:</p><pre><code class="language-text">±180°
</code></pre><p>while the Notes and Conversion Formula map the signed integer domain to:</p><pre><code class="language-text">±90°
</code></pre><p><code inline="">gstklvplugin</code> implements:</p><pre><code class="language-text">±90°
</code></pre><p>because this follows the tag's own conversion formula and is consistent with Tags 90–92.</p><p>The decision is explicitly documented in:</p><pre><code class="language-text">doc/standards.md
</code></pre><p>and:</p><p>➡️ <strong>[[MISB ST 0601.8]]</strong></p><hr><h1>16. Tag 94 — MIIS Core Identifier</h1><p>Tag 94 contains:</p><pre><code class="language-text">MIIS Core Identifier
</code></pre><p>defined using <strong>MISB ST 1204</strong>.</p><p>The ST 0601 Value contains the ST 1204 <strong>Binary Value</strong> portion.</p><p>It does not include another complete:</p><pre><code class="language-text">16-byte Universal Label
+
Length
</code></pre><p>for ST 1204.</p><p><code inline="">gstklvplugin</code> currently preserves the Tag 94 Value as:</p><pre><code class="language-text">opaque bytes
</code></pre><p>and does not claim semantic ST 1204 decoding.</p><hr><h1>17. Tag 95 — SAR Motion Imagery Metadata</h1><p>Tag 95 allows an ST 0601 UAS Local Set to contain:</p><pre><code class="language-text">SAR Motion Imagery Metadata
</code></pre><p>associated with <strong>MISB ST 1206</strong>.</p><p>Conceptually:</p><pre><code class="language-text">ST 0601 UAS Local Set
│
├── Tag ...
├── Tag ...
│
└── Tag 95
      │
      ▼
   ST 1206 SARMI
   Local Set Value
</code></pre><p><code inline="">gstklvplugin</code> currently preserves the nested payload as:</p><pre><code class="language-text">opaque bytes
</code></pre><p>and does not claim semantic ST 1206 decoding.</p><hr><h1>18. Error and reserved values</h1><p>The engineering ranges shown in this page do not necessarily use every possible raw integer value.</p><p>Some ST 0601 mapped fields reserve a raw representation as:</p><pre><code class="language-text">error
</code></pre><p>or:</p><pre><code class="language-text">out of range
</code></pre><p>For example, many signed <code inline="">int32</code> mapped values use:</p><pre><code class="language-text">0x80000000
</code></pre><p>as their error indicator.</p><p>Likewise, Tags 79 and 80 reserve:</p><pre><code class="language-text">0x8000
</code></pre><p>for the out-of-range condition.</p><p>Applications should therefore not interpret every possible raw integer as a valid engineering value.</p><hr><h1>19. Strings</h1><p>String fields include:</p><pre><code class="language-text">Tag 3   Mission ID
Tag 4   Platform Tail Number
Tag 10  Platform Designation
Tag 11  Image Source Sensor
Tag 12  Image Coordinate System
Tag 59  Platform Call Sign
Tag 63  Sensor Field of View Name
Tag 70  Alternate Platform Name
</code></pre><p>The current registry describes these using:</p><pre><code class="language-text">String
ISO 646
1..127 bytes
</code></pre><p>Example:</p><pre><code class="language-json">{
  "3": "MISSION-001",
  "4": "UAV-01",
  "10": "MY-UAS",
  "11": "EO"
}
</code></pre><hr><h1>20. 64-bit timestamps</h1><p>Two tags use unsigned 64-bit timestamps:</p><pre><code class="language-text">Tag 2  → UNIX Time Stamp
Tag 72 → Event Start Time
</code></pre><p>Both use:</p><pre><code class="language-text">microseconds
</code></pre><p>and must be represented without losing integer precision.</p><p>Example:</p><pre><code class="language-json">{
  "2": 1770260492651783,
  "72": 1770260470000000
}
</code></pre><p>Applications should avoid passing these through floating-point representations that cannot preserve the full integer exactly.</p><hr><h1>21. Registry implementation</h1><p>The authoritative project registry is:</p><pre><code class="language-text">data/stanag4609_tags.ini
</code></pre><p>Each entry contains information such as:</p><pre><code class="language-ini">[tag_082]
id = 82
name = Corner Latitude Point 1 (Full)
type = int32
length = 4
units = Degrees
range = +/- 90
scale = ~42 nano degrees.
</code></pre><p>The registry is used by the KLV encoding and decoding implementation to determine:</p><pre><code class="language-text">tag ID
type
encoded size
engineering range
scaling
string encoding
raw/binary handling
</code></pre><p>This allows most metadata processing to remain generic rather than relying on large tag-specific switch statements.</p><hr><h1>22. v1.0.2 registry correction</h1><p><code inline="">gstklvplugin</code> <strong>v1.0.2</strong> established the current corrected ST 0601.8 registry.</p><p>The release corrected several metadata definitions and, importantly, restored the normative allocation through Tag 95.</p><p>The corrected high-numbered region is:</p><pre><code class="language-text">79  Sensor North Velocity
80  Sensor East Velocity
81  Image Horizon Pixel Pack

82  Corner Latitude Point 1 (Full)
83  Corner Longitude Point 1 (Full)
84  Corner Latitude Point 2 (Full)
85  Corner Longitude Point 2 (Full)
86  Corner Latitude Point 3 (Full)
87  Corner Longitude Point 3 (Full)
88  Corner Latitude Point 4 (Full)
89  Corner Longitude Point 4 (Full)

90  Platform Pitch Angle (Full)
91  Platform Roll Angle (Full)
92  Platform Angle of Attack (Full)
93  Platform Sideslip Angle (Full)

94  MIIS Core Identifier
95  SAR Motion Imagery Metadata
</code></pre><p>This is the registry baseline used by all current documentation.</p><hr><h1>23. Recommended application practice</h1><p>For new ST 0601.8 metadata producers:</p><h3>Always provide an accurate timestamp</h3><pre><code class="language-json">{
  "2": 1770260492651783
}
</code></pre><p>using actual:</p><pre><code class="language-text">microseconds since the Unix epoch
</code></pre><hr><h3>Identify the ST 0601 baseline</h3><p>For ST 0601.8:</p><pre><code class="language-json">{
  "65": 8
}
</code></pre><hr><h3>Prefer full-range representations when appropriate</h3><p>For new applications capable of using them, prefer:</p><pre><code class="language-text">82–89
</code></pre><p>over the restricted Offset Corner representation when complete coordinates are available.</p><p>Likewise prefer:</p><pre><code class="language-text">90–93
</code></pre><p>when the full-range attitude representation is available.</p><hr><h3>Prefer HAE values when available</h3><p>When ellipsoid-referenced height is available, use:</p><pre><code class="language-text">75
76
78
</code></pre><p>as appropriate.</p><hr><h3>Do not invent nested metadata</h3><p>For:</p><pre><code class="language-text">48
73
74
81
94
95
</code></pre><p>provide correctly encoded payloads from the corresponding metadata specification.</p><p><code inline="">bytes</code> support means that <code inline="">gstklvplugin</code> can carry the payload; it does not mean that arbitrary bytes become valid MISB metadata.</p><hr><h1>24. Related pages</h1><p>For an introduction to KLV:</p><p>➡️ <strong>[[Understanding KLV]]</strong></p><p>For the ST 0601.8 requirements:</p><p>➡️ <strong>[[MISB ST 0601.8]]</strong></p><p>For packet encoding:</p><p>➡️ <strong>[[Checksums, BER and Universal Labels]]</strong></p><p>For video association:</p><p>➡️ <strong>[[Video–Metadata Synchronization]]</strong></p><p>For MPEG Transport Stream carriage:</p><p>➡️ <strong>[[MPEG-TS Metadata Signaling]]</strong></p><p>For standards scope:</p><p>➡️ <strong>[[Standards and Compliance]]</strong></p><hr><h2>References</h2><p>This reference is derived from:</p><ul><li><p><strong>MISB ST 0601.8 — UAS Datalink Local Set, 23 October 2014</strong></p></li><li><p><strong>SMPTE ST 336 — Data Encoding Protocol Using Key-Length-Value</strong></p></li><li><p>the <code inline="">gstklvplugin</code> v1.0.2 metadata registry;</p></li><li><p>the current <code inline="">gstklvplugin</code> encoder and decoder implementation.</p></li></ul><p>For exact normative semantics, mappings, enumerations and requirements, MISB ST 0601.8 remains authoritative.</p></body></html>