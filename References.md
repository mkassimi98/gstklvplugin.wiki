# References

This page collects the principal **standards, specifications, upstream documentation, project source files and validation resources** referenced throughout the `gstklvplugin` Wiki.

The goal is to make it easy to distinguish between:

- normative standards;
- broader interoperability profiles;
- GStreamer implementation documentation;
- `gstklvplugin` source-of-truth files;
- tests and verification tools;
- useful background material.

> [!IMPORTANT]
> When evaluating exact compliance or conformance requirements, the applicable **normative specification** always takes precedence over this Wiki and over explanatory project documentation.

---

## 1. Source hierarchy used by this Wiki

When multiple sources describe the same behaviour, this documentation follows the hierarchy below.

```mermaid
flowchart TD
    NORM["Normative standard"]
    CODE["Current gstklvplugin code"]
    REG[(Current tag registry)]
    TEST["Automated tests"]
    DOC["Project documentation"]
    WIKI["GitHub Wiki"]

    NORM --> CODE
    NORM --> REG

    CODE --> TEST
    REG --> TEST

    CODE --> DOC
    REG --> DOC
    TEST --> DOC

    DOC --> WIKI
    NORM --> WIKI

    classDef normative fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef implementation fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef registry fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef validation fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef docs fill:#37474F,stroke:#90A4AE,color:#FFFFFF,stroke-width:2px;

    class NORM normative;
    class CODE implementation;
    class REG registry;
    class TEST validation;
    class DOC,WIKI docs;
```

In practical terms:

1. **Normative standard**  
   Defines the required protocol or metadata semantics.

2. **Current source code**  
   Defines what `gstklvplugin` actually does today.

3. **Current registry**  
   Defines the runtime metadata types, ranges and encodings used by the project.

4. **Tests**  
   Demonstrate expected implementation behaviour and prevent regressions.

5. **Documentation / Wiki**  
   Explains the above material in an implementation-oriented form.

---

# 2. SMPTE ST 336 — KLV

## SMPTE ST 336:2017

**Data Encoding Protocol Using Key-Length-Value**

Official SMPTE publication:

https://pub.smpte.org/latest/st336/st0336-2017.pdf

This is the primary reference for:

- KLV triplet structure;
- Key-Length-Value encoding;
- ASN.1 BER Length encoding;
- Universal Labels;
- KLV groups and Local Sets;
- binary representation rules used by MISB metadata.

The project relies on this standard as the binary foundation underneath MISB ST 0601.

Related Wiki pages:

- [[Understanding KLV]]
- [[Checksums, BER and Universal Labels]]
- [[MISB ST 0601.8]]

---

# 3. MISB ST 0601.8

## MISB ST 0601.8

**UAS Datalink Local Set**

Project baseline:

```text
MISB ST 0601.8
23 October 2014
```

Public PDF:

https://upload.wikimedia.org/wikipedia/commons/1/19/MISB_Standard_0601.pdf

This is the primary metadata specification used by `gstklvplugin v1.0.2`.

It defines:

- the UAS Datalink Local Set Universal Label;
- metadata Tags 1–95;
- engineering-value mappings;
- Tag 1 checksum;
- Tag 2 timestamp;
- Tag 65 Local Set version;
- latitude, longitude and altitude encoding;
- platform and sensor attitude;
- full and offset corner coordinates;
- target, environment and platform metadata;
- references to additional MISB metadata structures.

The current project explicitly targets this revision rather than claiming generic support for all later ST 0601 revisions.

Related Wiki pages:

- [[MISB ST 0601.8]]
- [[ST 0601 Tag Reference]]
- [[Standards and Compliance]]
- [[Video-Metadata Synchronization]]

---

# 4. NGA / Motion Imagery Standards Board

## Motion Imagery Standards Board

Official NGA / Geospatial-Intelligence Standards Working Group page:

https://gwg.nga.mil/gwg/focus-groups/Motion_Imagery_Standards_Board_%28MISB%29.html

The MISB is responsible for developing and maintaining Motion Imagery standards covering areas such as:

- metadata;
- compression;
- transport;
- containers;
- interoperability;
- Motion Imagery conformance assessment.

This page is also important because it explains the relationship between:

```text
MISB standards
MISP
STANAG 4609
Motion Imagery conformance
```

