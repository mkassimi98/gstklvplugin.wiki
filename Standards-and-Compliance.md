# Standards and Compliance

This page defines the standards baseline, implementation scope, interoperability choices, and known strict-conformance differences for **gstklvplugin v1.0.2**.

> [!IMPORTANT]
> `gstklvplugin` does **not** claim that the plugin alone constitutes a fully STANAG 4609-compliant or formally MISB-conformant Motion Imagery system.

## Standards stack

```mermaid
flowchart TD
    SYS["STANAG 4609 / MISP"] --> ST1402["MISB ST 1402"]
    ST1402 --> ST0601["MISB ST 0601.8"]
    ST0601 --> ST336["SMPTE ST 336:2017"]
    ST336 --> GST["GStreamer 1.x"]

    classDef system fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef transport fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef metadata fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef syntax fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef runtime fill:#37474F,stroke:#90A4AE,color:#FFFFFF,stroke-width:2px;

    class SYS system;
    class ST1402 transport;
    class ST0601 metadata;
    class ST336 syntax;
    class GST runtime;
```

| Specification | Baseline used by this Wiki | Project role |
|---|---|---|
| SMPTE ST 336 | ST 336:2017 | KLV Key-Length-Value binary model and BER Lengths |
| MISB ST 0601 | **ST 0601.8** | UAS Datalink Local Set semantics |
| MISB ST 1402 | applicable transport/signalling concepts | KLV carriage and MPEG-TS metadata signalling |
| STANAG 4609 | Revision 5 interoperability context | broader Digital Motion Imagery system context |
| MISP | MISP-2019.1 context for STANAG 4609 Rev. 5 | system-level profile requirements |
| GStreamer | 1.20 or newer | actual media-processing implementation |

## SMPTE ST 336

The outer packet model is:

```text
Key | Length | Value
```

For the ST 0601.8 UAS Datalink Local Set, the Key is:

```text
06 0E 2B 34 02 0B 01 01 0E 01 03 01 01 00 00 00
```

Length fields use minimal ASN.1 BER short or long form.

## MISB ST 0601.8

The current registry follows the allocation through **Tag 95**. `v1.0.2` corrected the previous divergence beginning at Tag 81 and also corrected Tags 12, 20, 43, 44, 79 and 80.

Important packet-level requirements include:

- Tag 2 represents Unix time in **microseconds**.
- Tag 1 is the BCC-16 checksum and is the final Local Set item.
- Tag 65 identifies the UAS Local Set version; `8` identifies ST 0601.8.
- Local Set tag identifiers use BER-OID.
- Lengths use minimal BER.
- Unknown, correctly formatted tags must not make known tags after them unreadable.

### Tag 93 ambiguity

ST 0601.8 Section 8.93 contains an internal `±180` versus `±90` inconsistency. The project implements **±90**, following the tag's conversion text and matching Tags 90–92.

### Opaque referenced data

| Tag | Name | Referenced material |
|---:|---|---|
| 81 | Image Horizon Pixel Pack | MISB RP 0701 concepts |
| 94 | MIIS Core Identifier | MISB ST 1204 Binary Value |
| 95 | SAR Motion Imagery Metadata | nested MISB ST 1206 Local Set |

The project preserves these values byte-exactly and does not claim semantic parsing of their inner standards.

## MPEG-TS signalling

Current PMT model:

```text
stream_type              = 0x06
registration_descriptor  = 0x05, "KLVA"
metadata_descriptor      = 0x26
```

The project chooses `0x06 + KLVA` because `mpegtsmux` is carrying raw KLV; simply advertising `0x15` would not create the metadata access-unit wrapper implied by that signalling mode.

## Strict-conformance differences in v1.0.2

