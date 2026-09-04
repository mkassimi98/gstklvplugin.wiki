# Standards and Compliance

`gstklvplugin` is designed for building **GStreamer Motion Imagery workflows carrying KLV metadata**, with a particular focus on:

- SMPTE KLV encoding;
- MISB ST 0601.8 UAS Datalink Local Set metadata;
- video / metadata synchronization;
- MPEG Transport Stream carriage;
- MISB-oriented MPEG-TS metadata signalling;
- practical interoperability with GStreamer.

The current Wiki baseline is:

```text
gstklvplugin v1.0.2
GStreamer >= 1.20
MISB ST 0601.8
ST 0601 tags 1–95
```

> [!IMPORTANT]
> `gstklvplugin` does **not** claim that the plugin alone constitutes a fully STANAG 4609-compliant or formally MISB-conformant Motion Imagery system.
>
> Conformance applies to the complete system and to a **specific MISP version**, including all applicable requirements for compression, container, metadata, timing, signalling, transport and supporting MISB standards.

---

# 1. Standards model

The project sits across several different standards layers.

They solve different problems and should not be treated as interchangeable.

```mermaid
flowchart TD
    SYS["STANAG 4609 / MISP"]
    ST1402["MISB ST 1402"]
    ST0601["MISB ST 0601.8"]
    ST336["SMPTE ST 336"]
    GST["GStreamer 1.x"]
    WIRE[("MPEG-TS / SRT / UDP / File")]

    SYS -->|"Motion Imagery interoperability context"| ST1402
    ST1402 -->|"Metadata carriage and signalling"| ST0601
    ST0601 -->|"Metadata semantics"| ST336
    ST336 -->|"KLV binary representation"| GST
    GST -->|"Runtime media processing"| WIRE

    classDef system fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef transport fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef metadata fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef syntax fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef runtime fill:#37474F,stroke:#90A4AE,color:#FFFFFF,stroke-width:2px;
    classDef output fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class SYS system;
    class ST1402 transport;
    class ST0601 metadata;
    class ST336 syntax;
    class GST runtime;
    class WIRE output;
```

A useful mental model is:

```text
STANAG 4609 / MISP
    → What must a complete Motion Imagery system provide?

MISB ST 1402
    → How is metadata carried / identified in MPEG-TS?

MISB ST 0601.8
    → What does the UAS metadata mean?

SMPTE ST 336
    → How is KLV represented as bytes?

GStreamer
    → How are those streams processed in the actual implementation?
```

---

# 2. Standards baseline

| Specification | Project baseline | Role in `gstklvplugin` |
|---|---|---|
| **SMPTE ST 336** | ST 336:2017 | KLV Key-Length-Value binary encoding |
| **MISB ST 0601** | **ST 0601.8** | UAS Datalink Local Set metadata |
| **MISB ST 1402** | Applicable transport/signalling concepts | KLV signalling inside MPEG-2 Transport Stream |
| **STANAG 4609** | Revision 5 interoperability context | Broader NATO Digital Motion Imagery framework |
| **MISP** | MISP-2019.1 context for STANAG 4609 Rev. 5 | Motion Imagery requirements profile |
| **GStreamer** | **1.20 or newer** | Runtime media framework |

> [!NOTE]
> The project intentionally targets **MISB ST 0601.8**.
>
> Later ST 0601 revisions exist. Supporting ST 0601.8 does not imply support for all later revisions.

---

# 3. What is normative?

There are several sources of information in the project, but they do not all have the same authority.

```mermaid
flowchart TD
    STANDARD["Normative standard"]
    CODE["Current implementation"]
    REG[(stanag4609_tags.ini)]
    TEST["Automated tests"]
    WIKI["Wiki / documentation"]

    STANDARD -->|"Defines required behaviour"| CODE
    STANDARD -->|"Defines metadata semantics"| REG

    CODE --> TEST
    REG --> TEST

    CODE --> WIKI
    REG --> WIKI
    STANDARD --> WIKI

    classDef normative fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef implementation fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef registry fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef test fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef docs fill:#37474F,stroke:#90A4AE,color:#FFFFFF,stroke-width:2px;

    class STANDARD normative;
    class CODE implementation;
    class REG registry;
    class TEST test;
    class WIKI docs;
```

