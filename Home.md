# gstklvplugin Wiki

Welcome to the **gstklvplugin** documentation.

`gstklvplugin` is a **GStreamer 1.x plugin suite for end-to-end KLV metadata workflows**, with a focus on **MISB ST 0601.8 UAS metadata**, synchronized Motion Imagery and MPEG Transport Stream integration.

The project provides:

- JSON ↔ KLV encoding and decoding;
- MISB ST 0601.8 metadata support through **Tag 95**;
- per-Access-Unit KLV generation synchronized with H.264/H.265 video;
- MPEG-TS KLV metadata signalling;
- SRT, UDP and file-based workflows;
- Python and C++ integration examples;
- automated validation and transport-stream inspection tools.

> [!NOTE]
> **Current stable baseline:** `gstklvplugin v1.0.2`  
> **GStreamer:** 1.20 or newer  
> **Metadata baseline:** MISB ST 0601.8  
> **License:** GNU AGPL-3.0-only

---

## Architecture at a glance

A typical live workflow combines encoded video, dynamic metadata, MPEG-TS and network transport:

```mermaid
flowchart LR
    subgraph SENDER["Sender"]
        direction LR

        CAM[/"Video source"/] --> ENC["H.264 / H.265 encoder"]
        ENC --> PARSE["Parser"]

        META[/"Telemetry / Metadata"/] --> KFI["klvframeinject"]
        PARSE --> KFI

        KFI -->|video_src| QV["Video queue"]
        KFI -->|klv_src| QK["KLV queue"]

        QV --> MUX["mpegtsmux"]
        QK --> MUX

        MUX --> PMT["tspmtrewrite"]
    end

    PMT --> TRANSPORT[("SRT / UDP / File")]

    subgraph RECEIVER["Receiver"]
        direction LR

        DEMUX["tsdemux"]

        DEMUX -->|Video| VDEC["Video decoder"]
        VDEC --> VSINK(["Video"])

        DEMUX -->|meta/x-klv| KDEC["klvmetadec"]
        KDEC --> JSON[/"JSON metadata"/]
    end

    TRANSPORT --> DEMUX

    classDef source fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef metadata fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef plugin fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef gst fill:#37474F,stroke:#90A4AE,color:#FFFFFF,stroke-width:2px;
    classDef transport fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef output fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class CAM source;
    class META,JSON metadata;
    class KFI,PMT,KDEC plugin;
    class ENC,PARSE,QV,QK,MUX,DEMUX,VDEC gst;
    class TRANSPORT transport;
    class VSINK output;
```

The plugin does not replace GStreamer.

Instead, it adds the KLV-specific components required to integrate metadata into normal GStreamer media pipelines.

➡️ **[[Pipeline Architecture]]**

---

# What does gstklvplugin provide?

The plugin suite exposes four GStreamer elements.

| Element | Input | Output | Responsibility |
|---|---|---|---|
| **`klvmetaenc`** | `application/json` | `meta/x-klv` | Encode JSON metadata into MISB ST 0601.8 KLV |
| **`klvmetadec`** | `meta/x-klv` | `application/json` | Decode MISB ST 0601.8 KLV into JSON |
| **`klvframeinject`** | H.264 / H.265 | Video + KLV | Generate KLV alongside encoded video and associate both outputs through PTS/DTS |
| **`tspmtrewrite`** | `video/mpegts` | `video/mpegts` | Rewrite PMT metadata signalling for KLV interoperability |

The four elements are deliberately independent.

For metadata-only applications:

```mermaid
flowchart LR
    JSON[/"application/json"/] --> ENC["klvmetaenc"]
    ENC --> KLV[("MISB ST 0601 KLV")]
    KLV --> DEC["klvmetadec"]
    DEC --> OUT[/"application/json"/]

    classDef data fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef plugin fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef binary fill:#37474F,stroke:#90A4AE,color:#FFFFFF,stroke-width:2px;
    classDef output fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class JSON data;
    class ENC,DEC plugin;
    class KLV binary;
    class OUT output;
```