| Area | Status | Consequence |
|---|---|---|
| `klvmetaenc` full UAS UL | ✅ | complete 16-byte key |
| `klvmetaenc` checksum coverage | ✅ | normative packet range |
| `klvmetaenc` Tag 2 ordering | ⚠️ | preserves JSON order; caller must put Tag 2 first |
| `klvmetaenc` JSON tag count | ⚠️ | current parser handles up to 64 tags per buffer |
| automatic Tag 65 insertion | ⚠️ | caller must provide it where strict ST 0601.8 requires it |
| `klvmetadec` mismatch detection | ✅ | checksum mismatch detected |
| `klvmetadec` mismatch policy | ⚠️ | warns/continues rather than discarding |
| `klvframeinject` PTS/DTS copy | ✅ | KLV copies video timestamps |
| `klvframeinject` IDs through 95 | ✅ | old >93 ceiling removed |
| `klvframeinject` checksum coverage | ⚠️ | not the complete normative packet range |
| `klvframeinject use-system-time` | ⚠️ | convenience fallback uses seconds; Tag 2 requires microseconds |
| `0x06 + KLVA + 0x26` | ✅ current path | matches raw KLV GStreamer path |
| literal `0x15` metadata AU path | ❌ | wrapper construction not implemented |
| PMT sections > one TS packet | ⚠️ | not rewritten |
| multiple independent KLV services | ⚠️ | current workflow targets one KLV PID |
| RP 0701/ST 1204/ST 1206 semantic parsing | ❌ | opaque payloads |
| formal complete STANAG 4609 conformance | ❌ | not claimed |

## Terminology

- **Implemented** — represented by current code and tests.
- **Supported** — intended to work for the documented contract.
- **Aligned with** — follows relevant concepts without complete-conformance claim.
- **Interoperable with** — designed/tested against the named ecosystem.
- **Compliant/conformant** — reserved for complete applicable requirements and assessment.

## Verification

```bash
meson setup build
meson compile -C build
meson test -C build --print-errorlogs
./scripts/check_all.sh
python3 examples/test_95_tags.py
python3 tools/verify_ts_klv.py capture.ts --list-all
```

Expected PMT indicators:

```text
stream_type: 0x06
registration_descriptor: KLVA
metadata_descriptor: present
```

## Related pages

- [[Understanding-KLV|Understanding KLV]]
- [[MISB-ST-0601.8|MISB ST 0601.8]]
- [[ST-0601-Tag-Reference|ST 0601 Tag Reference]]
- [[Checksums-BER-and-Universal-Labels|Checksums, BER and Universal Labels]]
- [[MPEG-TS-Metadata-Signaling|MPEG-TS Metadata Signaling]]



## Normative requirement vs project implementation

A useful review pattern is to ask four separate questions for every behaviour:

| Question | Example |
|---|---|
| What does the standard define? | Tag 2 is an 8-byte timestamp in microseconds since epoch. |
| What does the current code generate? | `klvmetaenc` writes an 8-byte big-endian value supplied by JSON. |
| What does the current convenience path do? | `klvframeinject use-system-time` currently sources seconds. |
| What must an integrating application do? | Provide a correct microsecond Tag 2 through `tags-json` for production use. |

The same model is used for checksum acceptance policy and MPEG-TS signalling.

## STANAG 4609 / MISP scope

STANAG 4609 is a **system interoperability context**, not a synonym for ST 0601. A complete Motion Imagery stream may have requirements covering compression, MPEG-2 TS system structure, metadata, timing, transport and other MISB specifications.

For this reason the project uses careful wording:

- **ST 0601.8 support** refers to the UAS Local Set baseline implemented by the registry and KLV elements.
- **ST 1402-oriented signalling** refers to the PMT metadata concepts used by `tspmtrewrite`.
- **STANAG 4609 workflow/context** refers to the wider Motion Imagery architecture assembled with normal GStreamer components.
- **formal STANAG/MISP conformance** is not claimed for the plugin alone.

## Requirements-to-code map

| Standards concern | Project implementation |
|---|---|
| UAS Local Set UL | `include/gstklv/internal/klv_ul.h`, `src/klv/klv_ul.c` |
| BER Length | `src/klv/klv_ber.c` |
| BCC-16 helper | `src/klv/klv_checksum.c` |
| tag definitions / scaling metadata | `data/stanag4609_tags.ini` |
| JSON → KLV | `src/plugins/klvencode.c` |
| KLV → JSON | `src/plugins/klvdecode.c` |
| frame-associated metadata | `src/plugins/klvframeinject.c` |
| PAT/PMT/PSI helpers | `src/ts/ts_psi.c`, `src/ts/ts_crc32.c` |
| PMT rewrite | `src/plugins/tspmtrewrite.c` |
| wire verification | `tools/verify_ts_klv.py` |