The order of authority is conceptually:

1. applicable normative standard;
2. actual project implementation;
3. project metadata registry;
4. automated tests demonstrating implementation behaviour;
5. explanatory documentation.

If this Wiki and a normative specification disagree, the applicable standard takes precedence.

---

# 4. SMPTE ST 336 — KLV

SMPTE ST 336 defines the byte-level:

```text
Key + Length + Value
```

data encoding protocol.

The protocol is independent of the application and transport mechanism.

A normal SMPTE KLV packet is:

```text
+----------------------+----------------------+----------------------+
|         Key          |        Length        |        Value         |
+----------------------+----------------------+----------------------+
| 16-byte SMPTE UL     | ASN.1 BER            | application data     |
+----------------------+----------------------+----------------------+
```

For `gstklvplugin`, ST 336 provides the binary foundation used by MISB ST 0601.

---

## 4.1 KLV Key

The outer KLV Key is a fixed:

```text
16-byte SMPTE Universal Label
```

For the ST 0601.8 UAS Datalink Local Set, the current project uses:

```text
06 0E 2B 34 02 0B 01 01
0E 01 03 01 01 00 00 00
```

or:

```text
06 0E 2B 34 02 0B 01 01 0E 01 03 01 01 00 00 00
```

The complete 16-byte Key is validated by `klvmetadec`.

---

## 4.2 BER Length

The outer KLV Length uses ASN.1 BER encoding.

Examples:

```text
05
```

means:

```text
5 bytes
```

while:

```text
81 80
```

means:

```text
128 bytes
```

and:

```text
82 01 00
```

means:

```text
256 bytes
```

The project uses minimal BER representation.

➡️ **[[Checksums, BER and Universal Labels]]**

---

# 5. MISB ST 0601.8 — UAS Datalink Local Set

The metadata baseline implemented by the project is:

```text
MISB ST 0601.8
UAS Datalink Local Set
23 October 2014
```

The current `v1.0.2` registry follows the ST 0601.8 tag allocation from:

```text
Tag 1
```

through:

```text
Tag 95
```

The runtime registry is:

```text
data/stanag4609_tags.ini
```

---

# 6. ST 0601 Local Set structure

The outer KLV packet contains a Local Set:

```mermaid
flowchart TD
    UL["16-byte UAS Local Set UL"]
    LEN["BER Local Set Length"]
    T2["Tag 2 — UNIX Time Stamp"]
    META["Other ST 0601 metadata"]
    T65["Tag 65 — UAS LS Version Number"]
    T1["Tag 1 — Checksum"]

    UL --> LEN
    LEN --> T2
    T2 --> META
    META --> T65
    T65 --> T1

    classDef key fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef length fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef required fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef metadata fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef checksum fill:#B71C1C,stroke:#EF9A9A,color:#FFFFFF,stroke-width:2px;

    class UL key;
    class LEN length;
    class T2,T65 required;
    class META metadata;
    class T1 checksum;
```

Each Local Set item uses:

```text
BER-OID Tag
+
BER Length
+
Value
```

For ST 0601.8 Tags 1–95, the tag identifiers fit in a single BER-OID byte.

---

# 7. Current ST 0601.8 registry

Starting with **v1.0.2**, the project registry follows the normative ST 0601.8 allocation through Tag 95.

The high-numbered region is:

| Tag | Metadata item |
|---:|---|
| 79 | Sensor North Velocity |
| 80 | Sensor East Velocity |
| 81 | Image Horizon Pixel Pack |
| 82 | Corner Latitude Point 1 (Full) |
| 83 | Corner Longitude Point 1 (Full) |
| 84 | Corner Latitude Point 2 (Full) |
| 85 | Corner Longitude Point 2 (Full) |
| 86 | Corner Latitude Point 3 (Full) |
| 87 | Corner Longitude Point 3 (Full) |
| 88 | Corner Latitude Point 4 (Full) |
| 89 | Corner Longitude Point 4 (Full) |
| 90 | Platform Pitch Angle (Full) |
| 91 | Platform Roll Angle (Full) |
| 92 | Platform Angle of Attack (Full) |
| 93 | Platform Sideslip Angle (Full) |
| 94 | MIIS Core Identifier |
| 95 | SAR Motion Imagery Metadata |