and makes clear that conformance is evaluated at the Motion Imagery system level against an applicable MISP baseline.

---

## Current GEOINT Media Standards Board context

The NGA GEOINT Media Standards Board page is also relevant for the broader current organizational context:

https://gwg.nga.mil/gwg/focus-groups/GEOINT_Media_Standards_Board_%28GMSB%29.html

The GMSB assumes the roles and responsibilities historically associated with the MISB and imagery standardization activities.

For this project, the term **MISB** is still used when referring to the published MISB specifications themselves.

---

# 5. MISB document repository

Some MISB documents and conformance resources are distributed through the NGA / APAN environment.

Information about access:

https://gwg.nga.mil/gwg/focus-groups/MISB_APAN_SharePoint_Site.html

An APAN account may be required for some material.

This is particularly relevant when looking for:

- official MISB document distributions;
- conformance plans;
- conformance tools;
- supporting Motion Imagery documents;
- current MISB community material.

---

# 6. STANAG 4609

## NATO Digital Motion Imagery Standard

`gstklvplugin` is designed for workflows relevant to the broader **STANAG 4609 / Motion Imagery** ecosystem.

The current project documentation uses:

```text
STANAG 4609 Revision 5
```

as the broader interoperability context.

U.S. DoD ASSIST / QuickSearch record:

https://quicksearch.dla.mil/qsDocDetails.aspx?ident_number=278534

The record identifies:

```text
STANAG 4609
Revision 5
NATO Digital Motion Imagery Standard
MISP-2019.1
Active
Promulgation: 30 July 2020
```

> [!IMPORTANT]
> `gstklvplugin` does not claim that using the plugin alone creates a fully STANAG 4609-conformant Motion Imagery system.
>
> The standard covers a broader system-level interoperability context than KLV metadata alone.

Related Wiki page:

- [[Standards and Compliance]]

---

# 7. Motion Imagery Standards Profile

## MISP-2019.1

**NGA Motion Imagery Standards Profile**

The MISP describes the broader Motion Imagery structure and content requirements used in the STANAG 4609 interoperability ecosystem.

Useful public reference:

https://nisp.nw3.dk/standard/nato-nnstd-misp-2019.1.html

The profile covers areas including:

- Motion Imagery classes;
- compression;
- metadata;
- container requirements;
- timing;
- system interoperability;
- referenced commercial and government standards.

The NGA MISB page explains that formal Motion Imagery conformance is evaluated against a **specific MISP version**.

This distinction is why the Wiki avoids statements such as:

```text
gstklvplugin is fully STANAG 4609 compliant
```

and instead describes the exact implemented scope.

---

# 8. MISB ST 1402

MISB ST 1402 is relevant to **KLV metadata carriage and signalling inside MPEG-2 Transport Streams**.

The current project transport path should be understood in conjunction with:

- MISB metadata carriage concepts;
- MPEG-TS Program Map Table signalling;
- GStreamer's actual KLV muxing behaviour.

The project currently uses:

```text
stream_type              = 0x06
registration_descriptor  = KLVA
metadata_descriptor      = 0x26
```

rather than merely advertising:

```text
stream_type = 0x15
```

for a raw-KLV payload that does not contain the corresponding metadata access-unit wrapper.

See:

- [[MPEG-TS Metadata Signaling]]
- [[tspmtrewrite]]
- [[Standards and Compliance]]

For official/current MISB document distribution, use the NGA MISB document resources:

https://gwg.nga.mil/gwg/focus-groups/Motion_Imagery_Standards_Board_%28MISB%29.html

---

# 9. RFC 6597

## RTP Payload Format for SMPTE ST 336 Encoded Data

RFC 6597 provides useful standards background for transporting SMPTE ST 336 KLV over RTP.

RFC Editor:

https://www.rfc-editor.org/rfc/rfc6597.html

Although the principal `gstklvplugin` examples use:

```text
KLV
  ↓
MPEG-TS
  ↓
SRT / UDP / File
```

rather than the RFC 6597 RTP payload format, the RFC is useful for understanding KLV as a transport-independent metadata representation.

---

# 10. GStreamer

`gstklvplugin` is fundamentally a GStreamer plugin, so upstream GStreamer documentation is part of the project's implementation reference set.

## GStreamer documentation