## Current strictness levels

### Strongly enforced by code

- complete 16-byte ST 0601 UAS UL on decode;
- BER parsing with buffer-bound checks;
- numeric conversion according to the registry;
- Tag 1 generated internally by `klvmetaenc`;
- Tag 1 excluded from decoded JSON;
- KLV/video PTS/DTS association in `klvframeinject`;
- PMT rewrite defaults and descriptor construction.

### Detected but not strictly rejected

- `klvmetadec` checksum mismatch;
- Tag 1 appearing before the Local Set ends.

These produce warnings in v1.0.2.

### Application responsibilities

- provide valid physical values and coherent telemetry;
- provide microsecond Tag 2 values for production ST 0601 timestamping;
- include Tag 65 where strict ST 0601.8 packet requirements apply;
- respect Tag 2 ordering in paths that preserve input ordering;
- provide valid nested bytes for opaque fields.

## Standards change-control policy

Changing the baseline from ST 0601.8 to a later revision should be treated as a versioned engineering change, not an INI edit performed casually. A revision upgrade should review:

- tag allocation;
- tag semantics and reserved values;
- mandatory/conditional fields;
- Local Sets and Packs;
- range mappings and special indicators;
- timestamp requirements;
- packet ordering;
- tests and example payloads;
- backward compatibility.

## References and source material

### Normative / standards-facing

- [SMPTE ST 336:2017 PDF](https://pub.smpte.org/pub/st336/st0336-2017.pdf)
- [MISB ST 0601.8 public PDF copy](https://upload.wikimedia.org/wikipedia/commons/1/19/MISB_Standard_0601.pdf)
- [NGA MISB home / standards context](https://gwg.nga.mil/gwg/focus-groups/Motion_Imagery_Standards_Board_%28MISB%29.html)
- [MISB ST 1402 PDF location](https://gwg.nga.mil/misb/docs/standards/ST1402.pdf)
- [NATO NSO STANAG 4609 Ed. 5 record](https://nso.nato.int/nso/nsdd/main/standards/stanag-details/9257/EN)
- [NISP MISP-2019.1 reference record](https://nisp.nw3.dk/standard/nato-nnstd-misp-2019.1.html)

### Project evidence

- [doc/standards.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/standards.md)
- [doc/compliance_appendix.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/compliance_appendix.md)
- [data/stanag4609_tags.ini](https://github.com/mkassimi98/gstklvplugin/tree/main/data/stanag4609_tags.ini)
- [src/plugins/klvencode.c](https://github.com/mkassimi98/gstklvplugin/tree/main/src/plugins/klvencode.c)
- [src/plugins/klvdecode.c](https://github.com/mkassimi98/gstklvplugin/tree/main/src/plugins/klvdecode.c)
- [src/plugins/klvframeinject.c](https://github.com/mkassimi98/gstklvplugin/tree/main/src/plugins/klvframeinject.c)
- [src/plugins/tspmtrewrite.c](https://github.com/mkassimi98/gstklvplugin/tree/main/src/plugins/tspmtrewrite.c)
- [Test tree](https://github.com/mkassimi98/gstklvplugin/tree/main/tests/)

## References

- SMPTE ST 336:2017: https://pub.smpte.org/latest/st336/st0336-2017.pdf
- MISB: https://gwg.nga.mil/gwg/focus-groups/Motion_Imagery_Standards_Board_%28MISB%29.html
- ST 0601.8 public copy: https://upload.wikimedia.org/wikipedia/commons/1/19/MISB_Standard_0601.pdf
- GStreamer `mpegtsmux`: https://gstreamer.freedesktop.org/documentation/mpegtsmux/mpegtsmux.html
- Project standards notes: https://github.com/mkassimi98/gstklvplugin/tree/main/doc/standards.md

---

For the complete standards and upstream bibliography, see [[References-and-Source-Material|References and Source Material]].