➡️ **[[ST 0601 Tag Reference]]**

---

# 8. v1.0.2 registry correction

`v1.0.2` corrected the ST 0601.8 metadata registry following a complete audit of the project's declared baseline.

Important corrections include:

| Area | Correction |
|---|---|
| Registry allocation | Corrected through **Tag 95** |
| Tag 12 | Corrected to `Image Coordinate System`, String |
| Tag 20 | Corrected to unsigned 0..360° Sensor Relative Roll |
| Tags 43 / 44 | Corrected Target Track Gate Width / Height representation |
| Tags 79 / 80 | Corrected Sensor North / East Velocity range |
| Tag 81 | Restored Image Horizon Pixel Pack |
| Tags 82–89 | Restored Full Corner coordinates |
| Tags 90–93 | Corrected Full attitude fields |
| Tag 94 | Restored MIIS Core Identifier |
| Tag 95 | Restored SAR Motion Imagery Metadata |
| `klvframeinject` tag ceiling | Extended through Tag 95 |

The current Wiki therefore uses:

```text
ST 0601.8 Tags 1–95
```

and not the older incorrect:

```text
93-tag registry
```

terminology.

---

# 9. Numeric mapping

Many ST 0601 values are not transmitted as IEEE floating-point values.

Instead:

```mermaid
flowchart LR
    ENG[/"Engineering value"/] --> SCALE["ST 0601 mapping"]
    SCALE --> RAW[("Encoded integer")]
    RAW --> BYTES[/"Big-endian bytes"/]

    classDef value fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef process fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef binary fill:#37474F,stroke:#90A4AE,color:#FFFFFF,stroke-width:2px;
    classDef output fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class ENG value;
    class SCALE process;
    class RAW binary;
    class BYTES output;
```

The project performs these transformations using definitions loaded from:

```text
data/stanag4609_tags.ini
```

The registry provides:

```text
tag ID
name
type
length
units
engineering range
scale / encoding information
```

---

# 10. 64-bit timestamps

Two ST 0601.8 tags use raw unsigned 64-bit timestamps:

```text
Tag 2  — UNIX Time Stamp
Tag 72 — Event Start Time
```

Their unit is:

```text
microseconds
```

with Tag 2 representing microseconds since the Unix epoch.

These values are preserved as 64-bit integers rather than being intentionally converted through floating-point representation in the normal `klvmetaenc` / `klvmetadec` path.

---

# 11. ST 0601 opaque payload fields

Several fields reference structures that the current project does not semantically decode.

The project instead preserves them as byte payloads.

| Tag | Metadata | Handling |
|---:|---|---|
| 48 | Security Local Set | Raw / opaque bytes |
| 66 | Target Location Covariance Matrix | Raw / opaque bytes |
| 73 | RVT Local Data Set | Raw / opaque bytes |
| 74 | VMTI Local Data Set | Raw / opaque bytes |
| 81 | Image Horizon Pixel Pack | Raw / opaque bytes |
| 94 | MIIS Core Identifier | Raw / opaque bytes |
| 95 | SAR Motion Imagery Metadata | Raw / opaque bytes |

Of particular importance:

```text
Tag 81 → references MISB RP 0701 concepts
Tag 94 → references MISB ST 1204
Tag 95 → references MISB ST 1206
```

`gstklvplugin` can transport these payloads byte-exactly, but this does **not** mean that it implements semantic parsers for RP 0701, ST 1204 or ST 1206.

---

# 12. Tag 93 specification inconsistency

MISB ST 0601.8 contains an internal inconsistency in:

```text
Tag 93 — Platform Sideslip Angle (Full)
```

The summary Range field states:

```text
±180°
```

while the same section's conversion formula and explanatory notes describe mapping to:

```text
±90°
```

Tags 90–92 also use the full signed integer domain mapped to:

```text
±90°
```

The project therefore currently implements:

```text
Tag 93 = ±90°
```

This is explicitly documented rather than silently hiding the inconsistency.

➡️ **[[MISB ST 0601.8]]**

---

# 13. Tag 65 specification note

ST 0601.8 contains another editorial inconsistency concerning:

```text
Tag 65 — UAS Datalink LS Version Number
```

The normative packet-level requirements state that Tag 65 shall be present in every UAS Datalink Local Set.

Later explanatory prose associated with the tag suggests that it does not need to appear in every packet.

For strict ST 0601.8 generation, this Wiki follows the explicit normative requirement:

```text
Tag 65 present
```

For ST 0601.8:

```text
Tag 65 = 8
```

---

# 14. Checksum — Tag 1

ST 0601.8 uses:

```text
Tag 1 — Checksum
```

as the final Local Set element.

The checksum covers bytes beginning at:

```text
first byte of the 16-byte UAS Local Set UL
```

and ending at:

```text
the Length byte of Tag 1
```

The two checksum Value bytes themselves are excluded.

Conceptually:

```mermaid
flowchart LR
    UL["Universal Label"]
    BER["Outer BER Length"]
    DATA["Local Set metadata"]
    TAG["Tag 1"]
    LEN["Length = 2"]
    CS[/"Checksum Value"/]

    UL --> BER --> DATA --> TAG --> LEN
    LEN -. "checksum stops here" .-> CS

    classDef covered fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef checksum fill:#B71C1C,stroke:#EF9A9A,color:#FFFFFF,stroke-width:2px;

    class UL,BER,DATA,TAG,LEN covered;
    class CS checksum;
```

➡️ **[[Checksums, BER and Universal Labels]]**

---

# 15. Checksum behaviour by element

The checksum behaviour must be distinguished by code path.

## `klvmetaenc`

The JSON → KLV encoder currently calculates the BCC-16 over the correct ST 0601 packet range:

```text
UL
→ outer BER Length
→ Local Set
→ Tag 1
→ Tag 1 Length byte
```

excluding the two checksum Value bytes.

Status:

```text
✅ ST 0601 checksum coverage
```

---

## `klvmetadec`

The decoder:

- calculates the expected BCC-16;
- compares it with Tag 1;
- detects Tag 1 appearing before the end of the Local Set;
- logs warnings on violations.

However, the current `v1.0.2` implementation **continues decoding after a checksum mismatch**.

ST 0601.8 requires an invalid Local Set checksum to result in the Local Set being discarded.

Therefore:

```text
⚠️ Checksum detected correctly
⚠️ Acceptance behaviour is warning-only in v1.0.2
```

This is a known strict-conformance difference.

---

## `klvframeinject`

The current `v1.0.2` `klvframeinject` KLV-construction path calculates its checksum over the Local Set TLVs preceding Tag 1.

It does **not currently include**:

```text
16-byte Universal Label
outer BER Length
Tag 1 identifier
Tag 1 Length
```

in the checksum calculation.

Therefore:

```text
⚠️ klvframeinject v1.0.2 checksum coverage is not the complete ST 0601.8 range
```

This is an implementation limitation of the `klvframeinject` packet-generation path and does not apply to the normal `klvmetaenc` path.

---

# 16. Tag 2 timing behaviour

MISB ST 0601 Tag 2 requires:

```text
uint64
microseconds since Unix epoch
```

The application-facing JSON path can provide that value explicitly.

However, the current `v1.0.2` `klvframeinject` fallback:

```text
use-system-time = true
```

obtains system time using second-resolution Unix time.

Therefore:

```text
⚠️ klvframeinject use-system-time does not currently scale the system time to ST 0601 microseconds
```

For strict ST 0601 Tag 2 generation in `v1.0.2`, applications should supply a correctly scaled microsecond timestamp explicitly.

This does not affect the separate GStreamer PTS/DTS synchronization mechanism.

➡️ **[[Video–Metadata Synchronization]]**

---

# 17. GStreamer timing vs ST 0601 timing