For video-associated metadata, `klvframeinject` generates the KLV directly.

It is therefore **not necessary to place `klvmetaenc` before `klvframeinject`** in the normal per-frame video workflow.

---

# Standards model

`gstklvplugin` sits at the intersection of several standards and implementation layers.

They solve different parts of the problem:

```mermaid
flowchart TD
    SYS["STANAG 4609 / MISP context"]
    TS["MISB ST 1402"]
    META["MISB ST 0601.8"]
    KLV["SMPTE ST 336"]
    GST["GStreamer 1.x"]
    WIRE[("MPEG-TS / Network / File")]

    SYS -->|"Motion Imagery interoperability"| TS
    TS -->|"Metadata carriage and signalling"| META
    META -->|"Metadata semantics"| KLV
    KLV -->|"KLV binary representation"| GST
    GST -->|"Runtime media processing"| WIRE

    classDef system fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef transport fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef metadata fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef syntax fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef runtime fill:#37474F,stroke:#90A4AE,color:#FFFFFF,stroke-width:2px;
    classDef wire fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class SYS system;
    class TS transport;
    class META metadata;
    class KLV syntax;
    class GST runtime;
    class WIRE wire;
```

| Specification | Role in `gstklvplugin` |
|---|---|
| **SMPTE ST 336** | Key-Length-Value binary encoding model |
| **MISB ST 0601.8** | UAS Datalink Local Set metadata semantics |
| **MISB ST 1402** | MPEG-TS metadata carriage and signalling concepts |
| **STANAG 4609 / MISP** | Broader Motion Imagery interoperability context |
| **GStreamer 1.x** | Runtime media framework |

➡️ **[[Standards and Compliance]]**

---

## Important compliance note

`gstklvplugin` explicitly targets:

```text
MISB ST 0601.8
```

as its current UAS Datalink Local Set baseline.

Support for ST 0601.8 does **not** imply support for every later revision of MISB ST 0601.

Likewise, the plugin provides components for constructing **STANAG 4609 / MISB-oriented Motion Imagery workflows**, but installation of the plugin alone does not constitute certification or conformance of an entire Motion Imagery system.

Complete system conformance depends on the applicable:

- MISP profile and version;
- video encoding;
- metadata;
- timing;
- MPEG-TS structure;
- signalling;
- transport;
- security requirements;
- system-level interoperability requirements.

➡️ **[[Standards and Compliance]]**

---

# MISB ST 0601.8 support

The current project registry follows the **MISB ST 0601.8 UAS Datalink Local Set allocation from Tag 1 through Tag 95**.

The runtime registry is stored in:

```text
data/stanag4609_tags.ini
```

The project handles metadata including:

- timestamps;
- platform state;
- sensor state;
- latitude / longitude / altitude;
- sensor orientation;
- field of view;
- frame-center coordinates;
- frame-corner coordinates;
- target information;
- environmental information;
- full-range attitude representations;
- HAE representations;
- opaque binary and nested metadata payloads.

The ST 0601.8 UAS Datalink Local Set Universal Label used by the project is:

```text
06 0E 2B 34 02 0B 01 01
0E 01 03 01 01 00 00 00
```

The complete 16-byte key is validated by the KLV decoding path.

---

## ST 0601 encoding capabilities

The implementation includes support for:

| Capability | Status |
|---|:---:|
| UAS Datalink Local Set UL | ✅ |
| ST 0601.8 Tags 1–95 registry | ✅ |
| BER KLV Length encoding | ✅ |
| BER-OID Local Set tags | ✅ |
| Numeric ST 0601 mappings | ✅ |
| 64-bit timestamps | ✅ |
| Strings | ✅ |
| Binary / opaque fields | ✅ |
| Full Corner coordinates | ✅ |
| Full-range attitude fields | ✅ |
| Checksum generation | ✅ |
| Checksum mismatch detection | ✅ |
| JSON → KLV | ✅ |
| KLV → JSON | ✅ |
| Later ST 0601 revisions | ❌ Not implied |

Some metadata items reference structures defined by other MISB specifications.

