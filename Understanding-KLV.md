# Understanding KLV

KLV means **Key-Length-Value**.

For this project:

```text
SMPTE ST 336   → how KLV is encoded
MISB ST 0601.8 → what the UAS metadata means
```

## Outer packet

```text
+----------------------+----------------------+----------------------+
| Key                  | Length               | Value                |
+----------------------+----------------------+----------------------+
| 16-byte SMPTE UL     | BER                  | ST 0601 Local Set    |
+----------------------+----------------------+----------------------+
```

ST 0601.8 UAS Local Set key:

```text
06 0E 2B 34 02 0B 01 01 0E 01 03 01 01 00 00 00
```

## Local Set items

```text
BER-OID Tag | BER Length | Value
```

Examples:

```text
2  UNIX Time Stamp
5  Platform Heading Angle
13 Sensor Latitude
14 Sensor Longitude
65 UAS Datalink LS Version Number
1  Checksum
```

All baseline Tags 1–95 fit in one BER-OID byte.

## BER

```text
7F       → 127
81 80    → 128
82 01 00 → 256
```

Use the minimum representation.

## Numeric mapping

```mermaid
flowchart LR
    ENG[/"Engineering value"/] --> MAP["ST 0601 mapping"]
    MAP --> RAW[("Integer domain")]
    RAW --> BYTES[/"Big-endian bytes"/]
    BYTES --> INV["Inverse mapping"]
    INV --> OUT[/"Engineering value"/]

    classDef input fill:#0D47A1,stroke:#64B5F6,color:#FFFFFF,stroke-width:2px;
    classDef plugin fill:#4527A0,stroke:#B39DDB,color:#FFFFFF,stroke-width:2px;
    classDef binary fill:#00695C,stroke:#80CBC4,color:#FFFFFF,stroke-width:2px;
    classDef output fill:#1B5E20,stroke:#81C784,color:#FFFFFF,stroke-width:2px;

    class ENG input;
    class MAP,INV plugin;
    class RAW,BYTES binary;
    class OUT output;
```

## Time

Tag 2 is absolute Unix time in microseconds. GStreamer PTS/DTS are nanosecond media-timeline timestamps. They are different domains.

## Opaque bytes

The JSON interface can carry raw binary through `hex:` and `base64:`. This is used for nested/referenced fields where the plugin intentionally does not parse the inner standard.

## Transport independence

KLV itself is not SRT, UDP or MPEG-TS. The main repository workflow places KLV inside MPEG-TS, then transports/stores that TS.

## Related

- [[MISB-ST-0601.8|MISB ST 0601.8]]
- [[ST-0601-Tag-Reference|ST 0601 Tag Reference]]
- [[Checksums-BER-and-Universal-Labels|Checksums, BER and Universal Labels]]



## Why KLV exists

KLV separates **identity**, **size**, and **payload**. That makes binary metadata extensible: a receiver can identify a data structure, know exactly how many bytes belong to it, and skip unknown values without needing a fixed C struct.

For a Local Set such as ST 0601:

```text
outer 16-byte UL
outer BER Length
    Tag
    BER Length
    Value
    Tag
    BER Length
    Value
    ...
```

## Universal Labels

The `06 0E 2B 34` SMPTE prefix is common to many Universal Labels; it does not uniquely identify ST 0601. The decoder therefore checks all 16 bytes of the UAS Local Set UL.

## BER Length vs BER-OID

They are related BER concepts but serve different fields:

| Encoding | Used for | Example |
|---|---|---|
| BER Length | number of Value bytes | `81 80` = 128 bytes |
| BER-OID | Local Set tag identifier | Tags 1–95 are single-byte in ST 0601.8 |

Do not encode a Local Set tag ID using the BER Length long-form rules.

## Local Set extensibility

When a receiver encounters an unknown tag, a well-formed Length field gives it enough information to skip the item and continue. That is a major reason KLV Local Sets are useful for evolving metadata standards.

## Engineering values vs wire values

Latitude, heading and altitude are examples of values whose JSON representation is human-friendly but whose wire representation is fixed-width integer data. The registry supplies the type/range used for conversion.

For debugging, always distinguish:

```text
engineering value  ->  encoded integer  ->  big-endian bytes
```

A wrong engineering range can generate perfectly valid KLV bytes that still represent the wrong real-world value.

## Strings and binary data

The project treats `String` and `bytes` differently:

- `String` is textual metadata, capped by the registry/project rules;
- `bytes` is opaque binary content and should use `hex:` or `base64:` in JSON.

This avoids accidental UTF-8/ASCII interpretation of nested MISB structures.

## KLV does not define transport timing

KLV itself does not say "show this metadata with video frame N". That association is provided by the surrounding media system, which is why the project copies GStreamer timestamps onto generated KLV buffers before multiplexing.

## References

- [SMPTE ST 336:2017 PDF](https://pub.smpte.org/pub/st336/st0336-2017.pdf)
- [RFC 6597 — RTP Payload Format for SMPTE 336M Encoded Data](https://www.rfc-editor.org/rfc/rfc6597.html)
- [src/klv/klv_ber.c](https://github.com/mkassimi98/gstklvplugin/tree/main/src/klv/klv_ber.c)
- [src/klv/klv_ul.c](https://github.com/mkassimi98/gstklvplugin/tree/main/src/klv/klv_ul.c)
- [src/klv/klv_scaling.c](https://github.com/mkassimi98/gstklvplugin/tree/main/src/klv/klv_scaling.c)
- [doc/standards.md](https://github.com/mkassimi98/gstklvplugin/tree/main/doc/standards.md)

---

For the complete standards and upstream bibliography, see [[References-and-Source-Material|References and Source Material]].