These concepts must remain separate.

```text
ST 0601 Tag 2
    → absolute UTC metadata time

GstBuffer PTS
    → presentation position on the media timeline

GstBuffer DTS
    → decoding position on the media timeline
```

`klvframeinject` copies the incoming video:

```text
PTS
DTS
```

onto the corresponding generated KLV buffer.

This provides media-time association:

```mermaid
flowchart TD
    FRAME[/"Encoded video AU"/] --> KFI["klvframeinject"]

    KFI --> VIDEO["Video"]
    KFI --> KLV["KLV"]

    VIDEO --> VT["PTS = T / DTS = D"]
    KLV --> KT["PTS = T / DTS = D"]

    VT --> SYNC(["Same media timeline position"])
    KT --> SYNC

    classDef input fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef plugin fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef timing fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef success fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class FRAME input;
    class KFI,VIDEO,KLV plugin;
    class VT,KT timing;
    class SYNC success;
```

It does not mean:

```text
PTS = Tag 2
```

---

# 18. GStreamer KLV integration

GStreamer uses:

```text
meta/x-klv
```

for KLV metadata.

The current `mpegtsmux` path accepts:

```text
meta/x-klv, parsed=true
```

which allows complete KLV units generated by `gstklvplugin` to enter the MPEG Transport Stream muxer.

Typical flow:

```mermaid
flowchart LR
    KLV[("meta/x-klv")]
    VIDEO[/"H.264 / H.265"/]

    KLV --> MUX["mpegtsmux"]
    VIDEO --> MUX

    MUX --> TS[("MPEG-TS")]

    classDef data fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef video fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef gst fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef output fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class KLV data;
    class VIDEO video;
    class MUX gst;
    class TS output;
```

---

# 19. MISB ST 1402 and MPEG-TS signalling

Encoding valid KLV is not sufficient.

The MPEG Transport Stream must also identify the metadata elementary stream.

The current project places:

```text
tspmtrewrite
```

after:

```text
mpegtsmux
```

so that the generated PMT identifies the KLV stream using the project's current interoperability model.

---

# 20. Current PMT signalling

The current project uses:

```text
stream_type              = 0x06
registration_descriptor  = "KLVA"
metadata_descriptor      = 0x26
```

Conceptually:

```mermaid
flowchart TD
    PMT["PMT KLV elementary stream"]

    PMT --> TYPE["stream_type = 0x06"]
    PMT --> REG["registration_descriptor 0x05"]
    PMT --> META["metadata_descriptor 0x26"]

    REG --> KLVA["KLVA"]
    META --> DESC["MISB / KLVA metadata fields"]

    TYPE --> RESULT(["Private PES identified as KLV metadata"])
    KLVA --> RESULT
    DESC --> RESULT

    classDef root fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef signalling fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef metadata fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef result fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class PMT root;
    class TYPE,REG,META signalling;
    class KLVA,DESC metadata;
    class RESULT result;
```

---

# 21. Default metadata descriptor

The default `tspmtrewrite` configuration is:

| Field | Default |
|---|---|
| `metadata_application_format` | `0xFFFF` |
| `metadata_application_format_identifier` | `MISB` |
| `metadata_format` | `0xFF` |
| `metadata_format_identifier` | `KLVA` |
| `metadata_service_id` | `0x01` |
| `metadata_flags` | `0x00` |

The resulting default metadata descriptor payload is:

```text
FF FF
4D 49 53 42
FF
4B 4C 56 41
01
00
```

Full descriptor:

```text
26 0D FF FF 4D 49 53 42 FF 4B 4C 56 41 01 00
```

where:

```text
4D 49 53 42 → "MISB"
4B 4C 56 41 → "KLVA"
```

---

# 22. Why `0x06` instead of simply `0x15`?

This is an intentional design decision.

A metadata transport model may use:

```text
stream_type = 0x15
```

but changing only the PMT does not modify the actual PES payload.

The current GStreamer path carries the KLV units supplied through:

```text
meta/x-klv, parsed=true
```

without automatically generating every metadata access-unit wrapper implied by another signalling model.