For these fields, `gstklvplugin` can preserve the payload without claiming semantic implementation of the referenced specification.

Important examples include:

| Tag | Metadata | Current handling |
|---:|---|---|
| **81** | Image Horizon Pixel Pack | Opaque bytes |
| **94** | MIIS Core Identifier | Opaque bytes |
| **95** | SAR Motion Imagery Metadata | Opaque bytes |

➡️ **[[MISB ST 0601.8]]**

➡️ **[[ST 0601 Tag Reference]]**

➡️ **[[Checksums, BER and Universal Labels]]**

---

# Video and metadata synchronization

Motion Imagery metadata is useful only when a receiver can associate it with the imagery it describes.

`klvframeinject` creates one KLV buffer for each incoming encoded video Access Unit and copies the corresponding:

```text
PTS
DTS
```

from the video buffer.

```mermaid
flowchart TD
    VIDEO[/"Encoded video AU"/] --> KFI["klvframeinject"]
    META[/"Current metadata state"/] --> KFI

    KFI --> VOUT["Video output"]
    KFI --> KOUT["KLV output"]

    VOUT --> VP["PTS = T / DTS = D"]
    KOUT --> KP["PTS = T / DTS = D"]

    VP --> SYNC(["Same GStreamer media time"])
    KP --> SYNC

    classDef input fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef metadata fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef plugin fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef timing fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef success fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class VIDEO input;
    class META metadata;
    class KFI plugin;
    class VOUT,KOUT plugin;
    class VP,KP timing;
    class SYNC success;
```

This must not be confused with:

```text
ST 0601 Tag 2
```

which represents **absolute UTC metadata time in microseconds since the Unix epoch**.

In other words:

```text
PTS / DTS
    → GStreamer media timeline

ST 0601 Tag 2
    → Absolute UTC metadata timestamp
```

➡️ **[[Video–Metadata Synchronization]]**

---

# MPEG-TS and KLV

GStreamer provides support for KLV metadata through:

```text
meta/x-klv, parsed=true
```

on the MPEG Transport Stream muxing path.

The normal sender architecture is:

```mermaid
flowchart LR
    VIDEO[/"H.264 / H.265"/] --> KFI["klvframeinject"]
    META[/"Metadata"/] --> KFI

    KFI -->|video_src| QV["queue"]
    KFI -->|klv_src| QK["queue"]

    QV --> MUX["mpegtsmux"]
    QK --> MUX

    MUX --> PMT["tspmtrewrite"]

    PMT --> TS[("MPEG-TS")]
    TS --> OUT{"Transport"}
    OUT --> SRT(["SRT"])
    OUT --> UDP(["UDP"])
    OUT --> FILE[/"File"/]

    classDef source fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef metadata fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef plugin fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef gst fill:#37474F,stroke:#90A4AE,color:#FFFFFF,stroke-width:2px;
    classDef transport fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef output fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class VIDEO source;
    class META metadata;
    class KFI,PMT plugin;
    class QV,QK,MUX gst;
    class TS transport;
    class OUT transport;
    class SRT,UDP,FILE output;
```

---

# MPEG-TS metadata signalling

The current `gstklvplugin` transport path uses:

```text
stream_type              = 0x06
registration_descriptor  = "KLVA"
metadata_descriptor      = 0x26
```

Conceptually:

```mermaid
flowchart TD
    PMT["PMT elementary-stream entry"]

    PMT --> TYPE["stream_type = 0x06"]
    PMT --> REG["registration_descriptor = KLVA"]
    PMT --> META["metadata_descriptor = 0x26"]

    TYPE --> RESULT(["Private PES identified as KLV metadata"])
    REG --> RESULT
    META --> RESULT

    classDef root fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef field fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef result fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class PMT root;
    class TYPE,REG,META field;
    class RESULT result;
```

The project deliberately does **not** change the PMT to:

```text
stream_type = 0x15
```

while continuing to carry an incompatible raw KLV payload.

Changing only the PMT signalling does not automatically transform the underlying PES payload into the metadata access-unit representation associated with another carriage model.

