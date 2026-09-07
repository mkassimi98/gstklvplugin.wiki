# gstklvplugin Wiki

Welcome to the **gstklvplugin** documentation.

`gstklvplugin` is a GStreamer 1.x plugin suite for end-to-end **KLV metadata workflows**, focused on **MISB ST 0601.8 UAS metadata**, frame-associated Motion Imagery, and MPEG Transport Stream integration.

> [!NOTE]
> **Wiki baseline:** `gstklvplugin v1.0.2`  
> **GStreamer:** 1.20 or newer  
> **Metadata baseline:** MISB ST 0601.8, Tags 1–95  
> **License:** GNU AGPL-3.0-only

## What the project provides

| Element | Input | Output | Responsibility |
|---|---|---|---|
| `klvmetaenc` | `application/json` | `meta/x-klv, parsed=true` | Encode flat JSON metadata into ST 0601 KLV |
| `klvmetadec` | `meta/x-klv` | `application/json` | Decode ST 0601 KLV into JSON |
| `klvframeinject` | AU-aligned H.264/H.265 | `video_src` + `klv_src` | Generate one KLV buffer per encoded video Access Unit and copy PTS/DTS |
| `tspmtrewrite` | 188-byte `video/mpegts` | 188-byte `video/mpegts` | Rewrite PMT KLV signalling for the current GStreamer interoperability path |

```mermaid
flowchart LR
    CAM[/"Video source"/] --> ENC["H.264 / H.265 encoder"]
    ENC --> PARSE["AU-aligned parser"]
    META[/"Telemetry / metadata"/] --> INJ["klvframeinject"]
    PARSE --> INJ
    INJ -->|video_src| QV["queue"]
    INJ -->|klv_src| QK["queue"]
    QV --> MUX["mpegtsmux"]
    QK --> MUX
    MUX --> PMT["tspmtrewrite"]
    PMT --> TS[("MPEG-TS")]
    TS --> NET{"Transport"}
    NET --> SRT(["SRT"])
    NET --> UDP(["UDP"])
    NET --> FILE[/"File"/]

    classDef source fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef plugin fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef metadata fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef infra fill:#37474F,stroke:#90A4AE,color:#FFFFFF,stroke-width:2px;
    classDef signal fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef output fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class CAM source;
    class META metadata;
    class INJ,PMT plugin;
    class ENC,PARSE,QV,QK,MUX infra;
    class TS,NET signal;
    class SRT,UDP,FILE output;
```

## Standards model

```mermaid
flowchart TD
    MISP["STANAG 4609 / MISP"] -->|"system interoperability context"| ST1402["MISB ST 1402"]
    ST1402 -->|"metadata carriage / signalling"| ST0601["MISB ST 0601.8"]
    ST0601 -->|"UAS metadata semantics"| ST336["SMPTE ST 336"]
    ST336 -->|"KLV binary representation"| GST["GStreamer 1.x"]

    classDef system fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef transport fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef metadata fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef syntax fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef runtime fill:#37474F,stroke:#90A4AE,color:#FFFFFF,stroke-width:2px;

    class MISP system;
    class ST1402 transport;
    class ST0601 metadata;
    class ST336 syntax;
    class GST runtime;
```

`gstklvplugin` intentionally targets **MISB ST 0601.8**. Later ST 0601 revisions exist; support for ST 0601.8 does not imply support for every later revision.

The project also does **not** claim that the plugin alone makes a complete application STANAG 4609 compliant. See [[Standards-and-Compliance|Standards and Compliance]] for the exact scope and current limitations.

## ST 0601.8 baseline

The runtime registry is:

```text
data/stanag4609_tags.ini
```

and the current `v1.0.2` baseline follows **Tags 1–95**.

The UAS Datalink Local Set Universal Label is:

```text
06 0E 2B 34 02 0B 01 01
0E 01 03 01 01 00 00 00
```

Important opaque fields are intentionally preserved as raw bytes rather than being falsely described as fully parsed:

| Tag | Meaning | Current handling |
|---:|---|---|
| 81 | Image Horizon Pixel Pack | Opaque bytes |
| 94 | MIIS Core Identifier | Opaque ST 1204 Binary Value |
| 95 | SAR Motion Imagery Metadata | Opaque nested ST 1206 Local Set |

See [[MISB-ST-0601.8|MISB ST 0601.8]] and [[ST-0601-Tag-Reference|ST 0601 Tag Reference]].

## Current MPEG-TS signalling

```text
stream_type              = 0x06
registration_descriptor  = "KLVA"
metadata_descriptor      = 0x26
```

This is intentional: the current GStreamer `mpegtsmux` path carries raw KLV rather than constructing the metadata access-unit wrapper that would be required to claim a literal `0x15` payload model.