Therefore:

```text
PMT says 0x15
+
payload remains raw KLV
```

would create a mismatch between:

```text
signalling
```

and:

```text
actual bytes on the wire
```

The project instead uses:

```text
0x06
+
KLVA registration
+
metadata_descriptor 0x26
```

so that the PMT describes the actual private KLV PES path used by GStreamer.

➡️ **[[MPEG-TS Metadata Signaling]]**

---

# 23. What would be required for literal `0x15` carriage?

Correct `0x15` support would require more than a PMT rewrite.

Conceptually:

```mermaid
flowchart LR
    KLV[("KLV packet")] --> AU["Metadata access-unit construction"]
    AU --> PES["Metadata PES payload"]
    PES --> PMT["PMT stream_type = 0x15"]
    PMT --> TS[("MPEG-TS")]

    classDef data fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef process fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef signalling fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef output fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class KLV data;
    class AU,PES process;
    class PMT signalling;
    class TS output;
```

The current `gstklvplugin + mpegtsmux` path does not implement that additional metadata AU construction.

---

# 24. STANAG 4609 and MISP

STANAG 4609 defines the broader NATO Digital Motion Imagery interoperability framework.

The currently active Revision 5 is associated with:

```text
MISP-2019.1
```

The MISP is broader than KLV metadata.

A complete Motion Imagery implementation can include requirements relating to:

```text
video compression
container
metadata
timing
transport
system signalling
security
interoperability
```

For that reason:

```text
supports ST 0601.8
```

does **not** mean:

```text
complete STANAG 4609-compliant system
```

---

# 25. MISB conformance

MISB defines conformance at the **Motion Imagery system level**.

A conformant system must follow:

- applicable MISP-approved compression standards;
- applicable container standards;
- applicable metadata standards;
- requirements defined by the relevant MISP;
- requirements from supporting MISB standards and Recommended Practices when applicable.

Conformance assessment is performed against a **specific version of the MISP**.

Therefore project terminology intentionally distinguishes implementation support from formal system conformance.

---

# 26. Compliance terminology used by this Wiki

### Implemented

The required behaviour is explicitly represented in current project code.

### Supported

The project provides functionality intended to operate with the referenced format or workflow.

### Aligned with

The project follows relevant concepts from the specification, but the term does not claim complete formal conformance.

### Interoperable with

The implementation has been designed or tested to operate with a particular external component or ecosystem.

### Conformant / compliant

These words are used cautiously and should not be interpreted as certification unless a complete conformance assessment has actually been performed against the applicable requirements.

---

# 27. v1.0.2 implementation matrix

Legend:

```text
✅ Implemented / supported
⚠️ Supported with a documented limitation or strict-conformance difference
❌ Not implemented / not claimed
```

| Capability | Status | Notes |
|---|:---:|---|
| SMPTE ST 336 KLV structure | ✅ | Key + BER Length + Value |
| ST 0601.8 16-byte UAS Local Set UL | ✅ | Full Key validation |
| BER Length encoding | ✅ | Short and long forms |
| ST 0601.8 registry Tags 1–95 | ✅ | Corrected in v1.0.2 |
| Numeric ST 0601 mapping | ✅ | Registry driven |
| 64-bit Tag 2 / 72 values | ✅ | Raw uint64 path |
| Strings | ✅ | Registry-defined String fields |
| Raw binary fields | ✅ | `hex:` / `base64:` input |
| Tags 81 / 94 / 95 preservation | ✅ | Opaque byte-exact payloads |
| RP 0701 semantic parser | ❌ | Not implemented |
| ST 1204 semantic parser | ❌ | Not implemented |
| ST 1206 semantic parser | ❌ | Not implemented |
| `klvmetaenc` BCC-16 generation | ✅ | Full ST 0601 coverage |
| `klvmetadec` checksum detection | ✅ | Mismatch detected |
| `klvmetadec` checksum discard behaviour | ⚠️ | Warning-only in v1.0.2 |
| `klvframeinject` PTS/DTS association | ✅ | KLV copies video PTS/DTS |
| `klvframeinject` BCC-16 coverage | ⚠️ | Does not yet cover complete normative packet range |
| `klvframeinject use-system-time` Tag 2 | ⚠️ | Current fallback uses seconds instead of microseconds |
| `meta/x-klv, parsed=true` mux path | ✅ | Supported by GStreamer `mpegtsmux` |
| `0x06 + KLVA + descriptor 0x26` | ✅ | Current interoperability path |
| Literal `0x15` metadata-AU carriage | ❌ | Metadata AU wrapper not generated |
| PMT version update | ✅ | Per rewrite |
| PMT continuity handling | ✅ | Maintained modulo 16 |
| PMT sections larger than current single-packet rewrite capacity | ⚠️ | Not rewritten |
| Multiple independent KLV services per PMT | ⚠️ | Current workflow targets one KLV PID |
| Later ST 0601 revisions | ❌ | Not implied by ST 0601.8 support |
| Formal complete STANAG 4609 conformance | ❌ | Not claimed |

