# MPEG-TS Metadata Signaling

## Current path

```text
stream_type              = 0x06
registration_descriptor  = KLVA
metadata_descriptor      = 0x26
```

## PAT / PMT model

```mermaid
flowchart TD
    TS[("MPEG-TS")] --> PAT["PAT PID 0x0000"]
    PAT --> PMTPID["PMT PID"]
    PMTPID --> PMT["PMT"]
    PMT --> VIDEO["Video ES"]
    PMT --> KLV["KLV ES"]

    classDef transport fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef table fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef video fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef metadata fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;

    class TS transport;
    class PAT,PMTPID,PMT table;
    class VIDEO video;
    class KLV metadata;
```

Default descriptor:

```text
26 0D FF FF 4D 49 53 42 FF 4B 4C 56 41 01 00
```

## Why not plain `0x15`?

Changing a PMT byte does not construct a metadata access-unit wrapper. The current `mpegtsmux` path contains raw KLV, so the project advertises the real bytes using the GStreamer-compatible `0x06 + KLVA` model.

## Rewriter responsibilities

- discover PMT PID from PAT;
- identify KLVA entry;
- force current `0x06` stream type;
- ensure registration descriptor;
- add metadata descriptor;
- increment PMT version;
- maintain continuity;
- rebuild CRC.

It does not change video or KLV payload bytes.

## Limits

- one-packet PMT rewrite capacity;
- one KLV PID-oriented workflow;
- no generic conversion among all ST 1402 carriage modes.

## Verify

```bash
python3 tools/verify_ts_klv.py capture.ts --list-all
```

## MPEG-TS system context

An MPEG Transport Stream is made of fixed-size transport packets identified by PIDs. Program Specific Information gives a receiver the map needed to discover the program and its elementary streams.

```mermaid
flowchart LR
    PAT["PAT PID 0x0000"] --> PMT["PMT PID"]
    PMT --> V["Video PID"]
    PMT --> K["KLV PID"]
    V --> PESV["Video PES"]
    K --> PESK["KLV PES"]

    classDef psi fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef video fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef metadata fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;

    class PAT,PMT psi;
    class V,PESV video;
    class K,PESK metadata;
```

The KLV PID is not identified from a hard-coded number; the receiver learns stream semantics from PMT entries and descriptors.

## Registration descriptor

Descriptor tag `0x05` carries a four-byte registration identifier. The project expects/ensures:

```text
4B 4C 56 41
 K  L  V  A
```

That descriptor distinguishes KLVA from arbitrary `stream_type 0x06` private data.

## Metadata descriptor

With current defaults, the full descriptor is:

```text
26 0D
FF FF
4D 49 53 42
FF
4B 4C 56 41
01
00
```

Interpretation:

| Bytes | Meaning |
|---|---|
| `26` | metadata descriptor tag |
| `0D` | payload length |
| `FF FF` | application format uses identifier |
| `4D 49 53 42` | `MISB` |
| `FF` | metadata format uses identifier |
| `4B 4C 56 41` | `KLVA` |
| `01` | metadata service id |
| `00` | decoder configuration flags |

## PMT version and CRC

Changing descriptor bytes changes the PMT section. A correct rewriter therefore also updates:

- PMT version number so receivers can detect the change;
- PSI CRC-32/MPEG-2;
- continuity counter on rewritten PMT packets.

`tspmtrewrite` delegates section parsing/building to the repository TS helper layer.

## Current one-packet PMT design

The element intentionally handles the common case where the rewritten PMT section fits in one 188-byte TS packet. A large PMT with many elementary streams/descriptors is left unchanged with a warning.

This is a project implementation limit, not an MPEG-TS limit.

## Verification strategy

Use two levels:

### Project-specific structural check

```bash
python3 tools/verify_ts_klv.py capture.ts --list-all
```

### General MPEG-TS analysis

A protocol analyser or MPEG-TS inspection tool can independently verify:

- PAT/PMT PID structure;
- stream type;
- descriptors;
- continuity;
- PSI CRC.

## PMT elementary-stream anatomy

At the PMT level, an elementary-stream entry contains a stream type, PID and descriptor loop. For the current KLV path the descriptors carry the information that turns generic private PES data into identifiable KLVA metadata.

```text
stream_type                  0x06
reserved + elementary_PID    <KLV PID>
reserved + ES_info_length    <descriptor bytes>
  descriptor 0x05            KLVA registration
  descriptor 0x26            metadata descriptor
```

A receiver should not interpret every `0x06` stream as KLV. The `KLVA` registration is the critical disambiguator.

## Descriptor bytes

The registration descriptor is conceptually:

```text
05 04 4B 4C 56 41
      K  L  V  A
```

With the default metadata descriptor, the PMT provides both the application and metadata-format identifiers:

```text
26 0D FF FF 4D 49 53 42 FF 4B 4C 56 41 01 00
            M  I  S  B       K  L  V  A
```

## What literal `0x15` would change

A real switch to another metadata stream type is not a one-line PMT edit. It is a payload-format change as well as a signalling change:

```mermaid
flowchart LR
    KLV[("Raw KLV")] --> WRAP["Construct required metadata access unit"]
    WRAP --> PES["Build corresponding PES payload"]
    PES --> SIG["Advertise matching PMT stream type/descriptors"]
    SIG --> TS[("MPEG-TS")]

    classDef data fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef process fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef signal fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    class KLV,TS data;
    class WRAP,PES process;
    class SIG signal;
```

Until that wrapper exists, advertising it would make the PMT describe bytes that are not actually present.

## PSI repetition and receiver discovery

PAT/PMT tables are repeated in transport streams. A receiver joining mid-stream needs those tables to discover the program and KLV PID. PMT rewrite correctness therefore includes not only one section's descriptor bytes but also stable continuity/version behaviour over repeated sections.

## Debugging hierarchy

When `tsdemux` does not expose KLV:

1. confirm PAT points to the expected PMT PID;
2. confirm PMT contains the KLV PID;
3. confirm `stream_type 0x06`;
4. confirm descriptor `0x05 = KLVA`;
5. confirm descriptor `0x26` is well formed;
6. only then inspect KLV PES bytes.

This avoids debugging ST 0601 payloads when the receiver never identified the elementary stream in the first place.

## References

- [GStreamer `mpegtsmux`](https://gstreamer.freedesktop.org/documentation/mpegtsmux/mpegtsmux.html)
- [GStreamer `GstBaseTsMux` (`alignment=7` documentation)](https://gstreamer.freedesktop.org/documentation/mpegtsmux/GstBaseTsMux.html)
- [GStreamer `tsdemux`](https://gstreamer.freedesktop.org/documentation/mpegtsdemux/tsdemux.html)
- [MISB ST 1402 PDF location](https://gwg.nga.mil/misb/docs/standards/ST1402.pdf)
- [doc/compliance_appendix.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/compliance_appendix.md)
- [src/plugins/tspmtrewrite.c](https://github.com/mkassimi98/gstklvplugin/tree/main/src/plugins/tspmtrewrite.c)
- [src/ts/ts_psi.c](https://github.com/mkassimi98/gstklvplugin/tree/main/src/ts/ts_psi.c)
- [src/ts/ts_crc32.c](https://github.com/mkassimi98/gstklvplugin/tree/main/src/ts/ts_crc32.c)

---

For the complete standards and upstream bibliography, see [[References-and-Source-Material|References and Source Material]].