See [[MPEG-TS-Metadata-Signaling|MPEG-TS Metadata Signaling]].

## Where to start

```mermaid
flowchart TD
    START(["Choose your goal"])
    START --> TRY{"Try the plugin"}
    START --> STREAM{"Stream video + metadata"}
    START --> API{"Integrate into an app"}
    START --> STD{"Understand the standards"}

    TRY --> INSTALL["Installation"]
    INSTALL --> QUICK["Quick Start"]
    STREAM --> ARCH["Pipeline Architecture"]
    ARCH --> SRT["SRT Streaming"]
    ARCH --> UDP["UDP Streaming"]
    ARCH --> REC["MPEG-TS Recording"]
    API --> REF["Plugin Reference"]
    REF --> PY["Python and C++ Integration"]
    STD --> KLV["Understanding KLV"]
    KLV --> ST["MISB ST 0601.8"]
    ST --> TAGS["Tag Reference"]
    TAGS --> TS["MPEG-TS Signaling"]

    classDef start fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef decision fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef docs fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef advanced fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;

    class START start;
    class TRY,STREAM,API,STD decision;
    class INSTALL,QUICK,ARCH,REF,KLV,ST docs;
    class SRT,UDP,REC,PY,TAGS,TS advanced;
```

### First-time user

1. [[Installation]]
2. [[Quick-Start|Quick Start]]
3. [[Pipeline-Architecture|Pipeline Architecture]]

### Standards / KLV

1. [[Standards-and-Compliance|Standards and Compliance]]
2. [[Understanding-KLV|Understanding KLV]]
3. [[MISB-ST-0601.8|MISB ST 0601.8]]
4. [[ST-0601-Tag-Reference|ST 0601 Tag Reference]]
5. [[Checksums-BER-and-Universal-Labels|Checksums, BER and Universal Labels]]
6. [[Video-Metadata-Synchronization|Video-Metadata Synchronization]]
7. [[MPEG-TS-Metadata-Signaling|MPEG-TS Metadata Signaling]]

### Plugin elements

- [[klvmetaenc]]
- [[klvmetadec]]
- [[klvframeinject]]
- [[tspmtrewrite]]

### Streaming and integration

- [[SRT-Streaming|SRT Streaming]]
- [[UDP-Streaming|UDP Streaming]]
- [[MPEG-TS-Recording|MPEG-TS Recording]]
- [[Python-and-Cpp-Integration|Python and C++ Integration]]

## Documentation map

### Getting started

- [[Installation]]
- [[Quick-Start|Quick Start]]
- [[FAQ]]

### Architecture and timing

- [[Pipeline-Architecture|Pipeline Architecture]]
- [[Video-Metadata-Synchronization|Video-Metadata Synchronization]]
- [[MPEG-TS-Metadata-Signaling|MPEG-TS Metadata Signaling]]
- [[GStreamer-Interoperability|GStreamer Interoperability]]

### Standards and wire format

- [[Standards-and-Compliance|Standards and Compliance]]
- [[Understanding-KLV|Understanding KLV]]
- [[MISB-ST-0601.8|MISB ST 0601.8]]
- [[ST-0601-Tag-Reference|ST 0601 Tag Reference]]
- [[Checksums-BER-and-Universal-Labels|Checksums, BER and Universal Labels]]
- [[Security-and-Robustness|Security and Robustness]]

### Elements and application integration

- [[Plugin-Reference|Plugin Reference]]
- [[klvmetaenc]] / [[klvmetadec]] / [[klvframeinject]] / [[tspmtrewrite]]
- [[Python-and-Cpp-Integration|Python and C++ Integration]]

### Examples and operations

- [[Examples-and-Tools|Examples and Tools]]
- [[SRT-Streaming|SRT Streaming]]
- [[UDP-Streaming|UDP Streaming]]
- [[MPEG-TS-Recording|MPEG-TS Recording]]
- [[Troubleshooting]]
- [[Known-Issues-and-Limitations|Known Issues and Limitations]]

### Development and release

- [[Contributing-and-Development-Workflow|Contributing and Development Workflow]]
- [[Design-Decisions|Design Decisions]]
- [[Building-from-Source|Building from Source]]
- [[Testing-and-Validation|Testing and Validation]]
- [[Repository-Architecture|Repository Architecture]]
- [[Packaging-and-Deployment|Packaging and Deployment]]
- [[Docker]]
- [[Releases-and-Compatibility|Releases and Compatibility]]

### Reference

- [[Glossary]]
- [[References-and-Source-Material|References and Source Material]]

## Current stable release

The Wiki is written against **v1.0.2**.

The release establishes the corrected ST 0601.8 allocation through Tag 95, fixes several registry definitions outside the high-tag region, removes the old `tag_id > 93` limit in `klvframeinject`, and documents byte-exact handling for Tags 81, 94 and 95.

