# tspmtrewrite

PMT rewriter for the current KLV-in-MPEG-TS interoperability path.

## Caps

```text
video/mpegts, systemstream=true, packetsize=188
```

Place it after `mpegtsmux`.

## Defaults

| Property | Default |
|---|---|
| metadata app format | `0xFFFF` |
| app identifier | `MISB` |
| metadata format | `0xFF` |
| format identifier | `KLVA` |
| service id | `0x01` |
| flags | `0x00` |

## Current output

```text
stream_type = 0x06
registration_descriptor = KLVA
metadata_descriptor = 0x26
```

## Limits

- rewrites KLVA-tagged PMT entries;
- PMT must fit current single-packet rewrite capacity;
- one-KLV-PID-oriented design;
- no metadata AU wrapper generation for literal `0x15`.



## In-place transport transform

`tspmtrewrite` is a `GstBaseTransform` operating in-place on 188-byte MPEG-TS data. It tracks PAT/PMT state while buffers flow and substitutes rewritten PMT packets when the target section is supported.

## Discovery algorithm

Conceptually:

```mermaid
flowchart TD
    TS[("TS packets")] --> PID0PID 0?
    PID0 -->|Yes| PAT["parse PAT"]
    PAT --> PMTPID["remember PMT PID"]
    PID0 -->|No| CHECKcurrent PMT PID?
    CHECK -->|Yes| PMT["parse / rewrite PMT"]
    CHECK -->|No| PASS["pass through"]
    PMT --> OUT["replace PMT packet"]
    PASS --> OUT

    classDef transport fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef decision fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    classDef plugin fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef output fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class TS transport;
    class PID0,CHECK decision;
    class PAT,PMTPID,PMT plugin;
    class PASS,OUT output;
```

## Descriptor configuration

All default metadata descriptor fields are properties so integrators can change the application/format IDs and service identifier without editing code.

Identifiers are four-character values. The defaults are `MISB` and `KLVA`.

## Stream-type rationale

The element deliberately keeps the KLV elementary stream as private PES (`0x06`) plus the `KLVA` registration. This is a compatibility contract with the actual raw-KLV path used by GStreamer.

Treat a future move to literal `0x15` as a payload-format feature, not a one-byte PMT edit.

## PMT capacity

A multi-packet PMT requires section reassembly, modification, re-fragmentation and continuity handling across several TS packets. v1.0.2 intentionally limits rewriting to the simpler single-packet case.

## Verification

Validate both the PMT and downstream behaviour:

```bash
python3 tools/verify_ts_klv.py capture.ts --list-all
```

Then confirm the stream is actually exposed as KLV by the intended receiver/demuxer.

## PMT processing sequence

```mermaid
flowchart LR
    IN[("188-byte TS packets")] --> PAT["Observe PAT"]
    PAT --> PID["Discover PMT PID"]
    PID --> PARSE["Parse PMT"]
    PARSE --> FIND{"KLVA entry?"}
    FIND -->|yes| REWRITE["Rewrite ES descriptors"]
    REWRITE --> VER["Increment version"]
    VER --> CRC["Rebuild PSI CRC"]
    CRC --> OUT[("Rewritten TS")]
    FIND -->|no| PASS["Pass through"]
    PASS --> OUT

    classDef data fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef process fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef decision fill:#8D6E00,stroke:#FFD54F,color:#FFFFFF,stroke-width:2px;
    class IN,OUT data;
    class PAT,PID,PARSE,REWRITE,VER,CRC,PASS process;
    class FIND decision;
```

## Why PMT versioning matters

Receivers use the PSI `version_number` to identify table changes. Modifying descriptor bytes without changing version can leave receivers with cached old information. The rewriter therefore treats version/CRC/continuity as part of one coherent PMT rewrite operation.

## Descriptor ownership

The rewriter is the right layer for **transport signalling**, not KLV semantics. Do not put ST 0601 tag manipulation here. Conversely, do not try to solve a PMT interoperability problem by changing the ST 0601 payload.

## Verification beyond `gst-inspect`

`gst-inspect` can verify the element exists and expose its properties, but it cannot prove the produced PMT is correct for a specific capture. Use `verify_ts_klv.py` against the actual emitted TS.

## References

- [src/plugins/tspmtrewrite.c](https://github.com/mkassimi98/gstklvplugin/tree/main/src/plugins/tspmtrewrite.c)
- [src/ts/ts_psi.c](https://github.com/mkassimi98/gstklvplugin/tree/main/src/ts/ts_psi.c)
- [src/ts/ts_crc32.c](https://github.com/mkassimi98/gstklvplugin/tree/main/src/ts/ts_crc32.c)
- [doc/compliance_appendix.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/compliance_appendix.md)
- [GStreamer `mpegtsmux`](https://gstreamer.freedesktop.org/documentation/mpegtsmux/mpegtsmux.html)
- [GStreamer `tsdemux`](https://gstreamer.freedesktop.org/documentation/mpegtsdemux/tsdemux.html)

---

For the complete standards and upstream bibliography, see [[References-and-Source-Material|References and Source Material]].