The current approach keeps signalling aligned with the actual bytes carried through the GStreamer `mpegtsmux` / `tsdemux` path.

➡️ **[[MPEG-TS Metadata Signaling]]**

---

# Supported workflows

The repository includes working examples for:

| Workflow | Python | C++ |
|---|:---:|:---:|
| ST 0601.8 JSON ↔ KLV round trip | ✅ | — |
| H.264 + synchronized KLV | ✅ | ✅ |
| H.265 + synchronized KLV | ✅ | ✅ |
| SRT video + metadata | ✅ | ✅ |
| UDP video + metadata | ✅ | ✅ |
| MPEG-TS recording | ✅ | ✅ |
| MPEG-TS playback / reading | ✅ | ✅ |
| PMT / KLV inspection | ✅ | — |

The examples are intended as **integration references**, not only demonstrations.

---

# Where should I start?

Choose your path:

```mermaid
flowchart TD
    START(["What do you want to do?"])

    START --> TRY{"Try the plugin?"}
    START --> STREAM{"Stream video + metadata?"}
    START --> DEV{"Integrate in an application?"}
    START --> STD{"Understand the standards?"}

    TRY --> INSTALL["Installation"]
    INSTALL --> QUICK["Quick Start"]

    STREAM --> PIPE["Pipeline Architecture"]
    PIPE --> SRT["SRT Streaming"]
    PIPE --> UDP["UDP Streaming"]
    PIPE --> REC["MPEG-TS Recording"]

    DEV --> REF["Plugin Reference"]
    REF --> ENC["klvmetaenc"]
    REF --> DEC["klvmetadec"]
    REF --> INJ["klvframeinject"]
    REF --> PMT["tspmtrewrite"]

    STD --> KLV["Understanding KLV"]
    KLV --> ST["MISB ST 0601.8"]
    ST --> TAGS["ST 0601 Tag Reference"]
    TAGS --> TS["MPEG-TS Metadata Signaling"]

    classDef start fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef decision fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef docs fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef advanced fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;

    class START start;
    class TRY,STREAM,DEV,STD decision;
    class INSTALL,QUICK,PIPE,REF,KLV,ST docs;
    class SRT,UDP,REC,ENC,DEC,INJ,PMT,TAGS,TS advanced;
```

### I just want to try it

Start with:

**[[Installation]] → [[Quick Start]]**

---

### I want to stream video + KLV

Start with:

**[[Pipeline Architecture]]**

Then continue with:

- **[[SRT Streaming]]**
- **[[UDP Streaming]]**
- **[[MPEG-TS Recording]]**

---

### I want to integrate the plugin into an application

See:

- **[[klvmetaenc]]**
- **[[klvmetadec]]**
- **[[klvframeinject]]**
- **[[tspmtrewrite]]**
- **[[Python and C++ Integration]]**

---

### I want to understand KLV and the standards

Recommended order:

**[[Understanding KLV]]**

↓

**[[MISB ST 0601.8]]**

↓

**[[ST 0601 Tag Reference]]**

↓

**[[Checksums, BER and Universal Labels]]**

↓

**[[Video–Metadata Synchronization]]**

↓

**[[MPEG-TS Metadata Signaling]]**

---

# Current stable release

The current stable release documented by this Wiki is:

## `v1.0.2`

`v1.0.2` establishes the corrected **MISB ST 0601.8 Tag 1–95 registry** as the current project baseline.

Among the ST 0601 registry corrections included in this release are:

- corrected allocation through **Tag 95**;
- corrected Tag 12 — Image Coordinate System;
- corrected Tag 20 — Sensor Relative Roll Angle;
- corrected Tags 43/44 — Target Track Gate Width / Height;
- corrected Tags 79/80 — Sensor North / East Velocity;
- restored Tag 81 — Image Horizon Pixel Pack;
- restored Tags 82–89 — Full Corner coordinates;
- corrected Tags 90–93 — Full platform attitude fields;
- restored Tag 94 — MIIS Core Identifier;
- restored Tag 95 — SAR Motion Imagery Metadata;
- removal of the previous Tag 93 ceiling in the `klvframeinject` metadata path.