https://gstreamer.freedesktop.org/documentation/

---

## Application Development Manual

https://gstreamer.freedesktop.org/documentation/application-development/

Useful for:

- pipeline construction;
- element states;
- buses;
- pads;
- clocks;
- application integration.

---

## `GstBuffer`

https://gstreamer.freedesktop.org/documentation/gstreamer/gstbuffer.html

Particularly relevant to:

- PTS;
- DTS;
- buffer duration;
- metadata/video synchronization.

Related Wiki page:

- [[Video-Metadata Synchronization]]

---

## `GstPad`

https://gstreamer.freedesktop.org/documentation/gstreamer/gstpad.html

Relevant to:

- dynamic pads;
- pad probes;
- caps negotiation;
- `tsdemux` application integration.

---

## `GstBus`

https://gstreamer.freedesktop.org/documentation/gstreamer/gstbus.html

Relevant to application handling of:

```text
ERROR
EOS
STATE_CHANGED
WARNING
```

and other pipeline messages.

---

# 11. GStreamer MPEG-TS muxer

## `mpegtsmux`

Official documentation:

https://gstreamer.freedesktop.org/documentation/mpegtsmux/mpegtsmux.html

This is one of the most important upstream implementation references for the project.

The current `mpegtsmux` sink pad template explicitly accepts:

```text
meta/x-klv,
parsed=true
```

alongside video and audio elementary streams.

The muxer produces:

```text
video/mpegts
systemstream=true
```

with standard 188-byte packets by default.

This upstream behaviour is a key reason the project has a dedicated:

```text
tspmtrewrite
```

stage following `mpegtsmux`.

Related pages:

- [[Pipeline Architecture]]
- [[MPEG-TS Metadata Signaling]]
- [[tspmtrewrite]]
- [[GStreamer Interoperability]]

---

# 12. GStreamer `appsink`

Applications that need to consume decoded JSON directly commonly use `appsink`.

Documentation:

https://gstreamer.freedesktop.org/documentation/app/appsink.html

Typical use:

```text
meta/x-klv
    │
    ▼
klvmetadec
    │
    ▼
application/json
    │
    ▼
appsink
```

Related page:

- [[Python and C++ Integration]]

---

# 13. GStreamer test framework

## gst-check

https://gstreamer.freedesktop.org/documentation/check/

Used by the repository for element-level testing.

---

## GstHarness

https://gstreamer.freedesktop.org/documentation/check/gstharness.html

Useful for compact in-process testing of GStreamer elements.

The project uses gst-check / GstHarness where appropriate and small explicit test pipelines when a multi-pad element such as `klvframeinject` requires more complete topology validation.

Related page:

- [[Testing and Validation]]

---

# 14. PyGObject

Python examples use GStreamer through GObject Introspection / PyGObject.

Documentation:

https://pygobject.gnome.org/

This provides the Python interface used for:

```python
Gst
GLib
GObject
```

in the repository examples.

Related page:

- [[Python and C++ Integration]]

---

# 15. Meson

Meson is the canonical project build and test system.

Official documentation:

https://mesonbuild.com/

The normal project workflow is:

```bash
meson setup build
meson compile -C build
meson test -C build --print-errorlogs
```

`meson devenv` is also used to run the plugin directly from the build tree.

Related pages:

- [[Installation]]
- [[Building from Source]]
- [[Testing and Validation]]

---

# 16. CMake

CMake is supported as an alternative build path and is used by the repository for C++ example applications.

Official documentation:

https://cmake.org/documentation/

Example project usage:

```bash
cmake -S . -B build-cmake \
  -DGSTKLVPLUGIN_BUILD_EXAMPLES=ON

cmake --build build-cmake
```

Meson remains the canonical test runner.

---

# 17. Docker

Docker documentation:

https://docs.docker.com/

The repository documentation uses containers for:

- development;
- CI;
- installed-runtime images;
- package-based deployment;
- headless streaming tests.

Related page:

- [[Docker]]

---

# 18. gstklvplugin repository

## Main repository

https://github.com/mkassimi98/gstklvplugin

This repository is the primary implementation source for this Wiki.

---

## Current stable release

`v1.0.2`

https://github.com/mkassimi98/gstklvplugin/releases/tag/v1.0.2

