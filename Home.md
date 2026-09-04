# gstklvplugin Wiki

Welcome to the **gstklvplugin** documentation.

`gstklvplugin` is a GStreamer 1.x plugin suite for building end-to-end video and
KLV metadata workflows. It provides encoding and decoding of MISB ST 0601.8
metadata, frame-synchronised KLV generation, and MPEG-TS metadata signalling
for applications involving recorded or live Motion Imagery streams.

The project is written primarily in C and integrates directly with the
GStreamer plugin ecosystem.

---

## What does gstklvplugin provide?

The plugin suite contains four GStreamer elements:

| Element | Input | Output | Purpose |
|---|---|---|---|
| `klvmetaenc` | `application/json` | `meta/x-klv` | Encode JSON metadata into MISB ST 0601.8 KLV |
| `klvmetadec` | `meta/x-klv` | `application/json` | Decode MISB ST 0601.8 KLV into JSON |
| `klvframeinject` | H.264 / H.265 video | Video + KLV | Generate KLV metadata synchronised with video frames |
| `tspmtrewrite` | MPEG-TS | MPEG-TS | Rewrite PMT metadata signalling for KLV interoperability |

Together, these elements can be used to construct complete workflows such as:

    metadata
       │
       ▼
    JSON → KLV
              \
    video ──────→ MPEG-TS → SRT / UDP / file
              /
        synchronised KLV

and on the receiving side:

    SRT / UDP / file
           │
           ▼
       MPEG-TS
        /    \
     video   KLV
              │
              ▼
             JSON

---

## Standards baseline

`gstklvplugin` is built around the following standards and specifications:

| Standard | Role in gstklvplugin |
|---|---|
| **SMPTE ST 336** | KLV Key-Length-Value encoding model |
| **MISB ST 0601.8** | UAS Datalink Local Set implemented by the encoder and decoder |
| **MISB ST 1402** | MPEG-TS metadata carriage and signalling concepts |
| **STANAG 4609 / MISP** | Motion Imagery interoperability context |

### Important compliance note

The project currently implements **MISB ST 0601.8** as its UAS Datalink Local
Set baseline.

Later revisions of ST 0601 exist and introduce additional metadata items and
encoding rules. Support for ST 0601.8 must therefore not be interpreted as
support for every later ST 0601 revision.

Likewise, `gstklvplugin` provides components useful for constructing
STANAG 4609 / MISB-oriented Motion Imagery workflows, but the plugin by itself
does not constitute certification or conformance of a complete Motion Imagery
system.

See **[[Standards and Compliance]]** for the exact implementation scope.

---

## MISB ST 0601.8 support

The project contains a registry for the **93 metadata items defined by the
ST 0601.8 baseline**.

It handles:

- SMPTE Universal Label identification
- BER-encoded packet lengths
- BER-OID Local Set tags
- MISB ST 0601 value scaling
- 64-bit timestamps
- binary / nested Local Set payloads
- MISB checksum generation and validation
- unknown-tag handling at the KLV layer

The UAS Datalink Local Set Universal Label used by the project is:

    06 0E 2B 34 02 0B 01 01
    0E 01 03 01 01 00 00 00

See **[[MISB ST 0601.8]]** and **[[ST 0601 Tag Reference]]** for details.

---

## MPEG-TS and KLV

GStreamer provides native `meta/x-klv` support in its MPEG Transport Stream
muxing infrastructure.

A typical gstklvplugin sender architecture is:

    Video Source
        │
        ▼
    H.264 / H.265 Encoder
        │
        ▼
    Parser
        │
        ▼
    klvframeinject
       /       \
    video      KLV
       \       /
       mpegtsmux
           │
           ▼
      tspmtrewrite
           │
           ▼
      SRT / UDP / File

`tspmtrewrite` exists because standards-level MPEG-TS metadata signalling and
real-world GStreamer KLV interoperability are not identical concerns.

The current gstklvplugin transport path uses:

    stream_type = 0x06
    registration_descriptor = "KLVA"
    metadata_descriptor = 0x26

This allows raw KLV carried by the GStreamer MPEG-TS path to remain
interoperable with `tsdemux`.

The rationale and the distinction between asynchronous and synchronous
metadata carriage are explained in **[[MPEG-TS Metadata Signaling]]**.

---

## Where should I start?

### I just want to try the plugin

Start with:

**[[Installation]] → [[Quick Start]]**

You will build the plugin, validate that GStreamer can discover it and run a
local JSON → KLV → JSON round trip.

### I want to stream video + metadata

See:

- **[[SRT Streaming]]**
- **[[UDP Streaming]]**
- **[[MPEG-TS Recording]]**

### I want to integrate it into my application

See:

- **[[klvmetaenc]]**
- **[[klvmetadec]]**
- **[[klvframeinject]]**
- **[[tspmtrewrite]]**
- **[[Python and C++ Integration]]**

### I want to understand the standards

Start with:

**[[Understanding KLV]] → [[MISB ST 0601.8]] → [[MPEG-TS Metadata Signaling]]**

---

## Supported workflows

The repository includes working examples for:

- local JSON ↔ KLV validation
- H.264 video with per-frame KLV metadata
- H.265 integration through `klvframeinject`
- MPEG-TS recording and playback
- SRT video + metadata streaming
- UDP video + metadata streaming
- Python GStreamer applications
- C++ GStreamer applications
- MPEG-TS PMT inspection and validation

The examples are intended not only as demonstrations but also as integration
references for real applications.

---

## Project philosophy

The project follows three main principles:

**Standards first.**  
KLV packets should have well-defined meaning and encoding rather than simply
being arbitrary binary payloads.

**Video and metadata belong on the same timeline.**  
Metadata transport is useful only when consumers can correctly associate it
with the imagery it describes.

**Interoperability matters more than theoretical signalling.**  
Where standards requirements interact with actual GStreamer behaviour, the
implementation documents the distinction explicitly instead of hiding it.

---

## Current release

The current stable release is:

**v1.0.1**

This release includes the corrected MISB ST 0601.8 UAS Datalink Local Set
Universal Label and additional conformance tests around the complete 16-byte
key.

For release history, see **[[Releases and Compatibility]]**.

---

## License

gstklvplugin is distributed under the **GNU AGPL-3.0-only** license.

---

## Next steps

➡️ **[[Installation]]**

➡️ **[[Quick Start]]**

➡️ **[[Plugin Reference]]**

➡️ **[[Standards and Compliance]]**

➡️ **[[Pipeline Architecture]]**