For historical versions and compatibility information:

➡️ **[[Releases and Compatibility]]**

---

# Project principles

The project follows several core principles.

### Standards first

KLV should carry metadata with explicitly defined binary encoding and semantics rather than being treated as arbitrary byte payloads.

### Preserve the media timeline

Metadata is useful only when it can be associated with the imagery it describes.

### Keep responsibilities separate

Encoding, decoding, video association, MPEG-TS muxing and PMT signalling are implemented as separate layers.

### Describe the bytes that actually exist

Transport signalling should represent the payload that is really present on the wire.

### Prefer interoperability over superficial compliance claims

Where standards-level signalling and actual GStreamer behaviour differ, the implementation documents that distinction explicitly instead of hiding it.

### Test standards-related behaviour

Registry definitions, Universal Labels, numeric mappings, timestamps, raw fields, PMT handling and transport workflows are covered by automated tests.

---

# Project structure

At a high level:

```mermaid
flowchart TD
    ROOT[(gstklvplugin)]

    ROOT --> SRC["src"]
    ROOT --> INC["include/gstklv"]
    ROOT --> DATA[(data)]
    ROOT --> TEST["tests"]
    ROOT --> EX["examples"]
    ROOT --> DOC["doc"]
    ROOT --> TOOLS["tools"]
    ROOT --> SCRIPTS["scripts"]
    ROOT --> PKG["packaging/deb"]

    SRC --> KLV["KLV helpers"]
    SRC --> PLUGINS["GStreamer elements"]
    SRC --> TS["MPEG-TS helpers"]

    DATA --> REG["ST 0601.8 registry"]

    TEST --> CHECK["gst-check / GstHarness"]
    TEST --> SMOKE["Pipeline smoke tests"]

    EX --> PY["Python"]
    EX --> CPP["C++"]

    classDef root fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef code fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef data fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef test fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef docs fill:#37474F,stroke:#90A4AE,color:#FFFFFF,stroke-width:2px;
    classDef example fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class ROOT root;
    class SRC,INC,KLV,PLUGINS,TS code;
    class DATA,REG data;
    class TEST,CHECK,SMOKE test;
    class DOC,TOOLS,SCRIPTS,PKG docs;
    class EX,PY,CPP example;
```

---

# Documentation map

## Getting started

- **[[Installation]]**
- **[[Quick Start]]**

## Architecture

- **[[Pipeline Architecture]]**
- **[[Video–Metadata Synchronization]]**
- **[[MPEG-TS Metadata Signaling]]**

## Standards and KLV

- **[[Standards and Compliance]]**
- **[[Understanding KLV]]**
- **[[MISB ST 0601.8]]**
- **[[ST 0601 Tag Reference]]**
- **[[Checksums, BER and Universal Labels]]**

## Plugin reference

- **[[Plugin Reference]]**
- **[[klvmetaenc]]**
- **[[klvmetadec]]**
- **[[klvframeinject]]**
- **[[tspmtrewrite]]**

## Streaming and recording

- **[[SRT Streaming]]**
- **[[UDP Streaming]]**
- **[[MPEG-TS Recording]]**

## Application integration

- **[[Python and C++ Integration]]**

## Development

- **[[Building from Source]]**
- **[[Testing and Validation]]**
- **[[Repository Architecture]]**
- **[[Releases and Compatibility]]**
- **[[Troubleshooting]]**

---

# License

`gstklvplugin` is distributed under:

```text
GNU AGPL-3.0-only
```

See the repository `LICENSE` file for the complete license text.

---

# Next steps

If this is your first time using `gstklvplugin`:

### 1. Install and verify the plugin

➡️ **[[Installation]]**

### 2. Run a minimal working example

➡️ **[[Quick Start]]**

### 3. Understand the complete media architecture

➡️ **[[Pipeline Architecture]]**

### 4. Understand the standards baseline

➡️ **[[Standards and Compliance]]**

### 5. Explore the plugin elements

➡️ **[[Plugin Reference]]**