The Wiki is currently written against this release baseline.

---

# 19. Core source files

## Plugin registration

[`src/plugins/plugin.c`](https://github.com/mkassimi98/gstklvplugin/blob/main/src/plugins/plugin.c)

Registers:

```text
klvmetaenc
klvmetadec
klvframeinject
tspmtrewrite
```

---

## JSON → KLV encoder

[`src/plugins/klvencode.c`](https://github.com/mkassimi98/gstklvplugin/blob/main/src/plugins/klvencode.c)

Relevant to:

- JSON parsing;
- Local Set generation;
- Universal Label;
- BER Length;
- Tag 1 construction;
- checksum generation.

Related page:

- [[klvmetaenc]]

---

## KLV → JSON decoder

[`src/plugins/klvdecode.c`](https://github.com/mkassimi98/gstklvplugin/blob/main/src/plugins/klvdecode.c)

Relevant to:

- UL validation;
- BER parsing;
- tag decoding;
- inverse scaling;
- checksum verification;
- JSON generation.

Related page:

- [[klvmetadec]]

---

## Video / metadata injector

[`src/plugins/klvframeinject.c`](https://github.com/mkassimi98/gstklvplugin/blob/main/src/plugins/klvframeinject.c)

Relevant to:

- AU-aligned H.264/H.265;
- per-frame metadata snapshots;
- `tags-json`;
- PTS/DTS copying;
- fallback metadata properties;
- current checksum and system-time implementation behaviour.

Related pages:

- [[klvframeinject]]
- [[Video-Metadata Synchronization]]
- [[Known Issues and Limitations]]

---

## MPEG-TS PMT rewriter

[`src/plugins/tspmtrewrite.c`](https://github.com/mkassimi98/gstklvplugin/blob/main/src/plugins/tspmtrewrite.c)

Relevant to:

- PAT / PMT handling;
- KLV PID discovery;
- PMT rewriting;
- `KLVA`;
- metadata descriptor `0x26`;
- current `stream_type = 0x06` model.

Related pages:

- [[tspmtrewrite]]
- [[MPEG-TS Metadata Signaling]]

---

# 20. KLV helper implementation

## BER helpers

[`src/klv/klv_ber.c`](https://github.com/mkassimi98/gstklvplugin/blob/main/src/klv/klv_ber.c)

Implements BER Length encoding/decoding.

---

## Checksum helper

[`src/klv/klv_checksum.c`](https://github.com/mkassimi98/gstklvplugin/blob/main/src/klv/klv_checksum.c)

Implements the project's BCC-16 helper.

---

## Universal Label helpers

[`src/klv/klv_ul.c`](https://github.com/mkassimi98/gstklvplugin/blob/main/src/klv/klv_ul.c)

Contains Universal Label functionality used by the plugin.

---

# 21. Metadata registry

The current project runtime registry is:

[`data/stanag4609_tags.ini`](https://github.com/mkassimi98/gstklvplugin/blob/main/data/stanag4609_tags.ini)

This is one of the most important project source files.

It defines the current ST 0601.8 project baseline for:

```text
Tags 1–95
```

including:

- tag names;
- types;
- lengths;
- units;
- engineering ranges;
- numeric mappings.

> [!IMPORTANT]
> When the Wiki and the current registry disagree about an implementation value, the current repository must be re-audited before assuming the Wiki is correct.

Related pages:

- [[MISB ST 0601.8]]
- [[ST 0601 Tag Reference]]

---

# 22. Project standards documentation

## Standards notes

[`doc/standards.md`](https://github.com/mkassimi98/gstklvplugin/blob/main/doc/standards.md)

Includes the project's current standards baseline and implementation decisions.

---

## Plugin integration guide

[`doc/plugin_usage_guide.md`](https://github.com/mkassimi98/gstklvplugin/blob/main/doc/plugin_usage_guide.md)

Primary reference for integrating the plugin into Python and C++ applications.

Related page:

- [[Python and C++ Integration]]

---

## General examples

[`doc/examples.md`](https://github.com/mkassimi98/gstklvplugin/blob/main/doc/examples.md)

Describes repository example workflows.

---

## Docker guide

[`doc/docker.md`](https://github.com/mkassimi98/gstklvplugin/blob/main/doc/docker.md)

Related page:

- [[Docker]]

---

## Tests documentation

[`doc/tests.md`](https://github.com/mkassimi98/gstklvplugin/blob/main/doc/tests.md)

Related page:

- [[Testing and Validation]]

---

## Design decisions

[`doc/design_decisions.md`](https://github.com/mkassimi98/gstklvplugin/blob/main/doc/design_decisions.md)

Related page:

- [[Design Decisions]]

---

## Release process

[`doc/releasing.md`](https://github.com/mkassimi98/gstklvplugin/blob/main/doc/releasing.md)

Related page:

- [[Releases and Compatibility]]

---

# 23. Python examples

## Complete 95-tag example

[`examples/test_95_tags.py`](https://github.com/mkassimi98/gstklvplugin/blob/main/examples/test_95_tags.py)

This is one of the primary functional examples for the current ST 0601.8 Tag 1–95 registry.

---

## SRT sender

[`examples/srt-pipelines/python/srt_sender_95tags.py`](https://github.com/mkassimi98/gstklvplugin/blob/main/examples/srt-pipelines/python/srt_sender_95tags.py)

---

## SRT receiver

[`examples/srt-pipelines/python/srt_receiver_95tags.py`](https://github.com/mkassimi98/gstklvplugin/blob/main/examples/srt-pipelines/python/srt_receiver_95tags.py)

---

## UDP sender

[`examples/udp-pipelines/python/udp_sender_95tags.py`](https://github.com/mkassimi98/gstklvplugin/blob/main/examples/udp-pipelines/python/udp_sender_95tags.py)

---

## UDP receiver

[`examples/udp-pipelines/python/udp_receiver_95tags.py`](https://github.com/mkassimi98/gstklvplugin/blob/main/examples/udp-pipelines/python/udp_receiver_95tags.py)

---

## MPEG-TS recorder

[`examples/ts/python/klv_recorder.py`](https://github.com/mkassimi98/gstklvplugin/blob/main/examples/ts/python/klv_recorder.py)

---

## MPEG-TS reader

[`examples/ts/python/klv_video_reader.py`](https://github.com/mkassimi98/gstklvplugin/blob/main/examples/ts/python/klv_video_reader.py)

---

# 24. Verification tools

## MPEG-TS / KLV verifier

[`tools/verify_ts_klv.py`](https://github.com/mkassimi98/gstklvplugin/blob/main/tools/verify_ts_klv.py)

Used to inspect:

- PAT;
- PMT;
- elementary-stream PIDs;
- KLV registration;
- metadata descriptors;
- current KLV signalling.

Typical usage:

```bash
python3 tools/verify_ts_klv.py \
  capture.ts \
  --list-all
```

---

## SRT Transport Stream capture tool

[`tools/capture_ts_from_srt.py`](https://github.com/mkassimi98/gstklvplugin/blob/main/tools/capture_ts_from_srt.py)

Useful for capturing a live SRT MPEG-TS stream for offline inspection.

---

# 25. Automated tests

The repository's test suite is another important implementation reference.

Primary locations:

```text
tests/check/
tests/smoke/
```

Repository:

https://github.com/mkassimi98/gstklvplugin/tree/main/tests

The tests cover areas including:

- plugin factories;
- pad templates;
- Universal Labels;
- BER;
- checksum helpers;
- JSON ↔ KLV;
- binary fields;
- timestamp propagation;
- `klvframeinject`;
- PAT / PMT helpers;
- PMT rewriting;
- transport round trips;
- staged installation.

Related page:

- [[Testing and Validation]]

---

# 26. Which reference should I use?

| Question | Primary reference |
|---|---|
| What is valid KLV syntax? | SMPTE ST 336 |
| What does ST 0601 Tag N mean? | MISB ST 0601.8 |
| What type/range does the current plugin actually use? | `stanag4609_tags.ini` |
| How does JSON become KLV? | `klvencode.c` |
| How is KLV decoded? | `klvdecode.c` |
| How are video and KLV timestamps associated? | `klvframeinject.c` + `GstBuffer` docs |
| How does GStreamer accept KLV into MPEG-TS? | upstream `mpegtsmux` documentation |
| Why does this project use `0x06 + KLVA`? | `tspmtrewrite.c` + project standards documentation |
| What is broader STANAG 4609 conformance? | MISP / NGA MISB documentation |
| Does current behaviour have a regression test? | `tests/check` / `tests/smoke` |
| How do I integrate from Python/C++? | `plugin_usage_guide.md` + example applications |
| How do I validate an actual TS? | `tools/verify_ts_klv.py` |

---

# 27. Standards vs implementation

A recurring rule throughout this Wiki is:

```mermaid
flowchart LR
    STANDARD["What the standard requires"]
    IMPLEMENTATION["What v1.0.2 currently does"]
    TEST["What tests verify"]
    DOCUMENT["What the Wiki explains"]

    STANDARD --> DOCUMENT
    IMPLEMENTATION --> DOCUMENT
    TEST --> DOCUMENT

    STANDARD -. "may expose a gap" .-> IMPLEMENTATION

    classDef standard fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef implementation fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef validation fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef docs fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class STANDARD standard;
    class IMPLEMENTATION implementation;
    class TEST validation;
    class DOCUMENT docs;
```

A difference between the first two is **not automatically documentation error**.

It may instead represent:

- a known implementation limitation;
- an interoperability decision;
- a standards ambiguity;
- a pending bug fix.

These differences are explicitly documented in:

➡️ **[[Standards and Compliance]]**

➡️ **[[Known Issues and Limitations]]**

➡️ **[[Design Decisions]]**

---

# 28. Recommended reading order

For someone learning the project from scratch:

```text
SMPTE ST 336
        ↓
Understanding KLV
        ↓
MISB ST 0601.8
        ↓
ST 0601 Tag Reference
        ↓
Pipeline Architecture
        ↓
Video-Metadata Synchronization
        ↓
MPEG-TS Metadata Signaling
        ↓
Plugin Reference
        ↓
Python and C++ Integration
```

For someone validating standards behaviour:

```text
MISB ST 0601.8
        ↓
Standards and Compliance
        ↓
Checksums, BER and Universal Labels
        ↓
ST 0601 Tag Reference
        ↓
Current source code
        ↓
Current tests
        ↓
verify_ts_klv.py
```

---

# 29. Wiki navigation

### Getting started

- [[Installation]]
- [[Quick Start]]

### Architecture

- [[Pipeline Architecture]]
- [[Video-Metadata Synchronization]]
- [[MPEG-TS Metadata Signaling]]
- [[GStreamer Interoperability]]

### Standards

- [[Standards and Compliance]]
- [[Understanding KLV]]
- [[MISB ST 0601.8]]
- [[ST 0601 Tag Reference]]
- [[Checksums, BER and Universal Labels]]
- [[Security and Robustness]]

### Plugin reference

- [[Plugin Reference]]
- [[klvmetaenc]]
- [[klvmetadec]]
- [[klvframeinject]]
- [[tspmtrewrite]]

### Examples and integration

- [[Examples and Tools]]
- [[SRT Streaming]]
- [[UDP Streaming]]
- [[MPEG-TS Recording]]
- [[Python and C++ Integration]]

### Development

- [[Design Decisions]]
- [[Building from Source]]
- [[Testing and Validation]]
- [[Repository Architecture]]
- [[Packaging and Deployment]]
- [[Docker]]
- [[Releases and Compatibility]]
- [[Known Issues and Limitations]]
- [[Troubleshooting]]

---

# 30. Citation policy for this Wiki

When extending this Wiki:

1. Prefer the **official standards organization** whenever the document is publicly available.
2. Reference the exact project source file for implementation-specific claims.
3. Reference the current runtime registry for tag representation.
4. Reference tests when describing validated behaviour.
5. Clearly identify third-party mirrors when an official public PDF is not directly available.
6. Never imply that a secondary explanation overrides the applicable normative specification.
7. Keep URLs clean and canonical.

The project intentionally avoids analytics or source-tracking parameters in documentation URLs.

---

# 31. Final note

`gstklvplugin` exists at the boundary between several domains:

```text
KLV binary encoding
        +
UAS metadata semantics
        +
GStreamer timestamps
        +
MPEG-TS signalling
        +
network transport
```

No single document describes every layer.

For that reason, this Wiki should always be read together with:

- the applicable standards;
- current GStreamer documentation;
- the current `gstklvplugin` source;
- the current metadata registry;
- and the project's automated tests.