---

# 28. Current known implementation limitations

For clarity, the most relevant standards-related limitations of `v1.0.2` are:

### `klvframeinject` checksum coverage

Current path:

```text
Local Set TLVs before Tag 1
        │
        ▼
      BCC-16
```

Normative ST 0601 coverage:

```text
Universal Label
+
outer BER Length
+
Local Set
+
Tag 1
+
Tag 1 Length
```

The two are not equivalent.

---

### `klvframeinject use-system-time`

Current fallback:

```text
Unix seconds
```

Required Tag 2 representation:

```text
Unix microseconds
```

---

### Decoder checksum policy

Current behaviour:

```text
mismatch
   │
   ▼
GST_WARNING
   │
   ▼
continue decoding
```

Strict ST 0601 behaviour:

```text
mismatch
   │
   ▼
discard invalid Local Set
```

---

### Opaque referenced metadata

The project transports several nested/referenced metadata payloads but does not semantically parse all of their internal standards.

This is intentional and is preferable to claiming support that does not exist.

---

# 29. Standards-first design philosophy

The project follows a simple principle:

> **The documentation should describe the actual bytes and behaviour produced by the implementation.**

This means:

- implementation limitations are documented;
- standards ambiguity is documented;
- transport signalling is not used to disguise an incompatible payload;
- opaque metadata is not described as semantically implemented;
- complete system compliance is not claimed from partial component support.

---

# 30. Validation and testing

Standards-related behaviour is covered by automated tests and integration examples.

Areas covered include:

- KLV element creation;
- pad and caps contracts;
- full UAS Local Set UL validation;
- JSON → KLV;
- KLV → JSON;
- 64-bit integer preservation;
- raw binary payload round trips;
- ST 0601 tag registry handling;
- video/KLV PTS and DTS synchronization;
- MPEG-TS PSI helpers;
- PMT rewriting;
- UDP / TS round trips;
- plugin discovery from staged installations.

`v1.0.1` introduced explicit complete-UL regression coverage.

`v1.0.2` added the corrected ST 0601.8 Tag 1–95 registry and associated regression coverage.

Testing increases confidence in the implementation but is **not equivalent to formal MISB or STANAG conformance certification**.

➡️ **[[Testing and Validation]]**

---

# 31. Transport validation

The repository provides tools for inspecting generated MPEG Transport Streams.

A typical validation flow is:

```bash
python3 tools/capture_ts_from_srt.py \
  --host 127.0.0.1 \
  --port 5000 \
  --output capture.ts \
  --duration 5
```

Then:

```bash
python3 tools/verify_ts_klv.py \
  capture.ts \
  --list-all
```

For the current project transport model, expected PMT indicators include:

```text
stream_type = 0x06
registration_descriptor = KLVA
metadata_descriptor = present
```

---

# 32. Standards responsibility map

The complete project can be understood as:

```mermaid
flowchart TD
    APP[/"Application metadata"/] --> ST0601["MISB ST 0601.8"]
    ST0601 --> ST336["SMPTE ST 336 KLV"]
    ST336 --> GSTKLV[("meta/x-klv")]

    VIDEO[/"H.264 / H.265"/] --> SYNC["klvframeinject"]
    GSTKLV -. "metadata path" .-> SYNC

    SYNC --> MUX["mpegtsmux"]
    MUX --> PMT["tspmtrewrite"]
    PMT --> TS[("MPEG Transport Stream")]

    TS --> TRANSPORT{"Transport"}
    TRANSPORT --> SRT(["SRT"])
    TRANSPORT --> UDP(["UDP"])
    TRANSPORT --> FILE[/"File"/]

    classDef input fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef standard fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef metadata fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef gst fill:#37474F,stroke:#90A4AE,color:#FFFFFF,stroke-width:2px;
    classDef signalling fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef output fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class APP,VIDEO input;
    class ST0601,ST336 standard;
    class GSTKLV metadata;
    class SYNC,MUX gst;
    class PMT,TRANSPORT signalling;
    class TS,SRT,UDP,FILE output;
```

Each layer has a different responsibility:

| Layer | Responsibility |
|---|---|
| Application | Acquire / construct metadata |
| ST 0601.8 | Define metadata semantics |
| ST 336 | Define KLV representation |
| `klvframeinject` | Associate metadata with video media time |
| `mpegtsmux` | Multiplex elementary streams |
| `tspmtrewrite` | Metadata signalling in PMT |
| SRT / UDP / File | Transport or storage |

---

# 33. What gstklvplugin does not claim

`gstklvplugin` does **not** claim that:

- installing the plugin makes an application STANAG 4609 compliant;
- supporting ST 0601.8 means supporting all ST 0601 versions;
- supporting Tag 95 means implementing ST 1206;
- supporting Tag 94 means implementing ST 1204;
- carrying Tag 81 means implementing RP 0701;
- valid PMT signalling guarantees valid KLV;
- valid KLV guarantees valid MPEG-TS signalling;
- using `mpegtsmux` automatically produces every MISB transport mode;
- `stream_type = 0x15` can be obtained correctly by changing only a PMT byte;
- every GStreamer pipeline using the plugin is standards-compliant;
- project unit tests constitute formal conformance certification.

---

# 34. Future standards evolution

The project currently has an explicit baseline:

```text
gstklvplugin
    │
    ▼
MISB ST 0601.8
    │
    ▼
Tags 1–95
```

Support for a later ST 0601 revision should be treated as an explicit engineering change.

Such an upgrade may require:

```text
registry changes
new tags
changed semantics
new Local Sets
new Packs
new mappings
new tests
new compatibility rules
documentation updates
```

The project should therefore never silently interpret:

```text
ST 0601 support
```

as:

```text
latest ST 0601 support
```

---

# 35. Related pages

For a general introduction:

➡️ **[[Understanding KLV]]**

For the current UAS metadata baseline:

➡️ **[[MISB ST 0601.8]]**

For the complete Tag 1–95 reference:

➡️ **[[ST 0601 Tag Reference]]**

For binary packet rules:

➡️ **[[Checksums, BER and Universal Labels]]**

For time synchronization:

➡️ **[[Video–Metadata Synchronization]]**

For MPEG Transport Stream signalling:

➡️ **[[MPEG-TS Metadata Signaling]]**

For the complete media architecture:

➡️ **[[Pipeline Architecture]]**

For testing:

➡️ **[[Testing and Validation]]**

---

# 36. References

The implementation and this documentation are based primarily on:

- **SMPTE ST 336:2017 — Data Encoding Protocol Using Key-Length-Value**
- **MISB ST 0601.8 — UAS Datalink Local Set**
- **MISB ST 1402 — MPEG-TS KLV metadata carriage/signalling concepts**
- **STANAG 4609 Revision 5 — NATO Digital Motion Imagery Standard**
- **MISP-2019.1**
- **NGA Motion Imagery Standards Board documentation**
- **GStreamer `mpegtsmux` documentation**
- the current `gstklvplugin` source tree;
- the current `stanag4609_tags.ini` registry;
- the current project test suite.

The applicable normative standard always takes precedence over this explanatory Wiki when evaluating exact conformance requirements.