See [[Releases-and-Compatibility|Releases and Compatibility]].

## Project philosophy

- **Standards first:** describe what the bytes actually mean.
- **Preserve timing:** video and metadata belong on a coherent media timeline.
- **Keep layers separate:** KLV semantics, GStreamer timing, MPEG-TS muxing and PMT signalling are different responsibilities.
- **Document trade-offs:** interoperability choices and known strict-conformance gaps are explicit.
- **Test behaviour:** unit, helper, smoke and staged-install tests form the regression baseline.

## License

`gstklvplugin` is distributed under **GNU AGPL-3.0-only**.

## Repository

- Project: https://github.com/mkassimi98/gstklvplugin
- Current Wiki baseline release: https://github.com/mkassimi98/gstklvplugin/releases/tag/v1.0.2

## Documentation quality model

This Wiki deliberately separates three kinds of statements:

1. **Normative standard requirements** — what the applicable specification says.
2. **Current implementation behaviour** — what the v1.0.2 code actually does.
3. **Recommended integration practice** — the architecture that has proven reliable with GStreamer in this repository.

That distinction is important around checksum handling, timestamp generation and MPEG-TS signalling. A standards-oriented project is more useful when limitations are explicit than when every feature is labelled "compliant".

### Capability boundaries at a glance

| Area | What the project does | What it intentionally does not claim |
|---|---|---|
| KLV | ST 336 Key/Length/Value, BER lengths, ST 0601 UL | a generic parser for every SMPTE/MISB KLV schema |
| ST 0601 | registry and JSON conversion for Tags 1–95 | semantic parsing of every nested/referenced standard |
| Frame timing | copy video PTS/DTS to generated KLV | sensor fusion or clock discipline |
| MPEG-TS | mux through GStreamer and rewrite KLV PMT signalling | a general ST 1402 carriage-mode transcoder |
| Networking | example SRT/UDP pipelines | reimplementation of SRT or UDP |
| System conformance | building blocks for Motion Imagery workflows | certification of a complete STANAG 4609 system |

## Source-of-truth map

```mermaid
flowchart TD
    STD["Normative standards"] --> DOC["Wiki explanations"]
    CODE["Current source code"] --> DOC
    REG[(stanag4609_tags.ini)] --> DOC
    TEST["Automated tests"] --> DOC
    REL["Release v1.0.2"] --> DOC

    STD --> EXPECT["Expected wire semantics"]
    CODE --> ACTUAL["Actual implementation"]
    REG --> ACTUAL
    TEST --> EVIDENCE["Regression evidence"]

    classDef normative fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef impl fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef data fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef validation fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef output fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class STD normative;
    class CODE,DOC,ACTUAL impl;
    class REG data;
    class TEST,REL,EVIDENCE validation;
    class EXPECT output;
```

If the Wiki and a normative document disagree, use the standard for formal conformance and open an issue or documentation fix for the project.

## Primary references

### Project

- [Repository](https://github.com/mkassimi98/gstklvplugin)
- [v1.0.2 release](https://github.com/mkassimi98/gstklvplugin/releases/tag/v1.0.2)
- [README](https://github.com/mkassimi98/gstklvplugin/blob/main/README.md)
- [CHANGELOG](https://github.com/mkassimi98/gstklvplugin/blob/main/CHANGELOG.md)
- [Repository documentation index](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/index.md)
- [Runtime ST 0601 registry](https://github.com/mkassimi98/gstklvplugin/tree/main/data/stanag4609_tags.ini)

### Standards and external documentation

- [SMPTE ST 336:2017 — Data Encoding Protocol Using Key-Length-Value (PDF)](https://pub.smpte.org/pub/st336/st0336-2017.pdf)
- [MISB ST 0601.8 — UAS Datalink Local Set (public PDF copy)](https://upload.wikimedia.org/wikipedia/commons/1/19/MISB_Standard_0601.pdf)
- [NGA Motion Imagery Standards Board](https://gwg.nga.mil/gwg/focus-groups/Motion_Imagery_Standards_Board_%28MISB%29.html)
- [MISB ST 1402 — MPEG-2 Transport of Compressed Motion Imagery and Metadata (PDF location)](https://gwg.nga.mil/misb/docs/standards/ST1402.pdf)
- [NATO NSO — STANAG 4609 Edition 5](https://nso.nato.int/nso/nsdd/main/standards/stanag-details/9257/EN)
- [GStreamer documentation](https://gstreamer.freedesktop.org/)

A larger curated bibliography is available at [[References-and-Source-Material|References and Source Material]].

---

---

For the complete standards and upstream bibliography, see [[References-and-Source-Material|References and Source Material]].
